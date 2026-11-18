# CIDRViz - CI/CD 工作流可视化工具

## 项目名称
**CIDRViz**

## GitHub Repository Description
Visualize CI/CD pipeline command flows and dependency chains. Understand build failures, optimize pipelines, and track deployment patterns. Native shell integration.

## 项目描述
CIDRViz 解析 CI/CD 日志，生成可视化工作流图，诊断构建问题，优化流水线。

### 核心痛点

1. **构建失败难定位**：日志浩如烟海
2. **依赖关系不清**：无法理清流水线结构
3. **性能瓶颈不明**：不知道哪个步骤耗时
4. **历史模式丢失**：无法学习历史构建模式

## 核心功能

### 1. 流水线可视化 🌊
- 解析构建日志
- 生成步骤依赖图
- 时间线视图

### 2. 失败诊断 🔍
- 自动定位失败点
- 错误传播路径
- 建议修复方案

### 3. 性能分析 📊
- 步骤耗时统计
- 瓶颈识别
- 优化建议

## 使用示例

```python
from cidrviz import CIDRViz

viz = CIDRViz(log_dir="./ci-logs")

pipeline = viz.parse_pipeline("build.log")
viz.generate_graph(pipeline, "pipeline.dot")
viz.analyze_bottlenecks(pipeline)
```

## License
MIT License