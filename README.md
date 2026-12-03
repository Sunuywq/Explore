# 桑梓焱的博客

第一篇文章：**Hello world**。纯静态 HTML/CSS，不需要安装 Hexo、Node.js 或数据库，不依赖第三方字体或脚本。

## 在 Windows 或 Debian 本地预览

解压后打开 `docs/index.html`；也可以在项目目录运行 `python -m http.server 8000 --bind 127.0.0.1 --directory docs`（Debian 可用 `python3`），再打开 http://localhost:8000/。

## 发布到 GitHub Pages

1. 在你自己的 GitHub 账户中新建公开仓库。如果想要 `https://用户名.github.io/`，仓库名必须是 `用户名.github.io`；如果该仓库已经被占用，不要覆盖，建一个新仓库（如 `blog`），地址会是 `https://用户名.github.io/blog/`。
2. 解压后，把 `docs` 文件夹和 `README.md` 放在仓库根目录（保留 `docs/.nojekyll`），提交到 `main`。不要直接上传 ZIP。
3. 在仓库点 **Settings → Pages**。在 **Build and deployment** 选 **Deploy from a branch**，分支选 **main**，文件夹选 **/docs**，保存。发布后用页面上的 **Visit site** 验证首页和 Hello world。
4. 上线后如果需要验证大陆访问，再从大陆手机流量和宽带测试实际地址，不要先购买域名。

官方说明：https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

## 加文章

复制 `docs/posts/hello-world/index.html` 到同级的新目录，编辑标题和正文；在 `docs/index.html` 的文章列表添加链接。不要把个人资料、密钥或收款码误提交到公开仓库。
