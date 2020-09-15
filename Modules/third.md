### 1. 第三方包整理

#### 1.1 Java SDK使用的第三方包

| 包                                                 | 用途                           |
| -------------------------------------------------- | ------------------------------ |
| org.slf4j:slf4j-api:1.7.25                         | 支持日志功能                   |
| org.slf4j:slf4j-log4j12:1.7.25                     | 支持日志功能                   |
| org.apache.commons:commons-lang3:3.1               | Apache通用工具                 |
| com.fasterxml.jackson.core:jackson-databind:2.10.0 |                                |
| io.netty:netty-all:4.1.32.Final                    | 网络模块使用的包               |
| commons-configuration:commons-configuration:1.10   |                                |
| org.bouncycastle:bcprov-jdk15on:1.60               | 密码工具                       |
| org.apache.commons:commons-collections4:4.0        | Apache通用工具                 |
| junit:junit:4.12                                   | 测试用的包                     |
| org.mockito:mockito-core:2.23.0                    | 测试相关                       |
| com.squareup:javapoet:1.7.0                        | CodeGen模块使用的.java文件框架 |
| io.reactivex:rxjava:1.2.4                          | Flowable工具                   |
| com.alibaba:druid:1.0.29                           | JSON工具                       |

#### 1.2 需要替换的包

| 包                                                    | 替换成                                             |
| ----------------------------------------------------- | -------------------------------------------------- |
| io.netty:netty-tcnative:2.0.25.Final                  | org.fisco-bcos:netty-sm-ssl-context:1.0.0-SNAPSHOT |
| io.netty:netty-tcnative-boringssl-static:2.0.27.Final | org.fisco-bcos:netty-sm-ssl-context:1.0.0-SNAPSHOT |

#### 1.3 删除的包

| 包                                                 | 原因                    |
| -------------------------------------------------- | ----------------------- |
| org.springframework:spring-core:$spring_version    | Spring相关全部删掉      |
| org.springframework:spring-beans:$spring_version   | Spring相关全部删掉      |
| org.springframework:spring-context:$spring_version | Spring相关全部删掉      |
| org.springframework:spring-tx:$spring_version      | Spring相关全部删掉      |
| org.ethereum:solcJ-all:0.4.25                      | 合约编译功能从SDK中删除 |
| org.apache.httpcomponents:httpclient:4.5.5'        | 未使用                  |
| org.projectlombok:lombok:1.18.2                    | 未使用                  |
| org.java-websocket:Java-WebSocket:1.3.8            | 未使用                  |
| com.lambdaworks:scrypt:1.4.0                       | 未使用                  |
| io.reactivex.rxjava2:rxjava:2.2.2                  | 未使用                  |
| com.github.jnr:jnr-unixsocket:0.15                 | 未使用                  |
| commons-io:commons-io:2.4                          | 未使用                  |

#### 