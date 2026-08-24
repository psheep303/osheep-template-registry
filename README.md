# OSheep Template Registry

OSheep Template Registry 是 OSheep 模板市场的公开索引。

它只负责存储模板元数据（metadata），不存储模板文件本身。

OSheep 客户端读取本仓库的 `registry.json` 以展示可用模板；用户打开模板时，客户端再根据 `source` 从对应的 GitHub 仓库下载模板文件。

> 重要：Registry 不会自动创建 GitHub Release，也不会把 `version` 转换成版本号。
> 模板条目中的 `version` 会直接用于 GitHub Raw 和 jsDelivr 的路径，因此它必须是
> 模板仓库中真实存在的 Git ref：分支名、tag 或 commit SHA。

---

## 工作原理

```
OSheep
|
| fetch registry.json
|
v
Template Registry
|
| template metadata
|
v
GitHub Template Repository

```

Registry 负责：

- 模板 ID
- 模板名称
- 模板简介
- 模板来源
- 版本信息

Template Repository 负责：

- workflow 文件
- 图标
- 文档
- 模板资源

本仓库不负责托管、打包、发布或同步模板仓库，也不会自动创建 Git tag 或 GitHub Release。

---

## Registry Schema

`registry.json` 的完整结构如下：

```json
{
  "version": "1",
  "templates": [
    {
      "id": "code-review",
      "name": "Code Review Assistant",
      "description": "自动分析代码并提供建议",
      "source": {
        "type": "github",
        "repo": "user/repository",
        "path": "templates/code-review"
      },
      "version": "main"
    }
  ]
}
```

字段说明：

| 字段 | 说明 |
| --- | --- |
| `registry.version` | Registry 文件格式版本，不是模板版本，也不是 Git ref。当前为 `1`。 |
| `templates[].id` | 模板唯一 ID。必须匹配 `[A-Za-z0-9][A-Za-z0-9._-]{0,63}`；创建后不要修改。 |
| `templates[].name` | OSheep 中显示的模板名称。 |
| `templates[].description` | OSheep 中显示的模板简介。 |
| `source.type` | `github` 或 `cdn`。通常使用 `github`，客户端会自动保留 CDN 回退。 |
| `source.repo` | GitHub 仓库，格式为 `owner/repository`。 |
| `source.path` | 模板目录相对于仓库根目录的路径。单模板仓库可省略；首尾 `/` 会被自动裁剪，不能使用反斜杠，也不能包含 `.` 或 `..` 路径段。 |
| `templates[].version` | 下载 ref：分支名、tag 或 commit SHA。 |

### Version and Git Ref

模板条目的 `version` 不是强制要求的 GitHub Release 版本号。它必须能被下面的 URL 解析：

```text
https://raw.githubusercontent.com/{repo}/{version}/{path}/workflow.json
https://cdn.jsdelivr.net/gh/{repo}@{version}/{path}/workflow.json
```

因此以下写法都有效，前提是对应 ref 真实存在：

```json
{ "version": "main" }
{ "version": "v1.0.0" }
{ "version": "1.0.0" }
{ "version": "8f3c2a1" }
```

如果仓库只有 `main` 分支，没有 `1.0.0` 或 `v1.0.0` tag，就必须填写：

```json
{ "version": "main" }
```

如果希望使用稳定版本号，请先在模板仓库创建对应 tag，然后填写完全相同的 tag 名称。GitHub Release 不是必须的，tag 是必须可解析的。

当 `version` 为 semver 形式时，OSheep 客户端还会依次尝试 `v{version}`、`main` 和 `master` 作为下载回退；但 registry 仍应填写实际推荐的 ref，不能依赖回退行为。

### Template Update Behavior

客户端刷新模板市场时，只会重新下载本仓库的 `registry.json`，用于更新模板列表中的名称、描述和版本号；不会批量下载模板仓库。

客户端在打开某一个模板时检查其版本：

- 本地未安装该模板：下载并安装。
- 本地已安装且 `registry.json` 中的 `version` 不同：重新下载该模板，覆盖本地模板副本。
- 本地已安装且 `version` 相同：继续使用本地副本，不检查模板仓库的文件是否有变化。

因此，模板仓库中的 `workflow.json`、`README.md` 或图标发生任何发布性变更时，必须同时更新该条目的 `version`。推荐为每次发布创建不可变 Git tag，例如 `v1.2.0`，并在本仓库把该条目的 `version` 更新为同一个 tag。

