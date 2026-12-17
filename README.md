# IRIDIS 官网（内容对应 App v3.7.1，中英双语）

线上地址：https://wwrj3321.github.io/iridis-site/
仓库：WWRJ3321/iridis-site（GitHub Pages，main 分支根目录，带 .nojekyll）

## 结构
- index.html：整站。纯 HTML、CSS 和原生 JS，没有框架和构建步骤，字体用系统字体。直接改这个文件，推送到 main 就会上线。
- assets/：
  - mark.svg 是 logo 图形（3.5 新标志，12-10 RJ 定稿：#5B6FF5→#1FA8E8），不要随意改。
  - app-icon.svg / app-icon.png / favicon.svg 是应用图标。
  - wordmark-light.svg / wordmark-dark.svg 是字标，跟随深浅色切换。
  - iridis-bgm.mp3 是背景音乐，默认不播放。
  - giscus-light.css / giscus-dark.css 是留言板主题。
- giscus-theme/make.py：用来生成上面两个留言板主题。基础样式来自 giscus 官方 light/dark 主题，后面追加站点自己的样式。

## 已接的功能
- 下载按钮（带 data-apk 的链接）：HTML 里默认直链 v3.7.1 的 APK。页面先读本站 latest.json（Actions 每 30 分钟从 GitHub 最新 Release 更新），读不到再直接问 GitHub API，拿到最新 .apk 就自动替换。「认准官方」那个链接仍指向 Releases 页。
- 版本号、日期、APK 大小、Star 数：同上，先 latest.json 后 GitHub API，读不到就不显示。
- 中英双语（同一页面）：可翻译的元素带 data-i18n（纯文字）/ data-i18n-html（带图标等标签）/ data-i18n-attr（aria-label、title、alt），字典在页面底部第一个脚本的 I18N.zh / I18N.en，脚本里的提示语在 I18N_JS。首次按 navigator.language（zh* 中文，其余英文），顶栏「中 / EN」切换后记到 localStorage（iridis-lang），不刷新；<html lang>、title、description、og/twitter 文案一起切。**改中文文案时要同步改 I18N.zh 和 I18N.en 里对应的键**，否则切一次语言会变回旧字。
- 留言板语言跟随页面（giscus data-lang zh-CN / en），讨论帖不变。
- 留言板（#guestbook）：用 giscus，留言存在 WWRJ3321/IRIDIS 的 Discussions 里。
  - 参数：repo-id R_kgDOVPnrxA，分类 Announcements（DIC_kwDOVPnrxM4DM3IO），mapping specific，term「留言板」（对应 discussion #24），表情回应关闭。
  - 主题按系统深浅色加载 assets/giscus-*.css。主题地址要写绝对 URL，后面带 ?v=N，现在是 v=4。每次改 CSS 都要把 N 加一，不然会读到旧缓存。
  - 加载超过 12 秒会改成显示「去讨论区」链接。
- 页内跳转（导航和菜单）：只滚动，不往地址栏写 #hash。打开带 #xxx 的链接时，跳到对应位置后会自动清掉 hash。
- 其他：中 / EN 切换、手机端菜单、功能标签（智能体 / 悬浮窗 / 生图）、首屏扇形轮播、上手三步轮播、7 条 FAQ 折叠、复制群号、背景音乐开关、深色模式（跟随系统）。

## 作者定下的规则（改的时候请遵守）
- 文案不能夸大。智能体搜索、远程 MCP、局域网 API 都要联网，不能写「全部本地」或「数据只在手机上」。推理引擎和模型要分开说。
- 标点尽量少。标题和短句结尾不加「。」，换行前不留「，」。
- 留言板要保持简洁：不显示 giscus 署名、排序切换、点赞、表情、回复数；链接不加下划线；输入框获得焦点时不高亮。
- 不要加回这些：舞台遮罩、手机上的毛玻璃、吸顶的玻璃标签栏、面板提示条、轮播入场动画、视差效果、导航栏里的下载按钮。
- 主要看手机效果：大约 360px 宽的安卓 Chrome，深色和浅色都要看，不能出现横向溢出。

## 背景音乐
`assets/iridis-bgm.mp3`：为 IRIDIS 原创的钢琴独奏配乐（旋律、和声均为原创）。A♭ 大调，84 BPM，68.6 秒，无缝循环。默认不播放，点导航栏的音律按钮开始。

钢琴音色：Salamander Grand Piano（Yamaha C5），作者 Alexander Holm，SF2 版由 FreePats 整理，授权 CC BY 3.0（https://creativecommons.org/licenses/by/3.0/）。本曲为用该音色演奏渲染的作品。乐谱脚本：music/score_piano.py。
