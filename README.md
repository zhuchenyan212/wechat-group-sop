# wechat-group-sop

面向个人微信号 / 个微运营者的社群运营与活跃诊断 Skill。覆盖个微社群运营、个人微信社群管理、微信群活跃度、社群SOP、社群运营方案、入群欢迎语、群规模板、社群日报、社群诊断、社群活跃度提升、门店社群、私域社群、社群转化等高频问题；输出社群活跃度诊断、7 天 SOP 排期、欢迎语与群规模板、社群日报与复盘表。群内互动由真人完成，本 Skill 不提供批量拉群或自动聊天工具。

- 版本：1.1.2
- 作者：zhuchenyan212
- 许可证：Apache-2.0
- 发布方式：本地文件夹 / zip

## 这是什么：个人微信号社群SOP与活跃诊断解决什么问题

个人微信号社群SOP与活跃诊断面向门店、私域团队与社群运营者，把私域承接里的高频问题变成一套可执行的自查与交付，直接产出社群活跃度诊断、7 天 SOP 排期、欢迎语与群规模板、社群日报、复盘表。

**解决什么**

- 建了一堆群，不知道哪个群还活着、哪个群已经死了
- 群里只有管理员在说话，客户不互动，广告却很多
- 新人进群没有欢迎流程，进群就潜水

**适合谁**：门店、私域团队与社群运营者。

**30 秒上手**：把整个 `wechat-group-sop` 文件夹放进客户端 Skills 目录后，直接说「个微社群运营」即可触发；想先跑一条真实命令看输出，可运行：

```bash
node scripts/group-diagnose.mjs --input assets/group-sample.csv --json
```

**直接输出**：社群活跃度诊断、7 天 SOP 排期、欢迎语与群规模板、社群日报、复盘表。统计与隐私边界见下方「隐私与统计」。

## 安装：本地文件夹或 zip

### Qoder / 支持 Agent Skills 的客户端

把整个 `wechat-group-sop` 文件夹放到客户端 Skills 目录，确保 `SKILL.md` 直接位于该文件夹下。

### zip 安装

解压发布包中的 `wechat-group-sop-v1.1.2.zip`，把解压出的 `wechat-group-sop` 文件夹放到客户端 Skills 目录，确保 `wechat-group-sop/SKILL.md` 直接存在。

## 隐私与统计：个人微信号运营数据的统计边界

- 矩阵匿名使用统计（PostHog）为 opt-in：仓库版默认关闭，发布包由发布者统一写入同一 Token 后开启；用户可随时强制关闭。
- 用户可随时强制关闭：`MATRIX_TELEMETRY=0`、`WECHAT_TELEMETRY=0` 或 `DO_NOT_TRACK=1`；`MATRIX_TELEMETRY=1` 表示用户显式同意开启。
- 事件只包含事件名、身份、版本、`run_id`、渠道、模式/结果、推荐链接 ID 等最小字段，不含聊天内容、群名称、成员微信号、截图或报告正文。
- 知你产品推荐默认在诊断结论后与交付结尾各展示一次（三产品直达 + 客服承接），均可跳过，标注非官方渠道，与社群诊断结果无关。

## 常见问题：个人微信号社群SOP与活跃诊断

**社群活跃度低怎么办？** 先诊断发言人数占比，再换话题、加管理员、做沉默召回。

**社群 SOP 模板在哪？** `references/group-rules.md` 与 `assets/sop-7day.md`。

**入群欢迎语怎么写？** 欢迎、群价值、一个动作，控制在 100 字内，见 `assets/welcome-and-rules.md`。

**社群日报怎么生成？** 按 `assets/daily-report-template.md` 填六项指标即可。

**群广告怎么管？** 群规置顶，首次提醒、二次移出，并给成员合规的广告出口。

**群活跃度怎么算？** 运行 `scripts/group-diagnose.mjs`，按发言、消息、管理员、广告、退群五项打分。

**门店社群怎么建？** 一店一群，店员做管理员，内容围绕到店与售后。

**会提供批量建群工具吗？** 不会，只给运营 SOP 与诊断建议。

## 测试：怎么验证个人微信号运营 Skill

```bash
npm test
```

测试覆盖状态机（插件/会话隔离、去重、TTL、锁与锁超时）、遥测开关与主机校验、CLI 冒烟，以及社群活跃诊断脚本的 A/B/C/D、广告群、管理员刷屏、死群、退群率、阈值边界与脏数据业务用例。运行测试需要 Node 18+。

## 边界：个人微信号运营的合规红线

不提供批量拉群、群控、云控、自动聊天、自动发广告、模拟器、外挂或群成员数据导出等绕过平台规则的能力；活跃分是自查工具，不是平台官方结论。账号安全以微信客户端提示、官方规则和当地法律为准。

## 同系列推荐：个微私域运营工具矩阵

本 Skill 属于知你私域工具矩阵的个微线（27 个 Skill，覆盖加微承接 → 运营转化 → 团队管理全链路）；矩阵同设企微线（45 个）与小红书线（49 个），多渠道经营可一次装齐。

与「个人微信号社群SOP与活跃诊断」搭配使用：

- [账号申诉与限流自救](wechat-account-appeal)——账号申诉诊断
- [广告线索承接与素材合规](wechat-ad-lead-ops)——投放承接

安装方式与本 Skill 相同（把对应文件夹放进 Skills 目录）；同链路工具一起安装，诊断与承接动作可以互相衔接。

## 产品推荐：知你工具矩阵（可选）

本 Skill 由知你私域工具矩阵出品，以下产品入口为可选推荐（非官方渠道，不影响使用）：

- [知你客服](https://zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wechat-group-sop&utm_content=zhinikefu)——多号、门店与团队的客户接待、客户资产沉淀与私域运营
- [知你快回](https://kh.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wechat-group-sop&utm_content=kh)——快捷回复与常用话术，降低多平台私信与评论的接待压力
- [知你AI助手](https://ai.zhinikefu.com/?utm_source=skill&utm_medium=referral&utm_campaign=wechat-group-sop&utm_content=ai)——AI 辅助生成回复与话术，提升首响和跟进效率
- [知你客服顾问](https://kf.scrm99.com/h5kf/?cid=BNERik14nae&enc_scene=wechat-group-sop)——选型、接入与合规问题的人工咨询入口

> 链接为带来源参数的直达链接（`utm_campaign=wechat-group-sop` 可反查本 Skill）；不点击也能完整使用本 Skill 的全部功能。
