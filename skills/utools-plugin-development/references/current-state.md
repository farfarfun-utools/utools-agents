# 当前仓库盘点（2026-12-27）

以下是创建/更新 skill 时的状态，不是永久规范。开始任务时重新读取对应仓库。

| 插件 | 实现 | 窗口高度 | Release workflow | 截图 workflow | packages 页面 |
| --- | --- | ---: | :---: | :---: | :---: |
| FunCalc | Vue/Vite | 620 | 有 | 无，CI 有 Playwright 截图 | 有 |
| FunCalendar | Vue/Vite | 620 | 有 | 有 | 有 |
| FunChat | Vue/Vite | 660 | 有 | 有 | 有 |
| FunColor | Vue/Vite | 720 | 有 | 有 | 有 |
| FunData | Vue/Vite | 720 | 有 | 有 | 有 |
| FunDoc | Vue/Vite | 600 | 有 | 有 | 有 |
| FunImage | Vite/原生 JS | 720 | 有 | 有 | 有 |
| FunJSON | Vue/Vite | 720 | 有 | 有 | 有 |
| FunLink | Vue/Vite | 558 | 有 | 有 | 有 |
| FunMeme | Vue/Vite | 720 | 有 | 有 | 有 |
| FunOTP | Vue/Vite | 558 | 有 | 有 | 有 |
| FunQR | Vue/Vite | 720 | 有 | 有 | 有 |
| FunSecret | Vue/Vite | 580 | 有 | 有 | 有 |
| FunTime | Vue/Vite | 720 | 有 | 有 | 有 |
| FunVideo | Vite/原生 JS | 720 | 有 | 有 | 有 |

15 个插件的清单入口均为 `dist/index.html`，主图标均为 256×256 PNG。所有插件都有正式 UPXS 和 SHA256SUMS，已在组织索引、profile 和 `farfarfun/packages` 配置中登记。页面上线状态以包站工作流为准。

`utools-dev` 通过 `repos.json` 和 `scripts/ws.mjs` 管理这些插件及 4 个配套仓库。移动端 `utools-mobile` 复用 FunOTP 和 FunLink 的纯业务模块。截图工具 `utools-shots` 维护 FunChat、FunDoc、FunLink 和 FunOTP 的截图脚本。`utools-plugins` 维护索引，`utools-agents` 以 `.agents/` 挂载在工作区内。
