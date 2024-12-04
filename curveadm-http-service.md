DingoAdm HTTP Service
===

- [DingoAdm HTTP Service](#dingoadm-http-service)
  - [内容介绍](#内容介绍)
  - [如何使用](#如何使用)
  - [支持接口](#支持接口)

内容介绍
---

目前 DingoAdm 支持CLI(Command-Line Interface)方式进行 Curve 集群的部署管理，现新增 HTTP 接口，使得 DingoAdm 可以接收和处理来自其他服务的请求。目前在 Curve 控制台中管理集群就依赖该功能。支持该功能后，curveadm目录结构变化如下，增加了.dingoadm/http目录下的内容。

```shell
.
├── bin
│   └── dingoadm
├── CHANGELOG
├── dingoadm.cfg
├── data
│   └── dingoadm.db
├── http
│   ├── conf
│   │   └── pigeon.yaml
│   ├── html
│   ├── logs
│   │   ├── pigeon_access.log
│   │   ├── pigeon_error.log
│   │   └── pigeon.pid
│   └── pigeon
├── logs
├── plugins
└── temp
```

如何使用
---

目前release版本并不支持该功能，可升级到dev版本进行体验（升级前可先备份下当前curveadm）:

```shell
CURVEADM_VERSION=curve-dashboard dingoadm -u
```

补充http服务配置：

```shell
vim ~/.dingoadm/http/conf/pigeon.yaml
```

```yaml
servers:
  - name: dingoadm
    log_level: info
    listen: :11000
```

具体使用命令可以通过下面的命令查看：

```shell
dingoadm http -h
```

启动curveadm http service, 默认启动在本机11000端口，可在 `.dingoadm/http/conf/pigeon.yaml`中进行修改

```shell
dingoadm http start
```

停止curveadm http service

```shell
dingoadm http stop
```

支持接口
---

访问 URL: `http://127.0.0.1:11000?method=method`，目前已支持的接口如下：

| method               | 说明               |
| :------------------- | :----------------- |
| `host.list`          | 获取机器列表       |
| `host.commit`        | 提交机器列表       |
| `disk.list`          | 获取磁盘列表       |
| `disk.commit`        | 提交磁盘列表       |
| `disk.format.status` | 获取磁盘格式化进度 |
| `disk.format`        | 执行磁盘格式化     |
| `config.show`        | 获取集群配置       |
| `config.commit`      | 提交集群配置       |
| `cluster.list`       | 获取集群列表       |
| `cluster.add`        | 新增集群           |
| `cluster.deploy`     | 部署集群           |