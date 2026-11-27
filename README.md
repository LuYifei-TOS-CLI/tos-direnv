# direnv for TerraMaster TOS

在终端使用 direnv 进入目录时加载项目环境变量。上游开发者为 zimbatm and the direnv contributors，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载与 TNAS 架构对应的 Deb（`amd64` 对应 x86_64，`arm64` 对应 aarch64）及 SHA256SUMS。核对摘要后，在应用中心手动安装。 [TOS 包 Releases](https://github.com/LuYifei-TOS-CLI/tos-direnv/releases)

在一个测试目录创建 `.envrc`，并明确授权该文件。最后在这个环境中运行一个命令，查看变量是否生效。

```sh
cd "$(mktemp -d)"
echo 'export DEMO_MESSAGE=hello' > .envrc
direnv allow .
direnv exec . printenv DEMO_MESSAGE
```

## 隐私与来源

授权后，direnv 会在当前用户权限下运行 `.envrc`。先检查内容，再执行 `direnv allow`。如果项目变量包含密钥，应把它们保存在私有配置中，避免提交到共享 Git 仓库。

可以通过应用中心卸载命令。TOS 安装包按 soarpkgs 版本清单校验上游 Linux 可执行文件的 SHA-256，并随包提供许可证。 [上游项目](https://direnv.net) · [对应版本源码](https://github.com/direnv/direnv/tree/v2.38.2) · [上游源码](https://github.com/direnv/direnv)
