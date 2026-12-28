![Fightingzzy · Pixel city at night / 像素夜城](assets/city.svg)

# Fightingzzy · 向量检索与推荐系统

**求职方向 · Search, Ads & Recommendation Algorithms**<br>
[VSAG Contributor](https://github.com/antgroup/vsag/pulls?q=is%3Apr+author%3AFightingzzy) · Operations Research · C++

我的研究背景是运筹学。我关注两个问题：如何把向量均匀分给不同节点，以及如何在有限的推荐位里兼顾相关性与多样性。

I come from operations research. I work on balanced vector partitioning and want to bring the same constraint-aware approach to recommendation ranking.

## 01 / Open source · 开源贡献

### [antgroup / VSAG](https://github.com/antgroup/vsag) · C++ vector search

并行建索引时，向量最多的分区可能拖慢整个任务。我为 VSAG 实现了一个随机投影树分区工具，让每个分区的大小都有明确的上下界。

For parallel index builds, an oversized shard can hold up the whole job. My partitioner chooses each split by the number of buckets needed on either side, keeping shard sizes bounded even for skewed data.

![二维示意：16 个向量沿三个投影切面分成四组，每组四个。Illustration of 16 vectors divided into four equal buckets.](assets/partition.svg)

| Contribution · 算法贡献 | Pull request |
| --- | --- |
| 随机投影树均衡分区 · Random projection tree partitioning | [#3026](https://github.com/antgroup/vsag/pull/3026) <!-- pr:3026 -->🟣 Merged<!-- end:3026 --> |
| 均衡聚类分区工具 · Balanced k-means partitioning | [#3516](https://github.com/antgroup/vsag/pull/3516) <!-- pr:3516 -->🟡 Draft<!-- end:3516 --> |

[分区算法图解与边界条件 · Read the technical note →](notes/partition.md)

## 02 / Next quests · 项目计划

以下是准备探索的方向。 **Planned projects**

- **RecQuest** · 双塔模型生成向量，用 VSAG 召回候选电影。Train a two-tower model and measure recall against exact search.
- **OptiRank** · 在同一批候选上比较贪心、MMR 和整数规划。Compare relevance, diversity and latency under genre constraints.
- **OptiAgent** · 把自然语言要求转为可验证的重排约束。Translate requests into solver constraints and check the returned list.

## 03 / Activity · 开源足迹

[VSAG pull requests](https://github.com/antgroup/vsag/pulls?q=is%3Apr+author%3AFightingzzy) · [GitHub repositories](https://github.com/Fightingzzy?tab=repositories)

<!-- snake -->
