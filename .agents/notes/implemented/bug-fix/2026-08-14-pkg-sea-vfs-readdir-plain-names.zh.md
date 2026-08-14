# Agent Note: pkg SEA VFS readdir 返回纯名称

Status: implemented

[English](2026-08-14-pkg-sea-vfs-readdir-plain-names.md) | 中文

## 问题

`scripts/build-exe-for-python-sdk.ts` 构建的单文件可执行程序让每个包都运行在 pkg 的 SEA VFS 之上。该 VFS 的 `readdir` 会忽略 `withFileTypes` 选项并返回纯名称字符串，因此任何对条目调用 Dirent 方法的目录扫描器都会抛出 `TypeError: <entry>.isDirectory is not a function`。在桌面后端里，这破坏了 agent preset 名单（`agentPreset.list` 返回 HTTP 500）与 skill 发现——它们的扫描要读取位于快照内的目录（随应用发布的 preset 与 skill 根）。

## 决定

目录扫描器同时接受两种条目形态——Dirent 或纯名称——并且当平台只提供名称时用 `lstat` 推断类型：

- `packages/preset/agent-presets/src/discovery.ts` 的 `scanRoot` 把每个子项归一化为名称，并用新的基于 stat 的 `isDirectory` 辅助函数判断目录；在 readdir 与检查之间消失的条目会被跳过。
- `packages/preset/agent-presets/src/authoring.ts` 的 `tightenModes` 以同样方式归一化名称，并用 `lstat` 推断类型；消失的条目会像该写路径上其它模式失败一样让复制大声失败。
- `packages/skill/skill-filesystem/src/index.ts` 的 `nodeEntryKind` 接受 `string | Dirent`；对字符串条目先查 `lstat`，随后汇入与 Dirent 符号链接相同的「跟随符号链接」`stat` 路径。

真实文件系统上的行为不变：Dirent 条目保留原有快速路径，`lstat` 仅对纯名称条目执行。单元测试通过把 `node:fs/promises` 的 `readdir` mock 成返回名称来钉住纯名称契约。

## 备选方案

**修补 pkg 的 VFS。** SEA provider 是有意返回名称数组的，修复属于 `@yao-pkg/pkg` 上游；依赖上游发版会让每个打包构建在此之前持续损坏，而扫描器的容错既便宜又本地化。

**把所有扫描改为纯 stat。** 为一个只有 pkg VFS 才有的怪癖，在所有平台上放弃 Dirent 会改变每个平台的热路径；同时接受两种形态可以保持真实文件系统行为完全一致。

**在打包构建中跳过受影响的功能。** 从打包运行时移除 preset 名单或 skill 发现，是用损失产品行为代替修复扫描。

## 后果

买到的：preset 与 skill 发现在打包可执行程序内和普通文件系统上通过同一代码路径工作，且「readdir 条目可能是纯名称」的契约被测试钉住，后续扫描器无法回退。

付出的：仅在纯名称路径上每个条目多一次 `lstat`，以及一个内部辅助函数略宽的条目类型。
