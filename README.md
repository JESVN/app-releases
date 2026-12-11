# 共用发布源

多个应用共用的公开更新源：安装包放 Releases，更新清单按应用分目录放在 `feeds/` 下。

## 约定

- 每个应用一份固定地址的清单：`feeds/<应用名>/latest.json`，应用只读自己那份：
  `https://raw.githubusercontent.com/JESVN/app-releases/main/feeds/<应用名>/latest.json`
- 清单格式：`{version, url, sha256, size, notes, published, release_url, changelog}`
  （`url` 是安装包下载地址，`sha256` 是安装包校验值，下载后必须校验一致才安装）。
- GitHub 一个仓库只有一个 Latest Release，所以不要用 `releases/latest` 寻址新应用。
  本机桥标签是历史的 `vX.Y.Z`；其他应用用前缀标签（如 `prompt-hud-v1.2.0`），
  发布时 `--latest=false`，不抢 Latest。
- 发布顺序：先建 Release 传安装包，核对无误后再更新自己目录下的清单。
- 本仓库原名 `local-bridge-releases`，已改名为 `app-releases`。永远不要再建 `local-bridge-releases` 同名仓库：老版本客户端靠 GitHub 的改名重定向查更新，一建同名仓库重定向就失效。

## 应用

- `feeds/local-bridge/` — 本机桥（Local Bridge）
- `feeds/prompt-hud/` — Prompt HUD（标签 `prompt-hud-vX.Y.Z`）
