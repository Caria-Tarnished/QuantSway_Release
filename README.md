# QuantSway_Release

本仓库用于存放 **QuantSway 桌面端（Tauri v2）自动更新**所需的 **GitHub Releases 资产**（安装包、签名、`latest.json` 等）。

- 本仓库 **不包含源码**
- 源码仓库在：[QuantSway_BETA](cci:7://file:///f:/TEST/QuantSway_BETA:0:0-0:0)（私有/内部使用）
- 本仓库只做一件事：为客户端 updater 提供**稳定、可下载、可回滚**的发布资产

---

## 1. 仓库职责（为什么需要这个仓库）

QuantSway 桌面端使用 Tauri Updater 机制更新。Updater 需要满足：

- 一个固定可访问的 `latest.json`（包含版本、下载 URL、签名、发布时间、更新说明）
- 一个可下载的安装包（Windows 为 NSIS `.exe`）
- 一个安装包签名（`.sig`）

这些都是二进制/发布资产，不适合进入源码仓库的 Git 历史，因此单独放在 `QuantSway_Release` 的 GitHub Releases 中管理。

---

## 2. 渠道与规则（Stable / Beta）

### 2.1 Beta 渠道（滚动发布，tag 固定）

- **tag 固定为：`beta`**
- 每次 beta 发布可以 **覆盖（overwrite）** 同名 assets（推荐使用 `--clobber`）
- Beta 的 `latest.json` 固定从这里获取：

`https://github.com/Caria-Tarnished/QuantSway_Release/releases/download/beta/latest.json`

### 2.2 Stable 渠道（正式版本，使用 latest release）

- Stable 发布建议使用语义化 tag：`vX.Y.Z`（例如 `v0.1.3`）
- GitHub 的 “Latest release” 用于 stable 自动更新入口
- Stable 的 `latest.json` 固定从这里获取：

`https://github.com/Caria-Tarnished/QuantSway_Release/releases/latest/download/latest.json`

> 说明：stable 渠道由 GitHub “Latest release” 决定。要让客户端拉到某个稳定版本，需要把该 release 标记为 latest（或让它成为最新发布）。

---

## 3. Release 资产清单（每个渠道必须具备）

对于 Windows x64（当前主要支持平台），每次发布至少包含：

- `latest.json`
- `QuantSway_<version>_x64-setup.exe`（NSIS 安装包）
- `QuantSway_<version>_x64-setup.exe.sig`（安装包签名）

建议命名保持一致，避免客户端/脚本混乱。

---

## 4. `latest.json` 格式（Updater 使用）

`latest.json` 是 updater 的索引文件，至少包含：

- `version`：版本号（与桌面端 [tauri.conf.json](cci:7://file:///f:/TEST/QuantSway_BETA/desktop/src-tauri/tauri.conf.json:0:0-0:0) 一致）
- `notes`：更新说明
- `pub_date`：发布时间（ISO 8601）
- `platforms`：按平台键存放下载信息（Windows x64 常见键为 `windows-x86_64`）

示例结构（字段可能会随模板略有差异，但核心含义一致）：

```json
{
  "version": "0.1.3-beta.1",
  "notes": "QuantSway 0.1.3-beta.1 ...",
  "pub_date": "2026-01-07T12:00:00Z",
  "platforms": {
    "windows-x86_64": {
      "url": "[https://github.com/.../download/beta/QuantSway_0.1.3-beta.1_x64-setup.exe](https://github.com/.../download/beta/QuantSway_0.1.3-beta.1_x64-setup.exe)",
      "signature": "base64-encoded-signature"
    }
  }
}
