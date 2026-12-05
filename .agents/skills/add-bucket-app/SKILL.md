---
name: add-bucket-app
description: >-
  Adds a Windows app to this Scoop bucket by writing bucket/<app>.json and
  updating the README app table. Use when the user asks to add software, a
  GitHub repository, or an app to the bucket, guyu-bucket, or a Scoop manifest.
---

# 添加应用到 bucket

只改本次应用的 `bucket/<app>.json` 和 `README.md` 应用表。用户没有明确要求时，不提交、不推送。不改工作区里与本次无关的文件。

## 流程

1. 确认 `bucket/` 中没有同名清单。
2. 取最新稳定版，跳过 prerelease、beta 和 draft。记录 tag、许可证、系统要求和 Windows 资源。
3. 选定安装包，用 GitHub asset 的 `digest` 字段做哈希，不下载安装包实测。核对包内的可执行文件与配置目录时只解析元数据（如 GitHub API 或 zip 尾部目录），不下载整个包。
4. 写清单，再把应用按文件名插入 README 表格。
5. 用 `python -m json.tool bucket/<app>.json` 校验 JSON。

## 选包

按这个顺序选择：

1. 便携 zip。x64 与 arm64 的目录结构相同时都收录。
2. 免安装单文件 exe。下载名带版本时，用 Scoop 重命名片段 `url#/app.exe`。
3. 只有安装器时才用安装器。静默参数必须来自上游文档，并安装到 `$dir`。

上游或 Scoop Extras 已有清单时，用它核对 `bin`、`persist`、`checkver` 和 `autoupdate`。哈希直接用 GitHub asset `digest` 字段。

GitHub API 可能返回 403。改用 Release 页面、`gh` 或 `git ls-remote --tags`。

不下载安装包实测。哈希用 GitHub asset 的 `digest` 字段（格式 `sha256:<hex>`，取冒号后的十六进制）。包内结构（顶层目录、入口 exe）通过 API 元数据或只拉取 zip 末尾的 central directory 来确认，不下载整个文件。

## 清单

文件名只用小写字母、数字和连字符，例如 `bucket/my-app.json`。JSON 使用四空格缩进。

- `version` 不带前缀 `v`。
- `description` 用一句话说明主要功能。
- `homepage` 用稳定官网；没有官网时用 GitHub 仓库。
- `license` 用 SPDX 字符串，例如 `MIT`、`GPL-3.0-only`。
- `notes` 只记录影响安装或运行的事实：系统版本、未签名、配置目录、不要使用内置更新。
- `bin` 指向包内真实 exe。命令名不同时写成 `["相对路径", "命令名"]`，路径分隔符写 `\\`。
- `shortcuts` 写成 `[exe, 开始菜单显示名]`。
- `persist` 只在配置写在安装目录、升级会覆盖该目录时使用。目录必须由上游代码或官方清单证实。
- tag 为 `v1.2.3` 或 `1.2.3` 时，`checkver` 使用 GitHub 来源。tag 带固定后缀时，用能提取纯版本号的 `regex`，并排除 prerelease。
- `autoupdate` 的 URL 使用 `$version`。tag 本身没有 `v` 时不要补 `v`。上游发布 `$url.sha256` 时写上 `hash.url`。

## README

在 `<!-- APPS_TABLE_BEGIN -->` 与 `<!-- APPS_TABLE_END -->` 之间，按清单文件名排序插入一行：

```markdown
| [app](homepage) | description | version |
```

这一行的链接、描述和版本必须与清单字段一致。自动更新工作流会按文件名重排整张表。

## 完成前核对

- JSON 能被 `python -m json.tool` 解析。
- 哈希取自 GitHub asset 的 `digest` 字段；上游有 `.sha256` 时与之一致。
- `bin` 和 `shortcuts` 指向包内实际存在的 exe。
- `persist` 目录已由上游实现或官方清单证实。
- 没有提交，也没有推送。
