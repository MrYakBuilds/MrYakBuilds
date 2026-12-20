<img align="right" width="96" src="https://mryakbuilds.github.io/fieldnotes-ai/mr-yak.webp" alt="Mr Yak">

# Mr Yak · she/her

我研究多智能体系统与工业视觉中的决策可靠性，关注证据质量、专家调度和人工复核成本。

I build and evaluate AI agents and industrial vision systems. My experiments measure when additional evidence, specialist input or human review improves a decision.

[个人网站](https://mryakbuilds.github.io/fieldnotes-ai/) · [工程笔记](https://mryakbuilds.github.io/fieldnotes-ai/#notes) · [交互实验](https://mryakbuilds.github.io/fieldnotes-ai/learn/)

## 实验选读

**[多智能体调度与能力退化](https://mryakbuilds.github.io/fieldnotes-ai/returns/profiles.html)** · UCI Online Retail II

基于 60 周零售数据，比较固定分工、动态调度和 Qwen3-4B 的选择。动态调度将平均绝对误差从 1.619 降到 1.603，统计区间仍包含零。回放中可以查看每次交接前的证据和交接后的误差。

**[模型自评与查证成本](https://mryakbuilds.github.io/fieldnotes-ai/returns/meta.html)** · Amazon ESCI

在 320 条商品匹配测试记录中，Qwen3-4B 有 171 次自评分数达到 90% 以上，其中 52 次判断错误。实验比较直接回答、补查详情、专家复核和暂缓处理的代价。

**[工业视觉质检与漏检分析](https://mryakbuilds.github.io/fieldnotes-ai/inspection/)** · KolektorSDD

在 399 张图像中按模型评分安排复核。复核预算从 20% 提至 30% 后，多检查了 39 张图像，多发现 2 张缺陷图，仍有 7 张缺陷图未被选中。

[证据检索](https://mryakbuilds.github.io/fieldnotes-ai/scout/) · [长期记忆](https://mryakbuilds.github.io/fieldnotes-ai/returns/memory.html) · [提示词迭代](https://mryakbuilds.github.io/fieldnotes-ai/rsi/) · [售后复核](https://mryakbuilds.github.io/fieldnotes-ai/returns/#desk)
