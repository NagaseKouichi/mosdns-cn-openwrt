mosdns-cn for openwrt

构建时直接下载 [NagaseKouichi/mosdns-cn](https://github.com/NagaseKouichi/mosdns-cn) 中由 `PKG_SOURCE_VERSION` 指定的提交，使用 `PKG_HASH` 校验源码归档的 SHA256，沿用 Go 1.18 工具链。安装时会引入 `ca-bundle` 用于校验上游证书和在线目录的 HTTPS 连接。

在 LuCI 的本地或远程上游列表填写完整地址，或在 `/etc/config/mosdns-cn` 的现有配置段中设置，例如

```uci
list remote_upstream 'quic://dns.adguard-dns.com?netaddr=94.140.14.14&keepalive=30'
```

`doq://` 与 `quic://` 等价。请允许出站 UDP 853 或指定的自定义端口。路由器自身使用 mosdns-cn 解析域名时，请用 `netaddr` 指定服务器 IP 以避免循环解析。修改后执行 `/etc/init.d/mosdns-cn restart`。

## 查询日志与统计

OpenWrt 启动脚本默认打开本机管理套接字 `/var/run/mosdns-cn.sock`，提供累计和滑动窗口统计。每个有请求的上游固定分配 10 个一分钟桶、12 个五分钟桶和 48 个半小时桶。逐条日志默认关闭。向现有 UCI 配置段加入以下选项后重启服务即可记录最近 1000 条查询。

```uci
option query_log '1'
option query_log_size '1000'
option query_log_client '1'
option query_log_upstream '1'
option query_log_duration '1'
option query_log_answers '1'
```

记录数可设为 1 到 10000。服务重启时清空，关闭可选字段只影响日志内容。统计和日志均不写入文件。
