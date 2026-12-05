# Jianfeng Chen — Academic Homepage (`Colin-chan1366.github.io`)

## 1. 本地预览
直接在 Finder 中双击 `index.html`，用浏览器打开即可查看实时效果。

## 2. 上线前替换素材（可选，几分钟完成）
1. **头像**：把你的个人照片放到 `images/avatar.jpg`，然后在 `index.html` 把 `images/avatar.svg` 改成 `images/avatar.jpg`。
2. **论文 Teaser 图**：把三篇论文的框架图/效果图分别放到 `images/qcv.png`、`images/ifr.png`、`images/georouter.png`，并在 `index.html` 中替换对应的 `.svg`。
3. **简历 PDF**：把从 Overleaf 导出的 PDF 放进 `files/Jianfeng_Chen_CV.pdf`，页面上的 `CV` 按钮就能直接点开下载。
4. **Google Scholar / arXiv**：拿到链接后在 `index.html` 取消注释对应行即可。

## 3. 一键部署到 GitHub Pages
1. 登录 GitHub，点击右上角 **`+` → `New repository`**：
   - Repository name 填写：**`Colin-chan1366.github.io`**
   - 权限选 **Public**（不要勾选 Initialize with README）
   - 点击 **Create repository**
2. 在终端运行以下命令推送本地文件：
   ```bash
   cd /Users/colinchan/.gemini/antigravity/scratch/Colin-chan1366.github.io
   git init -b main
   git add .
   git commit -m "Initial academic homepage"
   git remote add origin https://github.com/Colin-chan1366/Colin-chan1366.github.io.git
   git push -u origin main
   ```
3. 打开仓库的 **`Settings` → `Pages`**，确认 Source 为 `Deploy from a branch`（`main` / `/ (root)`）。
4. 等待 1–2 分钟，访问 **`https://colin-chan1366.github.io/`** 即可看到你的个人学术主页！
