# Changelog

本项目所有值得记录的改动。格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，
版本号遵循 `主.次.修订`。

版本号规则（Tampermonkey 靠它判断更新，必须严格递增）：

| 位 | 什么时候动 | 例子 |
|---|---|---|
| **主版本** | 配置格式变了、答题流程重写、版本体系调整 | `2.0.0 → 3.0.0` |
| **次版本** | 新增功能：新按钮、新配置项、新的模型适配 | `2.0.0 → 2.1.0` |
| **修订号** | 修 bug、调参数、改提示词、改选择器 | `2.0.0 → 2.0.1` |

> **本分支从 `2.0.0` 起使用独立版本序列**，不再跟随上游 March-OwO 的 `1.x`。
>
> | `@version` 范围 | 含义 |
> |---|---|
> | `1.2.9` 及以下 | 上游 March-OwO 原版 |
> | `2.x` | Phiedeir 自维护分支（本仓库） |
>
> 上游停在 `1.2.9`，而本分支在其上做了大量重构（推理模型适配、诊断面板、结构化输出）。
> 继续沿用 `1.2.x` 会让人误以为只是上游的小补丁，也分不清手里的版本究竟来自哪一边。

每次发版用 `node scripts/bump.mjs <patch|minor|major> "摘要"` 自动完成，
它会同时改 `@version`、`CX_BUILD` 和本文件。

---

## [2.6.1] - 2026-12-05

- 修复获取模型后看不到/选不了：改用面板当前值请求，并新增可点选模型列表（chips）兜底 datalist
- build: `2.6.1-20261205d`

## [2.6.0] - 2026-12-05

- 配置页新增「获取模型」「测试链接」；提示词融合上游判断要点与本 fork 结构化输出
- build: `2.6.0-20261205c`

## [2.5.1] - 2026-12-05

- 补 finish_reason=length 截断检测：max_tokens 截断时重试，避免残缺答案交给填题
- build: `2.5.1-20261205b`

## [2.5.0] - 2026-12-05

- 安全加固：移除 _unsafeWindow._askStore 泄露 + safeUrl 校验 + anonymous + CJK 白名单 + rel；判断题锚定匹配修复误判 + 填空 trim
- build: `2.5.0-20261205a`

## [2.4.0] - 2026-11-03

UI 全面重写。原脚本把「运行框」和「配置」做成两个独立 `el-dialog`，由 Vue 组件的
`dialogVisible` / `dialogV` 控制，位置和层级都不受控，`dialogVisible` 初始还是 `true`
（一进页面就弹窗）。本次改为完全自绘，不再依赖原组件的渲染逻辑。

### 新增

- **单面板**：一个可拖窗口装下五个 tab —— 运行 / 日志 / 配置 / 工具 / 声明
- **可缩放**：右下角把手拖动调整宽高，尺寸与位置分别记在
  `GM_setValue("uiPanelSize")` 与 `GM_setValue("uiPanelPos")`，窗口变化时自动夹回视口
- **日志增量渲染**：只 append 新增行，不再每 400ms 全量重建 DOM（旧实现几百条时会闪烁卡顿）
- **复制入口**：日志 tab 顶部「复制全部 / 清屏」，任意日志行点击即复制该行；
  抓现场与导出日志也走同一套复制逻辑
- **Snackbar 反馈**：复制成功、剪贴板不可用等结果用 MD3 Snackbar 提示
- **MD3 视觉**：tonal 色板（主色 `#0061A4`）、16/28px 圆角、三级 elevation 阴影、
  标准缓动 `cubic-bezier(.2,0,0,1)`、filled 输入框、48×28 开关、跟随系统深色模式
- **配置直接写 GM**：表单字段在前端硬编码，保存时以 `getConfig()` 为基底覆盖后写
  `GM_setValue("config", …)`，字段增减不依赖原组件
- **FAB 单击开合面板**，状态含「失败/错误/异常」时亮红点
- **诊断不清日志**：只插分隔行，跑完自动切到日志 tab
- **清缓存二次确认**：首次点击变「再点一次确认」，2 秒内再点才执行

### 修复

- **浮窗乱跑**：Element Plus 的 `draggable` 靠累加 `el.style.transform` 实现位移，
  resize 或组件重渲染后偏移越积越远。改为 `left/top` 像素定位并把 `transform` 置 `none`
- **原弹窗默认打开**：按标题识别后对整个 `.el-overlay` 设 `display:none`，
  并用 MutationObserver 持续盯防，仅保留数据层（`askStore`、`getConfig`）
- 状态 chip 与工具条在同一行重叠

### 变更

- 移除中途引入的 Speed Dial 菜单与悬浮工具条，工具全部收进面板
- 移除对 `el-dialog` / `el-tabs` / `el-button` 等组件的样式覆盖

### 验证

- `node --check` 通过
- headless Chrome 渲染预览核对：五 tab、MD3 开关、filled 输入框、
  缩放把手、Snackbar 与 FAB 均正确

- build: `2.4.0-20261103d`

## [2.1.0] - 2026-11-02

- 新增视频后台/小窗保持播放：可见性伪装 + 事件拦截 + 媒体时钟恢复
- build: `2.1.0-20261102f`

## [2.0.0] - 2026-11-02

- 版本号体系与原项目分离：改用独立主版本号 2.x，此后不再跟随上游 1.x 序列，避免与 March-OwO 的版本混淆
- build: `2.0.0-20261102e`

