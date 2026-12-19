---
layout: post
title:  "Spring Boot 4.2: Safer Defaults for X-Forwarded-* vs Forwarded"
date:   2026-12-19 15:30:00 +0800
lang: en
slug_zh: spring-forwarded-headers
tags: [spring,java]
categories: [spring boot]
image: assets/images/spring-forwarded-headers-en.jpg
description: "The X-Forwarded-* vs RFC 7239 Forwarded header security issue behind reverse proxies: a Forwarded header injected by the client can spoof its IP address, host name and protocol. Reproduced on Spring Boot 3.5.16, 4.1.4 and 4.2.1, with the safer defaults in Spring Framework 7.1 and Spring Boot 4.2, the new server.request.header.forwarded.* properties and mitigations for older versions."
---

When an application sits behind a reverse proxy, the proxy passes the client's real IP address, the host name that was requested and the protocol that was used to the application through forwarded headers. There are two ways to write them: the de facto standard `X-Forwarded-*` headers, and the standard `Forwarded` header defined by RFC 7239. The problem is that most proxies only produce the former and pass the latter through untouched, while Jetty, Reactor Netty and Spring Framework before Spring Boot 4.2 accepted both kinds and preferred `Forwarded`. A client that sends its own `Forwarded` header can therefore forge its own IP address, the host name and the protocol.

