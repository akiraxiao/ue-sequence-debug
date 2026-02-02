# 复制 Sequence 后问题

## 常见问题

1. 特效不显示
2. MPC 参数失效
3. 动画不播放
4. 绑定丢失

## 原因分析

### 绑定问题
- Possessable Actor 引用可能丢失
- 检查 World 里对应 Actor 是否还在

### MPC 轨道状态
- 复制时可能保留了旧的本地值
- 需要 Reset to Default

### 资源引用
- 改过的东西可能引用了不同版本
- 检查 Niagara System、Material 等

## 排查步骤

1. 打开原 Sequence，对比两边设置
2. 检查特效轨道绑定（👤 或 🎲）
3. 检查 Level Visibility 是否一致
4. 检查 MPC 轨道有没有黄色锁

## 快速修复

1. 删除特效轨道，重新添加一次 Niagara System
2. MPC 轨道 Reset to Default
3. 确保 World 设置一致
