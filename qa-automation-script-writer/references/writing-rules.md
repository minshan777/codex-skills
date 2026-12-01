# qa-automation 用例编写规范

> 依据：`ori-openart/qa-automation`，提交 `441983c`。
> 来源：`docs/review-checklist.md`、`docs/workflow-for-qa.md`、`README.md`、`playwright.config.ts`、`pages/*`、`tests/*` 中的现有用例和各目录 README。
> 标注说明：**【硬性】** 是文档明确要求或配置强制的规则；**【惯例】** 是现有代码一致的写法，没有写进文档，但建议遵守。

---

## 1. 技术栈与运行前提

- 技术栈是 Playwright 1.58 + TypeScript（`strict`、`noImplicitAny`、`strictNullChecks` 全部开启）。**【硬性】** 提交前要通过 `npx tsc --noEmit`，对应脚本 `pnpm typecheck`。
- `qa-automation` 是自成一体的子项目，主仓库的 biome/tsconfig 都不扫描它。**【硬性】** 不要引入新依赖，现有依赖只有 `@playwright/test`、`@types/node`、`cross-env`、`typescript`。
- 环境由 `ENV` 决定（local / testing / staging / production），默认 testing。`baseURL` 固定指向 `<env>/suite/home`，**末尾不带斜杠**。

## 2. 新用例放在哪里

| 目录 | 放什么 | Playwright project | 是否默认执行 |
|---|---|---|---|
| `tests/url-navigation/suite/` | `/suite` 应用内的页面跳转和加载冒烟测试，可以登录或匿名 | `chromium`，依赖 `url-nav-setup` | 是 |
| `tests/url-navigation/marketing/` | 生产环境 openart.ai 的营销落地页，匿名访问 | `marketing` | 是 |
| `tests/generation/<image\|video\|audio\|...>/` | 真实调用模型生成，**消耗积分** | `generation` | 否，需要 `QA_INCLUDE_GENERATION=1` 或 `--project=generation` |
| `tests/ga/` | General Agent 对话和生成，消耗积分 | `ga` | 否，需要 `QA_INCLUDE_GA=1` |
| `tests/billing/` | 订阅和支付，走 Stripe 沙箱，只在 testing 环境跑 | `billing` / `billing-cards` | 否，需要 `QA_INCLUDE_BILLING=1` |
| `tests/assets/` | 资产详情里的各种操作 | `assets` | 否，需要 `QA_INCLUDE_ASSETS=1` |
| `tests/release-regression/` | 从 generation 和 ga 里挑出的上线门禁用例 | `release-regression-*` | 否 |

- **【硬性】** 会消耗积分或真实付费的用例，必须放进需要显式开启的 project。不能让 `pnpm test` 不加参数就跑到它们。
- **【硬性】** 新目录如果需要独立的 project，要在 `playwright.config.ts` 里登记。可以照抄现有写法：`testIgnore: optIn ? undefined : /.*/`。
- 新增 generation 领域要改 4 处（README「Adding a new generation domain」），其中 workflow 里有 3 处必须保持一致。
- 注意：`review-checklist.md` 提到的 `tests/regression/`、`tests/production-smoke/` 目前**还没有建**，不要往里放文件。

## 3. 命名与标签

- **【硬性】** 文件名用小写连字符：`xxx-yyy.spec.ts`。setup 和 teardown 文件分别叫 `*.setup.ts`、`*.teardown.ts`。项目匹配靠这个命名，比如 `nav.setup.ts`、`cards-*.spec.ts`。
- **【硬性】** 给用例打标签：`@smoke`、`@generation`、`@marketing`，资产类用 `@assets`。现在有两种写法：
  - 写在 describe 标题里：`test.describe("@smoke home", ...)`。url-navigation 目录用这种。
  - 用 tag 参数：`test.describe("image asset actions", { tag: ["@assets", "@image"] }, ...)`。assets 目录用这种。
  - 新用例**沿用所在目录的写法**。
- **【硬性】** 用例标题要读起来像一句业务描述，比如 `home page responds 2xx and renders a header`，不要写成 `test 3`。
- **【惯例】** 标题、注释和断言说明都用**英文**，和现有代码保持一致。
- **【惯例】** 导航类标题用 `区域 → 入口` 的格式，比如 `Sidebar → Image`、`Help → Feedback`。
- **【硬性】** 一条用例只讲一条业务路径。如果描述里出现“并且还要……”，就拆成多条。

## 4. 页面对象（Page Object）

