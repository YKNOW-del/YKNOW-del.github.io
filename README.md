# Kongxin Yu (余孔鑫) — Academic Personal Homepage

一个零依赖、单文件的学术个人主页，适用于 OpenReview 等论文投递平台的个人主页验证。

## 文件说明
- `index.html`：完整的个人主页（默认英文视图，支持右上角切换中/英文；无需外部字体或第三方库，海内外均可快速访问）。

## 快速免费上线（获取 `https://` 网址）

### 方法一：GitHub Pages（最推荐，学术界通用）
1. 登录 [GitHub](https://github.com/)，点击右上角 **+** -> **New repository**。
2. 仓库名（Repository name）填写 `<你的GitHub用户名>.github.io`（例如用户名是 `kongxinyu`，就填 `kongxinyu.github.io`），可见性选择 **Public**，点击 **Create repository**。
3. 在新仓库页面点击 **uploading an existing file**，将 `index.html` 拖入并点击 **Commit changes**。
4. 等待 1–2 分钟后，访问 `https://<你的GitHub用户名>.github.io` 即可看到个人主页，将此链接填入投递网站。

### 方法二：Netlify Drop（免建仓库，最快 30 秒上线）
1. 打开 [Netlify Drop](https://app.netlify.com/drop)（需登录 Netlify，可直接用 GitHub 登录）。
2. 将整个 `kongxin-yu-homepage` 文件夹拖到页面虚线框内。
3. 上传完成后即可获得一个 `https://xxx.netlify.app` 链接（可在 Site configuration 中自定义子域名）。

## 后续扩展
打开 `index.html`，搜索 `OPTIONAL SECTIONS` 即可取消注释并添加研究方向（Research Interests）、论文列表（Publications）或项目链接；如需更换头像，可将照片命名为 `avatar.jpg` 放在同目录下并按注释替换 `.avatar` 区域。
