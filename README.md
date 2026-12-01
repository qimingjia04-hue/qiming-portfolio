# Qiming's Journal｜星露谷像素风个人简历作品集

纯静态网页，不需要安装 npm 或构建工具。可直接用 VS Code 修改，并可部署到 GitHub Pages。

## 网页内容

目前共 8 张手帐跨页：

1. 能力属性：内容策划、项目执行、视觉制作、数据分析、协作沟通、学习成长。
2. 蓝色光标 AE 实习：客户项目、营销素材、小红书交付与行业研究。
3. 青岛港与方舟智慧港航实习：专题策划、官方账号运营、数据复盘与内容资产体系。
4. 联合利华市场调研与毕业服装艺术秀。
5. ICFTBA_BH 2026 会议论文投稿：真实英文题目、摘要、关键词和研究方法，可下载英文稿。
6. 香港岭南大学、天津工业大学教育背景与技能。
7. 个人介绍、真实联系方式与完整简历 PDF 下载。
8. 互动创作日志：设计过程、作品说明与 200 字总结；点击站点可让角色行走，点击角色可切换像素心情。

论文依据投稿确认书写为“会议论文投稿”，未标记为已录用或已发表。

## 文件结构

- `index.html`：网页全部结构、样式、翻页交互与声音系统。
- `assets/`：网页引用的封面、手帐内页、人物与心情精灵图，以及 `resume.pdf`、`paper.docx` 下载文件。
- `.nojekyll`：让 GitHub Pages 原样发布静态文件。
- `封面.png`、`手账.png`、`人物图.png`：原始图片素材，网页不直接引用，保留备用。
- 根目录中的简历与论文原文件：原始附件，保留备用；网页使用 `assets/` 中的副本。

## 在 VS Code 中预览

1. 打开 VS Code，选择“文件 → 打开文件夹”，选择本文件夹。
2. 打开 `index.html`，右键选择“在默认浏览器中打开”；也可以安装 **Live Server** 扩展后点击 **Go Live**。
3. 点击“打开我的手帐”进入网页，同时启动原创 8-bit BGM。
4. 支持按钮翻页、键盘左右方向键、手机左右滑动；属性栏支持鼠标悬停、键盘聚焦和点击展开。
5. 最后一页点击“设计过程 / 作品说明 / 200 字总结”可让角色沿路线行走；点击“从设计过程走一走”可自动播放路线，点击角色会切换心情并播放音效。
6. 顶部的 `BGM` 与 `SFX` 按钮可分别开关背景音乐和点击音效。受浏览器规则影响，声音只会在用户点击或按键后启动。

BGM 与音效由 Web Audio API 即时合成，无需音频文件或外部音频服务。

## 修改内容

直接用 VS Code 编辑 `index.html`：

- 第一页六组 `data-name`、`data-level`、`data-desc`：属性名称、数值与说明。
- 各 `<article class="spread">`：对应一张手帐跨页，可修改经历与文字。
- `assets/resume.pdf`：替换此文件可更新网页下载的简历。
- `assets/paper.docx`：替换此文件可更新网页下载的论文。

## 部署到 GitHub Pages（网页操作）

1. 登录 GitHub，新建一个公开仓库，例如 `qiming-portfolio`。
2. 将 `index.html`、`.nojekyll` 和整个 `assets` 文件夹上传到仓库根目录；README 也可一并上传。
3. 打开仓库的 **Settings → Pages**。
4. 在 **Build and deployment** 中，**Source** 选择 **Deploy from a branch**。
5. **Branch** 选择 `main`，目录选择 `/(root)`，点击 **Save**。
6. 等待几分钟后，访问 `https://你的GitHub用户名.github.io/qiming-portfolio/`，检查翻页、声音和下载功能后，把链接提交给老师。

如果仓库名恰好是 `你的GitHub用户名.github.io`，访问地址则为 `https://你的GitHub用户名.github.io/`。

## 使用命令行推送（可选）

在本文件夹打开终端，将仓库地址替换为你自己的地址：

```bash
git init
git add index.html assets .nojekyll README.md
git commit -m "Add interactive pixel journal and creative process"
git branch -M main
git remote add origin https://github.com/你的GitHub用户名/qiming-portfolio.git
git push -u origin main
```

然后按上面的步骤在仓库设置中开启 GitHub Pages。