- **【硬性】** 页面放在 `pages/`，文件名是 `xxx.page.ts`，对话框和组件用 `xxx-dialog.ts`、`sidebar.ts` 这类名字。只给 generation 用的辅助代码放在 `tests/generation/_shared/`。
- **【硬性】** 完整页面继承 `BasePage`，声明 `readonly path`：
  - `path` **不能以 `/` 开头**，比如写 `"create-image/flux"`。写成 `"/create-image/flux"` 会丢掉 `/suite`，跳到营销站。
  - `path` 不能是空字符串。首页写 `"home"`。
- 弹窗和局部组件（SidebarNav、SignInDialog、WhatsNewModal）不需要继承，直接在构造函数里接收 `page` 即可。
- **【硬性】** 页面对象只暴露**有名字的定位器**（getter）和**业务动作**（比如 `openSignInDialog()`、`openAllTools()`），不要把原始选择器交给测试代码。
- **【硬性】** 前端改版后，只改页面对象，不改测试代码。
- **【惯例】** 每个类上方写 JSDoc，说明它对应哪个前端组件文件、页面结构，以及选择这种定位方式的原因。

## 5. 定位器

**【硬性】** 优先级：`getByTestId` / `getByRole` / `getByLabel` / `getByText`，其次才是 CSS。现在代码里用得最多的是 `getByRole`，有 311 处。

禁止以下写法：
- 自动生成的类名，比如 `.css-1a2b3c`、`.Button__root___x8Kq`；
- `nth-child`、`:nth-of-type` 这类按位置定位的写法，除非确实没有别的属性可用；
- 只依赖可能被翻译或做 A/B 测试的文案，而且没有兜底方案。

【惯例】常见技巧：
- 用 `{ exact: true }` 精确匹配可访问名称，比如 `getByRole("button", { name: "Login", exact: true })`。
- 行里还有副标题或角标（“New”“10% Off”）时，用 `.filter({ has: page.getByText(label, { exact: true }) })`，不要直接按可访问名称匹配。
- 用 `.filter({ hasText })` 或 `.filter({ hasNotText })` 区分同类对话框。
- 只有在确认第一个就是目标时才用 `.first()`，并加注释说明原因。
- 宽松的兜底定位（比如 `locator("header, nav").first()`）只放在页面对象里，并注明为什么要放宽。

## 6. 等待与重试（最容易出错）

- **【硬性】** 不要用 `page.waitForTimeout(固定毫秒)` 当等待。要等的话，用 `expect(locator).toBeVisible()`、`page.waitForURL()`、`page.waitForResponse()`。
  - 例外：轮询接口时的间隔，以及用环境变量开关、默认不生效的调试暂停（`DEMO_PAUSE_MS`）。
- **【惯例】点击之后状态可能没生效，统一用 `expect(async () => {...}).toPass()` 重试。** 页面还没完成交互绑定时，第一次点击可能被丢掉：
  ```ts
  await expect(async () => {
    if (!(await menu.isVisible())) await trigger.click({ timeout: 2_000 });
    await expect(menu).toBeVisible({ timeout: 2_000 });
  }).toPass({ timeout: 60_000 });
  ```
  要点：每次重试前**先检查当前状态**，避免重复点击；里面的 click 和 expect 用很短的超时，外层 `toPass` 给足总时长。
- **【惯例】** testing 环境的首页因为有自动播放的宣传视频，可能长时间处于 loading 状态，所以导航用 `page.goto("home", { waitUntil: "commit" })`。`BasePage.goto` 默认用 `domcontentloaded`。不要用 `networkidle`，有些页面的 websocket 会一直保持连接。
- **【惯例】** 慢操作的超时写成文件顶部的常量，并注明原因，比如 `const NAV_TIMEOUT = 120_000; // testing 环境客户端路由切换可能超过 30 s`。
- 全局默认值：用例超时 90s，`expect` 10s，单个动作 15s，导航 60s。慢的 spec 在文件顶部用 `test.setTimeout(300_000)` 单独放宽。
- 新标签页：先 `const p = page.context().waitForEvent("page")`，再点击，然后 `await p`。

## 7. 断言

- **【惯例】每个 `expect` 都带第二个参数，写清楚这一步检查什么。** 失败时报告能直接看出原因：
  ```ts
  await expect(home.header, "header/nav element should be visible").toBeVisible();
  expect(res.status(), `${endpoint} returned ${res.status()} on ${qaConfig.env}`).toBeLessThan(500);
  ```
- **【硬性】** 断言必须真的能抓到问题：如果把被点击的按钮删掉，这条用例应该失败。禁止写 `expect(true).toBe(true)` 这类空断言。
- **【惯例】** 页面能打开，不只看 HTTP 状态码：
  - URL 用 `waitForURL(正则)` 检查，正则要锚定好，避免旧地址或重定向失败也能匹配上，可以参考 `Help Center` 那段注释；
  - 检查关键标题可见：`getByRole("heading", { level: 1 }).first()`；
  - 页面上没有报错文案：`expect(page.getByText(/Application error/)).toHaveCount(0)`；
  - 营销页还要识别“状态码 200 但实际是 404”的页面（看 H1 文字）。
