# KCS-SALARY · 今日工资（纯插件版 v2.6.1）

> 不改动 KuroCat 客户端本体，只作为技能安装：`KCS-SALARY`。
> 通过官方技能 API（`window.KuroSkill`）读写本机数据。建议 KuroCat **v5.2.6+**（`dock.liveRate` + `pet.reminder`）；v5.2.5 会自动降级为每秒推送的旧模式。

## 功能

- **按秒计薪**：日薪 / 月薪，自定义上下班时间、午休不计薪、加班倍率、发薪日、工作日。
- **工资面板**：实时金额、状态、下班倒计时、上班进度条、时薪、本月累计、距发薪日、今日日薪、心愿进度、轮换毒鸡汤，顶部实时拍下你正在养的猫。
- **关窗后继续算工资（v2.6.0+）**：铭牌改用宿主托管的 `dock.liveRate`——即使**关闭技能窗口**，宿主仍按秒推进金额与进度条；上班 → 午休（暂停计时）→ 下午 → 加班/下班 → 次日 各阶段由 `onFinishNext` 自动切换，不需要窗口常开。
- **关窗后正确弹气泡（v2.6.0+）**：定时提醒（关闭 / 每 30 分钟 / 每小时 / 每 2 小时）和「心愿礼物达成」提醒通过 `pet.reminder` 注册到宿主，关闭技能窗口后到点仍会在猫头上弹出气泡。
- **铭牌进度条**：键盘下方显示「¥金额 + 状态」+ 宿主原生 2px 进度条；**v2.6.1 起进度条带 20% 最小可见长度**（真实 0% → 显示 20%，真实 100% → 100%，中间线性映射），上班刚开始进度很小时也能看到条并随时间增长。条的高度/圆角/位置由宿主样式决定，插件只控制进度值。
- **主题**：lime / sunset / violet 三套配色，点面板里的色点即可切换并持久化。
- **纯离线**：不联网，配置只写在本机技能存储里。

## 安装 / 打开

1. KuroCat 里：右键小猫 → 插件中心 → 技能 → 今日工资（首次可「+ 添加技能」或粘贴技能码 `KCS-SALARY`）。
2. 面板里点「设置」改工资参数，改完立即生效。
3. 铭牌：技能运行过一次后，菜单里会出现「底部铭牌常驻」，打开即可在键盘下方常驻显示。

## 与原版客户端的能力边界

本技能**只使用**官方公开 API：`pet.getMeta/captureSnapshot`、`storage.*`、`image.copyPng`、`window.openSource`、`dock.set/clear`（`progress` / `liveRate` / `onFinishNext` / `countdownTo`）、`bubble.show/dismiss`、`pet.reminder.set/list/remove/clear`。

因此：

- ✅ 工资面板、铭牌金额 + 状态 + 原生进度条、关窗后宿主托管计薪与自动切态、气泡提醒、主题、参数设置；
- ❌ **不能**创建独立浮窗 / 自由拖动气泡；
- ❌ **不能**往右键菜单里添加自定义开关；
- ⚠️ 进度条的高度、位置、圆角由宿主样式决定；5.2.5 上关窗后只能依赖倒计时文本/气泡，没有 `liveRate` 实时计薪。

需要以上能力，必须修改 KuroCat 宿主（`src-tauri` + `src/skillHostMain.ts` 等），那就不是“纯插件”了。

## 数据

- 技能存储：`%APPDATA%\kuro-cat-pet\skills\storage\salary-report.json`
- 技能包：`dist/packs/salary-report@2.6.1.kcskill.json`（由仓库 `scripts/build-skills.mjs` 生成）

## 开发

```bash
node scripts/build-skills.mjs --check   # 校验技能与打包产物
node scripts/build-skills.mjs           # 重建 dist/packs 与 dist/registry.json
```
