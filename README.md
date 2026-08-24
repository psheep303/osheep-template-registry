# OSheep Template Registry

OSheep Template Registry 是 OSheep 的模板索引中心。

它只负责存储模板元数据（metadata），不存储模板文件本身。

OSheep 客户端通过读取 Registry 获取模板信息，然后根据 source 下载对应的 GitHub 仓库或目录。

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
| `templates[].id` | 模板唯一 ID。建议使用小写字母、数字和 `-`。 |
| `templates[].name` | OSheep 中显示的模板名称。 |
| `templates[].description` | OSheep 中显示的模板简介。 |
| `source.type` | `github` 或 `cdn`。通常使用 `github`，客户端会自动保留 CDN 回退。 |
| `source.repo` | GitHub 仓库，格式为 `owner/repository`。 |
| `source.path` | 模板目录相对于仓库根目录的路径。单模板仓库填写空字符串或省略。 |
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
- `icon.png`：模板图标（可选，可使用其他图片格式）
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
2. 上传到 GitHub 仓库。
3. 确认 `workflow.json` 和 `README.md` 已经存在于 `source.path` 指向的目录。
4. 选择一个真实存在的 Git ref，并将它填写到模板条目的 `version`。
5. 在 `registry.json` 添加模板 metadata。
6. 用下面的 URL 检查文件可以访问，然后提交 Pull Request。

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

---

## Design Principles

* Registry 只保存模板索引，不保存模板文件。
* 模板可以来自任意 GitHub 仓库。
* 一个仓库可以包含多个模板。
* `source.path` 必须始终指向模板根目录。
* 所有模板遵循统一目录结构。

---

## License

MIT
