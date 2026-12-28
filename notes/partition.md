# 分区大小如何控制？ / Bounding shard sizes

[VSAG #3026](https://github.com/antgroup/vsag/pull/3026) · [Code](https://github.com/antgroup/vsag/pull/3026/files)

![16 vectors, four buckets](../assets/partition.svg)

## 为什么不直接沿中位数切分？ / Why not split at the median?

假设有 17 个向量，每个桶最多装 4 个。需要 5 个桶。若左右分别安排 3 个桶和 2 个桶，且中位数切分恰好把 9 个向量分到右侧，右侧的 8 个位置就不够了。

With 17 vectors and capacity 4, we need five leaves. A median split that assigns nine vectors to the two-leaf side exceeds its capacity of eight. The split rank needs to respect the leaf budget.

## 方法 / Method

1. 给当前节点分配 k = ceil(n / L) 个叶子。Reserve k leaves for n vectors and capacity L.
2. 左子树拿到 ceil(k / 2) 个叶子，其余给右子树。Allocate the extra leaf to the left when k is odd.
3. 沿随机方向投影，按叶子预算选取切分秩。用向量 ID 打破平局。Select the cut by projection rank, breaking ties by vector ID.
4. 递归到单桶。Recurse until each node needs only one bucket.

## 验证 / Checks

对非空输入和正容量，检查每个 ID 恰好出现一次、桶数等于 ceil(n / L)、最大桶不超过 L。当 n ≥ L 时，最大桶不超过最小桶的两倍。特别测试重复向量、全相同向量和刚超过容量的输入。

Check coverage, uniqueness, bucket count and capacity, including identical vectors and inputs just over capacity. For n ≥ L, check that the largest bucket is at most twice the smallest. Balanced sizes alone do not guarantee higher recall or lower latency.

[Balanced k-means proposal · #3516](https://github.com/antgroup/vsag/pull/3516) uses two learned centroids at each split instead of a random direction. Its target bucket sizes differ by at most one.
