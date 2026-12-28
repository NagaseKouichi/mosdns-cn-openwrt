mosdns-cn for openwrt

构建时会依次将 `patches/100-doq.patch` 和 `patches/110-dns-catalog.patch` 应用到 v1.4.0 源码。沿用该版本的 Go 1.18 工具链。安装时会引入 `ca-bundle` 用于校验上游证书和在线目录的 HTTPS 连接。

在 LuCI 的本地或远程上游列表填写完整地址，或在 `/etc/config/mosdns-cn` 的现有配置段中设置，例如

```uci
list remote_upstream 'quic://dns.adguard-dns.com?netaddr=94.140.14.14&keepalive=30'
```

`doq://` 与 `quic://` 等价。请允许出站 UDP 853 或指定的自定义端口。路由器自身使用 mosdns-cn 解析域名时，请用 `netaddr` 指定服务器 IP 以避免循环解析。修改后执行 `/etc/init.d/mosdns-cn restart`。
