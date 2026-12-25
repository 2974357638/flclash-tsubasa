# FlClash Tsubasa Android 定制版

基于 FlClash v0.9.5 的个人定制版本，保留原有 Flutter 界面，重编并替换 Go Mihomo 内核 `libclash.so`，增加 `tsubasa` 和 `tsubasa-tun` 出站支持。

- 架构：Android arm64-v8a；最低 Android 7.0（API 24）
- 内核：Go Mihomo v1.19.34；Tsubasa v1.310.34
- [下载 APK、校验文件及补丁](../../releases/tag/v0.9.5-tsubasa310.34)

## 安装

1. 在现有 FlClash 中导出并备份配置。
2. 本构建使用个人签名，无法覆盖安装官方签名版本；卸载原版后安装 APK。
3. 导入备份配置。Tsubasa 节点请通过 YAML 配置导入，图形编辑器没有对应专用表单。

如果手机与电脑同时连接同一 Tsubasa 服务端，需要检查服务端是否允许多客户端。

## 校验与限制

APK SHA-256：`821872c5f9058b97718c93d80649099317f33cb3f665d6e9d55c86a042f24c13`

构建记录显示已检查签名、对齐与内核；真机安装和网络连接仍需实测。签名密钥未上传，请妥善保管本地备份，以便后续覆盖升级。

本构建涉及 FlClash / Mihomo 的 GPLv3 与 Tsubasa 的 PolyForm Noncommercial 许可；依照本项目实施方案，仅供个人非商业使用，请勿公开分发。

## 上游

- [FlClash](https://github.com/concord-net/FlClash) v0.9.5
- [Tsubasa](https://github.com/AFK-in-RL/tsubasa) v1.310.34
