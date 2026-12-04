# magpie-meoo-auth 多账号签到补丁

针对社区插件 [`github:q1094/magpie-meoo-auth`](https://github.com/q1094/magpie-meoo-auth) **v1.4.0** 的一个小补丁：让 magpie 里的**多个 Meoo（秒悟）账号各自用独立的浏览器 profile 自动签到**，互不覆盖。

原插件 MIT 许可证，作者 q1094 等；本仓库只包含增量改动，版权归原作者。

---

## 为什么需要这个补丁

原版插件的每日签到走 `web.mjs` 里的受控浏览器：打开 `meoo.com`、在页面上下文调用 `/api/mc/entitlement/init` 完成领积分。问题在于：

- **所有 meoo 账号共用一个浏览器 profile**：`~/.meoo/web-profile`
- 而 **meoo.com 的网页会话一次只能登录一个账号**

结果：加了第二个、第三个账号后，签到时插件永远只打开那个 profile，只有最早登录的账号能签到；新账号每天领不到积分。

## 改了什么

只动两个文件、4 处，纯增量，不改任何请求逻辑、AK 处理或模型调用代码。

### `web.mjs`

1. `profileDir()` 接受可选的 `accountId`：
   - 传账号名 → `~/.meoo/web-profiles/<账号名>/`
   - 不传 → 沿用旧的 `~/.meoo/web-profile`（完全向后兼容）
   - 账号名做字符过滤（只保留 `A-Za-z0-9._-`，最长 120），避免目录名注入
2. `launch(headless, accountId)` → 用 `profileDir(accountId)` 定位 profile
3. `webDaily({ headless, accountId })` → 把账号名往下传
4. `checkinViaWeb(accountId)` → 同上，并把"没有登录态"的报错改成针对当前账号的提示

### `index.mjs`

`checkin()` 钩子签名从 `checkin()` 改成 `checkin(getAuth)`：从 `getAuth()` 拿到当前账号的 `username / accountId / openid`，传给 `checkinViaWeb(accountId)`。没有账号信息时回退到旧的单 profile 行为。

## 效果

每个账号用自己的目录，签到互不干扰：

```
~/.meoo/web-profiles/
├── <账号A的 username>/
├── <账号B的 username>/
└── <账号C的 username>/
```

新增账号时，只要给它建一个同名 profile 并在里面登录一次 meoo，签到钩子就会自动命中，无需再改代码。

## 怎么用

前提：已安装 [`github:q1094/magpie-meoo-auth`](https://github.com/q1094/magpie-meoo-auth) **v1.4.0**。

### 打补丁（推荐）

```bash
PLUGIN="$HOME/.config/magpie/plugins/node_modules/magpie-meoo-auth"
cd "$PLUGIN"
git apply /path/to/patches/0001-per-account-checkin-profile.patch
```

补丁基于 v1.4.0；如果插件版本不同可能冲突，手动对照 `patches/` 里的 diff 改那 4 处即可。

> 本仓库只发布 patch 文件；`patched/` 下的全量 `web.mjs` / `index.mjs` 体积较大，未随仓库提供。需要整文件替换时，先套用上面的补丁，再用生成的这两个文件覆盖插件目录。

然后**重启 magpie** 让改动生效。

### 建新账号的 profile

1. magpie 里登录好新账号（拿到它的 `username`）
2. 建目录 `~/.meoo/web-profiles/<username>/`
3. 用指向该目录的浏览器窗口登录一次 `meoo.com`（网页会话必须落到这个 profile）
4. 关掉浏览器让 Cookie 落盘

之后签到钩子按账号名自动命中。

## 验证

- 每个账号 profile 里的 `meoo.com` Cookie 含 `oneday_sid`、`login_oneday_ticket`
- 签到钩子返回 `done` / `claimed`（`done` 表示当天已签到，正常）
- 多个账号可以同时各自签到成功

## 注意事项 / 已知风险

- **插件升级会覆盖本补丁**：`magpie plugin update meoo` 或从 GitHub 重装时，会从上游拉新代码，改动丢失。升级后需要重新打补丁（或等上游合并）。
- bun 的 install cache 与 node_modules 里的插件文件是同一份（硬链接），所以打补丁时缓存也会一起变；从缓存恢复不会退回原版。
- 一个 profile 仍然只能保持一个 meoo 网页会话——这是 meoo.com 的限制，补丁只是让每个账号各有一个 profile。
- 改动已在本地 3 个账号上验证：各自 profile 的签到钩子均返回 `done`，AK 调模型 HTTP 200。

## 许可证

原插件 [MIT License](LICENSE) © q1094, Fish-under-sea, Chensy (elysia395)。本补丁为衍生改动，同样遵循 MIT。