## [1.2.14] - 2026-11-02

- README 增加致谢区与 Powered by DeepSeek 徽章，声明面板标注 AI 能力来源
- build: `1.2.14-20261102d`

## [1.2.13] - 2026-11-02

- 重写 README，补齐 @homepageURL/@supportURL，声明面板显示构建号
- build: `1.2.13-20261102c`

## [1.2.12] - 2026-11-02

- add @updateURL/@downloadURL for Tampermonkey auto-update
- build: `1.2.12-20261102b`

## [1.2.11] - 2026-11-02

### 新增

- **页面内诊断面板**（免 F12）：右侧悬浮「诊断 / 复制日志 / 抓现场 / 清缓存 / 日志面板」五个按钮
- **抓现场快照**：一键导出当前题目的 DOM 结构（`.TiMu` 计数、`li` 结构、`#answer<qid>` 值、`qid`、`.choice<qid>`、`answertype`、HTML 片段）
- **关闭思维链**：六种参数变体按命中率排序探测 —— `reasoning_effort:none`、`chat_template_kwargs.enable_thinking:false`、`enable_thinking:false`、`thinking:{type:disabled}`、`effort:minimal`、`effort:low`；被拒的记入 `BAD_VARIANT`，后续跳过
- **结构化输出协议**：约定模型只输出一行 `答案：B. 3月14日`，脚本同时拿到字母与选项原文，原文核对 + 字母兜底
- **视频倍速可调可关**：新增 `videoRate`（1~16）、`videoRateOn`、`videoMute` 三项配置；实时回读播放器实际生效倍速，并在巡检中持续校正
- **答题间隔可调**：配置页新增「答题间隔(秒)」「任务间隔(秒)」，支持小数（下限 0.1），保存后当章立即生效
- **日志上限提升**：20 → 300 条（`keepLog` 可配 20~2000）
- **答案本地缓存**：以「题型+题干+选项」为键，命中即返回，0 token；上限 3000 条，按时间淘汰
- **按题型分配 token 预算**：单选/判断 24、多选 48、填空 240、简答 480

### 修复

- **`pickContent` 把思维链当答案**：旧实现 `if (!s && m.reasoning_content) s = ...` 直接返回 `reasoning_content`，导致 `matchAnswer` 拿一段分析去和选项比对；现在标记为 `reasoning-only`，绝不返回
- **`content` 装的是分析文本**：部分中转站把 reasoning 塞进 `content`，新增 `CONTENT_ANALYSIS` 识别（开头 `我们/让我/首先/题目/分析/需要/思考…` 且长度 >40），抠不到答案就降级重试
- **`matchAnswer` 要求逐字相等**：改为三层匹配 —— 逐字 → 归一化（去空白/标点、全角转半角）→ 包含（唯一命中才采信）
- **字母抽取误判**：旧 `/[A-Da-d]/` 会把 `Archimedes` 的 A 当成答案；改为「显式标记 → 整段即字母 → 独立成词单字母」三级
- **推理模型参数 400**：`max_tokens` 改 `max_completion_tokens`，`temperature:0.1` 在推理模型上自动剥离
- **失败无原因**：`fillAnswer` 失败时写入 `_fillError`（区分「选项没抓到」「选项对不上」「写入页面失败」）
- **`homework()` 正常路径不 resolve**：外层 `await` 永久挂住
- **`exam()` 解析失败空指针**、**`pdf()` 无 `#panView` 时抛错打断任务点循环**
- **`clearCurrent` 在 `UE` 缺失时抛异常**
- **选项提取只认 `li .after`**：改为 `.after → .num_option → 裸 li`（并去掉 `A.` 前缀）
- **Token 显示全 0**：中转站不返回 `usage` 时按字符数估算并标注「估算」
- **`getConfig()` 缺键**：改为逐键合并默认值，旧配置不再掉回死默认值
- **`GM_setValue` 吃 Vue proxy**：改为先 `JSON.parse(JSON.stringify())`
- **字体解码性能**：从固定遍历 20902 个码位改为只算页面实际出现的字符（通常几十个），并改字符级替换

### 变更

- `@connect` 精简为 `api.deepseek.com` + `*`
- 版本标识：`CX_BUILD = "1.2.11-20261102a"`，日志首行可核对当前实际运行的构建

### 已知限制

- 页面源码里写死的 `debugger` 断点无法从 JS 层移除（devtools 需手动 Deactivate breakpoints）；由 `Function` 构造注入的断点已被过滤
- 中转站若把 `reasoning_content` 原样塞进 `content` 且截断，脚本只能尽量抽取，抽取失败时如实报错

---

## [1.2.10] - 2026-11-01

### 新增

- 推理模型参数阶梯（`max_tokens` ↔ `max_completion_tokens`、`temperature` 自动剥离）
- `/v1/responses` 端点兜底
- `__cxDiag()` 自检：列 `/v1/models` 可用模型名、逐级试探参数、报告被拒变体
- 失败原因上屏（题目下方 + 运行日志）

### 修复

- 400 被静默吞成空答案，面板只显示「暂无答案」
- `apiModel` 默认值指向不存在的模型名

---

## [1.2.9] - 基线

上游 March-OwO 的初始版本，仅支持 DeepSeek 系接口。
