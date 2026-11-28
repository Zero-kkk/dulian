# 读练 · 部署说明

这是一个纯静态网站，只有一个 `index.html`，不需要服务器、数据库或构建步骤。托管到 GitHub Pages 后，别人打开网址就能用。

## 上线前需要知道

- 每个访问者需要自己准备一把模型 API Key（DeepSeek、OpenAI、Anthropic 或兼容接口），在页面右上角「接口设置」里填写。
- Key 只存在访问者当前页面的内存里，不写入代码，刷新就清空。不要把自己的 Key 写进文件或截图发出去。
- 网站需要联网：模型调用、Google 字体、PDF/EPUB 解析库都走网络。
- 浏览器直连要求接口允许跨域。如果对方的接口不允许，页面会提示连接失败，需要换一个允许跨域的兼容地址。
- 书稿在浏览器本地解析，只有出题需要的章节文字会发给访问者自己配置的模型接口。

## 用 GitHub Pages 上线（免费，有 HTTPS）

1. 登录 [github.com](https://github.com)，右上角加号 → **New repository**。
2. 仓库名填 `dulian`（或你喜欢的英文名），可见性选 **Public**，不要勾选初始化 README，点 **Create repository**。
3. 进入空仓库，点 **Add file → Upload files**，把本文件夹里的 `index.html` 和 `README.md` 拖进去，点 **Commit changes**。
4. 打开仓库的 **Settings → Pages**。
5. 在 **Build and deployment** 里，**Source** 选 **Deploy from a branch**；**Branch** 选 `main`，目录选 `/ (root)`，点 **Save**。
6. 等 1 到 2 分钟，刷新 Settings → Pages，顶部会出现网址，形如：
   `https://你的GitHub用户名.github.io/dulian/`
7. 打开这个网址，点右上角「接口未设置」，填自己的 Key，先用「先看看题目长什么样」或一章书试一下。

以后更新：在仓库里点 `index.html` → 铅笔图标编辑，或用 **Add file → Upload files** 覆盖上传，提交后 Pages 会自动重新部署。

## 常见问题

- **打开是 404**：等 2 到 3 分钟；确认 `index.html` 在仓库根目录，不是套在子文件夹里；确认 Pages 的 Branch 是 `main`、目录是 `/ (root)`。
- **页面能开但提示连接失败**：先确认 Key、模型名和接口地址；再确认该接口允许浏览器直连（CORS）。不允许的话，换一个允许跨域的兼容地址。
- **PDF 上传后说没有文字**：这是扫描版 PDF，需要先做 OCR，或者换 EPUB、TXT。
- **字体或解析功能没加载**：检查网络，刷新页面。TXT 不依赖解析库。
- **刷新后书和 Key 都没了**：当前版本不做本地存档，这是预期行为。

## 换成更好看的域名（可选）

如果不想用 `github.io` 的地址，可以注册一个域名，在 GitHub Pages 的 **Custom domain** 里填写，并按 GitHub 的提示配置 DNS。也可以在 Netlify 里连接这个 GitHub 仓库，之后每次提交自动部署，还能自定义一个 `xxx.netlify.app` 的站点名。

## 提醒

仓库是公开的，页面代码谁都能看。代码里没有密钥，这是正常的；任何让你在陌生页面里输入 API Key 的版本都要谨慎。