On December 17, 2026 the Spring blog published [The X-Forwarded-* vs Forwarded Header Conundrum](https://spring.io/blog/2026/12/17/forwarded-headers-safer-defaults), which describes the safer defaults that Spring Framework and Spring Boot adopted in response. The trigger was a report by security researcher Lauri Koskela, [Forwarded Without Question](https://www.lkoskela.fi/blog/2026-11-05-forwarded-without-question/). This post reproduces the problem on Spring Boot 3.5.16, 4.1.4 and 4.2.1 and covers the new configuration, as well as what to do when upgrading is not an option yet.

The complete code is available in the example projects [https://github.com/qihaiyan/springcamp/tree/main/spring-forwarded-headers](https://github.com/qihaiyan/springcamp/tree/main/spring-forwarded-headers) (WebMvc + Jetty) and [https://github.com/qihaiyan/springcamp/tree/main/spring-forwarded-headers-webflux](https://github.com/qihaiyan/springcamp/tree/main/spring-forwarded-headers-webflux) (WebFlux + Reactor Netty). Each has an `/echo` endpoint, and the behavior of the default naming, the `rfc-7239` naming, the `framework` strategy and `X-Forwarded-Prefix` is covered by tests:

``` bash
./gradlew :spring-forwarded-headers:test :spring-forwarded-headers-webflux:test
```

## 1. Background: reverse proxies and forwarded headers

In production an application usually sits behind Nginx, a cloud load balancer or an API gateway. Once a request has passed through the proxy, the protocol, host name, port and client IP that the application sees are the proxy's: `request.getScheme()` is always `http` and `getRemoteAddr()` is always an internal address of the proxy. To restore the client's view, the proxy puts that information into request headers.

`X-Forwarded-*` is the de facto industry standard and uses one header per value:

``` http
X-Forwarded-For: 203.0.113.7
X-Forwarded-Proto: https
X-Forwarded-Host: www.example.com
```

[RFC 7239](https://www.rfc-editor.org/rfc/rfc7239), published in 2014, defines the standard `Forwarded` header, which combines the same information into a single header:

``` http
Forwarded: for=203.0.113.7;proto=https;host=www.example.com
```

The fields correspond like this:

| `Forwarded` field | `X-Forwarded-*` header | Meaning |
|---|---|---|
| `for=` | `X-Forwarded-For` | Client IP address (and the proxies on the way) |
| `by=` | (none) | Interface where the proxy received the request |
| `host=` | `X-Forwarded-Host` | Host name the client requested |
| `proto=` | `X-Forwarded-Proto` | Protocol used by the client |
| (none) | `X-Forwarded-Port` | Port the client requested |
| (none) | `X-Forwarded-Prefix` | Path prefix the proxy stripped before forwarding |
{:.table .table-sm .table-bordered}

Once forwarded header support is enabled in Spring Boot, this information is written back into `request.getScheme()`, `getServerName()`, `getRemoteAddr()` and friends, so everything that builds absolute URLs from them is affected, for example `ServletUriComponentsBuilder.fromCurrentRequest()` and the Location produced by `sendRedirect()`. The work can be done by the container (Tomcat's `RemoteIpValve`, Jetty's `ForwardedRequestCustomizer`, Reactor Netty's `forwarded`) or by Spring Framework (`ForwardedHeaderFilter` for the servlet stack, `ForwardedHeaderTransformer` for the reactive stack).

<!-- more -->

## 2. The problem: proxies ignore `Forwarded`, applications prefer it

A forwarded header is just an ordinary request header that any client can send, so it is only trustworthy when a trusted proxy wrote it. The Spring documentation has always stressed that the proxy at the edge of trust must remove or overwrite **all** forwarded headers that come from the outside. In practice the defaults on both sides do not line up:

- On the proxy side: reverse proxies and load balancers pass client information to the backend through `X-Forwarded-*` (Nginx needs `proxy_set_header` for that) and do nothing with the `Forwarded` header, which is passed along exactly as the client sent it. Going by the documentation Koskela reviewed, the same is true for CDNs such as Cloudflare, CloudFront and Akamai and for the load balancers of AWS, Google Cloud and Azure: their docs only mention `X-Forwarded-*` and say nothing about handling `Forwarded`. The one exception among the cloud services Koskela looked at is AWS API Gateway, which converts `X-Forwarded-*` into `Forwarded`.
- On the application side: before Spring Boot 4.2, with forwarded header processing enabled, Jetty, Reactor Netty and Spring Framework all accepted both kinds and preferred `Forwarded`. Tomcat itself only understands `X-Forwarded-*`, so it is not affected with the `native` strategy. With the `framework` strategy, however, Spring Framework's `ForwardedHeaderFilter` does the work instead, and it can be spoofed as well.

Put the two defaults together and the problem appears: the proxy faithfully writes the real information into `X-Forwarded-*`, forwards the client's forged `Forwarded` header unchanged, and the application believes the latter.

![Forwarded header spoofing](/assets/images/forwarded-header-spoofing-en.png)

Three kinds of information can be forged, each with typical vulnerabilities:

- `for=`: a forged client IP address, which bypasses IP-based access control and rate limiting, or pollutes access logs and audit records
- `host=`: a forged host name, most typically a password reset link that ends up pointing at the attacker's domain
- `proto=` and `host=`: a forged protocol and host name, which turn into web cache poisoning once a cache stores the response

## 3. Reproducing it: an echo endpoint and one curl

Write an endpoint that returns the request exactly as the application sees it:

``` java
@RestController
public class EchoController {

    @GetMapping("/echo")
    public Map<String, Object> echo(HttpServletRequest request) {
        Map<String, Object> result = new LinkedHashMap<>();
        result.put("scheme", request.getScheme());
        result.put("serverName", request.getServerName());
        result.put("serverPort", request.getServerPort());
        result.put("remoteAddr", request.getRemoteAddr());
        result.put("requestURL", request.getRequestURL().toString());
        return result;
    }
}
```

The example uses Jetty: exclude `spring-boot-starter-tomcat` from `spring-boot-starter-web` and add `spring-boot-starter-jetty`. Start it on Spring Boot 4.1.4 with the container's own forwarded header processing enabled:

``` bash
java -jar app.jar --server.forward-headers-strategy=native
```

Simulate a request forwarded by a proxy: the first three headers are the real information written by the proxy, the last one is forged by the client and passed through untouched.

``` bash
curl -s http://localhost:8080/echo \
  -H 'X-Forwarded-For: 203.0.113.7' \
  -H 'X-Forwarded-Proto: https' \
  -H 'X-Forwarded-Host: www.example.com' \
  -H 'Forwarded: for=127.0.0.1;host=evil.example;proto=http'
```

In the response the protocol, host name and client IP all come from the forged `Forwarded` header:

``` json
{
  "scheme": "http",
  "serverName": "evil.example",
  "serverPort": 80,
  "remoteAddr": "127.0.0.1",
  "requestURL": "http://evil.example/echo"
}
```

If the application has an admin endpoint that "only allows internal IP addresses", the value `127.0.0.1` is enough to get past it. Drop the first three headers and send only `Forwarded`: the result is exactly the same. The same request under the other combinations:

| Spring Boot 4.1.4 | Server | Forwarded header config | What the application sees |
|---|---|---|---|
| WebMvc | Jetty | `forward-headers-strategy=native` | Spoofed |
| WebMvc | Jetty | `forward-headers-strategy=framework` | Spoofed |
| WebFlux | Reactor Netty | `forward-headers-strategy=native` | Spoofed |
| WebFlux | Reactor Netty | `forward-headers-strategy=framework` | Spoofed |
| WebMvc | Tomcat | `forward-headers-strategy=framework` | Spoofed |
| WebMvc | Tomcat | `forward-headers-strategy=native` | Correct |
{:.table .table-sm .table-bordered}

In other words, Tomcat combined with `native` is the only combination that is not affected. On Spring Boot 3.5.16, Jetty and WebFlux (`native`, `framework`) behave the same as on 4.1.4.

The example projects run on Spring Boot 4.2.1, so the default configuration no longer reproduces this result. To see the behavior from before the fix, compare `LegacyFilterTests` and `LegacyTransformerTests`: they declare a no-arg `ForwardedHeaderFilter` and `ForwardedHeaderTransformer` themselves, which is exactly what Spring Boot auto-configured before 4.2, and the forged `Forwarded` header takes effect again.

## 4. Spring Framework: choosing one kind explicitly

`ForwardedHeaderFilter` and `ForwardedHeaderTransformer` have a new constructor with a boolean parameter that declares which kind of forwarded header the application expects:

``` java
// Only X-Forwarded-* is processed, which matches what most proxies do
ForwardedHeaderFilter filter = new ForwardedHeaderFilter(false);

// Only the RFC 7239 Forwarded header is processed
ForwardedHeaderFilter filter = new ForwardedHeaderFilter(true);

// The WebFlux counterpart is ForwardedHeaderTransformer, with the same parameter
ForwardedHeaderTransformer transformer = new ForwardedHeaderTransformer(false);
```

The new constructor guarantees that only the chosen kind is read: with `true`, `X-Forwarded-*` is ignored; with `false`, `Forwarded` is ignored. When both kinds are present there is no longer any question of which one wins.

Handling of `X-Forwarded-Prefix` has been split out as well. The header has no counterpart in RFC 7239 and is no longer processed by default when the new constructor is used; switch it on explicitly if you need it:

``` java
filter.setUseForwardedPrefix(true);
```

The no-arg constructor keeps the previous behavior (both kinds accepted, `Forwarded` preferred, `X-Forwarded-Prefix` processed) and is marked `@Deprecated(forRemoval = true)` in 7.1. By version:

- Spring Framework 7.1: new constructor and `setUseForwardedPrefix` added, no-arg constructor deprecated
- Spring Framework 7.0.9 and later 7.0.x: the new constructor was backported, the no-arg constructor is not deprecated, so this is an optional and non-breaking change; maps to Spring Boot 4.0.x and 4.1.x
- Spring Framework 6.2.20 and 6.1.29: also backported, but published for commercial subscribers only. 6.2.x on Maven Central stops at 6.2.19, so Spring Boot 3.x users on the open source line do not get the new constructor

## 5. Spring Boot 4.2: new properties and defaults

Spring Boot 4.2 groups the forwarded header configuration under `server.request.header.forwarded`. Besides the existing choice of where the headers are processed, there are two new choices: which kind is processed, and whether the path prefix is processed:

``` properties
# Where they are processed: web-server (by the container, formerly native), framework (by Spring Framework) or none
server.request.header.forwarded.strategy=web-server
# Which kind is processed: x-forwarded (default, X-Forwarded-*) or rfc-7239 (the standard Forwarded header)
server.request.header.forwarded.naming=x-forwarded
# Whether X-Forwarded-Prefix is processed, false by default
server.request.header.forwarded.use-prefix=false
```

A few notes:

- `naming` defaults to `x-forwarded`. So after upgrading from 4.1 to 4.2, the injected `Forwarded` header is ignored even without changing a single line of configuration. The curl from section 3 against 4.2.1 + Jetty now returns `https`, `www.example.com` and `203.0.113.7`.
- When `strategy` is not set, it defaults to `web-server` on supported cloud platforms and to `none` everywhere else.
- The old `server.forward-headers-strategy` has been deprecated since 4.2.0 and is scheduled for removal in 4.4.0. It still works and is equivalent to `strategy`; the new `naming` and `use-prefix` properties apply to it as well, and it defaults to the `x-forwarded` naming when they are not set. The old and the new property must not be set at the same time, otherwise the application fails to start:

``` text
The following configuration properties are mutually exclusive:
	server.forward-headers-strategy
	server.request.header.forwarded.strategy
```

- `naming=rfc-7239` should only be switched on when the whole chain really uses the standard header, for example when the backend sits behind AWS API Gateway.

The `web-server` strategy relies on what the container can do, and the three containers do not support the same things. Measured on 4.2.1:

| Container | `naming=x-forwarded` | `naming=rfc-7239` | `use-prefix=true` |
|---|---|---|---|
| Tomcat | Supported | Fails to start | Fails to start |
| Jetty | Supported | Supported | Fails to start |
| Reactor Netty | Supported | Supported | Supported |
{:.table .table-sm .table-bordered}

Unsupported combinations are rejected at startup with a clear message:

``` text
Tomcat does not support RFC 7239 or 'prefix' forwarded header
Jetty does not support the 'prefix' forwarded header
```

The `framework` strategy is carried out by `ForwardedHeaderFilter` or `ForwardedHeaderTransformer`, independent of the container, so all combinations in the table above work on the three containers. The official recommendation is to prefer `web-server`, which is more efficient than Spring Framework's generic implementation, and to switch to `framework` when the container does not support what you need.

Two details are worth knowing when using the `framework` strategy:

- In WebFlux, the `remoteAddress` set by `ForwardedHeaderTransformer` is an unresolved `InetSocketAddress`: `getAddress()` returns `null`, so use `getHostString()` to get the client IP. With the `web-server` strategy Reactor Netty provides a resolved address, and `getAddress().getHostAddress()` works as usual.
- `use-prefix=true` is only meaningful with `naming=x-forwarded`. With the `web-server` strategy, combining it with `rfc-7239` fails at startup with `'usePrefix' can only be used with 'x-forwarded' naming`; the `framework` strategy currently has no such check (on 4.2.1 the application starts, and while `X-Forwarded-*` is ignored, `X-Forwarded-Prefix` still takes effect), so the configuration has to be kept consistent by hand.

## 6. What to do if you cannot upgrade yet

The root cause lies at the trust boundary, and that is also the most reliable place to fix it: have the outermost proxy remove or overwrite both kinds of forwarded headers coming from clients. This is also what the Spring team recommends for those who cannot upgrade yet.

### 1. At the proxy (all versions)

The Nginx configuration:

``` nginx
location / {
    proxy_pass http://127.0.0.1:8080;

    # A Forwarded header forged by the client: set to an empty string, so it is not passed to the backend
    proxy_set_header Forwarded "";

    # X-Forwarded-*: always overwrite with what the proxy actually saw, whatever the client sent
    proxy_set_header X-Forwarded-For   $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host  $host;
}
```

Here `X-Forwarded-For` is overwritten rather than appended with the common `$proxy_add_x_forwarded_for`. Appending keeps whatever the client sent as the leftmost entry, and Jetty, Reactor Netty and Spring Framework all use the leftmost entry. With a header such as `X-Forwarded-For: 1.2.3.4, 203.0.113.7`, the `remoteAddr` seen on 4.2.1 by Jetty, Reactor Netty and the `framework` strategy is the forged `1.2.3.4`; only Tomcat's own processing (`web-server` strategy) picks `203.0.113.7`. Appending is only needed when there is another trusted proxy in front (a CDN forwarding to Nginx, for example), and whether the appended value can be trusted then depends on whether the outermost hop overwrote it.

Also note that `proxy_set_header` is inherited from the previous level only if no `proxy_set_header` directives are defined on the current level. As soon as there is one in a `location`, the ones on the `server` level no longer apply, so keep these directives on the same level.

If the outermost layer is Spring Cloud Gateway, the `RemoveRequestHeader` filter can drop the header. To apply it to all routes, move the filter to `default-filters` under the same prefix (older versions use the `spring.cloud.gateway` prefix):

``` yml
spring:
  cloud:
    gateway:
      server:
        webflux:
          routes:
            - id: backend
              uri: http://127.0.0.1:8080
              filters:
                - RemoveRequestHeader=Forwarded
```

### 2. Spring Boot 4.0 and 4.1

These versions map to Spring Framework 7.0.x, which got the new constructor backported in 7.0.9 (applications on Tomcat with the `native` strategy were never affected and need no change). Switch the strategy to `framework` and declare the filter yourself; once Boot sees that the application already defines a `ForwardedHeaderFilter`, it stops creating its own:

``` properties
server.forward-headers-strategy=framework
```

``` java
@Bean
public ForwardedHeaderFilter forwardedHeaderFilter() {
    return new ForwardedHeaderFilter(false);
}
```

The WebFlux counterpart:

``` java
@Bean
public ForwardedHeaderTransformer forwardedHeaderTransformer() {
    return new ForwardedHeaderTransformer(false);
}
```

The strategy has to be changed to `framework` at the same time. With `native`, the request is still rewritten by Jetty or Reactor Netty according to the `Forwarded` header first; a request carrying only a `Forwarded` header is still spoofed.

### 3. Spring Boot 3.x

The open source Spring Framework 6.2 does not have the new constructor, but `ForwardedHeaderFilter` can be subclassed to hide the `Forwarded` header before handing the request over to the parent class. This only uses public API:

``` java
@Bean
public ForwardedHeaderFilter forwardedHeaderFilter() {
    return new ForwardedHeaderFilter() {
        @Override
        protected void doFilterInternal(HttpServletRequest request, HttpServletResponse response,
                                        FilterChain chain) throws ServletException, IOException {
            super.doFilterInternal(new HttpServletRequestWrapper(request) {
                @Override
                public String getHeader(String name) {
                    return "Forwarded".equalsIgnoreCase(name) ? null : super.getHeader(name);
                }

                @Override
                public Enumeration<String> getHeaders(String name) {
                    return "Forwarded".equalsIgnoreCase(name)
                            ? Collections.emptyEnumeration() : super.getHeaders(name);
                }

                @Override
                public Enumeration<String> getHeaderNames() {
                    List<String> names = Collections.list(super.getHeaderNames());
                    names.removeIf("Forwarded"::equalsIgnoreCase);
                    return Collections.enumeration(names);
                }
            }, response, chain);
        }
    };
}
```

The WebFlux version is a bit shorter:

``` java
@Bean
public ForwardedHeaderTransformer forwardedHeaderTransformer() {
    return new ForwardedHeaderTransformer() {
        @Override
        public ServerHttpRequest apply(ServerHttpRequest request) {
            return super.apply(request.mutate().headers(headers -> headers.remove("Forwarded")).build());
        }
    };
}
```

This also needs `server.forward-headers-strategy=framework`. Verified on Spring Boot 3.5.16 with Jetty and WebFlux: after the change the forged `Forwarded` header is ignored, and `remoteAddr` and the other values come from the `X-Forwarded-*` headers again.

## 7. Checklist

**Find out whether the application parses the `Forwarded` header.** A parsing failure makes the application answer with 400, so a header with an invalid port is enough:

``` bash
curl -s -o /dev/null -w '%{http_code}\n' https://your-app.example/ \
  -H 'Forwarded: host=example.com:invalidport'
```

`400` means the application parses the `Forwarded` header; `200` means it does not. Results measured in this post:

- Spring Boot 3.5.16 and 4.1.4: `400` for Jetty and WebFlux with forwarded header processing enabled (`native` or `framework`), and for Tomcat with the `framework` strategy
- Spring Boot 4.2.1 with the default `x-forwarded` naming: `200` on all three containers; with `naming=rfc-7239` explicitly set: `400`
- Applications with forwarded header processing switched off: `200`

The request has to reach the application through the proxy; if a WAF or the like drops it along the way, the result proves nothing.

The rest:

1. The outermost proxy removes or overwrites the `Forwarded` and `X-Forwarded-*` headers sent by clients, and the application port is not exposed to the outside directly
2. On Spring Boot 4.2 keep the default `naming=x-forwarded`, unless the whole chain uses the standard `Forwarded` header
3. Only turn `X-Forwarded-Prefix` on with `use-prefix=true` when it is really needed
4. On older versions follow section 6, or upgrade to Spring Boot 4.2

## References

- [The X-Forwarded-* vs Forwarded Header Conundrum](https://spring.io/blog/2026/12/17/forwarded-headers-safer-defaults), the Spring blog
- [Forwarded Without Question: How Web Frameworks Overtrust the Forwarded Header](https://www.lkoskela.fi/blog/2026-11-05-forwarded-without-question/), Lauri Koskela's report
- [RFC 7239: Forwarded HTTP Extension](https://www.rfc-editor.org/rfc/rfc7239)
- [Spring Boot reference: Running Behind a Front-end Proxy Server](https://docs.spring.io/spring-boot/how-to/webserver.html#howto.webserver.use-behind-a-proxy-server)
- Spring Framework reference: [Forwarded Headers in WebMVC](https://docs.spring.io/spring-framework/reference/web/webmvc/filters.html#filters-forwarded-headers), [Forwarded Headers in WebFlux](https://docs.spring.io/spring-framework/reference/web/webflux/reactive-spring.html#webflux-forwarded-headers)
