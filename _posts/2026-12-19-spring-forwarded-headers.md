---
layout: post
title:  "Spring Boot 4.2 转发头安全默认值：X-Forwarded-* 与 Forwarded"
description: "介绍反向代理转发头 X-Forwarded-* 与 RFC 7239 Forwarded 的安全问题：客户端注入 Forwarded 头可以伪造自己的 IP、访问域名和协议。在 Spring Boot 3.5.16、4.1.4、4.2.1 上实际复现，讲解 Spring Framework 7.1 与 Spring Boot 4.2 更安全的默认值、server.request.header.forwarded.* 新配置，以及暂时无法升级时的缓解办法。"
date:   2026-12-19 15:30:00 +0800
tags: [spring,java]
categories: [spring boot]
image: assets/images/spring-forwarded-headers.jpg
---

应用部署在反向代理后面时，代理通过转发头（Forwarded Headers）把客户端的真实 IP、访问的域名、使用的协议带给应用。转发头有两种写法：事实上的标准 `X-Forwarded-*`，以及 RFC 7239 定义的标准 `Forwarded` 头。问题在于，大多数代理只生成前者，对后者原样透传；而 Spring Boot 4.2 之前的 Jetty、Reactor Netty 和 Spring Framework 同时接受两种头，并且优先采信 `Forwarded`。客户端只要自己带一个 `Forwarded` 头，就能伪造自己的 IP、访问的域名和协议。

