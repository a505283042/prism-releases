# prism-releases

PrismOS 独立资源发布工程，记录经过验证的固件、APP、Theme、View、Font、Sound 版本、兼容组合、静态资源索引、来源、校验和签名信息。

## 当前阶段

P1.3.3.0d：仓库初始化。没有活动下载索引、生产服务器地址、签名密钥、GitHub Actions 工作流或自动部署脚本。尚未选择新资源正式包扩展名和协议；不会修改设备默认下载源或触发 Aster 既有发布工作流。

## 职责

- 以 PrismOS 公开的系统 ABI 和后续资源契约为权威，记录 SDK、APP、Theme、Font、模拟器及工具的固定版本。
- 对发布资源记录真实 SHA-256、大小、来源版本、目标架构/板型、ABI 或相关接口版本、能力及依赖，保留许可证和署名。
- 后续复用现有 AppStore / StoreServer / prism-sdk 静态分发能力；保持旧 .ast 和首次开机协议兼容。
- 将大体积可发布产物放在经确认的 GitHub Releases 或 HTTPS 对象存储，而不是长期堆在 Git 历史；正式源和签名方案由 P4 确定。
- 先完整上传并校验不可变版本，后更新活动索引；失败保持上一套可用版本，维护回退能力。

目录入口：[config](config/README.md)、[catalog](catalog/README.md)、[manifests](manifests/README.md)、[tools](tools/README.md)、[发布许可与来源](docs/RESOURCE_PROVENANCE.md)。

参考：[PrismOS 开发计划](https://github.com/a505283042/PrismOS/blob/main/docs/DEVELOPMENT_PLAN.zh-CN.md)（P1.3.3.0d–0f、P4、第 13 章）。本阶段只能作为工程规划和目录基线；没有完成可用的资源发布服务。
