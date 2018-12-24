# 微服务快速开发框架

[![聊天](https://badges.gitter.im/zhouxiaoxiang/oriole-service.svg)](https://gitter.im/oriole-service/Lobby?utm_source=share-link&utm_medium=link&utm_campaign=share-link) [![测试](https://travis-ci.org/zhouxiaoxiang/oriole-service.svg?branch=master)](https://travis-ci.org/zhouxiaoxiang/oriole-service)

[【中文使用说明书】](https://github.com/zhouxiaoxiang/oriole-service/wiki)

[【英文使用说明书】](https://github.com/zhouxiaoxiang/oriole-service/blob/master/README.md)

[【框架核心代码】](https://github.com/zhouxiaoxiang/oriole-service)

**oriole之禅：软件之道，唯快不破**

## 准备工作

1. 安装软件

  具体安装方法取决于你的系统，都比较简单。

  比如ubuntu使用apt-get，fedora使用yum。

 - python >= 3.6
 - mongodb
 - mysql
 - rabbitmq
 - redis

2. 安装微服务框架oriole-service
```
  pip install oriole-service
```

## 编写微服务配置 services.cfg

  [services.cfg](https://github.com/zhouxiaoxiang/oriole-service/wiki/services.cfg)

## 编写微服务代码，比如日志服务

  [services/log.py](https://github.com/zhouxiaoxiang/oriole-service/wiki/log.py)

## 运行日志服务

  老风格使用`oriole run`，新风格统一使用`o r`

```
  o r log
```

## 运行控制台

  老风格使用`oriole shell`，新风格统一使用`o s`

  控制台中新的调用方式，如：`log_service.ping()`

```
  o s
```

![](https://github.com/zhouxiaoxiang/oriole-service/raw/master/docs/run.gif)

## 停止日志服务
```
  o h log
```
## 自动微服务文档
```
  o d
```

## 检查所有运行中的微服务，使用`o s`可以查看所有联机的微服务

![](https://github.com/zhouxiaoxiang/oriole-service/raw/master/docs/check_service.gif)

## 创建镜像

如果你没有docker的使用经验，那么本节可以略过，或者努力学会使用docker。

创建镜像，如日志镜像。 

```
  o b log
```

现在，你可以将log_service镜像部署到kubernetes.

## 注意
本软件可以自由使用，但是作者不对使用本软件出现的任何损失承担责任。

