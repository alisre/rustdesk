# RustDesk 1.5.5 私有构建

根仓基于官方标签 `1.5.5`（`c8fcee54f`），`libs/hbb_common` 基于该标签记录的官方提交 `4aa4ed26519b`。两个仓库的迁移分支均为 `pre-1.5.5`。首次发布前，先将子模块分支推到 `.gitmodules` 指定的远端，再推根仓分支。若子模块远端是私有仓库，CI 检出还需要单独授权；根仓的默认 `GITHUB_TOKEN` 不能读取另一个私有仓库。不要把官方 `1.5.5` 标签重指到私有提交。

## 配置与发布

- 在 GitHub Actions 配置 `RENDEZVOUS_SERVER`、`RELAY_SERVER`、`API_SERVER`、`RS_PUB_KEY`，以及可选的 `APP_NAME`。这些值可从发布包中提取；不要将私钥或密码用作这些变量。
- 手动运行 `flutter-build.yml` 默认使用私有配置；手动 Nightly 和版本标签构建也使用私有配置。普通 `flutter-ci.yml`（包括 PR）不继承发布 Secrets。`playground.yml` 是历史实验工作流，不用于 1.5.5 发布。
- 本地构建可导出同名环境变量，并设 `RUSTDESK_PRIVATE_BUILD=true` 以要求四项服务器配置齐全。未注入的值保留上游回退；私有配置未显式指定端口时，ID 和 relay 分别补全为 `2379` 和 `2380`。运行时设置的优先级不变。
- 发布目标为 Windows x86_64、macOS（Intel 和 Apple Silicon）、Linux x86_64（Flutter/DRM、Sciter）。iOS 任务已停用：上游从不发布其 IPA，而它会占用紧缺的 macOS arm64 构建机。Linux 保留 DEB、Fedora RPM 和 Arch Linux 包，不构建 Flatpak、AppImage 或 openSUSE RPM。Linux Flutter 与 DRM 在同一容器中编译；Sciter 独立传递变量。
- GitHub 的 macOS arm64 构建机经常排不上，任务会以 “not acquired by Runner” 被取消。此时在运行页面使用 **Re-run failed jobs** 只重跑失败任务；其他平台的安装包已单独发布，未签名汇总包也会用已构建的 DMG 继续生成。
- 保留 1.5.5 的 TCP 安全握手验证。若现有服务无法连接，先核对服务端协议版本、传输配置和服务器公钥。不再支持用 `CONNECTION_PASSWORD` 内置跨设备共用密码；无人值守访问应在设备上分别配置。

首次发布先在 Actions 上验证各启用平台，再安装产物确认 ID、relay、API、公钥及隐式端口全部指向预期服务。对 Linux Flutter/DRM 和 Sciter 分别检查。验证私有变量缺失时构建失败，以及修改变量后增量构建确实使用新值。
