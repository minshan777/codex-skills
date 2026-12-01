---
name: qa-automation-script-writer
description: 当用户说“帮我写自动化测试脚本”时，把用户发来的功能用例按本地 QA-Automation（ori-openart/qa-automation）的编写规则转成 Playwright TypeScript 脚本，写入本地项目并做类型检查；用户说“执行脚本”时按本技能的执行规则在正式环境（谷歌账号）或测试环境（3 个测试账号）运行。不提交 git。
---

# 功能用例 → QA-Automation 自动化脚本

## 触发与输入
- 触发语：“帮我写自动化测试脚本”（或同义说法）。
- 输入：用户在本次对话里发的功能用例（文字、表格、Excel 或截图）。用例没有发出来时，先请用户发用例，不要凭空编写。

## 项目位置
- 项目根：`/Users/chengminshan/Desktop/OpenArt/QA-Automation/qa-automation`（git 稀疏克隆，依赖、Chromium、`.env`、登录态已就绪）。只在这里写，Desktop 下其他旧副本不要用。
- 动手前先读项目里的 `README.md`、`docs/review-checklist.md`、`docs/workflow-for-qa.md`、`playwright.config.ts`，以及目标目录下的现有 spec 和 `pages/` 页面对象，复用已有页面对象和工具函数（`utils/`、`tests/*/_shared/`）。项目文档与规范冲突时以项目当前代码为准，并告诉用户。

## 编写规则
完整规则见 [references/writing-rules.md](references/writing-rules.md)，必须逐条遵守。要点：
1. **放对目录和 project**：导航/冒烟放 `tests/url-navigation/suite/`；消耗积分或付费的用例必须放进需要显式开启的 project（generation/ga/billing/assets），新 project 要登记到 `playwright.config.ts`。
2. **命名标签**：文件 `xxx-yyy.spec.ts`；沿用所在目录的标签写法（`@smoke` 等）；标题、注释、断言说明用英文，读起来像业务描述；一条用例只走一条业务路径。
3. **页面对象**：新页面放 `pages/xxx.page.ts`，继承 `BasePage`，`path` 不以 `/` 开头且非空；只暴露命名定位器和业务动作，测试代码里不出现原始选择器。
4. **定位器**：优先 `getByRole`/`getByTestId`/`getByLabel`/`getByText`；禁止自动生成类名和按位置定位。
5. **等待**：不用 `waitForTimeout` 固定等待；点击后状态变化用 `expect(async () => {...}).toPass()` 重试（每次先做一次可见断言、再查状态决定是否点击，内短外长超时；见下文“实测踩过的坑”第 1 条）；导航 `goto("home", { waitUntil: "commit" })`，不用 `networkidle`。
6. **断言**：每个 `expect` 写第二个参数说明检查什么；独立检查点用 `expect.soft`；请求体用 `toMatchObject`；断言必须能真正抓到问题。
7. **登录态**：已登录导航用例复用 `URL_NAV_STATE_PATH`，扩展 `page` fixture 自动关闭 WhatsNew 弹窗；账号和地址从 `qaConfig`/`.env` 读取，不写死。
8. **积分**：用最便宜模型、每次 1 张；扣费按 historyId 核对积分流水，不用余额差；只验证提交内容时拦截创作接口。
9. spec 顶部写注释块：覆盖的流程、账号/登录态、不覆盖的内容。

## 用例到脚本的映射
- 每条功能用例对应一个 `test`（或数据驱动循环中的一项），标题里带上原用例编号/标题的英文描述，便于回溯。
- 用例中的前置条件 → 登录态 / setup project；步骤 → 页面对象动作；预期结果 → 带说明的 expect。
- 无法自动化或依据不足的用例（需要人工判断视觉效果、需要真实付费、会发真实审批或 Slack 通知等）不硬写，列出原因；会发真实通知的操作必须先问用户。
- 页面定位信息不确定时，可以用已登录浏览器或前端源码核实，但不要为此执行测试脚本。

