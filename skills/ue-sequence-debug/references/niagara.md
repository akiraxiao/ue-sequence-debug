# Niagara 特效问题排查

## 特效不显示

### 检查项

1. **轨道绑定类型**
   - Possessable: 需要 World 里有对应 Actor
   - Spawned: 会在播放时自动生成

2. **Sequencer 绑定状态**
   - 看轨道图标：👤 (Possessable) 或 🎲 (Spawned)
   - 检查绑定是否还在

3. **Niagara System 本身**
   - 在 World 里直接放一个测试是否能跑
   - 检查 Parameters 和 Emitters

4. **Visibility**
   - 检查 Level Visibility 轨道
   - 确保特效所在时间点不是 hidden

## 复制 Sequence 后特效消失

1. 检查绑定是否还在
2. 删除特效轨道重新添加
3. 确保 Niagara System 引用正确

## Niagara + MPC

如果特效材质用了 MPC：
- 确保 MPC 轨道没有本地覆盖
- 尝试 Reset to Default
