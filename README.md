# 抖音procc · Pro

<p align="center">
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/repository.svg" height="32" alt="仓库地址"></a>
  <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinpro/releases/latest"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/badges/icons/badges/full_version.svg" height="32" alt="最新版本"></a>
  <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinpro/releases/latest"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/badges/icons/badges/full_downloads.svg" height="32" alt="本仓附件总下载量"></a>
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/stargazers"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/badges/icons/badges/stars.svg" height="32" alt="主仓 Star"></a>
  <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/issues"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/badges/icons/badges/issues.svg" height="32" alt="主仓未关闭的问题"></a>
</p>

| 版本 | 应用名称 | 主要功能 | 操作 |
|:---:|---|---|:---:|
| <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinspark"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/lite.svg" width="78" alt="Lite"></a> | **抖音续火花cc** | 自动续火花<br>会话名单、文案模板、定时唤醒与补发 | <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html?mode=lite"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/preview.svg" width="78" alt="预览 Lite"></a> <a href="https://github.com/tiantong007/io.github.tiantong007.douyinspark/releases/latest/download/douyinspark.apk"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/lite_apk.svg" width="78" alt="下载 douyinspark.apk"></a> |
| <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinpro"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/full.svg" width="78" alt="Pro"></a> | **抖音procc** | 包含 Lite 全部功能<br>另有精灵、媒体明细、关系变化和工具台 | <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html?mode=full"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/preview.svg" width="78" alt="预览 Pro"></a> <a href="https://github.com/Xposed-Modules-Repo/io.github.tiantong007.douyinpro/releases/latest/download/douyinpro.apk"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/badges/full_apk.svg" width="78" alt="下载 douyinpro.apk"></a> |

Pro（Full）可从底栏直达「精灵」。点右上角菜单打开调试和使用文档。

好友在每日任务执行后才回复时，可用「奖励自动补领」分别检查点亮火花的亲密度和每日互发消息的火星。**升级后补领默认关闭**，原有计划保留。[查看设置步骤](https://github.com/tiantong007/io.github.tiantong007.douyinspark#互发消息后补领奖励pro)

## 界面预览

<p align="center">
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html?mode=full&amp;panel=drawer"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-drawer-b.png" width="230" alt="Pro 功能菜单"></a>
  <br><sub>Pro 功能菜单（点图体验）</sub>
</p>

点上方截图可预览 Pro，也可在网页顶部切换版本。会话和操作结果为离线示例，不会发送消息。赞赏码与 App 相同。

## 启用模块

1. 在已取得 Root 权限的 Android 9 及以上设备上安装 Pro（`douyinpro.apk`），包名 `io.github.tiantong007.douyinpro`。在 LSPosed 启用模块，作用域勾选「抖音」。
2. 强制停止抖音，重新打开并进入消息页。回模块点「今天」右上角刷新。两版的配置各自保存。同时安装时，Lite 会让出续火花任务，请启用并配置 Pro。
3. 只想试用时，先关闭「自动续火花」。点火花总数进入「会话名单」，展开会话编辑文案，或在模板页克隆到多个会话。克隆会覆盖原文案。
4. 在「设置」核对自动名单、发送时段和总开关。需要定时执行时，再设置「定时与唤醒」并检查唤醒权限。

## 核对发送结果

- **名单不全**　默认只看已确认的火花。点「同步详情」核对遗漏，到抖音加载更多会话，再点「完整刷新」。重点会话待复核时暂不自动发送。
- **今天还有待发**　「可发送」有可用文案，「缺文案」需要先补齐。固定发允许已确认无火花的会话加入待发，固定不发排除自动发送。
- **担心重复发**　手动发送前先看预览。常规自动发送会跳过今天发过的会话，手动发送和补发可能重复。补发默认关闭。
- **没有按时执行**　先看「唤醒诊断」，再查「日志与诊断 → 运行日志」。反馈问题前请遮住账号和消息内容。

## Pro 扩展功能

<p align="center">
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html?mode=full&amp;page=pet"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/icons/preview-pet.png" width="230" alt="精灵任务与奖励"></a>
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html?mode=full&amp;page=media"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-media.png" width="230" alt="媒体明细"></a>
  <a href="https://tiantong007.github.io/io.github.tiantong007.douyinspark/ui/index.html?mode=full&amp;page=relation"><img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/docs/ui/preview-relation.png" width="230" alt="关系变化"></a>
  <br><sub>精灵任务与奖励 · 媒体明细 · 关系变化（点图体验）</sub>
</p>

- **精灵**　点「查看明细」核对喂养、互动和奖励，点头像切换。批量喂养先核对单价和总额上限。每日自动计划默认关闭，只用免费食物，领取火星需单独勾选。结果见「运行记录」。
- **奖励补领**　在「精灵 → 自动完成任务」开启「每日自动执行」，勾选领取亲密度或火星，再打开「开启补领」并保存。智能补领会在任务更新、点亮火花或回到抖音时检查。定时补领默认 23:52 检查、23:57 按需补查。也可以点「立即补领」只查一次。
- **核对进度**　补领不发消息、不喂养、不互动。点「查看明细」核对每只精灵的奖励。火星状态待确认时，请在抖音打开对应精灵的「赚火星」再刷新。
- **媒体明细**　在抖音打开作品后点「采当前作品」。可复制分享链接、文案和可用资源链接，直链可能过期。
- **关系变化**　立即采集或每天首次打开抖音时自动采集。默认与上一份完整快照比较，可手动更换基准。
- **工具台和调试**　搜索 105 个工具，查看会话同步和服务状态。本机 REST 与 MCP 随抖音运行，默认使用回环端口 19320。更改服务开关后重启抖音。详见[工具目录](https://github.com/tiantong007/io.github.tiantong007.douyinspark/blob/main/docs/工具目录.md)和[接口契约](https://github.com/tiantong007/io.github.tiantong007.douyinspark/blob/main/docs/接口契约.md)。

## 支持作者

「使用文档 → 支持作者」可放大并保存微信赞赏码。赞赏完全自愿，不影响任何功能。

<p align="center">
  <img src="https://raw.githubusercontent.com/tiantong007/io.github.tiantong007.douyinspark/main/android/core-spark/src/main/res/drawable-nodpi/support_code.png" width="214" alt="微信赞赏码">
</p>

## 帮助与许可

[使用指南](https://github.com/tiantong007/io.github.tiantong007.douyinspark#快速上手) · [来源说明](NOTICE) · [许可条款](LICENSE)

本项目以 Apache-2.0 发布。感谢 [yfishyon/doumcp](https://github.com/yfishyon/doumcp) 和 [WorldMargin/SparkFlame](https://github.com/WorldMargin/SparkFlame)。
