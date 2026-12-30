# 数据来源与许可声明

当前版本：**0.8.0**

## 1. 许可概览

| 内容 | 来源 | 许可 |
| --- | --- | --- |
| 脚本代码 | 原作者 EFT 及后续维护者 | MIT（见 `LICENSE`） |
| 漫改 / 原创基础分类、B 站集数映射 | TeleConan（数据源自维基百科） | CC BY-SA 3.0 |
| 篇章范围、线路分类、篇章简介 | conan-bilibili-helper | MIT |
| 1–1123 话主线名单（304 话） | 原脚本数据，按要求保留 | 随项目提供 |
| 1124–1285 话主线名单、旅游篇 / J联赛 / 联动 / 特别篇列表 | 公开资料整理（参考 conan.xin、柯南百科、B 站条目标题） | 事实性列表，随项目提供 |

## 2. 分类口径（0.8.0）

| 标签 | 编号 | 口径 |
| --- | --- | --- |
| 主线 | `m` | 1–1123 话沿用原脚本的 304 话主线（其中包括 39 话未被开源仓重点篇章收录的集数，按维护者要求继续保持主线）；1124–1285 话按 conan.xin 主线资料（更新至 1276 话）并结合 B 站标题核对，共 47 话 |
| 重点 | `k` | 被 conan-bilibili-helper 列为重点篇章、但不属于「主线」的集数：1–1123 话 119 话，1124–1285 话为 1163–1164 话，共 121 话 |
| 漫改 / 原创 | `a` / `o` | TeleConan 基础来源分类（同时含 manga 与 original 时按漫改处理） |
| 推理之旅 | `t` | 旅游篇第 1–21 期，共 42 话 |
| 联动 | `c` | 剧场版前传/后传与跨界联动，共 15 话 |
| J联赛 | `j` | 795、962、1141、1267，共 4 话 |
| 特别篇 | `s` | 89、119，共 2 话 |

优先级：**主线 / 重点 > 推理之旅 / J联赛 / 联动 / 特别篇 > 漫改 / 原创**。

全量分布（1–1285 话）：主线 351、重点 121、漫改 219、原创 531、推理之旅 42、联动 15、J联赛 4、特别篇 2。

## 3. TeleConan（CC BY-SA 3.0 数据）

- 项目：<https://github.com/xingrz/TeleConan>
- 使用文件（`data` 分支）：
  - `episodes.yaml`：官方集数的 `manga` / `original` 来源分类
  - `streaming_bilibili.yaml`：B 站拆分版集数 → 官方集数映射
- 项目代码许可：GPL-3.0；其数据标注来源为维基百科（CC BY-SA 3.0）。
- 本项目**仅使用其数据**，未复制其程序代码。
- 数据来源页面：<https://zh.wikipedia.org/wiki/名偵探柯南動畫集數列表>（CC BY-SA 3.0）
- 许可全文：<https://creativecommons.org/licenses/by-sa/3.0/>

**本项目对数据的修改**：把 B 站拆分版编号映射为 `a`（漫改）/ `o`（原创）标签；对同时含 `manga` 与 `original` 的条目按 `a` 处理；再叠加主线、重点、推理之旅、联动、J 联赛、特别篇等覆盖分类，合并为脚本内的紧凑分类表。衍生自维基百科的数据部分以 CC BY-SA 3.0 提供。

## 4. conan-bilibili-helper（MIT）

- 项目：<https://github.com/tiying291736352-rgb/conan-bilibili-helper>
- 作者：Chang
- 许可：MIT
- 使用内容：`RAW_EPISODE_RANGES` 中的 169 个重点篇章范围、线路分类与中文简介；本项目将其作为「重点篇章」数据，按是否属于主线分别标为 `m`（主线）或 `k`（重点），并用于悬停提示中的篇章简介。
- 修改说明：
  - 修正 1222 话之后 5 处范围偏移：`1223-1226 → 1222-1225`、`1228-1229 → 1227-1228`、`1230-1231 → 1229-1230`、`1237-1238 → 1236-1237`、`1243-1244 → 1242-1243`。
  - 补充 `1173-1174`、`1274-1276` 两个主线篇章。
  - 将篇章范围与线路分类、简介合并进脚本的 `arcs` 数据结构。

第三方 MIT 许可声明：

```text
MIT License

Copyright (c) 2026 Chang

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

## 5. 公开资料整理的固定列表

- **推理之旅 / 旅游篇**（第 1–21 期，共 42 话）：255–256、274–275、321–322、367–368、408–409、453–454、567–568、605–606、645–646、691–692、730–731、772–773、814–815、854–855、906–907、946–947、988–989、1026–1027、1131–1132、1214–1215、1249–1250。
- **J联赛**：795、962、1141、1267。
- **联动**：746、788、827、868、910、953、993、1007、1059、1096、1138、1178、1219、1256、1262。
- **特别篇**：89、119。
- **1124–1285 主线**：参考 conan.xin 主线资料（<https://www.conan.xin/>，更新至 1276 话）与 B 站条目标题；1163–1164 在 conan-bilibili-helper 中为「安室＋基德」重点篇章，不列入主线，标为「重点」。

## 6. 与旧版数据（1–1123 话）的对比

0.8.0 中，1–1123 话相对旧数据共有 **123 话变化**，逐话一致率 **89.0%**（1000 / 1123）：

| 变化 | 话数 | 说明 |
| --- | ---: | --- |
| 漫改 → 重点 | 119 | 开源仓列为重点篇章、但旧数据不算主线的集数，归入新增的「重点」分类 |
| 原创 → 推理之旅 | 2 | 321–322 为旅游篇第 3 期，旧数据漏标 |
| 原创 → 联动 | 2 | 1059、1096 为 M24 / M25 前传 |

旧数据的 304 话主线全部保留，未降级为漫改。
