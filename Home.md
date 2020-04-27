# Spring Cloud Razor 

<div align="center"><img src="docs/banner.png"/></div>

![GitHub last commit](https://img.shields.io/github/last-commit/yangb92/spring-cloud-razor) ![Build passing](https://img.shields.io/badge/build-passing-green)

> Entities should not be multiplied unnecessarily -Occam's Razo 

## 简介

Spring Cloud Razor 是基于 Spring Cloud 的微服务整合方案，秉承奥卡姆剃刀原理 "如无必要,勿增实体" 设计思想，本套微服务架构中唯一依赖的外部服务 —— Mysql数据库，
因此方便上手，易于使用。

### 功能介绍

**(1) 微服务功能**
* [x] 服务授权/令牌传递 (OAuth2 + JWT)
* [x] 服务注册/调用 (Eureka + OpenFeign)
* [x] 服务网关/负载均衡 (Spring Cloud Gateway + Ribbon)
* [x] 服务降级/熔断 (Hystrix)

**(2) 业务模块功能**
* [x] mybatis增强 (mybatis + tk.mybatis)
* [x] 分页 (PageHelper)
* [x] 代码生成 (Maven generator 插件生成 dao,entity,mapper.xml)

### 项目结构

```
microservice
  | business-order      # 订单模块
  | business-payment    # 支付模块
  | serve-discover      # 服务发现
  | serve-gateway       # 网关服务
  | serve-oauth2        # OAuth2认证中心
  | api-common          # 存放共享实体和封装组件等
```
订单和支付模块用于框架功能演示，实际情况请根据业务进行变更。

* `business-*` 是业务模块，根据具体的业务量扩展变更
* `serve-*` 服务模块，为业务模块提供通信，入口，鉴权等等服务。


## 关于作者

[@杨斌](http://yangb.xyz)

![Q群135821423](https://img.shields.io/badge/Q群-135821423-blue)
![QQ 523084685](https://img.shields.io/badge/QQ-523084685-blue)



## 版权信息

Copyright (c) 2020 杨斌 All rights reserved.

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="知识共享许可协议" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a>