## 实测踩过的坑（写脚本时就避开）
1. **任何“读取页面状态”之前都要先有一个动作或自动等待的断言**（不只是重试块，也包括页面对象里的普通读取函数，如 `runMode()`）。What's New 等弹窗可能在任意一步之后才弹出，模态弹窗会把整页从无障碍树里藏起来；`addLocatorHandler` 的自动关闭只在点击、填写等动作和 `expect` 断言前触发，`getAttribute`/`isVisible`/`innerText`/`count`/`boundingBox` 这类读取不会触发，会一直超时。写法：
   - 读状态前先 `await expect(目标).toBeVisible(...)`（重试块里用 2 秒短超时），再读、再决定是否点击；
   - 控件点击幂等时（如已选中的分段按钮再点无变化），直接“点击 + 断言结果”，不要先读属性；
   - 写完或修这类问题时，全项目搜一遍新代码里的 `getAttribute(`、`isVisible(`、`innerText(`、`count(`、`boundingBox(`，逐个确认前面有断言或动作，不要只修报错的那一处。
2. **弹窗/组件的定位要对照真实渲染结构，不要照“看起来相关”的组件推断**。前端常通过 Provider/动态加载换成另一个组件（例：“Attach from Assets” 弹窗里的素材不是 `asset-card.tsx` 的 `role=group` 卡片，而是“素材名按钮 + Preview <素材名> 按钮”）。写之前优先拿到实际的无障碍树：已登录浏览器快照，或已有失败的 `test-results/*/error-context.md`；只能从源码推断的定位，在页面对象注释和交付说明里标出“未实测”。
3. **名称会重复的列表项**（素材名、会话名 “Untitled”）不要按名字定位，用 href 里的 id，或配对的稳定元素（如它的 Preview 按钮）去找。
4. **选中/完成状态用页面上能看到的信号断言**（如 “Selected 1 / 20” 计数、附件 chip 的 Remove 按钮），不要依赖猜测的 `data-*` 属性。
5. **用例里的细节预期先对照代码核实，再写硬断言**。尤其是 URL 参数、文案、按钮名这类容易和实现对不上的细节（例：用例要求会话地址带 `projectId`，但 `with-project-params.ts` 只会延续当前地址已有的参数，首页本来不带，所以从首页进入的会话地址也不带）。写法：
   - 等待/定位只依赖一定会出现的核心信号（如聊天 id + workSessionId）；
   - 不确定会不会出现的参数写成“如果出现，必须是正确值”；
   - 用例与代码不一致的地方写进 spec 头部注释，并在交付说明里建议用户修改用例。
6. **会产生数据的用例，清理要在任何失败点都生效**：
   - 用例开始就记下数据快照（如会话 id 列表）；`finally` 里若还没记录到新建的 id，就重新对比快照找出来再删；
   - 用接口删除前先看该接口的校验和限流：前端自动带的请求头脚本要自己带（例：删除会话要 `x-story-session-id`，不带返回 400）；
   - 有编辑锁的资源（如会话），锁归创建/操作它的那个页面的标签页标识所有，离开页面后锁还会保留一段时间，换个标识去删会一直 423。做法：在 page fixture 里用 `context.on("request")` 从页面自己的请求头记下“资源 id → 标签页标识”（会话：`x-work-session-id` → `x-story-session-id`），删除时用同一个标识；本项目已有实现 `trackWorkSessionTabs` + `deleteWorkSession`（`tests/url-navigation/suite/_shared/agent-all-in-one.ts`），直接复用；
   - 重试删除要慢：删除会话接口每人每分钟限 10 次，快速重试会 429；对 423 每 10 秒重试一次、设上限；
   - 清理失败只打印警告、不让用例失败；用户贴回的输出里有清理警告时，列出残留数据的标题和 id，请用户处理。
