# OSheep Template Registry

OSheep Template Registry 是 OSheep 的模板索引中心。

它只负责存储模板元数据（metadata），不存储模板文件本身。

OSheep 客户端通过读取 Registry 获取模板信息，然后根据 source 下载对应的 GitHub 仓库或目录。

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
3. 在 `registry.json` 添加模板 metadata。
4. 提交 Pull Request。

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