# Perplexity on Arch Linux (unofficial AUR packaging)

[English](#perplexity-on-arch-linux-unofficial-aur-packaging) | [简体中文](#简体中文)

Maintainer: [gonwe](https://github.com/gonwe) · [Project standards](https://github.com/gonwe/gonwe/blob/main/PROJECT_STANDARDS.md)

[AUR](https://aur.archlinux.org/packages/perplexity-bin) · [GitHub](https://github.com/gonwe/perplexity-bin)

An independent, community-maintained Arch Linux/CachyOS packaging repository for Perplexity's upstream Linux DEB. Package: `perplexity-bin`; executable: `perplexity`; architecture: x86_64. It is not the old community web wrapper.

> **Unofficial project:** Not affiliated with, endorsed by, or sponsored by Perplexity AI, Inc. Arch Linux packaging and support are provided by the community, not by Perplexity.

## Upstream license and trademarks

Perplexity and its associated names and marks belong to Perplexity AI, Inc. or their respective rights holders. The name identifies the upstream application, not the publisher of this AUR package.

This repository and AUR publish packaging recipes and scripts only. The build downloads the vendor's proprietary DEB directly from its server and adapts installation metadata and integration for Arch Linux. No upstream application binaries or prebuilt installation packages are distributed by this project. The repository's 0BSD license applies only to our packaging and scripts, not the upstream application, third-party components, or trademarks.

Review the applicable [Perplexity Terms of Service](https://www.perplexity.ai/hub/legal/terms-of-service), particularly sections 5 and 6, and [upstream installation instructions](https://www.perplexity.ai/en-GB/hub/products/portable-computer). No separate license explicitly authorizing this third-party packaging has been identified. These notices do not grant permission or establish that the packaging is authorized. Written permission should be sought from the rights holder before further publication if required by applicable terms or law. See [LICENSE.upstream](LICENSE.upstream).

## Installation

```bash
yay -S perplexity-bin
# or: paru -S perplexity-bin

# Build locally after reviewing PKGBUILD:
git clone https://github.com/gonwe/perplexity-bin.git
cd perplexity-bin
makepkg -si
```

Conflicts with the older community package `perplexity`. This package does not automatically install Docker or NVIDIA tooling or enable services. Configure optional local model runtimes separately for Arch; the upstream Ubuntu install script does not apply.

## Input and launch flags

On Wayland with XWayland available, the launcher defaults to `--ozone-platform=x11` for Fcitx compatibility in some Electron/KDE setups. Chromium sandboxing remains enabled.

Set one complete argument per line in `~/.config/perplexity-flags.conf`. Blank lines and comments are ignored; shell expressions are not executed. For native Wayland:

```text
--ozone-platform=wayland
--enable-wayland-ime
```

Or run `perplexity --ozone-platform=wayland --enable-wayland-ime`.

## Upstream and maintenance

- [Official Linux installation information](https://www.perplexity.ai/en-GB/hub/products/portable-computer)
- [Official APT package index](https://packages.perplexity.ai/deb/dists/stable/main/binary-amd64/Packages)
- [Upstream announcement](https://www.perplexity.ai/hub/blog/introducing-portable-computer-for-local-first-ai)

Initial version: 26.10.2, build 117519. Encode plus signs in download URLs as `%2B`. PKGBUILD pins SHA256 checksums. GitHub Actions checks upstream daily at 10:00 China time, updates recipes and validates builds, and can publish to AUR when the maintainer has configured the dedicated `AUR_SSH_PRIVATE_KEY` secret. Manual dispatch is also available.

```bash
python3 scripts/update.py --check
python3 scripts/update.py --apply
scripts/validate.sh
scripts/publish-aur.sh
```

Publish only after reviewing and validating changes and successful CI. A new build of the same version increments pkgrel; a new version resets it to 1. Downgrades and unexpected checksum changes for identical upstream builds require manual review. SHA256 from the upstream HTTPS index is not an independent security audit or signature verification.

The publication script syncs required recipe/source files to AUR and verifies remote .SRCINFO; it does not upgrade locally installed software. Namcap validation retains shared-library, permission and metadata checks; the documented upstream layout exceptions are detailed in the Chinese section.

Initial verification covered package building, desktop entry, official login screen and Chinese input. Logged-in workflows and local model execution have not been verified.

## 简体中文

[AUR](https://aur.archlinux.org/packages/perplexity-bin) · [GitHub](https://github.com/gonwe/perplexity-bin)

将 Perplexity 官方 Linux DEB 转换为 Arch Linux / CachyOS 软件包。包名是
`perplexity-bin`，启动命令为 `perplexity`，支持 x86_64。

本项目由社区独立维护，并非旧的社区网页封装版。

> **非官方项目：** 与 Perplexity AI, Inc. 不存在隶属、背书或赞助关系。Arch Linux 的打包和支持由社区提供，而非 Perplexity 官方。

### 上游许可与商标

Perplexity 及其相关名称和商标归 Perplexity AI, Inc. 或相应权利人所有；软件包名称仅用于识别上游应用，不表示 AUR 包的发布者为 Perplexity 官方。

本仓库和 AUR 仅发布打包配方及脚本，构建时直接从上游服务器下载专有 DEB，并针对 Arch Linux 调整安装元数据和集成方式。本项目不托管或分发上游应用二进制文件及预编译安装包。仓库的 0BSD 许可证仅适用于本项目的配方与脚本，不适用于上游应用、第三方组件或商标。

使用前请阅读适用的 [Perplexity 服务条款](https://www.perplexity.ai/hub/legal/terms-of-service)（尤其是第 5、6 节）以及[上游安装说明](https://www.perplexity.ai/en-GB/hub/products/portable-computer)。目前未找到明确授权此类第三方打包的独立许可。上述声明不授予任何权利，也不代表打包已获授权；如适用条款或法律要求，应在进一步发布前取得权利人的书面许可。参见 [LICENSE.upstream](LICENSE.upstream)。

## 安装

```bash
yay -S perplexity-bin
# 或 paru -S perplexity-bin
```

也可以检查本仓库的 PKGBUILD 后运行：

```bash
git clone https://github.com/gonwe/perplexity-bin.git
cd perplexity-bin
makepkg -si
```

与旧社区包 `perplexity` 冲突，安装时包管理器会提示移除旧包。安装本包不会
自动安装 Docker、NVIDIA 工具包或启用服务；可选本地模型运行环境须按 Arch
方式自行配置。上游随附的 Ubuntu 安装脚本不适用于 Arch。

## 中文输入及启动参数

Wayland 桌面存在 XWayland 时，启动器默认使用 `--ozone-platform=x11`，用于兼容
部分 Electron/KDE 环境下的 Fcitx 中文输入。Chromium 沙箱保持启用。

自定义参数写入 `~/.config/perplexity-flags.conf`，每行一个完整参数；空行和
以 `#` 开头的注释忽略，不执行 shell 表达式。例如选择原生 Wayland：

```text
--ozone-platform=wayland
--enable-wayland-ime
```

也可以直接执行 `perplexity --ozone-platform=wayland --enable-wayland-ime`。

## 上游来源

- [Portable Computer 官方介绍和 Linux 安装说明](https://www.perplexity.ai/en-GB/hub/products/portable-computer)
- [官方 APT 包索引](https://packages.perplexity.ai/deb/dists/stable/main/binary-amd64/Packages)
- [官方发布公告](https://www.perplexity.ai/hub/blog/introducing-portable-computer-for-local-first-ai)

当前初始版本为 **26.10.2，构建 117519**。下载 URL 中的 `+` 必须编码成 `%2B`。
DEB 的 SHA256 固定记录在 PKGBUILD 中，构建时会校验全部来源。

## 更新维护

通过 GitHub Actions 每天北京时间 10:00 检查官方 APT 索引，也可在 Actions 页面手动触发。
有新版或新构建时，自动更新配方、构建校验、提交 GitHub 并同步 AUR；无变化时不重复提交。
首次启用 AUR 自动发布需要将专用 AUR SSH 部署密钥保存为仓库 Secret `AUR_SSH_PRIVATE_KEY`。
GitHub Actions 对 push、PR 和手动触发执行 Arch 构建验证。

```bash
python3 scripts/update.py --check   # 只检查上游
python3 scripts/update.py --apply   # 更新版本、构建号、SHA256 和 .SRCINFO
scripts/validate.sh                # 构建并检查包，需要已安装 depends 和打包工具
```

同版本的新构建递增 `pkgrel`；应用新版本重置 `pkgrel=1`。自动更新拒绝降级，
也拒绝同版本、同构建号却改变 SHA256 的上游文件，留待人工检查。
SHA256 来自官方 HTTPS 索引，并非独立的代码审计或数字签名验证。

维护者提交验证后的文件并推送 GitHub，确认 CI 成功后执行：

```bash
scripts/publish-aur.sh
```

该脚本只向 AUR 发布配方及其必需的本地来源文件，并读取远端 `.SRCINFO` 确认。
自动化不升级维护者本机已安装的软件；用户通过正常 AUR 升级流程获取新版。

Namcap 检查保留共享库、权限和包元数据等规则；排除不适用于此上游布局的
`elfpaths`（官方二进制位于 `/opt`），以及把应用模板的独立 Python venv 误判为
宿主依赖的 `pydepends` 和 `shebangdepends`。其他 Namcap 错误会阻止验证通过。

## 验证范围

首次发布检查完整软件包构建、桌面入口、官方 Linux 登录界面启动和实际中文
输入。登录后的聊天、Computer 工作流及本地模型执行需要相应账号或硬件，
不属于已完成的验证。