7. **记录地址变化（`framenavigated`）时先记下当前地址**，否则从已加载页面出发的跳转会漏掉起点，统计为 0。
8. **定位的“范围”也要对照真实结构，尤其小心否定断言**。一个容器装着某些元素，不代表旁边的元素也在里面（例：实验组会话页里消息在 `general-chat-surface` 里，但输入框、运行模式、Stop 按钮在它旁边，两者同属 `tabpanel "Agent"`）。
   - 范围选错时，“应该存在”的断言会失败（容易发现），“应该不存在/数量为 0”的断言却会永远通过（抹不到问题）。
   - 否定断言（`toHaveCount(0)`、`toBeHidden`、`not.`）用整页或已确认包含目标的容器；写完自问：“把这个元素加回去，这条断言会失败吗？”
9. **页面 hydrate 前的拖拽、快捷键会被丢掉**。服务端渲染的控件先显示出来，React 事件处理器和 `useEffect` 里注册的全局按键监听要等 hydrate 后才挂上；`goto(..., { waitUntil: "commit" })` 后马上拖分隔条或按 ⌘B，动作不报错但没有效果。写法：把这类“第一次交互”放进 `toPass` 重试，每轮先判断状态是否已改变，没变才重做（拖拽用“拖到目标宽度为止”，按键用“状态没切换才再按”）；目标值有上下限时重复拖不会出错。项目里已有 `WsSidebarLayout.dragUntilWidth`。
10. **悬停才显示的按钮宽度为 0，Playwright 判为不可见**（如聊天行的 “More options for …”，类名含 `w-0 opacity-0 group-hover:...`）。检查“存在”用 `toBeAttached`；比较位置时量它所在的整行，不量按钮本身。
11. **多个页面共用的控件不能证明到了目标页**（如 “Agents | Tools” 切换在首页和会话页都有）。新标签页/跳转后先 `waitForURL` 等地址里出现目标 id（正则转义），再断言只属于错误页面的元素已隐藏，最后断言目标页自己的元素可见。
12. **`filter({ has })` 里的定位器要从 `page` 起**：写成 `this.dialog.filter({ has: this.dialog.getByRole(...) })` 会变成在弹窗里再找一个弹窗，永远找不到。
13. **会话页的拖拽分隔条用 requestAnimationFrame 更新宽度，松开时会丢掉还没执行的帧**。`mouse.move` 后、`mouse.up` 前等两帧（`page.evaluate` 里嵌套两次 `requestAnimationFrame`），项目里已有 `waitFrames`。
14. **全局弹窗自动关闭处理器要有短超时和兜底**：弹窗动画期间关闭按钮“不稳定”，不设超时的 `click()` 会卡满 15 秒拖垮当前用例。写成 `click({ timeout: 2_000 }).catch(() => page.keyboard.press("Escape"))`。

## 写脚本时就要兼容正式环境
- 脚本默认要能在正式环境（`ENV=production`）跑：账号通过 `QA_NAV_STATE_PATH` 传入的登录态读取，不写死账号；需要第二个账号、新注册账号或特定付费状态的用例，在没有对应登录态时自动跳过并写明原因。
- 依赖 Amplitude 实验分组的用例，在用例里探测当前账号分组，不符合就跳过。

## 执行规则（用户说“执行脚本”时）
- **默认在正式环境执行**，除非用户说在测试环境跑。
- **正式环境**：只用那个谷歌登录的账号。登录态文件是 `fixtures/.auth/prod-nav-state.json`（由 `scripts/save-session-state.mjs` 从浏览器 Cookie 生成；过期时请用户重新登录 openart.ai 并更新 `.env` 里的 `QA_PROD_SESSION_TOKEN` 后重新生成）。命令形如 `ENV=production QA_NAV_STATE_PATH=fixtures/.auth/prod-nav-state.json npx playwright test <spec> --project=<项目> --no-deps --reporter=list`（`--no-deps` 避免 nav.setup 用测试账号登录）。
  - 需要换账号的用例跳过（第二账号、新注册账号、免费/特定实验账号等）。
  - **对照组（control）用例跳过**，只跑实验组和不分组的用例。实验组/对照组由用户在正式环境手动切换；执行前如果探测到账号不在需要的组，告诉用户去切换，而不是改脚本。
  - **消耗积分不需要再问用户**，可以直接执行扣积分的用例（如 `--project=work-session`、generation、ga）。这是用户对本地执行的明确授权，优先于项目规范里“生产只读”的约定；但支付/订阅类（Stripe）用例仍不在正式环境跑。
