# 产品3D结构设计师作品集网站

纯静态站点：双击 `index.html` 即可本地预览全部页面与效果。
线上部署后自动读取 `works.json`（由后台 CMS 编辑），保存后自动同步。

## 文件结构
- `index.html` — 单文件站点（首页/作品/详情/关于/服务/联系）
- `works.json` — 作品数据（后台 CMS 自动读写）
- `admin/` — 免费可视化后台（Decap CMS），上线后访问 `https://域名/admin/`
- `media/` — 后台上传的图片自动保存于此（部署后自动生成）
- `images/` — 占位图目录，**请替换为真实项目图**（文件名不变即可）
- `netlify.toml` / `vercel.json` — 部署配置

## 替换位置
- 个人姓名/简介/联系方式：搜索 `index.html` 中的「替换为真实」字样
- 作品图片：上传到后台替换，或直接替换 `images/` 下占位图
- 表单邮箱：`designer@example.com` 与电话 `138-0000-0000` 为占位

## 上线（Netlify，推荐，含后台）
1. 把本文件夹推送到 GitHub 仓库
2. Netlify → Add new site → Import from Git → 选择仓库 → Build command 留空 → Publish directory 填 `.`
3. 在 Netlify 站点后台：Identity → Enable，再 Settings → Identity → Services → Enable Git Gateway；
   然后在 Identity → Invite users 邀请你的邮箱 → 打开 `https://域名/admin/` 用邮箱登录即可管理作品

## 上线（Vercel，纯展示站）
Vercel → Add New → Project → 导入仓库即可，后台 CMS 推荐使用 Netlify 方案。
