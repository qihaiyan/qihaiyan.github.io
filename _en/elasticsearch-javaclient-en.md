---
layout: post
title:  "Introduction to the New ElasticSearch Java Client"
date:   2022-04-17 17:50:00 +0800
lang: en
slug_zh: elasticsearch-javaclient
tags: [spring,ElasticSearch]
categories: [spring boot]
image: assets/images/elasticsearch-intro.png
description: "A quick guide to the new Elasticsearch Java API Client since 7.17, with typed sync/async calls, fluent request building, and notes on the legacy REST Client."
---

Before version 7.17, the Java client for ElasticSearch was the Java REST Client. Starting with version 7.17, the official team marked the Java REST Client as deprecated and recommended the new Java Client.
This article introduces the basic usage of the new ElasticSearch Java Client.
The complete code is available in the example project [https://github.com/qihaiyan/springcamp/tree/main/elasticsearch-javaclient](https://github.com/qihaiyan/springcamp/tree/main/elasticsearch-javaclient).

## 1. Overview

The new Java API Client introduced in Elasticsearch 7.17 has the following advantages:

1. Strong typing
2. Synchronous and asynchronous calls
3. Fluent and functional calls
4. Seamless integration with Jackson
5. Built-in handling of common concerns such as connection pooling, retries, and JSON serialization

## 2. Adding Dependencies to the Project

Add the dependencies to your project's gradle or maven build.

Gradle:

``` gradle
dependencies {
    implementation 'co.elastic.clients:elasticsearch-java'
}
```

Maven:

``` xml
<project>
  <dependencies>

    <dependency>
      <groupId>co.elastic.clients</groupId>
      <artifactId>elasticsearch-java</artifactId>
    </dependency>

  </dependencies>
</project>
```

No version is specified above: the version of elasticsearch-java is managed by the Spring Boot BOM (Spring Boot 4.2 maps to 9.5.x). If your project does not use Spring Boot, you have to specify the version yourself. The 9.x client already depends on Jackson, so there is no need to add jackson-databind manually, and the Jackson version is managed by the Spring Boot BOM as well.

The major versions of the client and the server have to match. According to Elastic's official [compatibility table](https://www.elastic.co/guide/en/elasticsearch/client/java-api-client/current/index.html), the 9.x client goes with an Elasticsearch 9.x server, and 8.19.x is the maintained client of the 8.x branch. So if your server is still 8.x, keep using the 8.x client; see the initialization section below.

The early official documentation suggested manually adding the jakarta.json package to resolve compatibility issues with Spring Boot projects (see the [official documentation](https://www.elastic.co/guide/en/elasticsearch/client/java-api-client/current/installation.html#spring-jakarta-json)). Since Spring Boot 3.x, the Boot BOM manages jakarta.json-api, so there is no need to add it manually; only older Boot versions need it, and the example project has this dependency commented out.

## 3. Initializing the JavaClient

The Java API Client consists of three parts:

1. The client class, ElasticsearchClient
2. A JSON object mapper for serializing and deserializing data
3. The underlying transport

In 9.x, the underlying transport is Rest5Client, which is based on Apache HttpClient 5 (artifact co.elastic.clients:elasticsearch-rest5-client) and is the default and recommended implementation. The initialization code is:

``` java
    Rest5Client rest5Client = Rest5Client.builder(new HttpHost("localhost", 9200)).build();
    ElasticsearchTransport transport = new Rest5ClientTransport(rest5Client, new JacksonJsonpMapper());
    elasticsearchClient = new ElasticsearchClient(transport);
```

Two things changed compared to 8.x: RestClient/RestClientTransport are replaced by Rest5Client/Rest5ClientTransport (package co.elastic.clients.transport.rest5_client), and HttpHost moved from org.apache.http to org.apache.hc.core5.http of HttpClient 5.

If your server is still 8.x and you keep the 8.x client, the original code still applies:

``` java
    RestClient restClient = RestClient.builder(new HttpHost("localhost", 9200)).build();
    ElasticsearchTransport transport = new RestClientTransport(restClient, new JacksonJsonpMapper());
    elasticsearchClient = new ElasticsearchClient(transport);
```

## 4. Basic Operations of ElasticSearch

1. Saving data: thanks to the Java Client's automatic serialization, we can pass objects directly to the Java Client without manually handling JSON serialization for ElasticSearch.

``` java
    DemoDomain record = new DemoDomain();
    record.setId("1");
    record.setName("test");

    IndexRequest<DemoDomain> indexRequest = IndexRequest.of(b -> b
            .index(MY_INDEX)
            .id(record.getId())
            .document(record)
            .refresh(Refresh.True));  // Make it visible for search

    elasticsearchClient.index(indexRequest);
```

2. Querying all data: JSON deserialization is also handled automatically by the Java Client, and functional programming keeps the code concise.

``` java
    SearchRequest searchRequest = SearchRequest.of(s -> s
                .index(MY_INDEX)
                .query(q -> q
                        .bool(b -> b
                                .must(m -> m.term(t -> t.field("name").value(FieldValue.of("test"))))
                        )
                ));
    SearchResponse<DemoDomain> search = elasticsearchClient.search(searchRequest, DemoDomain.class);
    return search.hits().hits().stream().map(Hit::source).toList();
```

3. Querying a single record: specifying the id in the query conditions retrieves exactly one record.

``` java
    SearchRequest searchRequest = SearchRequest.of(s -> s
                .index(MY_INDEX)
                .query(q -> q
                        .bool(b -> b
                                .must(m -> m.term(
                                        t -> t.field("id").value(FieldValue.of("1"))))
                                .must(m -> m.term(
                                        t -> t.field("name").value(FieldValue.of("test"))))
                        )
                ));
    SearchResponse<DemoDomain> search = elasticsearchClient.search(searchRequest, DemoDomain.class);
    return search.hits().hits().get(0).source();
```

4. Deleting a single record: a DeleteRequest deletes the record with the specified id.

``` java
    DeleteRequest deleteRequest = DeleteRequest.of(s -> s
                .index(MY_INDEX)
                .id(id));
    elasticsearchClient.delete(deleteRequest);
```

5. Deleting the records found by a query: the query and delete operations are combined into one.

``` java
    SearchRequest searchRequest = SearchRequest.of(s -> s
                .index(MY_INDEX)
                .query(q -> q
                        .bool(b -> b
                                .must(m -> m.term(
                                        t -> t.field("name").value(FieldValue.of("test"))))
                        )
                ));
    SearchResponse<DemoDomain> search = elasticsearchClient.search(searchRequest, DemoDomain.class);
    if (search != null) {
        search.hits().hits().stream().filter(record -> record.source() != null).forEach(record -> {
            DeleteRequest deleteRequest = DeleteRequest.of(s -> s
                    .index(MY_INDEX)
                    .id(record.source().getId()));
            try {
                elasticsearchClient.delete(deleteRequest);
            } catch (IOException e) {
                throw new RuntimeException(e);
            }
        });
    }
```
