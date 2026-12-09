# DSH 版本适配

## 当前状态

| 项目 | 值 |
| --- | --- |
| 插件版本 | 0.3.1 |
| 声明兼容（`engines.dsh`） | `>=0.2.0 <0.3.0` |
| 已实测通过 | **0.2.2-rc.5**（桌面端 0.2.2.0，Windows） |
| 上次实测日期 | 2026-12-09 |
| 实测环境 | DSH 桌面端 0.2.2.0 / ntapi 0.2.2-rc.5 |

## 版本矩阵

| DSH 版本 | 状态 | 说明 |
| --- | --- | --- |
| 0.2.0 系列 | 可用 | 插槽在启动时已挂载，旧预检逻辑能通过 |
| 0.2.1 系列 | 可用 | 同 0.2.0；本版仍保留 5 秒轮询兜底（宿主插槽服务未就绪时用） |
| **0.2.2-rc.5 / 0.2.2.0** | **可用，本版重点适配** | 见下方「0.2.2 改变了什么」 |
| 0.2.3 及以上 | 未验证 | 宿主插槽契约若再变需重新适配；`engines.dsh` 上限钉在 `<0.3.0` |

## 0.2.2 改变了什么

### 表现

升级到 0.2.2 后，侧栏 `⋯` 菜单里没有「删除会话」；`/api/state` 的 `client.stage` 报 `menu=0, menuDeclared=0`。设置页开关、确认框其余功能正常。

### 原因

官方插槽 `sidebar.workspaces.session.menu.item` 的**声明时机变了**：

- 0.2.1 及以前：它作为 `sidebar.workspaces` 的子项在启动时就已存在，`apply()` 阶段探测得到。
- 0.2.2 起：它由 `contextMenu.content` 里的一个条目**条件声明**，只在菜单挂载期间存在。宿主插槽目录原件（`dsh-cordis-client-runner` 的 `slot-catalog.ts`）写得很明确：

  ```
  declaredBy: 'an entry in \'contextMenu.content\' (client-ui-workspace),
               so it exists while that entry is mounted'
  ```

原代码在 `apply()` 里做预检：

```js
if (menuOff === undefined && sidebarDeclaresMenu()) {   // 探测恒为空
  menuOff = slots.inject(MENU_SLOT, () => ...)
}
```

守卫恒假 → `slots.inject()` 永远不执行 → 菜单项永不注册。0.2.1 加的「6 秒短轮询补齐」也补不上，因为轮询检查的仍是同一个恒假条件。

### 修法（0.3.1）

去掉预检，直接注入：

```js
if (menuOff === undefined) {
  menuOff = slots.inject(MENU_SLOT, () => slots.register({...}, Component))
}
```

依据是官方插槽约定本身（`slot-catalog.ts`）：

> Wrap every registration in `ctx.slots.inject(key, () => ctx.slots.register(...))`.
> A slot exists only while the entry that declared it is mounted, and registering into an undeclared slot throws;
> **`inject` runs your registration when the declaration is (or becomes) live and re-runs it if the owner remounts.**

「等声明生效再注册、owner 重挂时重跑」本就是 `inject` 的职责，预检多余且有害。

原函数保留、改名 `menuSlotVisibleEarly()`，只作为观测值上报 `/api/state`，不再参与决策。

## 自检怎么读（升级后重点）

```
GET /dsh-session-delete/api/state
```

```json
{
  "client": {
    "stage": "ui-changed menu=1,overlay=1,toast=1,settings=1,menuDeclaredEarly=0,locale=0,localeErr=...,label=删除会话,lang=zh-CN"
  }
}
```

| 字段 | 含义 |
| --- | --- |
| `menu=1` | 菜单项插槽注册成功（**主判据**） |
| `stage` 前缀 `ui-changed` | 界面入口已就绪；旧版成功时是 `ui-registered` |
| `overlay=1` / `toast=1` / `settings=1` | 确认框 / 提示条 / 设置开关已挂上 |
| **`menuDeclaredEarly=0`** | **0.2.2 上恒为 0，属正常**——只表示「启动瞬间看不到该插槽」，不代表菜单项没挂上 |
| `localeErr=already has locale "zh"` | 热更新重复注册中文包的残留，重启 DSH 即消失，不影响显示 |

> 0.3.1 之前这个字段叫 `menuDeclared`，旧版里 `0` 表示失败；现在语义已改，别按旧含义读。

## 其它依赖（与 DSH 版本无关）

- 可选服务：`sessionPersistence`、`sessions`、`sessionProjectionCache`、`spillStore`。有就顺手停活会话 / 清缓存 / 发事件，没有也不影响磁盘删除。只有 `webServer` 是必须的。
- 会话目录名依赖官方 `encodeSegment` 转义规则（`.`/`..` 特判，其余非法字符转 `~XXXX`）。官方若改这条规则，需同步改 `index.js` 里的 `encodeSegment`。
- 只在 `platform: web` 生效（桌面端内置的就是 web 前端）。

## 升级注意

装完**必须重启 DSH 桌面端**。浏览器端模块有 ESM 缓存，热更新不会重新 import。
