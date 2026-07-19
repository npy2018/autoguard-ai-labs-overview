# 集成链路

各仓库彼此独立，但接口契约相互兼容：

```text
edge-capture EventPacket（事件包）
        ↓
fleet-drift 上下文评估
        ↓
grounded-diagnosis 基于证据的假设
        ↓
counterfactual-lab 实验结果
        ↓
发布门禁 / 回归工作流
```

对于端到端驾驶技术栈，`autoguard-e2e-divergence` 可提供高影响输入区域、轨迹分布漂移和潜在表示漂移，并将其作为补充证据交给 `autoguard-grounded-diagnosis`。

