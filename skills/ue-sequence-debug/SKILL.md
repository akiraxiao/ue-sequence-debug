---
name: ue-sequence-debug
description: UE5 Sequence 常见问题排查指南。用于解决 Sequencer 中特效、动画、MPC 等问题。包括 Niagara 不显示、MPC 参数失效、复制 Sequence 后异常、动画不播放等场景。
---

# UE Sequence Debug Skill

当用户遇到 UE5 Sequencer 相关问题时触发此 skill。

## 快速索引

| 问题类型 | 参考文件 |
|---------|---------|
| Niagara 特效不显示 | [niagara.md](references/niagara.md) |
| MPC 参数不生效 | [mpc.md](references/mpc.md) |
| 复制 Sequence 后失效 | [copy-sequence.md](references/copy-sequence.md) |
| 动画不播放 | [animation.md](references/animation.md) |

## 通用排查步骤

1. 检查轨道类型（Possessable vs Spawned）
2. 查看绑定状态
3. 检查 Level Visibility
4. 确认 World 设置

## 常见问题模式

### "复制后特效消失了"
- 参考 [copy-sequence.md](references/copy-sequence.md)
- 通常是 MPC 轨道状态或绑定引用问题

### "MPC 改了不生效"
- 参考 [mpc.md](references/mpc.md)
- 检查 Sequencer 里有没有本地覆盖

### "Niagara 特效不播放"
- 参考 [niagara.md](references/niagara.md)
- 检查 Niagara System 绑定和参数
