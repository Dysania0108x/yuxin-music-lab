# MIDI 与演奏控制｜MIDI & Performance Control

## Core note data
- Pitch：音高
- Position：起始位置
- Length / Duration：时值
- Velocity：Note On 时的击键力度数据

## Continuous / channel controls
- CC1：常用于 Modulation / Dynamics，具体映射取决于音源
- CC11：Expression，常用于声部内部表达变化
- CC64：Sustain Pedal，常用于延音踏板
- Pitch Bend：连续音高弯曲
- Aftertouch / Channel Pressure：触后压力控制，支持情况取决于控制器和音源

Velocity 与音量不是同一个概念。不同采样音源可能用 Velocity 切换力度采样层或改变音色响应；CC 映射必须查看对应音源说明。
