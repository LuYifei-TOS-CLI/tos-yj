# yj for TerraMaster TOS

使用 `yj` 在 YAML、TOML、JSON 和 HCL 之间转换数据。上游开发者为 Stephen Levine，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-yj/releases)

把本地 YAML 配置转换为 JSON，结果输出到终端。

```sh
yj -yj < config.yaml
```

## 隐私与来源

命令从标准输入读取配置并在 TNAS 上转换。使用 Shell 重定向时，结果会写入指定位置。

可以通过应用中心卸载命令。TOS 安装包使用上游发布的 Linux 可执行文件，按 soarpkgs 版本清单校验 SHA-256，并随包提供许可证。 [上游项目](https://github.com/sclevine/yj) · [二进制发行](https://github.com/sclevine/yj/releases/tag/v5.1.0)
