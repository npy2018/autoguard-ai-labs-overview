<div align="center">

# 🛡️ AutoGuard AI Labs

### Modular Autonomous Vehicle Anomaly Diagnosis Projects

面向自动驾驶异常捕获、车队漂移、证据化诊断、反事实验证与端到端模型差异分析的五个独立研究型 MVP。

</div>

## 项目概览

AutoGuard AI Labs 将原本“大而全”的异常诊断方案拆分为五个可独立发布、独立演示和独立评审的 GitHub 项目。每个仓库只解决一个关键工程问题，同时可以按照统一数据契约串联为完整闭环。

| 项目 | 解决的问题 | 主要方法 | 仓库 |
|---|---|---|---|
| AutoGuard Edge Capture | 车端低资源异常捕获与证据冻结 | 安全规则、微型自编码器、环形缓存 | [查看仓库](https://github.com/npy2018/autoguard-edge-capture) |
| AutoGuard Fleet Drift | OTA 灰度阶段的车队行为漂移 | BOCPD、Conformal、层级行为指纹 | [查看仓库](https://github.com/npy2018/autoguard-fleet-drift) |
| AutoGuard Grounded Diagnosis | 多 Agent 幻觉与无证据根因推理 | 工具约束 Agent、证据 URI、有界执行 | [查看仓库](https://github.com/npy2018/autoguard-grounded-diagnosis) |
| AutoGuard Counterfactual Lab | 根因假设的可证伪验证 | 贝叶斯实验规划、信息增益、证据分级 | [查看仓库](https://github.com/npy2018/autoguard-counterfactual-lab) |
| AutoGuard E2E Divergence | 端到端驾驶模型的新旧版本差异 | MC Dropout、CKA、Integrated Gradients | [查看仓库](https://github.com/npy2018/autoguard-e2e-divergence) |

## 总体架构

<p align="center">
  <img
    src="docs/assets/autoguard-ai-labs-architecture.png"
    alt="AutoGuard AI Labs overall architecture"
    width="900"
  />
</p>

AutoGuard AI Labs 由五个独立项目组成，并通过统一的事件包、证据 URI、漂移告警、根因假设和反事实实验结果串联为完整闭环。每个项目都可以独立运行和评审，也可以按图中的数据流组合使用。

## 文档导航

- [核心方法选择依据](METHOD_SELECTION.md)
- [五个项目集成方式](INTEGRATION.md)
- [测试结果](TEST_RESULTS.md)

## 仓库定位

本仓库只保存五个项目的总览、方法说明、集成协议和测试结果，不重复保存各子项目源码。所有子项目均以独立仓库形式维护。

## 当前状态

五个项目均为 Competition / Research MVP，目标是展示可运行的工程方法，而不是替代生产级车辆安全验证、法规认证或人工工程审核。

## License

MIT License
