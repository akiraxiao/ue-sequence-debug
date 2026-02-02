# UE Sequence Debug Skill

UE5 Sequence 常见问题排查指南。

## 内容

- `SKILL.md` - 主入口 + 快速索引
- `references/` - 详细排查指南
  - `niagara.md` - Niagara 特效问题
  - `mpc.md` - MPC 参数问题
  - `copy-sequence.md` - 复制后失效
  - `animation.md` - 动画不播放

## 使用

在 OpenClaw 中遇到 UE5 Sequencer 相关问题时，此 skill 会被自动触发，提供排查指南。

## 问题类型

- Niagara 特效不显示
- MPC 参数改了不生效
- 复制 Sequence 后特效/动画消失
- 动画不播放

## 安装

```bash
clawdhub install ue-sequence-debug
```

或者手动下载后放到 `skills/` 目录。
