# 计算实践实验室 | C++ 四个真实世界项目

面向大一学生的计算思维与 C++ 程序设计综合实践在线学习网站。

四个项目：猫语分析、最短路径规划、数字图像分析、手写数字识别。
网站由 HTML、CSS、JavaScript 构成，无需安装 Node.js 或构建工具。核心交互在浏览器运行，不依赖 ChatGPT Sites 后端。

## 本地预览

在该目录运行：

```bash
python -m http.server 8000
```

浏览器访问 http://localhost:8000/ 。建议使用本地 HTTP 服务，而不是直接双击 HTML，以保证图像样例的 fetch 请求正常。

## GitHub Pages 发布

1. 新建 GitHub 仓库，例如 cpp-real-world-lab。
2. 将解压后的全部文件及 assets 目录上传至仓库 main 分支的根目录（index.html 应直接位于根目录）。
3. Settings → Pages → Build and deployment → Source: Deploy from a branch。
4. 选择 main、/(root)，点击 Save。
5. 等 GitHub 完成部署，使用 Pages 界面显示的网址。
6. 发布 GitHub Pages 通常会让网页可被公众访问，请先确认课件、数据样本及素材允许对外公开。即使源仓库为私有，Pages 网站也可能公开。免费账户通常需要公开仓库才能使用 Pages。

## 文件
- index.html：课程内容、四个项目、作业验收与资源
- style.css：响应式布局
- app.js：声音、路径、图像及 KNN 交互实验
- assets/：数据、音频、图片、地图、报告模板等资源
- .nojekyll：使用静态页面而不依赖 Jekyll

## 数据来源与使用

在网站“数据与资源”章节提供详细署名及链接。
- CatMeows 录音样本来自教师提供的采样数据；原数据集 https://zenodo.org/records/4008297 ，按发布说明用于科研和非商业教学，并保留署名。公开发布之前应核对原始数据的再分发授权。
- 手写数字演示数据是 UCI Optical Recognition of Handwritten Digits 的子集，来源见网站说明，仅作教学演示。
- 建筑原照片 danielbuechele，CC BY 2.0，已缩放及灰度化，原始作品 https://www.flickr.com/photos/danielbuechele/6061409035/ ；许可 https://creativecommons.org/licenses/by/2.0/ 。
- 合成样例和示意地图用于程序验证，不代表实际测量结果。

源网站内容保持原样；新增本 README 和 .nojekyll 仅为迁移发布方便。请勿删除 assets 目录。