不要把会频繁变化的 `main` 用作稳定发布版本。使用 `main` 时，客户端不会因为分支内容变化而更新已安装模板，除非 registry 中的 `version` 也变为其他值。

从市场模板创建的普通工作流是独立副本。后续模板更新不会修改用户已经创建的工作流。模板从 registry 移除也不会自动删除用户本地已经安装的副本。

---

## Template Format

所有 OSheep 模板必须符合以下结构：

```
template/
├── workflow.json
├── icon.png
└── README.md

```

说明：

- `workflow.json`：模板核心工作流定义（必需）
- 图标：可选。支持 `icon.png`、`icon.jpg`、`icon.jpeg`、`icon.webp`、`icon.gif` 或 `icon.svg`；建议同一模板只提供一个图标，避免依赖客户端的优先级选择。
- `README.md`：模板说明文档（必需）

OSheep 安装模板时会验证该目录结构。

---

## Repository Structure

支持两种仓库形式。

### Single Template Repository

整个仓库包含一个模板：

```
repository/
├── workflow.json
├── icon.png
└── README.md

```

Registry:

```json
{
  "source": {
    "type": "github",
    "repo": "user/repository",
    "path": ""
  }
}
```

---

### Multi Template Repository

一个仓库包含多个模板：

```
repository/

├── template-a/
│   ├── workflow.json
│   ├── icon.png
│   └── README.md
│
└── template-b/
    ├── workflow.json
    ├── icon.png
    └── README.md
```

Registry 中的 `path` 必须指向具体模板目录：

```json
{
  "source": {
    "type": "github",
    "repo": "user/repository",
    "path": "template-a"
  }
}
```

---

## Adding Templates

添加模板：

1. 创建符合 OSheep Template Format 的模板目录。
2. 将模板提交到 GitHub 仓库，并确认 `workflow.json` 和 `README.md` 已经存在于 `source.path` 指向的目录。
3. 运行或检查工作流，确保 `workflow.json` 是合法 JSON，且顶层包含 `nodes` 和 `edges` 数组。
4. 创建一个可解析的 Git tag（推荐）或确认目标分支 / commit 已存在。
5. 在 `registry.json` 添加条目，`version` 填写该 tag、分支或 commit SHA。
6. 用下面的 URL 检查必需文件可访问。
7. 提交只包含 registry 元数据变更的 Pull Request。

```text
https://raw.githubusercontent.com/{repo}/{version}/{path}/workflow.json
https://raw.githubusercontent.com/{repo}/{version}/{path}/README.md
```

### Release Checklist

- [ ] `id` 在 registry 中唯一。
- [ ] `source.repo` 使用 `owner/repository` 格式。
- [ ] `source.path` 指向模板根目录，而不是仓库父目录。
- [ ] `workflow.json` 是合法 JSON，并包含 `nodes` 和 `edges` 数组。
- [ ] `README.md` 存在。
- [ ] `version` 对应真实存在的分支、tag 或 commit。
- [ ] Raw GitHub URL 返回 HTTP 200。
- [ ] jsDelivr URL 返回 HTTP 200，或等待 jsDelivr 完成缓存后再验证。

### Updating an Existing Template

1. 在模板仓库完成变更并创建新的 Git tag，例如从 `v1.0.0` 更新到 `v1.1.0`。
2. 在本仓库更新该模板条目的 `version` 为 `v1.1.0`。
3. 如果市场展示文案变化，同时更新 `name` 或 `description`。
4. 按 Release Checklist 验证新 ref 的文件 URL。

只修改模板仓库而不修改 registry 的 `version`，不会触发客户端更新已安装模板。

### Removing a Template

从 `registry.json` 删除条目只会让它不再出现在后续刷新得到的市场列表中；不会删除任何用户机器上已经安装的模板，也不会删除从模板创建的工作流。移除前应确保模板仓库仍可访问一段时间，避免已知用户无法重新安装或查看该模板。

---

## Design Principles

* Registry 只保存模板索引，不保存模板文件。
* 模板可以来自任意 GitHub 仓库。
* 一个仓库可以包含多个模板。
* `source.path` 必须始终指向模板根目录。
* 所有模板遵循统一目录结构。
* 每个 `version` 应指向可复现的模板内容，优先使用不可变 tag 或 commit SHA。

---

## License

MIT
