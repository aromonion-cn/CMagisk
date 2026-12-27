# CMagisk 3.9 正式版 / Stable

作者 / Author：aromonion

CMagisk 是基于 Magisk 核心代码、高度可自定义的液态玻璃 root 管理器。3.9 为正式版：功能冻结打磨，全量审计修复。

CMagisk is a highly customizable liquid-glass root manager based on Magisk core code. 3.9 is the stable release: feature freeze, polish and full audit fixes.

- 包名 / Package：`com.aromonion.cmagisk`
- 版本 / Version：**3.9**（versionCode 30717），可覆盖安装 3.8.5，数据保留 / installs over 3.8.5 keeping data.
- APK：`magisk-liquid-glass-cmagisk-3.9.apk`（SHA-256 `bba3f6b2a6f742d75a44452b69f64ba8b55b0f3938ddbbd536e406973bfc6189`）
- Patch：`cmagisk-3.9.patch`（相对上游 v30.7 的完整改动，不含签名密钥）

## 链接 / Links

- Gitee 仓库 / repo：https://gitee.com/aromonion/cmagisk
- GitHub 下载页 / download page：https://github.com/aromonion-cn/cmagisk/releases/latest
- GitHub 仓库主页 / repo home：https://github.com/aromonion-cn/cmagisk
- B站 / Bilibili：https://b23.tv/G8TJLRj
- 酷安 / Coolapk：https://www.coolapk.com/u/43240829

应用内关注链接（主页 + 关于页）：Gitee / B站 / 酷安 / GitHub；点 GitHub 直达 CMagisk 下载界面（releases/latest）。

## 功能总览 / Features

- 液态玻璃界面：底部胶囊导航水珠透镜（匀速分档移动、拖拽不对称拉伸随速度变化）、卡片长按自定义背景/移动、个性化（玻璃档位、帧率、渲染模式、背景与主题色）、深色模式（浅色/暗色/跟随系统）。
- 语言：跟随系统（默认，启动面具图标阶段定语言）/ 中文 / English，手动选择更新后保持。
- 主页：真实核心/应用版本、Zygisk（含 ZygiskNext 识别）/ Ramdisk、安装三方式（选择并修补 / 直接安装 / 未使用槽位，强确认 + 备份 boot）、重启菜单（含软重启）。
- 超级用户：已授权/未授权双列卡片、真实图标、滑动开关授权/撤销、搜索带开关。
- 日志：真实日志、模块卡片、保存/清除、自定义日志目录。
- 模块：本地列表（启用/禁用/操作/WebUI/输出窗/待移除灰色禁用）、仓库下载（Magisk Modules Alt Repo）、本地模块搜索定位闪烁、更新检测（最新灰色、检查转圈、发现新更新汇总、确认左取消右更新）、刷入代码日志窗。
- 更新：启动面具阶段并行检查、进主页第一时间弹窗（左取消右下载）、更新后本次内容弹窗（左确定右取消）；**更新来源可选 Gitee（默认）/ GitHub**，应用内下载（进度条 + 百分比 + 速度、断点续传、已有完整包直接安装、校验后系统安装器）；核心按功能修订号提示，纯应用更新不催刷核心。
- 所有弹窗/提示为液态玻璃卡片窗口，跟随个性化参数；无黑色 toast 条。

## 3.9 更新日志 / What's New

- 正式版：功能冻结打磨，全量审计修复（中英五页、搜索作用域、弹窗、拖卡确定栏、待移除/已最新灰色、导航匀速分档与水珠形变两模式、语言跟随系统、应用内下载已有包、启动查更新、模块检查转圈汇总逐项核对）。
- 关注链接新增 GitHub（主页 + 关于页），应用内点击直达下载界面。
- 设置新增更新来源：可选 Gitee 或 GitHub 更新（默认 Gitee，选择保存）；GitHub 仓库/发行版不存在或网络失败时明确提示检查失败，不误报已是最新。
- 清理残留文案：用户可见 Magisk 字样仅保留关于页开源归属与模块仓库来源名，无共存/调试/占位文案，关注链接齐全。
- 核心未变化（修订号不变），覆盖安装不催刷核心。

English: Stable release with full audit fixes; GitHub added to follow links (opens the download page in-app); new update-source setting (Gitee default / GitHub, persisted; GitHub failures report clearly instead of "up to date"); leftover wording cleaned; core unchanged, no core reflash on upgrade.

## 安装 / Install

1. 已装 CMagisk：直接覆盖安装 3.9 APK，数据与授权保留，核心不用刷。
2. 首次使用：安装 APK 后按主页「安装」三方式修补/刷入 boot，执行前务必备份原 boot；直接安装会把核心换成 CMagisk，重启后生效。刷机有风险，保留原厂 boot 以便 fastboot 回滚。
3. 更新来源在设置 → CMagisk 设置 → 更新来源切换（Gitee / GitHub）。

## 开源 / 源码 / Open Source

- 基于官方 Magisk v30.7 源码（tag v30.7，commit `e8a58776f1d7bdf852072ad0baa6eceb9a1e4aac`）二次开发，**GPL-3.0** 协议；上游仓库 https://github.com/topjohnwu/Magisk ，许可证见仓库 LICENSE 文件。
- 随附 `cmagisk-3.9.patch` 是相对上游 v30.7 的完整改动（148 文件）。仓库文件为 README、LICENSE、patch；APK 只作 Release 附件，不进仓库文件区。
- 应用 patch 与构建大致步骤：
  1. 克隆上游并切到 v30.7：`git clone https://github.com/topjohnwu/Magisk && cd Magisk && git checkout e8a58776f1d7bdf852072ad0baa6eceb9a1e4aac`
  2. 应用 patch：`git apply cmagisk-3.9.patch`（或 `git am`）。
  3. 按上游文档准备 JDK 21 / Android SDK / NDK，生成页面：`python3 liquidglass/build_coexist_html.py`。
  4. 配置自己的签名（`config.prop`，参考 `config.prop.sample`）后构建：`python3 build.py -r app`，产物 `out/app-release.apk`。
- **签名 keystore 不在仓库内**，也不随 patch 提供；自行构建请用自己的密钥签名（与官方发布包签名不同，不能覆盖安装官方包，需卸载重装，核心管理器身份亦随签名变化，操作前备份）。

English: Derivative of Magisk v30.7 (commit above), GPL-3.0. `cmagisk-3.9.patch` is the complete diff vs upstream (148 files). Repo holds README, LICENSE and the patch; the APK is a Release attachment only. Apply the patch on the pinned upstream commit, generate the page, configure your own signing in `config.prop`, then `python3 build.py -r app`. The signing keystore is **not** in the repo.