2026 年 12 月 17 日，Spring 官方博客发布了 [The X-Forwarded-* vs Forwarded Header Conundrum](https://spring.io/blog/2026/12/17/forwarded-headers-safer-defaults)，介绍了 Spring Framework 与 Spring Boot 为此调整的更安全的默认值，起因是安全研究员 Lauri Koskela 的调查报告 [Forwarded Without Question](https://www.lkoskela.fi/blog/2026-11-05-forwarded-without-question/)。本文在 Spring Boot 3.5.16、4.1.4、4.2.1 上实际复现了这个问题，并整理了新版本的配置方法，以及暂时无法升级时的缓解办法。

具体的代码参照示例项目 [https://github.com/qihaiyan/springcamp/tree/main/spring-forwarded-headers](https://github.com/qihaiyan/springcamp/tree/main/spring-forwarded-headers)（WebMvc + Jetty）和 [https://github.com/qihaiyan/springcamp/tree/main/spring-forwarded-headers-webflux](https://github.com/qihaiyan/springcamp/tree/main/spring-forwarded-headers-webflux)（WebFlux + Reactor Netty）。两个项目里各有一个 `/echo` 接口，默认命名、`rfc-7239` 命名、`framework` 策略、`X-Forwarded-Prefix` 这几种配置的行为都写成了测试：

``` bash
./gradlew :spring-forwarded-headers:test :spring-forwarded-headers-webflux:test
```

## 一、背景：反向代理与转发头

生产环境中，应用前面通常有 Nginx、云负载均衡器或者 API 网关。请求经过代理之后，应用看到的协议、域名、端口、客户端 IP 都是代理的：`request.getScheme()` 永远是 `http`，`getRemoteAddr()` 永远是代理的内网地址。为了还原出客户端视角的信息，代理会把这些数据放进请求头带过来。

`X-Forwarded-*` 是事实上的行业标准，用一组头分别传递：

``` http
X-Forwarded-For: 203.0.113.7
X-Forwarded-Proto: https
X-Forwarded-Host: www.example.com
```

2014 年发布的 [RFC 7239](https://www.rfc-editor.org/rfc/rfc7239) 定义了标准的 `Forwarded` 头，把同样的信息合并进一个头：

``` http
Forwarded: for=203.0.113.7;proto=https;host=www.example.com
```

两者的字段对应关系如下：

| `Forwarded` 字段 | `X-Forwarded-*` 头 | 含义 |
|---|---|---|
| `for=` | `X-Forwarded-For` | 客户端 IP（以及途经的代理） |
| `by=` | （无） | 代理接收请求的接口地址 |
| `host=` | `X-Forwarded-Host` | 客户端访问的域名 |
| `proto=` | `X-Forwarded-Proto` | 客户端使用的协议 |
| （无） | `X-Forwarded-Port` | 客户端访问的端口 |
| （无） | `X-Forwarded-Prefix` | 代理在转发前剥掉的路径前缀 |
{:.table .table-sm .table-bordered}

在 Spring Boot 中开启转发头处理后，这些信息会被写回 `request.getScheme()`、`getServerName()`、`getRemoteAddr()` 等方法，所有基于它们拼接绝对地址的地方都会受影响，例如 `ServletUriComponentsBuilder.fromCurrentRequest()` 和 `sendRedirect()` 生成的 Location。处理工作可以交给容器（Tomcat 的 `RemoteIpValve`、Jetty 的 `ForwardedRequestCustomizer`、Reactor Netty 的 `forwarded`），也可以交给 Spring Framework（Servlet 栈的 `ForwardedHeaderFilter`、响应式栈的 `ForwardedHeaderTransformer`）。

<!-- more -->

## 二、问题：代理不处理 Forwarded，应用却优先采信它

转发头本身只是普通的请求头，客户端可以随便发送，所以它只有在"由可信代理写入"时才可信。Spring 的文档一直强调：位于信任边界上的代理，必须把来自外部的**全部**转发头删除或者覆盖。实际情况是，代理和应用两边的默认行为对不上：

- 代理侧：反向代理和负载均衡器都是通过 `X-Forwarded-*` 向后端传递客户端信息的（Nginx 需要自己通过 `proxy_set_header` 配置），对 `Forwarded` 头则不做任何处理，客户端发什么就透传什么。根据 Koskela 对各家文档的梳理，Cloudflare、CloudFront、Akamai 等 CDN，以及 AWS、Google Cloud、Azure 的负载均衡器，文档里同样只有 `X-Forwarded-*`，没有提到对 `Forwarded` 头的处理。Koskela 调查的云服务里只有 AWS API Gateway 是反例，它把 `X-Forwarded-*` 转换成了 `Forwarded`。
- 应用侧：Spring Boot 4.2 之前，只要开启了转发头处理，Jetty、Reactor Netty 和 Spring Framework 的实现都会同时接受两种头，并且 `Forwarded` 优先。Tomcat 自身只认 `X-Forwarded-*`，使用 `native` 策略时不受影响；但如果策略是 `framework`，处理请求的换成了 Spring Framework 的 `ForwardedHeaderFilter`，同样会被伪造。

两边的默认行为组合在一起，问题就出现了：代理把真实信息老老实实写进 `X-Forwarded-*`，同时把客户端伪造的 `Forwarded` 头原样送到应用，应用却更相信后者。

![Forwarded 头伪造示意](/assets/images/forwarded-header-spoofing.png)

能被伪造的是三类信息，对应的典型漏洞：

- `for=`：伪造客户端 IP，绕过基于 IP 的访问控制和限流，或者污染访问日志与审计记录
- `host=`：伪造访问域名，最典型的是密码重置邮件里的链接被拼成攻击者的域名
- `proto=`、`host=`：伪造协议和域名，被缓存层缓存之后演变成 Web 缓存中毒

## 三、复现：一个 echo 接口加一条 curl

写一个接口，把应用"看到"的请求信息原样返回：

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

示例使用 Jetty：`spring-boot-starter-web` 排除 `spring-boot-starter-tomcat`，再加入 `spring-boot-starter-jetty`。用 Spring Boot 4.1.4 启动，并开启容器原生的转发头处理：

``` bash
java -jar app.jar --server.forward-headers-strategy=native
```

模拟代理转发过来的请求：前三个头是代理写入的真实信息，最后一个头是客户端伪造、被代理原样透传的内容。

``` bash
curl -s http://localhost:8080/echo \
  -H 'X-Forwarded-For: 203.0.113.7' \
  -H 'X-Forwarded-Proto: https' \
  -H 'X-Forwarded-Host: www.example.com' \
  -H 'Forwarded: for=127.0.0.1;host=evil.example;proto=http'
```

返回结果里，协议、域名、客户端 IP 全部来自伪造的 `Forwarded` 头：

``` json
{
  "scheme": "http",
  "serverName": "evil.example",
  "serverPort": 80,
  "remoteAddr": "127.0.0.1",
  "requestURL": "http://evil.example/echo"
}
```

如果应用里有"只允许内网 IP 访问"的管理接口，`127.0.0.1` 这个值足以绕过它。去掉前三个头、只发送 `Forwarded`，结果完全一样。同样的请求在其它几种组合下的结果：

| Spring Boot 4.1.4 | 服务器 | 转发头配置 | 应用看到的结果 |
|---|---|---|---|
| WebMvc | Jetty | `forward-headers-strategy=native` | 被伪造 |
| WebMvc | Jetty | `forward-headers-strategy=framework` | 被伪造 |
| WebFlux | Reactor Netty | `forward-headers-strategy=native` | 被伪造 |
| WebFlux | Reactor Netty | `forward-headers-strategy=framework` | 被伪造 |
| WebMvc | Tomcat | `forward-headers-strategy=framework` | 被伪造 |
| WebMvc | Tomcat | `forward-headers-strategy=native` | 正确 |
{:.table .table-sm .table-bordered}

也就是说，只有 Tomcat 配合 `native` 这一种组合不受影响。Spring Boot 3.5.16 上 Jetty 和 WebFlux（`native`、`framework`）的结果与 4.1.4 相同。

示例项目基于 Spring Boot 4.2.1，默认配置下已经复现不出这个结果。想看"修复前"的行为，可以对照其中的 `LegacyFilterTests` 和 `LegacyTransformerTests`：它们自己声明了无参构造的 `ForwardedHeaderFilter` 和 `ForwardedHeaderTransformer`，也就是 Spring Boot 4.2 之前自动配置的样子，伪造的 `Forwarded` 头重新生效。

## 四、Spring Framework：显式选择一种转发头

`ForwardedHeaderFilter` 和 `ForwardedHeaderTransformer` 新增了一个带 boolean 参数的构造器，用来声明应用期望的是哪一种转发头：

``` java
// 只处理 X-Forwarded-*，与大多数代理的行为一致
ForwardedHeaderFilter filter = new ForwardedHeaderFilter(false);

// 只处理 RFC 7239 的 Forwarded 头
ForwardedHeaderFilter filter = new ForwardedHeaderFilter(true);

// WebFlux 对应的是 ForwardedHeaderTransformer，参数含义相同
ForwardedHeaderTransformer transformer = new ForwardedHeaderTransformer(false);
```

新构造器保证只有被选中的那一种头会被读取：传 `true` 时忽略 `X-Forwarded-*`，传 `false` 时忽略 `Forwarded`，两种头同时存在时不再存在"谁优先"的问题。

`X-Forwarded-Prefix` 的处理也被单独拆了出来。这个头在 RFC 7239 中没有对应物，使用新构造器时默认不再处理，需要的时候显式打开：

``` java
filter.setUseForwardedPrefix(true);
```

无参构造器保留了原有的行为（两种头都接受、`Forwarded` 优先、处理 `X-Forwarded-Prefix`），在 7.1 中已经标记为 `@Deprecated(forRemoval = true)`。各版本的情况：

- Spring Framework 7.1：新增构造器和 `setUseForwardedPrefix`，无参构造器废弃
- Spring Framework 7.0.9 及之后的 7.0.x：回移植了新构造器，无参构造器没有废弃，属于不破坏兼容性的可选升级，对应 Spring Boot 4.0.x、4.1.x
- Spring Framework 6.2.20、6.1.29：同样回移植了，但只面向商业订阅用户发布，Maven 中央仓库上的 6.2.x 止于 6.2.19，使用 Spring Boot 3.x 的开源用户拿不到新构造器

## 五、Spring Boot 4.2：新的配置项与默认值

Spring Boot 4.2 把转发头相关的配置归并到 `server.request.header.forwarded` 之下，除了原有的"在哪里处理"，还增加了"处理哪一种头"和"是否处理路径前缀"两个选择：

``` properties
# 在哪里处理：web-server（交给容器，即原来的 native）、framework（交给 Spring Framework）、none
server.request.header.forwarded.strategy=web-server
# 处理哪一种头：x-forwarded（默认，X-Forwarded-*）或者 rfc-7239（标准的 Forwarded 头）
server.request.header.forwarded.naming=x-forwarded
# 是否处理 X-Forwarded-Prefix，默认 false
server.request.header.forwarded.use-prefix=false
```

几点说明：

- `naming` 的默认值是 `x-forwarded`。所以应用从 4.1 升级到 4.2 之后，即使一行配置都不改，注入的 `Forwarded` 头也会被忽略。第三节那条 curl 在 4.2.1 + Jetty 上的返回变回了 `https`、`www.example.com`、`203.0.113.7`。
- `strategy` 不配置时，在受支持的云平台上默认是 `web-server`，其它环境默认是 `none`。
- 旧的 `server.forward-headers-strategy` 从 4.2.0 起废弃，计划在 4.4.0 移除。它目前仍然可用，效果等同于 `strategy`，新增加的 `naming`、`use-prefix` 对它同样生效，不配置时默认使用 `x-forwarded` 命名。新旧两个属性不能同时设置，否则应用启动失败：

``` text
The following configuration properties are mutually exclusive:
	server.forward-headers-strategy
	server.request.header.forwarded.strategy
```

- `naming=rfc-7239` 只应该在整条链路确实使用标准头的时候才打开，比如后端部署在 AWS API Gateway 后面。

`web-server` 策略依赖容器自身的能力，三种容器的支持范围并不一样，在 4.2.1 上实测的结果：

| 容器 | `naming=x-forwarded` | `naming=rfc-7239` | `use-prefix=true` |
|---|---|---|---|
| Tomcat | 支持 | 启动失败 | 启动失败 |
| Jetty | 支持 | 支持 | 启动失败 |
| Reactor Netty | 支持 | 支持 | 支持 |
{:.table .table-sm .table-bordered}

不支持的组合在启动时会被直接拦截，异常信息也很明确：

``` text
Tomcat does not support RFC 7239 or 'prefix' forwarded header
Jetty does not support the 'prefix' forwarded header
```

`framework` 策略由 `ForwardedHeaderFilter` 或者 `ForwardedHeaderTransformer` 完成，与容器无关，上表中的组合在三种容器上都能正常工作。官方的建议是优先使用 `web-server`，它比 Spring Framework 的通用实现更高效，容器不支持时再切换到 `framework`。

使用 `framework` 策略时有两个细节需要留意：

- WebFlux 下，`ForwardedHeaderTransformer` 设置的 `remoteAddress` 是一个未经解析的 `InetSocketAddress`，`getAddress()` 返回 `null`，取客户端 IP 应该使用 `getHostString()`。`web-server` 策略下 Reactor Netty 给出的是已解析的地址，`getAddress().getHostAddress()` 可以正常使用。
- `use-prefix=true` 只在 `naming=x-forwarded` 下有意义。`web-server` 策略下把它和 `rfc-7239` 配在一起，启动时会报 `'usePrefix' can only be used with 'x-forwarded' naming`；`framework` 策略下目前没有这层校验（4.2.1 实测可以正常启动，但 `X-Forwarded-*` 被忽略的同时 `X-Forwarded-Prefix` 仍然生效），需要自己保证配置合理。

## 六、暂时无法升级时怎么办

问题的根源在信任边界上，最可靠的修复位置也是信任边界：让最外层的代理把来自客户端的两类转发头全部删除或者覆盖。这也是 Spring 官方给暂时无法升级的用户的建议。

### 1. 代理层（所有版本通用）

Nginx 的写法：

``` nginx
location / {
    proxy_pass http://127.0.0.1:8080;

    # 客户端伪造的 Forwarded 头：置为空字符串后不会转发给后端
    proxy_set_header Forwarded "";

    # X-Forwarded-*：不管客户端发了什么，一律用代理看到的真实值覆盖
    proxy_set_header X-Forwarded-For   $remote_addr;
    proxy_set_header X-Forwarded-Proto $scheme;
    proxy_set_header X-Forwarded-Host  $host;
}
```

这里 `X-Forwarded-For` 用的是覆盖而不是常见的追加写法 `$proxy_add_x_forwarded_for`。追加写法会把客户端发来的值保留在最左边，而 Jetty、Reactor Netty 和 Spring Framework 取的都是最左边的那一段。实测 `X-Forwarded-For: 1.2.3.4, 203.0.113.7` 这样的头，在 4.2.1 的 Jetty、Reactor Netty 以及 `framework` 策略下得到的 `remoteAddr` 都是伪造的 `1.2.3.4`，只有 Tomcat 自身的处理（`web-server` 策略）取到了 `203.0.113.7`。只有当代理前面还有一层可信代理（例如 CDN 回源到 Nginx）时才需要追加，并且追加下来的值是否可信，取决于最外层那一跳有没有做覆盖。

另外注意，`proxy_set_header` 只有在当前层级一条都没有定义时才会从上一层继承。只要在 `location` 里写了一条，`server` 层的同名指令就全部失效，所以这几条要写在同一个层级里。

如果最外层是 Spring Cloud Gateway，可以用 `RemoveRequestHeader` 过滤器删掉这个头。要对所有路由生效，把过滤器挪到同一前缀下的 `default-filters` 里即可（旧版本的配置前缀是 `spring.cloud.gateway`）：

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

### 2. Spring Boot 4.0、4.1

这两个版本对应的 Spring Framework 7.0.x 从 7.0.9 起回移植了新的构造器（使用 Tomcat 并且策略是 `native` 的应用本来就不受影响，不需要改动）。把策略改成 `framework`，然后自己声明 Filter，Boot 检测到应用已经定义了 `ForwardedHeaderFilter` 之后就不会再创建默认的：

``` properties
server.forward-headers-strategy=framework
```

``` java
@Bean
public ForwardedHeaderFilter forwardedHeaderFilter() {
    return new ForwardedHeaderFilter(false);
}
```

WebFlux 对应的写法：

``` java
@Bean
public ForwardedHeaderTransformer forwardedHeaderTransformer() {
    return new ForwardedHeaderTransformer(false);
}
```

策略必须同时改成 `framework`。如果保留 `native`，请求仍然先被 Jetty 或者 Reactor Netty 按照 `Forwarded` 头改写，实测只发送 `Forwarded` 头的请求依旧会被伪造。

### 3. Spring Boot 3.x

开源版本的 Spring Framework 6.2 没有新构造器，可以子类化 `ForwardedHeaderFilter`，在交给父类处理之前先把 `Forwarded` 头藏起来，只用到了公开 API：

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

WebFlux 的写法更简单一些：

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

同样需要配置 `server.forward-headers-strategy=framework`。在 Spring Boot 3.5.16 的 Jetty 和 WebFlux 上实测，改完之后伪造的 `Forwarded` 头被忽略，`remoteAddr` 等信息恢复为 `X-Forwarded-*` 中的值。

## 七、自查清单

**判断应用是否会解析 `Forwarded` 头。** 解析失败时应用会返回 400，利用这一点发一条端口不合法的头即可：

``` bash
curl -s -o /dev/null -w '%{http_code}\n' https://your-app.example/ \
  -H 'Forwarded: host=example.com:invalidport'
```

返回 `400` 说明应用在解析 `Forwarded` 头，返回 `200` 说明没有解析它。实测结果：

- Spring Boot 3.5.16、4.1.4：开启了转发头处理的 Jetty 和 WebFlux（`native` 或者 `framework`），以及使用 `framework` 策略的 Tomcat，都是 `400`
- Spring Boot 4.2.1 默认命名 `x-forwarded`：三种容器都是 `200`；显式配置 `naming=rfc-7239`：`400`
- 没有开启转发头处理的应用：`200`

这个请求需要能穿过代理到达应用，中途被 WAF 等设备拦截时，结果不能作为依据。

其余几项：

1. 最外层的代理删除或者覆盖客户端发来的 `Forwarded` 和 `X-Forwarded-*`，应用的端口不要直接暴露到外网
2. Spring Boot 4.2 保持 `naming=x-forwarded` 的默认值，除非整条链路都使用标准的 `Forwarded` 头
3. `X-Forwarded-Prefix` 只在确实需要时才用 `use-prefix=true` 打开
4. 低版本按照第六节处理，或者升级到 Spring Boot 4.2

## 参考资料

- [The X-Forwarded-* vs Forwarded Header Conundrum](https://spring.io/blog/2026/12/17/forwarded-headers-safer-defaults)，Spring 官方博客
- [Forwarded Without Question: How Web Frameworks Overtrust the Forwarded Header](https://www.lkoskela.fi/blog/2026-11-05-forwarded-without-question/)，Lauri Koskela 的调查报告
- [RFC 7239: Forwarded HTTP Extension](https://www.rfc-editor.org/rfc/rfc7239)
- [Spring Boot 官方文档：Running Behind a Front-end Proxy Server](https://docs.spring.io/spring-boot/how-to/webserver.html#howto.webserver.use-behind-a-proxy-server)
- Spring Framework 参考文档：[WebMVC 的 Forwarded Headers](https://docs.spring.io/spring-framework/reference/web/webmvc/filters.html#filters-forwarded-headers)、[WebFlux 的 Forwarded Headers](https://docs.spring.io/spring-framework/reference/web/webflux/reactive-spring.html#webflux-forwarded-headers)
