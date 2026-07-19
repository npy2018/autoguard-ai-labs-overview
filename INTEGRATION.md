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

## 推荐的比赛演示流程

1. Edge Capture 生成一个急刹车事件包。
2. Fleet Drift 展示在匹配的雨天/城区上下文中，新 OTA 车队分组的行为已经发生变化。
3. Grounded Diagnosis 查询日志、版本变更和配对回放证据。
4. Counterfactual Lab 选择参数回滚实验，并更新根因后验概率。
5. 对于没有明确模块边界的端到端模型，使用 E2E Divergence 展示另一条分析路径。
