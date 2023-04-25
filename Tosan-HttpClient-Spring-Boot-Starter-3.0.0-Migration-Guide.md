This document is meant to help you migrate your application to Tosan HttpClient Spring Boot Starter 3.0.x.

## Before You Start

### Upgrade to the Latest 2.0.2 Version
&nbsp;&nbsp;Before you start the upgrade, make sure to upgrade to the latest available 2.0.2 version. This will make sure that you are building against the most recent dependencies of that line.

### Review System Requirements
&nbsp;&nbsp;Tosan HttpClient Spring Boot Starter 3.0 requires Spring Boot 3.0 and Spring Cloud 2022.0.1 and Java 17 or later. It also requires Spring Framework 6.0.

## Upgrade to Tosan HttpClient Spring Boot Starter 3.0
&nbsp;&nbsp;Once you have reviewed the state of your project and its dependencies, upgrade to the latest maintenance release of Tosan HttpClient Spring Boot Starter 3.0.

### Auto-configuration Files
&nbsp;&nbsp;Spring Boot 2.7 [introduced](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-2.7-Release-Notes#changes-to-auto-configuration) a new META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports file for registering auto-configurations.<br>
&nbsp;&nbsp;So you must replace spring.factories with org.springframework.boot.autoconfigure.AutoConfiguration.imports in where generate your server api sdk.
> Therefore, when you use this library to build a client api, in order to enable auto-configuration related to your client, you should use the org.springframework.boot.autoconfigure.AutoConfiguration.imports file instead of the spring.factories file and fill it according to the provided release notes.

&nbsp;&nbsp;&nbsp; For example, you can refer to the following file which is placed as an example in the sample project:
[org.springframework.boot.autoconfigure.AutoConfiguration.imports](https://github.com/Tosan/tosan-httpclient-spring-boot-starter/blob/main/tosan-httpclient-spring-boot-sample/src/main/resources/META-INF/spring/org.springframework.boot.autoconfigure.AutoConfiguration.imports)

<a name="abstract_feign_configuration">
</a>

### AbstractFeignConfiguration class
&nbsp;&nbsp;In order to build the client api in previous versions, there was an abstract class called [AbstractFeignConfiguration](https://github.com/Tosan/tosan-httpclient-spring-boot-starter/blob/main/tosan-httpclient-spring-boot-starter/src/main/java/com/tosan/client/http/starter/configuration/AbstractFeignConfiguration.java), which had to be defined for the configuration of the required beans.<br>
&nbsp;&nbsp;In the new version, there are changes in some of some methods of this class as follows:
> The return type of the apacheHttpClientFactory(..) method has been replaced with the ConfigurableApacheHttpClientFactory, previously this method returned the ApacheHttpClientFactory type.

```
public ApacheHttpClientFactory apacheHttpClientFactory(HttpClientBuilder builder,
                                                           ApacheHttpClientConnectionManagerFactory clientConnectionManagerFactory,
                                                           HttpClientProperties customServerClientConfig) {
        return new ConfigurableApacheHttpClientFactory(builder, clientConnectionManagerFactory, customServerClientConfig);
    }
```
&nbsp;&nbsp;&nbsp; Has been replaced with:
```
public ConfigurableApacheHttpClientFactory apacheHttpClientFactory(HttpClientBuilder builder,
                                                           PoolingHttpClientConnectionManagerBuilder connectionManagerBuilder,
                                                           HttpClientProperties customServerClientConfig) {
        return new ConfigurableApacheHttpClientFactory(builder, connectionManagerBuilder, customServerClientConfig);
    }
```

> The connectionManagerFactory() method has been replaced with connectionManagerBuilder() and The return type of this method is PoolingHttpClientConnectionManagerBuilder, previous method returned the ApacheHttpClientConnectionManagerFactory type.

```
public ApacheHttpClientConnectionManagerFactory connectionManagerFactory() {
        return new DefaultApacheHttpClientConnectionManagerFactory();
    }
```
&nbsp;&nbsp;&nbsp; Has been replaced with:
```
public PoolingHttpClientConnectionManagerBuilder connectionManagerBuilder() {
        return PoolingHttpClientConnectionManagerBuilder.create();
    }
```

> Therefore, the corresponding inputs in methods apacheHttpClientFactory(..) and httpClient(..) and clientHttpRequestFactory(..) are also changed.

### AbstractHttpClientConfiguration class
&nbsp;&nbsp;In order to produce a rest client on the restTemplate platform in previous versions, there was an abstract class called [AbstractHttpClientConfiguration](https://github.com/Tosan/tosan-httpclient-spring-boot-starter/blob/main/tosan-httpclient-spring-boot-resttemplate-starter/src/main/java/com/tosan/client/http/resttemplate/starter/configuration/AbstractHttpClientConfiguration.java), which had to be defined for the configuration of the required beans.<br>
&nbsp;&nbsp;The changes made in [AbstractFeignConfiguration](#abstract_feign_configuration) class have also been made in this class.

**_NOTE:_**<br>
&nbsp;&nbsp;Also, for more help, you can see [CustomServerFeignConfig](https://github.com/Tosan/tosan-httpclient-spring-boot-starter/blob/main//tosan-httpclient-spring-boot-sample/src/main/java/com/tosan/client/http/sample/server/api/config/feign/CustomServerFeignConfig.java) and [ExternalServiceConfiguration](https://github.com/Tosan/tosan-httpclient-spring-boot-starter/blob/main//tosan-httpclient-spring-boot-sample/src/main/java/com/tosan/client/http/sample/restclient/config/ExternalServiceConfiguration.java) files that were inherited from the mentioned classes and the desired changes.