- **【惯例】** 一条用例里有多个互不依赖的检查点（请求内容、扣费等），用 `expect.soft(值, "原因")`，不要因为第一个失败就中断。
- **【惯例】** 检查请求内容用 `toMatchObject(期望的部分字段)`，只锁定关心的字段。
- **【惯例】** 用 `attachJson(name, value)` 把请求、响应、积分流水挂到报告上，方便定位问题。

## 8. 登录状态与前置数据

- **【惯例】** 需要登录的 url-navigation 用例不自己登录，复用 setup 保存的登录状态：
  ```ts
  test.use({ storageState: URL_NAV_STATE_PATH });
  ```
  setup 里只做**一次**界面登录和必要的数据准备，所有 worker 共享。
- **【惯例】** 前置数据（比如要先生成的资产）放到**独立的 setup project**，不要放在 `beforeAll` 里。用例失败后 worker 会重启，`beforeAll` 会再跑一遍，导致重复生成、重复扣费。
- 账号来自 `.env`：`QA_TEST_EMAIL[_N]`、`QA_TEST_PASSWORD[_N]`、`QA_SESSION_TOKEN[_N]`。用 `resolveQaConfig()` 或 `qaConfig` fixture 读取，**不要写死账号**。
- **【硬性】** 不要写死 `https://testing.openart.ai`。地址统一用 `qaConfig.baseUrl`，或者写相对路径。接口要用相对 `baseUrl` 拼接：`new URL("api/auth/session", qaConfig.baseUrl)`。

## 9. 弹窗处理

- **【硬性】** `BasePage.goto` **不会**自动关闭宣传弹窗。弹窗要作为页面对象显式处理。
- **【惯例】** 已登录的 spec 在文件里扩展一次 `page` fixture，自动关闭 What's New 弹窗：
  ```ts
  const test = base.extend({
    page: async ({ page }, use) => {
      await new WhatsNewModal(page).autoDismiss();
      await use(page);
    },
  });
  ```
- 订阅相关的弹窗用 `tests/billing/_shared/popups.ts` 里的 `dismissBlockingPopups(page)`，在重试块里每次点击前先调用。
- 未登录访问 `/home` 会出现注册墙（`HomePage.signupWall`），登录流程用 `home.openSignInDialog(dialog)` 处理。

## 10. 数据驱动

- **【惯例】** 同一类入口用“常量数组 + `for` 循环生成 `test`”，标题里带上变量：
  ```ts
  for (const { label, url } of HELP_PAGES) {
    test(`Help → ${label}`, async ({ page }) => { ... });
  }
  ```
- **【惯例】** 生成类用例的数据放在 `*.cases.ts` 里，一个模型一条记录，字段包括 `modelUiName`、`modelPayloadValue`、`urlPath`、`prompt`、`imageCount`、`expectedCreditsPerImage` 等。每个价格写注释说明计算依据（对应哪个前端或后端文件、是否有活动价）。runner 负责把 cases 转成任务。
- **【惯例】** 文件私有的辅助函数放在文件末尾的 `// ── Helpers ──` 区，并写简短的 JSDoc 说明原因。

## 11. 积分与成本

- **【硬性】** 只要能覆盖到要测的流程，就用最便宜的模型，每次只生成 1 张，除非就是在测批量。
- **【硬性】** 扣费按 historyId 在积分流水（`/api/credits/logs`）里核对：`assertCreditChargeByHistory`。拿不到 historyId 时，用 `snapshotLedgerEntryIds` + `assertCreditChargeSince`。**不要用余额差来判断**，并发时无法区分是哪条用例扣的。
- **【惯例】** 只检查“提交了什么”、不需要真的生成时，拦截创作接口 `POST /api/forms/creations/*`（`interceptCreationSubmits`），只检查请求内容，不扣费。
- 生成完成与否通过 `/suite/api/history/{id}` 轮询判断（`pollHistory`）。
- 会进 CI 例行执行的扣费用例，要在 PR 里估算每月消耗的积分。

## 12. 环境与安全

- **【硬性】** 生产环境只能做只读检查。涉及支付或真实扣费的用例要跳过生产环境：
  ```ts
  test.skip(process.env.ENV === "production", "Stripe live mode");
  ```
- 依赖功能开关（feature flag）时，在 spec 顶部注释里写明是哪个开关、取什么值。
- 不要假定时区或语言，除非测的就是本地化功能。

## 13. 数据清理与相互独立

