# 动画不播放问题

## 检查项

1. **动画轨道类型**
   - Animation Track: 播放 Montage 或 AnimSequence
   - Transform Track: 控制 Actor 变换

2. **Animation Asset 是否正确**
   - 检查 AnimSequence/Montage 引用
   - 确认 Asset 没有被移动或删除

3. **时间轴范围**
   - 确保播放区间有内容
   - 检查关键帧位置

4. **Sequencer 设置**
   - Play Rate 是否为 1
   - Loop 是否开启
   - Start/End 时间

5. **World 设置**
   - 确保不是 Paused 状态
   - 检查是否在正确的时间轴上

## 常见原因

1. Animation Asset 引用丢失
2. Play Rate = 0
3. 关键帧范围不对
4. Loop 关闭了

## 调试技巧

1. 拖动时间轴手动播放
2. 在 World 里直接测试 Animation Asset
3. 检查 Animation Blueprint 逻辑