- **测试环境**（`ENV=testing`）：才使用 `.env` 里的 3 个测试账号（QA_TEST_EMAIL / _2 / _3），按项目默认 setup 登录；对照组用例照常执行。
- **每条用例只跑 1 次**（用户决定，不按项目规范连续跑 5 次）。**一出现失败就停下来**：加 `--max-failures=1`，不继续跑后面的用例、不自动重跑；向用户报告失败的用例、失败原因（附 trace/截图路径），以及已通过/跳过的用例，等用户决定下一步。全部跑完没有失败时，汇总通过/跳过数量。
- 会发出真实审批请求或 Slack 通知的操作，仍要先问用户。
- 用户也可能要命令自己在终端跑：给出完整可复制的命令（含 `cd`、环境变量、`--no-deps --workers=1 --max-failures=1`、排除对照组用例的 `--grep-invert`）。
- **已经通过的用例不再重跑**（用户要求）。修复后给的重跑命令只包含失败的用例和还没跑到的用例：用 `--grep "标题关键词1|标题关键词2"` 只选这些用例（只剩某个文件的用例时，只传那个文件和对应 project）。不要为了“顺便验证”让用户重跑已通过的用例；对已通过用例的修改（如公共清理逻辑）会在后续用例里自然得到验证，在回复里说明即可。每轮回复列清哪些已通过、哪些还待跑。

## 失败分析（用户贴回失败输出时）
1. 先读该用例的 `test-results/<目录>/error-context.md`（失败时的无障碍树）和 `test-failed-1.png` 截图，再下结论。终端截图里看不到具体报错时，解压同目录的 `trace.zip`：`test.trace` 里的 `"error":{...}` 有完整报错和行号，`*.trace`/`*.network` 里能搜到实际访问过的地址。`reports/results.json` 在用 `--reporter=list` 时不会更新，别以它为准。
   - 软断言（`expect.soft`）失败时，先看产品主要行为是否正确，再判断是不是统计或断言本身写错。
2. 分清是**脚本问题**（定位不对、等待不稳、弹窗挡住）、**环境/账号问题**（分组不对、登录态过期、缺数据）还是**产品问题**；产品问题不改脚本去迎合，告诉用户。
   - 失败截图是 “Something went wrong loading this page.”、trace 里大量 `/_next/static/chunks/*.js` 返回 404 并有 `ChunkLoadError` 时，是运行期间站点刚发布新版本，不改脚本，单独重跑该用例；重跑仍出现再报给研发。
   - `test-results` 每次运行开始都会被清空：分析要趁下一次运行前读；运行命令加 `--reporter=list,json` 并设 `PLAYWRIGHT_JSON_OUTPUT_NAME`，结果才能留存。
3. 脚本问题：修复根因，并把同样的写法在其他页面对象/用例里一并改掉；跑 `tsc --noEmit`；给出重跑命令。若发现新的通用坑，建议补进本技能“实测踩过的坑”。
4. 顺带从快照判断账号分组（如侧边栏是旧版导航 = 对照组），提醒用户切换。

## 完成后的检查与停止点
1. 在项目目录沙箱内运行 `npx tsc --noEmit`，修复类型错误。
2. 写完脚本后**不要自行运行**，等用户明确说“执行脚本”再按上面的执行规则执行。
3. **不要 git commit / push / 建 PR**，除非用户另外明确要求；这些执行规则也不写进 QA-Automation 项目。
4. 回复用中文：列出新增/修改的文件、每条功能用例与 test 的对应关系、是否消耗积分及开启方式、未自动化的用例和原因、执行命令示例。
