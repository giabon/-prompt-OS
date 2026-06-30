# 品类内容增长 Prompt OS - GitHub Pages 静态版

这是一个可以直接上传到 GitHub Pages 的静态文件包。

## 上传方式

1. 在 GitHub 新建一个仓库，例如 `category-content-growth-prompt-os`。
2. 把本文件夹里的全部文件上传到仓库根目录：
   - `index.html`
   - `.nojekyll`
   - `README.md`
3. 进入仓库 `Settings` -> `Pages`。
4. `Build and deployment` 选择：
   - Source: `Deploy from a branch`
   - Branch: `main`
   - Folder: `/root`
5. 保存后等待 1-3 分钟。
6. GitHub 会生成一个访问地址，格式通常是：

```text
https://你的GitHub用户名.github.io/仓库名/
```

## 说明

- 这个版本不需要 Node.js，不需要服务器，打开网页即可使用。
- 生成逻辑在浏览器本地运行，适合 GitHub Pages、Netlify、Vercel 静态部署。
- 如果后续要接真实大模型 API，建议改为后端部署，避免 API Key 暴露在前端。

