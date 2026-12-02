# 蓝鹏辉 · 个人简历主页

> 前端开发工程师（AI 应用方向）的在线简历，纯静态单页，托管于 GitHub Pages。

**在线地址：** <https://lanphsir.github.io/>

## 关于本站

`index.html` 是一份不依赖任何框架、构建工具和后端服务的单文件简历页面：HTML、CSS 与原生 JavaScript 全部内联，图片以相对路径引用 `snapshots/` 下的本地静态资源，克隆后即可直接打开。

主要内容：

- 个人简介、项目经验、工作经历、专业技能与教育背景
- 22 张项目界面快照（评分平台脱敏复刻版 / QuickLauncher / blog-vue / 虚拟影像平台历史存档），点击可灯箱放大，支持 `←` `→` 切换、`Esc` 关闭
- 培训课实操教学佐证材料
- 响应式布局与 `@media print` 打印样式（浏览器「打印为 PDF」即可导出纸版简历）

> 所有快照均来自公开的开源仓库或 Internet Archive 存档。原公司线上系统已下线，评分平台展示的是[脱敏复刻版](https://github.com/LanphSir/pingfen-rebuild)基于内置示例库的真实渲染，不含任何真实业务数据；存档图仅作项目历史存在性佐证。全部材料仅用于求职演示。

## 目录结构

```
.
├── index.html          # 简历单页：结构 + 样式 + 灯箱脚本，站点唯一入口
├── snapshots/          # 本地图片资源，按项目分目录
│   ├── pingfen/        # 评分平台脱敏复刻版      8 张
│   ├── quicklauncher/  # QuickLauncher 精选       7 张
│   ├── blog-vue/       # blog-vue                 6 张
│   ├── archive/        # 虚拟影像平台首页存档     1 张
│   └── evidence/       # 培训课佐证材料           1 张
├── .nojekyll           # 让 GitHub Pages 跳过 Jekyll，按纯静态发布
├── .gitignore
└── README.md
```

## 本地预览

页面全部使用相对路径，直接双击 `index.html` 也能查看。若想模拟线上环境（推荐），在仓库根目录启动一个静态服务器：

```bash
# Python 3
python -m http.server 8000

# 或 Node.js
npx serve .
```

然后访问 <http://localhost:8000/>。

## 部署（GitHub Pages 用户页）

本仓库名为 `LanphSir.github.io`，属于 **User Pages** 仓库。GitHub 会自动把**默认分支 `main` 根目录**发布到 `https://lanphsir.github.io/`，因此：

1. `index.html` 必须留在仓库根目录，不要移入 `docs/` 或 `dist/`。
2. 根目录的 `.nojekyll` 使 Pages 跳过 Jekyll 构建，直接按静态文件发布（也可避免将来新增下划线开头目录时被忽略）。
3. 推送后到仓库 **Settings → Pages** 确认 Source 为 `Deploy from a branch` → `main` → `/ (root)`；新建仓库通常已自动配置好。
4. 首次发布约需 1–2 分钟；此后每次 push 到 `main` 自动更新，**无需 CI 工作流、无需构建命令**。

```bash
git remote add origin git@github.com:LanphSir/LanphSir.github.io.git
git add .
git commit -m "feat: 初始化个人简历主页"
git push -u origin main
```

如需绑定自定义域名，在根目录添加内容为域名本身的 `CNAME` 文件，并在 DNS 侧配置对应解析记录。

## 内容维护

| 想改什么 | 改哪里 |
| --- | --- |
| 姓名、联系方式、一句话简介 | `index.html` 的 `<header>` 与 `#intro` |
| 项目描述、数据、外链 | `#projects` 下对应的 `.card` |
| 工作经历 / 技能 / 教育背景 | `#experience` / `#skills` / `#education` |
| 图片 | 替换 `snapshots/<项目>/` 下的同名文件，或同步修改 `index.html` 中的 `src` |

几点注意：

- GitHub Pages 构建环境为 Linux，**文件名大小写敏感**，`src` 必须与实际文件完全一致。
- 增删快照时，同步更新 `data-cap`（灯箱标题）、`alt` 文本以及分组标题里的「N 张」计数。
- `<title>` 与 `<meta name="description">` 决定搜索结果与分享摘要，内容改动时记得同步。
- 无外部 CDN、无字体/脚本依赖，离线或内网环境同样可完整展示。

## 隐私与版权

- `index.html` 中含手机号与邮箱：仓库公开后任何人可见，且可能被搜索引擎收录。发布前请确认是否接受，必要时改为「邮件联系」等弱暴露形式。
- 界面快照、历史存档与培训现场图片仅用于说明项目经历，权利归各自原权利人所有；本站文字内容与排版为作者所有，未经许可请勿转载。
- 简历中涉及原公司的项目均已脱敏，不含真实运行数据。

## 相关仓库

- [pingfen-rebuild](https://github.com/LanphSir/pingfen-rebuild) — 评分平台脱敏复刻版（Vue3 + FastAPI，可本地一键运行）
- [QuickLauncher](https://github.com/LanphSir/QuickLauncher) — 插件化桌面快捷启动器（Electron + Vue3）
- [blog-vue](https://github.com/LanphSir/blog-vue) — 全栈博客（Vue3 + FastAPI）

---

© 2026 蓝鹏辉 · Hosted on [GitHub Pages](https://pages.github.com/)
