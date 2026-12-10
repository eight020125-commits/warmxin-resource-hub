# 暖新资料台 · 公开静态资料目录

**在线地址**：https://eight020125-commits.github.io/warmxin-resource-hub/

一个部署在 GitHub Pages 上的纯静态资料目录。管理员在页面里上架文件和视频，所有人无需账号即可搜索、预览、下载。

## 目录结构

| 路径 | 作用 |
|---|---|
| `index.html` | 公开资料目录页面（深蓝工作台风格，原生 JS，无外部依赖） |
| `data/resources.json` | 资料清单：标题、板块、分类、类型、文件地址、日期、说明等 |
| `assets/` | 实际文件与视频，由 GitHub Pages 直接提供下载 |
| `legacy/cloud-version.html` | 旧版云端工作台（配置已脱敏，需填自己的云服务配置才能运行） |
| `legacy/local-demo-v2.html` | 本地演示版（数据只存浏览器 IndexedDB / localStorage） |

## 工作原理

- 页面加载时读取 `data/resources.json`，渲染出可搜索、可筛选的资料列表。
- 点「下载文件」时，链接指向仓库内的 `assets/<文件名>` 或外部公网链接，**文件不经过页面、也不存在浏览器里**，所以别人能真正下载到。
- 管理上架通过 GitHub REST API 写回仓库：上传文件到 `assets/`、更新 `data/resources.json`。写入需要仓库写权限，由 GitHub 服务端强制校验；普通访客即使改前端代码也无法提交。
- Pages 约 1–2 分钟重新构建，之后所有访客看到的都是同一份最新清单，数据天然同步。

## 管理员首次配置

1. 在 GitHub 创建 **Fine-grained personal access token**：Repository access 只选本仓库，Permissions 勾选 **Contents: Read and write**。
2. 打开在线页面 →「⚙ 管理上架」→「连接 GitHub」→ 粘贴并保存令牌（只存在本机浏览器，绝不写入仓库）。
3. 到「上架资料」填信息并提交；大文件 / 视频先到「仓库文件」页用 GitHub 网页端上传到 `assets/`，再扫描登记。

不配置令牌也能用：所有人仍可正常查询和下载，只是不能在页面里直接上架；可在「清单管理」导出 JSON 后手动提交。

## 边界与限制

- 纯静态，**不接数据库、不调用 AI、不消耗 WorkBuddy 云服务资源点**。
- GitHub Contents API 直传文件上限约 1 MB；GitHub 单文件上限 100 MB，仓库建议 ≤ 1 GB，Pages 有每月带宽软限制。
- 这是**公共仓库**：清单与 `assets/` 内所有文件对全网可见可下载。不要放内部机密资料；需要权限隔离请改用私有仓库或带账号体系的服务端方案。
- 视频若使用外链，能否播放取决于外链服务本身；仓库内视频由 Pages 直接提供，最稳定。
- 旧版 `legacy/` 两个页面仅作存档对照，首页不依赖它们。

## 本地预览

因为页面用 `fetch` 读取清单，直接双击 HTML（`file://`）会被浏览器拦截。请在本目录起一个静态服务：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000/
```
