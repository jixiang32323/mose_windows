# mose_windows
Mose 是一个面向 Windows 的本地优先 AI 工作台。它把对话、日程、文档、网页/轻应用创作、信息查询与审批式自动化放进同一个客户端。

- **本机优先**：对话、文档、项目、日程、资料卡保存在本机 JSON 文件中。
- **审批式执行**：打开外部网页、创建内容、执行工作流步骤前都由你确认；不绕过验证码、不自动提交注册表单、不代付。
- **模型托管**：默认使用 Qwen Token Plan（CN）的 `auto` 模型；模型列表来自账户实时可用性检测。
- **凭证隐藏**：API 凭证仅存在于 Electron 主进程，渲染界面、日志、导出数据中都不会出现。
- **兼容性**：为兼容 Windows 10 1607 / Windows Server 2016，固定使用 Electron 22.3.27（Chromium 108、Node 16.17）。
## 两个版本
- **Windows 桌面版**：`dist/Mose-Setup-1.0.0.exe`，或 `dist/Mose-1.0.0-win64.zip` 便携版。
- **Android 手机版**：`dist/Mose-Android-1.0.0.apk`，详见 [mobile/README.md](mobile/README.md)。
手机版使用原生本地代理转发模型请求，API Key 只存在于 Android 原生进程；界面为移动端单列布局与底部导航。
## 功能
| 模块 | 说明 |
| --- | --- |
| 总览 | 今日日程、最近文档/项目、能力入口与工作台状态 |
| 对话 | 流式回答、思考过程、模型切换、联网查询、复制/重新生成、对话导出 |
| 日程 | 月历、当日议程、即将到来、提醒时间、系统通知 |
| 文档 | Markdown 编辑/预览、自动保存、字数统计、AI 续写/润色/摘要/大纲、导出 |
| 创作工坊 | 一句话生成单文件 HTML 网页/轻应用、沙箱预览、代码编辑、导出 |
| 信息查询 | Bing 公开结果检索、AI 摘要、来源链接、查询历史 |
| 自动化 | 免费服务器申请等模板、AI 拆解步骤、逐步审批、资料卡复制、检索入口 |
| 设置 | 默认模型、完整模型列表、审批边界、数据导入/导出/重置、关于 |
| 托盘与启动 | 右下角常驻托盘、首次关闭询问、记住关闭选择、开机自启动 |
| Android | 对话、日程、文档、创作工坊、搜索、自动化、设置；底部导航与移动端抽屉弹窗 |
## 托盘与开机自启动
- 启动后右下角会出现 Mose 托盘图标。
- 第一次关闭主窗口时会询问“最小化到托盘 / 退出应用”，可勾选“记住我的选择，不再提醒”。
- 设置 → 通用 → 启动与托盘中可修改关闭行为、开机自启动；托盘右键菜单也提供开机自启动开关。
- 关闭到托盘后，单击托盘图标或再次启动 Mose 都会恢复窗口。
## 官网与更新检查
- 官网源码：[`mose/`](mose/README.md)，纯静态，可直接部署到 Cloudflare Pages。
- 官网支持中英双语、下载区、发布分支（main / dev / canary）和 `version.ini`。
- 桌面版每次启动会请求 version.ini 比较版本：`设置 → 关于 → 更新检查地址`。
- 默认更新地址：`https://mose-site.pages.dev/version.ini`。部署 Cloudflare 后，把你自己的 `https://你的域名/version.ini` 填进应用设置即可。
- 更新检查只提示并打开下载页，不会静默下载或替换程序；网络不可用时静默跳过。
- 本地预览：`npm run site:serve`，打开 http://127.0.0.1:4174/。
## 运行
```powershell
npm install
npm start
```
如果 Electron 二进制下载被网络或安全策略阻断，可手动下载 Electron 22.3.27 的
`electron-v22.3.27-win32-x64.zip`，解压到 `node_modules/electron/dist`，并在
`node_modules/electron/path.txt` 中写入 `electron.exe`（不要带换行），再执行 `npm start`。
使用安装包的用户不需要安装 Node.js。
## 构建安装包
```powershell
npm run dist
```
产物位于 `dist/`：
- `Mose-Setup-1.0.0.exe`：NSIS 安装程序，可选择安装目录。
- `Mose-1.0.0-win64.zip`：解压即用的便携目录（若构建产物中提供）。
如需同时生成单文件便携版，可运行 `npm run dist:all`（压缩耗时较长）。
当前构建未配置代码签名证书，Windows SmartScreen 可能提示“未知发布者”；这是本地构建的正常现象，校验文件来源后再运行即可。
## 凭证与网络
默认凭证内置在主进程 `electron/config.js`，仅用于本机运行。需要更换时可任选一种方式：
1. 设置环境变量 `MOSE_API_KEY`。
2. 在用户数据目录创建 `secrets.json`：
```json
{ "apiKey": "sk-...", "baseUrl": "https://token-plan.cn-beijing.maas.aliyuncs.com/compatible-mode/v1" }
```
用户数据目录可在 **设置 → 数据 → 打开目录** 查看。界面不会显示或允许复制凭证。
模型服务地址：`https://token-plan.cn-beijing.maas.aliyuncs.com/compatible-mode/v1`
## 自动化边界
“免费服务器申请”工作流会：
1. 明确需求与预算；
2. 检索官方免费额度；
3. 核对条款、限制与到期规则；
4. 由你打开官方入口并亲自完成注册、验证码与实名认证；
5. 记录账号与到期时间，并建议创建提醒。
Mose 不会：
- 自动提交注册表单、验证码或实名认证；
- 保存密码、银行卡或验证码；
- 绕过网站风控、批量注册或代替你同意服务条款；
- 在未获批准时打开外部页面。
## 数据文件
- 数据：Electron `userData/mose-data.json`，自动生成 `mose-data.backup.json`。
- 备份：设置 → 数据 → 导出 JSON（不包含 API 凭证）。
- 恢复：设置 → 数据 → 导入 JSON（覆盖前会确认）。
## 目录
```text
electron/         主进程、预加载、API/搜索、模型目录、存储
renderer/         原生 HTML/CSS/JS 界面
renderer/js/views 各功能页
assets/           应用图标（PNG / ICO）
smoke/            自动冒烟测试截图与报告（开发用，不打包）
```
## 已知限制
- 生成项目为单文件 HTML，复杂多文件工程需要后续扩展。
- 信息查询依赖 Bing 公开结果；网络不可达时会提示失败，不影响其他模块。
- 外部页面的账号注册、实名认证与支付必须由用户本人完成。
- 当前安装包面向 Windows x64。
## 质量检查
- 全部 JS 执行 `node --check` 语法检查。
- Electron 端到端冒烟：8 个页面截图、真实流式对话、文档创建、日程创建、创作工坊预览、自动化工作流、模型列表 23 项与默认 `auto`。
- Android APK：`aapt` / `apksigner` 校验，移动界面在 Edge 移动视口通过 8 页回归（`mobile/smoke/`）。
- 结果见 `smoke/report.json`、`mobile/smoke/report.json` 与截图（运行 `npm run smoke` / `npm run mobile:test` 重新生成）。
### 便携版窗口在后台
便携版由 NSIS 自解压器启动时，Windows 可能不授予子进程前台激活权，窗口虽然创建但会排在其他窗口后面。新版会在启动时短暂置顶并强制聚焦。
另外，安装版和便携版共用 `%APPDATA%\Mose` 单实例锁：如果安装版已经在运行（包括缩到托盘），便携版会直接退出。请先在托盘菜单退出安装版，再测试便携版。
## 双击后没有窗口 / 托盘出现后消失
旧版在 Windows 10 1607、Server 2016 或受限显卡驱动环境中，Chromium 沙箱渲染器可能启动失败（exit code 18），表现为任务管理器短暂出现 Mose、托盘出现后进程消失。新版已默认启用软件渲染并关闭 Chromium 沙箱（界面只加载本地资源，仍保留 contextIsolation 和 nodeIntegration=false）。
若仍异常，查看启动日志：%APPDATA%\Mose\startup.log，其中会记录窗口创建、页面加载、渲染进程退出和异常堆栈。
## 安装时报 “Error writing temporary file”
这是 NSIS 在解压安装负载时对系统临时目录写入失败，不是安装包损坏。可按顺序处理：
1. 关闭错误框，并结束所有残留的 `Mose-Setup-1.0.0.exe` 进程，避免多个安装实例同时运行。
2. 在资源管理器地址栏输入 `%TEMP%`，确认目录存在且能新建文件；可清空临时文件后再试。
3. 把安装包复制到桌面或本地磁盘再双击，右键选择“以管理员身份运行”。
4. 检查杀毒软件是否拦截了未签名安装程序的临时解压，必要时添加信任。
5. 仍失败时直接解压 `Mose-1.0.0-win64.zip`，运行 `Mose.exe`；便携版不需要写安装临时目录。
本机已验证同一安装包可正常进入安装向导，并通过 `/S` 静默安装到自定义目录。
