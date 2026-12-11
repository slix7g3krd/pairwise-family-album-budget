# pairwise-family-album-budget

## 场景

一家四口共用一个共享相簿，妈妈在飞机上加了二十张，落地后只有九张同步过来

## 说明

这是一个业务项目，入口在 mobile/pipeline.py。请根据需求修复现有实现，并保持现有目录结构与接口约定。

## 接口

- prepare(items)：可选的批量预处理。
- process(batch, options=None)：处理一批业务记录，返回与 batch 等长的结果列表。
- reset()：清理跨批状态。
