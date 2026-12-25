# FlClash Tsubasa Android 定制版

基于 FlClash v0.9.5 的个人定制版本，保留原有 Flutter 界面，重编并替换 Go Mihomo 内核 `libclash.so`，增加 `tsubasa` 和 `tsubasa-tun` 出站支持。

- 架构：Android arm64-v8a；最低 Android 7.0（API 24）
- 内核：Go Mihomo v1.19.34；Tsubasa v1.310.34
- 作者已在 Android 手机上安装并测试，反馈可正常使用。
- [下载 APK、校验文件及补丁](../../releases/tag/v0.9.5-tsubasa310.34)

## 安装

1. 在现有 FlClash 中导出并备份配置。
2. 本构建使用个人签名，无法覆盖安装官方签名版本；卸载原版后安装 APK。
3. 导入备份配置。Tsubasa 节点请通过 YAML 配置导入，图形编辑器没有对应专用表单。

## Android YAML 配置建议

在 YAML 中的 Tsubasa 代理节点内设置 `mtu: 1360`，这是作者手机测试时更稳定的设置。移除 DNS 配置中会超时的海外 DoH `fallback`，并根据实际规则和代理配置让海外域名交由 VPS 远端解析。仅删除 fallback 并不保证所有域名都会远端解析；还需确保相关请求以域名形式经 Tsubasa 出站，避免规则或客户端 DNS 提前解析。

如果手机与电脑同时连接同一 Tsubasa 服务端，需要检查服务端是否允许多客户端。

## 校验与限制

APK SHA-256：`821872c5f9058b97718c93d80649099317f33cb3f665d6e9d55c86a042f24c13`

构建记录显示已检查签名、对齐与内核；作者反馈已在 Android 手机上安装并正常使用。其他设备和网络环境的表现可能不同。签名密钥未上传，请妥善保管本地备份，以便后续覆盖升级。

本构建涉及 FlClash / Mihomo 的 GPLv3 与 Tsubasa 的 PolyForm Noncommercial 许可；依照本项目实施方案，仅供个人非商业使用，请勿公开分发。

## 上游

- [FlClash](https://github.com/concord-net/FlClash) v0.9.5
- [Tsubasa](https://github.com/AFK-in-RL/tsubasa) v1.310.34


## 多客户端连接

手机和电脑同时连接同一 Tsubasa 服务端时，请在 VPS 的服务端配置文件（例如 `/etc/tsubasa/exit.toml`）顶层设置：

```toml
multi = true
```

保存后重启对应的 Tsubasa 服务使配置生效。未开启时为单客户端模式，多设备同时连接会互相踢下线。