- **【硬性】** 每个 spec 都能单独运行，spec 之间不共享可变状态，也不依赖上一个用例生成的 ID。
- **【硬性】** 产生数据的用例，以下三种方式选一种：自己清理（推荐）；跑在允许数据累积的专用账号上；写明由谁负责的定期清理任务。可以参考 billing-cards 的 setup + teardown（记录积分包数量，跑完后恢复）。
- 下载类用例校验文件扩展名和文件头特征字节，然后删除下载的文件。

## 14. 文件头注释（惯例）

spec 顶部写一个注释块，说明三件事：覆盖哪些业务流程、用什么账号和登录状态、有哪些不覆盖或刻意不做的事。例如：

```ts
// ────────────────────────────────────────────────────────────────────────────
// Top-nav "Upgrade" → plan picker ... Nothing is paid: each case stops once
// Checkout has rendered its pay button.
// Runs signed in via the storageState written by nav.setup.ts. ...
// ────────────────────────────────────────────────────────────────────────────
```

## 15. 合并前检查（来自 review-checklist）

1. 本地**连续跑 5 次全部通过**。只要有一次需要重试才通过，就要查原因。CI 上 url-nav 是 `--retries=1`，配置默认值是 0。
2. 打开 HTML 报告看 trace：每一步都对应真实的用户操作，没有超过 3 秒、又没有任何网络请求的空档，正常流程里没有 4xx/5xx 接口错误。
3. 失败截图显示的是真正的失败画面，不是白屏或加载中。
4. 没有生产数据，也没有个人信息。
5. 失败的用例**不要静默禁用**：用 `test.fixme(...)` 标记（不用 `test.skip`），附上 trace 提工单。被注释掉的用例直接删除。
6. PR 描述写清楚：覆盖的业务流程、本地运行命令和结果、新增的 secrets、积分消耗。

---

## 附：新增一个已登录导航用例的模板

```ts
// tests/url-navigation/suite/my-feature-navigation.spec.ts
import { expect, type Page, test as base } from "@playwright/test";

import { MyFeaturePage } from "../../../pages/my-feature.page";
import { WhatsNewModal } from "../../../pages/whats-new-modal";
import { URL_NAV_STATE_PATH } from "../../../utils/env";

// ────────────────────────────────────────────────────────────────────────────
// <What business flow this covers, which account/state it relies on, and
// what is deliberately out of scope.>
// Runs signed in via the storageState written by nav.setup.ts.
// ────────────────────────────────────────────────────────────────────────────

// <Why this timeout is needed.>
const NAV_TIMEOUT = 120_000;

const test = base.extend({
  page: async ({ page }, use) => {
    await new WhatsNewModal(page).autoDismiss();
    await use(page);
  },
});

test.use({ storageState: URL_NAV_STATE_PATH });
test.setTimeout(300_000);

test.describe("@smoke my-feature-navigation", () => {
  test("My feature opens from Home", async ({ page }) => {
    const feature = new MyFeaturePage(page);
    await page.goto("home", { waitUntil: "commit" });

    // A click before hydration is dropped, so retry until we land.
    await expect(async () => {
      if (!/\/suite\/my-feature\b/.test(page.url())) {
        await feature.entryLink.click({ timeout: 2_000 });
      }
      await page.waitForURL(/\/suite\/my-feature\b/, { timeout: 15_000 });
    }).toPass({ timeout: NAV_TIMEOUT });

    await expect(feature.heading, "My feature page should render").toBeVisible({
      timeout: 30_000,
    });
    await expect(page.getByText(/Application error/)).toHaveCount(0);
  });
});
```

```ts
// pages/my-feature.page.ts
import type { Locator } from "@playwright/test";

import { BasePage } from "./base.page";

/**
 * My Feature page — `frontend/<path-to-component>.tsx`.
 * <Layout notes and why each locator is chosen.>
 */
export class MyFeaturePage extends BasePage {
  readonly path = "my-feature"; // no leading slash

  get entryLink(): Locator {
    return this.page.getByRole("link", { name: "My Feature", exact: true });
  }

  get heading(): Locator {
    return this.page.getByRole("heading", { level: 1 }).first();
  }
}
```

## 附：常用命令

```bash
cd ~/OA-QA/ori-openart-qa/qa-automation
npx playwright test tests/url-navigation/suite/xxx.spec.ts --project=chromium      # 跑单个文件
npx playwright test tests/url-navigation/suite --project=chromium -g "标题关键词"   # 按标题跑
npx playwright test --ui                                                            # 交互式编写和调试
npx playwright codegen https://testing.openart.ai/suite/home                       # 录制操作
npx tsc --noEmit                                                                    # 类型检查
npx playwright show-report reports/html                                             # 查看报告
for i in {1..5}; do npx playwright test <spec> --project=chromium || break; done    # 连续 5 次稳定性检查
```
