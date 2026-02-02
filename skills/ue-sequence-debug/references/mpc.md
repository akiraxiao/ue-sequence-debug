# MPC 参数问题排查

## MPC 改了不生效

### 原因
- Sequencer 里可能有本地覆盖
- 复制 Sequence 时 MPC 轨道状态没同步
- World 里其他 Sequence 或 Blueprint 在改同一个 MPC

### 解决方案

1. **Reset to Default**
   - 选中 MPC 轨道 → 右键 → Reset to Default

2. **清除本地覆盖**
   - 找黄色小锁图标
   - 删除被锁定的参数行

3. **删除重建**
   - 删除 MPC 轨道
   - 重新添加一次

4. **World 检查**
   - 确保 Persistent Level 里 MPC 是初始状态
   - 检查其他可能修改 MPC 的 Sequence

## Niagara + MPC

- Niagara 材质引用 MPC 时
- 复制 Sequence 后 MPC 轨道可能锁定了旧值
- 重置 MPC 轨道让 Niagara 读全局值
