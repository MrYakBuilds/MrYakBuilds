<img align="right" width="96" src="https://raw.githubusercontent.com/MrYakBuilds/fieldnotes-ai/main/public/mr-yak.webp" alt="Mr Yak">

# Mr Yak · she/her

我做过中药材图像识别、MRI 分类，后来做了电商。现在我研究 AI 如何核对证据。一张图配错一行标注，或一款商品引用了另一款的规格，模型都可能给出看似合理的答案。

I build small AI experiments you can replay. Try [shifting the annotations by one row](https://mryakbuilds.github.io/fieldnotes-ai/learn/#pair). On 360 digits, the same two classifiers go from **331** correct to **237**.

[个人网站](https://mryakbuilds.github.io/fieldnotes-ai/) · [十节双语实验](https://mryakbuilds.github.io/fieldnotes-ai/learn/) · [代码与复现步骤](https://github.com/MrYakBuilds/fieldnotes-ai/tree/main/labs)

## [Agent 元认知 · 这次匹配，值得再查吗？](https://mryakbuilds.github.io/fieldnotes-ai/returns/meta.html)

我拿 Amazon ESCI 的真实搜索记录做了两轮实验。第一轮，小模型把 640 件商品全判成精确匹配，读完详情仍然没有改判。第二轮换用 4B 模型，另取 640 条记录，比较直接回答、查详情、请商品专家复核和暂缓处理。你可以改变一次误判的代价，看看主控在哪些商品上改变决定。[查看数据与方法](https://github.com/MrYakBuilds/return-ops/blob/main/study/META.md)

## [选择性遗忘 · 两条记忆都说三点，还要查吗？](https://mryakbuilds.github.io/fieldnotes-ai/returns/conflict.html)

如果要还原当时的跨境订单截止时间，最新规则可能给出错误答案。我对照 10 个 IANA 历史版本，在 18 个时区核验 197,280 个正午换算结果。用两份常用日历的预算，比较保留最近版本和保护历史例外，再让 Qwen3-4B 决定何时回查。[查看实验与代码](https://github.com/MrYakBuilds/return-ops/blob/main/study/CONFLICT.md)

## [长期记忆实验 · 规则变了，旧账怎么算？](https://mryakbuilds.github.io/fieldnotes-ai/returns/memory.html)

我用纽约市 TLC 的真实行程记录回放两次收费变化。主控看到连续两天的预测偏差后请求复核，新策略要经过第三天的数据验证。以 2025 年拥堵区费用为例，用新版重算旧账，准确率只有 32.28%。按行程日期和当时可用的版本查询，旧账准确率为 99.80%，最后 28 天为 85.49%。[数据与复现实验](https://github.com/MrYakBuilds/return-ops/blob/main/study/MEMORY.md)

## [主控会主动查证吗？](https://mryakbuilds.github.io/fieldnotes-ai/returns/inquiry.html)

上一次，两张工单的投票结果完全相同，主控无法区分。我让主控按需查原始期限，让系统从每次查证带来的得失中学习。48 张模拟测试单中，我刻意加入了条款漏判。模型自己改写的建议在验证集上有进步，在测试集上却从 36 张分对降到 32 张。我把“何时查”和“怎样核算”拆开。在另一批 96 张模拟工单上，同一套查询策略配合 14B 分对 87 张，配合程序核算分对 96 张。[查看逐单回放与实验设计](https://github.com/MrYakBuilds/return-ops/blob/main/study/INQUIRY.md)

## [主控为什么会分错单？](https://mryakbuilds.github.io/fieldnotes-ai/returns/lead.html)

N03 和 N07 收到的三票完全相同，都只要求补凭证。但 N07 还有两条冲突的退货期限，条款角色漏报了。我在 Colab 上固定三个角色的输出，比较 Qwen3-4B、14B 和固定优先级。两个模型各自复盘、改写三次，其中一版把两条应当拦截的消息送进了正常审批队列，系统自动回滚。 [逐轮输出和复现方法](https://github.com/MrYakBuilds/return-ops/blob/main/study/LEAD.md)

## [多 Agent 实跑与失败复盘](https://mryakbuilds.github.io/fieldnotes-ai/returns/team.html)

一张售后工单少了照片，财务、条款和凭证三个角色却一致建议通过。我用 Colab T4 跑了 Qwen3-4B，保留了角色交接、拦截记录、重试和五次改版的结果。

在第二组 16 张新工单上，三个专业角色分别答对 16、15、16 张，主控只分对 5 张。我事后让相同的角色判断按固定优先级分流，结果是 15/16。这个小样本让我更关注角色之间如何传递决定。 [查看代码与原始输出](https://github.com/MrYakBuilds/return-ops/tree/main/study)

## Return Ops　电商售后项目

一张实付 120 元的订单收到了 76 元和 68 元两笔申请。分别看都成立，同时批准就会超出 24 元。我把这个问题拆成三个可以单独运行、也可以串在一起的项目，2026 年 12 月实现。

| 项目 | 业务问题 | 交付内容 |
| --- | --- | --- |
| [订单对账](https://mryakbuilds.github.io/fieldnotes-ai/returns/#ledger) | 同一订单被重复导入，如何防止重复统计？ | CSV 批处理、SQLite 事务、余额和超额清单 |
| [LangChain 条款检索](https://mryakbuilds.github.io/fieldnotes-ai/returns/#policy) | 新旧退货政策同时存在，如何选择适用版本？ | 市场与日期过滤、双语关键词排序、冲突保留 |
| [LangGraph 售后复核](https://mryakbuilds.github.io/fieldnotes-ai/returns/#desk) | 多人同时操作，如何避免重复审批？ | 三个专业角色、人工审批、版本检查和事件记录 |

[本地部署与测试](https://github.com/MrYakBuilds/return-ops)　公开页面回放合成工单。模型参与复核为可选功能，实际预留需要人工审批，系统不执行支付。

## 2022–2024　硕士阶段

我在 Kaggle 学习和找数据，主要使用天池的中医药数据集。最初从数据采集、清洗和 scikit-learn 分类入手，后来用视觉模型识别、解析中药材图像，也做了 MRI 图像分类。我从 CNN 学到 Transformer，开始尝试将大模型生成的文字与图像标注对齐。

- [资料清洗](https://mryakbuilds.github.io/fieldnotes-ai/learn/#catalog)　编号写法不同，怎样辨认重复记录和冲突标签？
- [MRI 划分](https://mryakbuilds.github.io/fieldnotes-ai/learn/#mri)　为什么随机标签也可能得到满分？另见 [2024 年腰椎 CNN 学习用 Fork](https://github.com/MrYakBuilds/LumbarSpine_CNN)。
- [图文对齐](https://mryakbuilds.github.io/fieldnotes-ai/learn/#pair)　把描述和图像错开一行，再比较融合前后的结果。

## 2025 年 6 月至今　从电商到 Agent

硕士阶段之后，我做了电商。2025 年开始研究大模型和 LangChain。我把商品资料里的一个问题带进了现在的项目。一份规格表即使写得完全正确，它适用的款式、市场和日期也可能与用户的问题不同。

| 阶段 | 学习与实践 | 可以查看的内容 |
| --- | --- | --- |
| 2025 | 大模型、LangChain 和电商场景 | [商品信息核验](https://mryakbuilds.github.io/fieldnotes-ai/learn/#listing)　切换新旧规格，查看证据如何变化 |
| 2026.05 | 生成式搜索 | [学习用 Fork](https://github.com/MrYakBuilds/awesome-generative-engine-optimization) |
| 2026.11 | 自主调研 Agent | [学习用 Fork](https://github.com/MrYakBuilds/Awesome-Autonomous-Research-Agent) |
| 2026.12 | 检索、人工复核与提示词评测 | [Scout](https://mryakbuilds.github.io/fieldnotes-ai/scout/) / [LangGraph](https://mryakbuilds.github.io/fieldnotes-ai/learn/#graph) / [Prompt Lab](https://mryakbuilds.github.io/fieldnotes-ai/rsi/) |

十节实验于 2026 年 12 月整理实现。中药材目录和商品资料使用模拟数据，MRI 划分用合成身份演示，图文对齐用公开手写数字和规则生成的描述。早期学习时间与代码发布日期分别记录。

[Earlier Java work](https://github.com/MrYakBuilds/coolwether) · [Imaging archive and Split Review](https://github.com/MrYakBuilds/Quantum-Ecosystem-for-Efficient-Medical-Imaging) · [Industrial inspection](https://mryakbuilds.github.io/fieldnotes-ai/inspection/)
