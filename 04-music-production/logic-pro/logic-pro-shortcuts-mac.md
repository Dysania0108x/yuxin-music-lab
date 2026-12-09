# Logic Pro 常用快捷键速查表（Mac）

这是从 Notion 里的快捷键笔记整理过来的版本，主要给自己在 Logic Pro 里做编曲时随手查。先把目前用过、记下来的键位放在一起，之后遇到新的操作再慢慢补。

这份表按 Mac 默认键位整理。Logic Pro 的版本、当前键盘焦点、打开的编辑器，以及自己有没有改过 Key Commands，都可能影响实际结果。标注「需核对」的项目不要直接当成所有窗口都通用的快捷键；可以在 Logic Pro 的「按键命令」里搜索命令名称确认。

整理日期：2026-12-08。原始笔记来自 Notion 页面「Logic Pro｜常用快捷鍵速查表（Mac）」。

<br><br>

**播放、录音与文件**

| 快捷键 | 功能 |
|---|---|
| Space | 播放 / 停止 |
| R | 开始录音 |
| Return | 播放头返回开头 |
| ⌘ S | 保存工程 |
| ⌘ Z | 撤销 |
| ⇧ ⌘ Z | 重做 |
| ⌘ A | 全选当前焦点内的内容 |
| ⌘ C / ⌘ V | 复制 / 粘贴 |
| Delete | 删除选中的内容 |
| C | 循环播放开关 |
| K | 节拍器开关 |
| ⌘ K | Musical Typing（音乐键入） |

<br><br>

**窗口与编辑器**

| 快捷键 | 功能 |
|---|---|
| P | Piano Roll（钢琴卷帘） |
| E | 下方编辑器 |
| X | Mixer（混音器） |
| Y | Library（音色资源库） |
| I | Inspector（检查器） |
| D | 右侧列表编辑器 / Event List（事件列表） |
| A | 自动化显示切换；在 Piano Roll 中的效果依当前焦点而定 |
| B | Smart Controls |
| G | Global Tracks（全局轨道） |
| ⌘ 2 | 打开独立 Mixer 窗口 |
| ⌘ 4 | 打开独立 Piano Roll 窗口 |
| ⌥ K | Key Commands（按键命令编辑器） |

<br><br>

**MIDI 与 Piano Roll**

| 快捷键 / 操作 | 功能 |
|---|---|
| ⌘ A | 选中当前 Piano Roll 里的音符 |
| ⌥ 拖动 | 复制选中的音符或 MIDI Region |
| 拖动音符右边缘 | 修改 Note Length（音符时值） |
| 左右拖动音符 | 修改起始时间 |
| 上下拖动音符 | 修改音高 |
| ⌘ Z | 撤销错误的 MIDI 修改 |
| MIDI Transform → Humanize | 批量微调起点、力度和长度；它不是自动生成演奏表情 |
| MIDI Draw → Note Velocity | 查看 / 编辑力度 |
| MIDI Draw → CC64 Sustain | 查看 / 编辑延音踏板事件 |

<br><br>

**轨道与编曲**

| 快捷键 | 功能 |
|---|---|
| ⌥ ⌘ N | 新建轨道对话框 |
| ⌘ D | 复制轨道设置，具体复制哪些内容取决于命令 |
| ⌘ R | 重复所选 Region / 事件 |
| ⌘ T | 在播放头位置分割；依当前焦点和选取状态而定 |
| S | Solo（独奏）；需核对当前键位与焦点 |
| M | Mute（静音）；需核对当前键位与焦点 |
| Control + M | 静音选中的事件 / 片段；需核对 |

<br><br>

**混音、导出与导航**

| 快捷键 | 功能 |
|---|---|
| X | Mixer（混音器） |
| A | Track Automation（轨道自动化） |
| B | Smart Controls |
| ⌘ B | Bounce（弹跳 / 输出） |
| Z | Zoom to Selection（缩放到选中内容） |
| ⌘ + 方向键 | 部分缩放映射可能因配置不同而变化，需核对 |

这里有些键位在不同窗口里会有不同作用。例如 X 在主窗口里可以打开 Mixer，A 可以切换自动化显示，但具体操作仍然和当前焦点有关。遇到按下快捷键却没有预期反应时，先确认焦点是在主窗口、轨道区还是 Piano Roll，不要马上认定快捷键失效。

<br><br>

**目前自己实际用过的工作流**

1. 选中 MIDI Region，再按 P 打开 Piano Roll，编辑音高和音符时值。
2. 选中轨道后按 Y 打开 Library，换钢琴或其他音色；原来的 MIDI 音符可以保留。
3. 选中音符后，在 Functions / MIDI Transform 里找 Humanize。批量处理前先复制一份 Region 备份，方便比较。
4. 在 Piano Roll 的 MIDI Draw 中选择 Note Velocity，调整音符力度。
5. 如果需要精确查看或修改 CC64 数值，可以打开 Event List（D）查看 Controller 64。原笔记中记录：127 通常表示踏板踩下，0 表示放开。
6. 修改前后按 ⌘ S 保存，并保留原始 MIDI 版本，之后可以 A/B 比较。

<br><br>

**怎么确认自己当前的快捷键**

如果某个键位没有反应，或者和这份表不一样，可以在 Logic Pro 里打开「按键命令 → 编辑」（Key Commands → Edit），搜索对应命令的英文名称，查看当前实际映射。

这份表是方便日常查找的个人速查笔记，不代表所有键位都已经在当前安装版本、所有窗口和所有键盘焦点下逐项测试。尤其是 S、M、Control + M、⌘ T 和 ⌘ + 方向键，使用前最好在自己的 Logic 设置里确认。

参考：[Apple Logic Pro 使用手册](https://support.apple.com/guide/logicpro/welcome/mac)
