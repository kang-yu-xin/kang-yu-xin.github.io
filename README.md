# Yuxin Kang 个人学术网站

纯 HTML + CSS，五个页面，不需要任何构建工具。

```
index.html          Home
cv.html             CV（直接显示 PDF，带下载按钮）
research.html       Research
teaching.html       Teaching
resources.html      Resources（会议截止日期、数据、方法）
assets/style.css    所有页面共用的样式
images/profile.jpg  个人照片（4:5）
images/sky.jpg      页面顶部的天空背景
files/Yuxin_Kang_CV.pdf  CV 文件
```

## 发布到 GitHub Pages

1. 在 GitHub 新建一个公开仓库，名字写成 `你的用户名.github.io`。
2. 把这个文件夹里的全部文件上传到仓库根目录（网页上 Add file → Upload files 即可）。
3. 打开仓库 Settings → Pages，Source 选 Deploy from a branch，分支选 `main`，目录选 `/ (root)`，保存。
4. 一两分钟后访问 `https://你的用户名.github.io`。

## 日常修改

- 换照片：用同名文件替换 `images/profile.jpg`，竖版 4:5 效果最好。
- 换背景：用同名文件替换 `images/sky.jpg`，横版、天空在上方的照片最合适。
- 换 CV：用同名文件替换 `files/Yuxin_Kang_CV.pdf`。
- 更新会议：在 `resources.html` 的表格里改对应的 `<tr>` 行，并改表格上方的 “Status as of” 日期。
- 加论文：在 `research.html` 里复制一个 `<article class="paper">…</article>` 块，改标题、作者、期刊和链接。
