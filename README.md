# homebrew-omatelier

Omatelier 的 Homebrew tap，只发布 macOS App cask（`omatelier`），不提供 CLI formula。桌面 App 内置同一个 `oma` sidecar，CLI 仍通过 [pi-harness Releases](https://github.com/wyf0931/pi-harness/releases/latest) 的 `install.sh` 与 `oma update` 安装更新。

## 安装与升级

```sh
brew tap wyf0931/omatelier
brew install --cask omatelier

brew upgrade --cask omatelier
```

> 当前 `v0.5.0` Release 早于桌面 App 产物，尚未上传 dmg。首个包含 `ohmyagent-<version>-darwin-arm64.dmg` 的稳定版发布后，本仓库 workflow 会自动更新 `Casks/omatelier.rb`；初始 cask 仅由本地验证 dmg 生成用于校验语法，暂不可安装。

## 卸载与数据

```sh
brew uninstall --cask omatelier        # 保留用户数据
brew uninstall --cask --zap omatelier  # 清理 App 数据、缓存与日志
```

App 与 CLI 共用 `~/Library/Application Support/ohmyagent`。`--zap` 会删除该目录（包括 CLI 的会话、Provider 配置和设置）以及 `~/Library/Logs/Omatelier` 等 App 缓存与偏好，执行前请确认。

## Gatekeeper 与签名

当前没有 Apple Developer ID，App 使用 ad-hoc 签名与 Hardened Runtime（未公证，也未启用 App Sandbox）。首次打开若被 Gatekeeper 拦截，请右键点击 `Omatelier.app` 选择「打开」，或执行：

```sh
xattr -dr com.apple.quarantine /Applications/Omatelier.app
```

`brew install --cask --no-quarantine omatelier` 会跳过本次下载的隔离检查，存在安全风险；仅在信任发布来源时使用。文档与 Release Notes 不会声称已公证。

## 自动更新

`Casks/omatelier.rb` 由 [update-cask.yml](.github/workflows/update-cask.yml) 自动生成并提交，请勿手工修改：

- 只读取 `wyf0931/pi-harness` 的最新稳定版 GitHub Release（忽略 draft / prerelease）；要求同一 Tag 同时包含 `ohmyagent-<version>-darwin-arm64.dmg` 与 `.dmg.sha256`，并校验两者 SHA-256 一致。
- `repository_dispatch`（`release-published`，由 pi-harness 稳定版 release workflow 在配置 `HOMEBREW_TAP_TOKEN` 后发送）与手动 `workflow_dispatch` 立即更新。
- 每小时定时检查一次作为兜底；若最新稳定版尚未附带 dmg，会安全跳过。
- `Casks/omatelier.rb` 的 `version` / `sha256` 必须与同一 Tag 的 Release 资产同源；`livecheck` 指向 GitHub 最新版本。
