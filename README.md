# uma-clock-emu（赛马娘赛道模拟器 · 简体中文汉化版）

本仓库 fork 自 [urakagi/uma-clock-emu](https://github.com/urakagi/uma-clock-emu)，在上游基础上新增**简体中文**语言支持。原作者与上游贡献者的署名和提交历史完整保留。

## 这是什么

一个在浏览器里运行的赛马娘比赛模拟器（Vue 2 + Element UI）。输入马娘五维、跑法、干劲、适性、技能和赛道，按帧模拟整场比赛，输出完赛时间分布（平均/最好/最坏/标准差）、终盘冲刺率、剩余耐力、技能发动情况和速度曲线图。

两种模式：

- **团体赛（Team Race）**：多匹马同场对比，比较完赛时间差。
- **冠军会议（Champions Meeting）**：按冠军会议赛道条件模拟。

核心机制（`src/components/MixinRaceCore.vue`）：

- 阶段目标速度、加速度/减速度、坡道修正、最低速度；
- 位置争抢、存脚（conserve power）、焦躁、位置意识（`MixinPositionKeeping.vue`）；
- 终盘冲刺参数求解：按剩余耐力反推可维持的冲刺速度，含全力全开候选；
- 技能系统：触发条件检查、随机区、冷却、持续时间、回耐、红技能（降速/降耐）；
- 技能数据由 `tools/skill-updater` 从 GameTora 等来源生成（`skillDataGen.js`）。

## 汉化说明

上游已内置日语、繁体中文、韩语、英语。本 fork 新增简体中文：

- `src/locales/zh.json`：界面文案简体版（由繁体版转换并润色术语，如跑法/保存/导出）；
- `src/locales/skill-zh.json`：910 条技能名简体版；
- `src/i18n.js`：注册 `zh` 语言，浏览器语言为 zh-CN 时自动使用简体；
- `src/App.vue`：语言菜单新增「简体中文」。

打开页面后在左下角语言菜单选「简体中文」即可。

## 本地运行

```bash
npm install
npm run serve    # 开发模式，热重载
npm run build    # 生产构建（注意：上游 build 脚本末尾会执行 uploadToS3.js 上传，本地构建请自行去掉该步）
npm run lint
```

## 注意

- 本项目为社区模拟实现，机制参数来自社区逆向与实测，**不是官方判定**；数值结论请与游戏主数据/真实比赛数据对账后再引用。
- 上游仓库未声明开源许可证，本 fork 仅作学习与汉化用途，权利归原作者所有。
- 与 [mee1080/umasim](https://github.com/mee1080/umasim) 的关系：umasim 的赛道部分（race/calc2）移植自本项目。
