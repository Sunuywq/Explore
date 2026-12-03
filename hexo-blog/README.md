# 桑梓焱的博客 · Hexo 版

使用 Hexo 将 Markdown 生成静态 HTML。首篇文章在 `source/_posts/hello-world.md`。宽屏首页左侧简介、右侧文章；移动端单列；文章正文保持窄栏。原站的 `docs/` 不受影响。

## 本地编辑（Windows Git Bash 或 Debian）

使用 Node.js 22。从 Explore 仓库根目录运行：

```bash
cd hexo-blog
npm ci
npm run dev
```

打开 http://localhost:4000/。按 Ctrl+C 停止预览。添加新文章可运行 `npx hexo new "文章标题"`，在 `source/_posts/` 编辑 Markdown。运行 `npm run build` 生成 `public/`。

## 按教程部署到 Netlify

创建站点时选择 **Import an existing project → GitHub → Sunuywq/Explore**。选择包含此版本的分支；如果只想预览，不必改 GitHub Pages 的发布来源。仓库根目录 `netlify.toml` 已指定 base = `hexo-blog`、build = `npm run build`、publish = `public`（相对于 base）。

先用 Netlify 给的 `.netlify.app` 地址验证首页、文章和归档。不需要先买域名。若以后要绑自有域名，再配置 DNS；如同时使用 Cloudflare 代理，应按 Netlify 的 HTTPS 说明先完成证书签发，免费代理也不保证大陆访问。当前未配置收款、追踪代码或自定义域名。

## 以后若决定继续使用 GitHub Pages

`npm run build:pages` 会按现有的 `/Explore/` 路径生成 `public/`。只有在确认要替换现有站点、已保留回退版本之后，再将生成物发布到 Pages。保留 `.nojekyll`。不要将 Netlify 根路径版直接用于 `/Explore/`。
