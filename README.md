# 产品方案图片

产品方案中的截图、界面效果图和说明配图，统一存放于本仓库。

## 图片仓库分工

| 仓库 | 用途 |
| --- | --- |
| `chuckcheck/product-images` | 产品方案截图及配图 |
| `chuckcheck/sop-images` | SOP 操作指引截图及配图 |
| `chuckcheck/app-flow-images` | 工程师 App 上门全流程画布截图 |

网页 HTML 继续发布到 `chuckcheck/pages`。

## 图片访问地址

- 主地址：`https://chuckcheck.github.io/product-images/<文件名>`
- Raw 兜底：`https://raw.githubusercontent.com/chuckcheck/product-images/main/<文件名>`

## 上传约定

- 使用 `main` 分支，图片放在根目录；未经明确要求，不新建子目录。
- 文件名使用英文 kebab-case；可附内容摘要避免同名冲突。
- 已有同名文件先比较内容：相同则复用，不同则先确认，不直接覆盖。
- 不删除或改名已被页面引用的图片，保证原链接继续有效。
- 内嵌在 HTML 中的图片和 Logo 保持原样，不自动拆图上传。
- 本仓库的建立不触发对旧仓库或旧页面的批量迁移。
