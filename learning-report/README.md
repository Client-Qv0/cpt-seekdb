# 数据库、多模态检索与派生数据的一致性

数据库确定一条记录何时提交、对谁可见。向量数据库进一步要定义候选集合、相似度和搜索误差。把向量用于图文检索以后，系统还得维护向量、索引和源数据之间的版本关系。我们从这三个问题出发，结合 MiniVectorDB 加赛中的故障注入和 TopK 实测，再通过并发排班、文档检索和模型升级考察这些机制的适用边界。商品搜图和 Agent 长期记忆分别用于说明跨模态匹配与事实版本维护。

加赛最后一次提测提交为 `813a59ac4f08a9e47712913d2463e4a29c571b5e`。该提交的 Prompt 材料保留了回滚、强杀恢复和并行 TopK 实验记录。R1、Q7 属于各自的候选实验，版本及复核材料见第 1.4、2.6 节。

## 一、数据库如何确定哪些数据可见

### 1.1 一条 SQL 如何变成读写操作

以商品表为例，主键标识商品，类目和库存参与过滤，向量参与相似度计算。一条“筛选有货商品，再按距离取前十”的查询，先经过解析和名称、类型检查，再由执行计划决定怎样访问数据。比如，计划可以先用类目索引找出一批主键，再检查库存并对剩余行计算距离。类目覆盖了表中大部分行时，大量回表可能抵消索引收益，全表扫描也可能是合理选择。无论访问路径怎样变化，返回的行都要满足同一条查询的过滤、可见性和排序要求。

几种索引解决的问题不同。主键索引回答“这条记录在哪里”，普通索引支持等值和范围等谓词，全文倒排索引从词找到文档，向量索引则帮助找到近邻候选。索引为查询节省工作，也会增加写入、存储与维护成本。更新类目要处理普通索引里的旧键，更新商品图则还要考虑派生向量及其索引何时跟上。 [seekdb 决赛分支的查询与索引示例](https://github.com/oceanbase/seekdb/blob/2026-competition-final/README.md)

验证访问路径时，可以准备同一张商品表的两个过滤条件，一个只命中少数行，一个覆盖大部分行。用 `EXPLAIN` 看优化器选了什么，再用运行时 profile 核对实际路径、访问行数和耗时。估计与实际相差很大时，应检查统计信息和谓词相关性。比如雨具类目的库存分布可能与全表不同，用两个条件各自的平均比例相乘容易估错交集。 [CMU 15-445/645 查询优化讲义](https://15445.courses.cs.cmu.edu/fall2026/notes/15-optimization1.pdf) · [OceanSeek 运行时统计](https://docs.oceanbase.com/oceanseek/display_profile)

### 1.2 写入、提交和恢复是不同的时点

一个数据库可以先把变更追加到日志，再把内存中的状态整理成更适合长期读取的磁盘布局。写前日志（WAL）的原则是让用于恢复的日志先持久化，再允许对应数据页持久化，提交确认也要满足约定的持久化条件。检查点为恢复保留已知状态。在 ARIES 中，分析可利用检查点的信息，而重做仍可能从早于检查点的脏页最早必要日志位置开始。以 OceanBase 的 LSM 存储架构为例，写入先进入 MemTable，冻结后可转储为磁盘上的 SSTable，后续再合并多个版本的数据。加赛原型采用自己的追加日志和检查点。 [ARIES 原论文](https://people.csail.mit.edu/tdanford/6830papers/mohan-aries.pdf) · [OceanBase 存储架构](https://docs.oceanbase.com/oceanbase-database/oceanbase-architecture) · [OceanBase 重做日志](https://docs.oceanbase.com/oceanbase-database/V4.4.2-redo-logs)

例如设备遥测连续写入、偶尔回查历史，先在内存聚合记录、再按批生成有序文件，可以把一部分零散写变成批量写。如果不同层级同时包含同一设备的数据，读取可能要访问多份有序文件，合并过程也会重写历史数据。压测时应记录合并前后每批写入的实际磁盘字节和读延迟。这样才能判断吞吐提升是否来自批量写，以及多付出了多少读写开销。 [O’Neil 等人的 LSM-Tree 原论文](https://dsf.berkeley.edu/cs286/papers/lsm-acta1996.pdf)

ARIES 展示了一个需要区分日志与数据页的例子。它允许尚未提交事务的脏页落盘，也允许事务提交时先持久化日志、稍后再落盘数据页。崩溃后先分析哪些事务尚未结束、哪些页可能需要重做。重做按日志补上尚未反映在数据页中的修改，其中可以包含未提交事务的修改。随后撤销未完成事务，补偿日志则让撤销过程本身也可重做。这解释了为什么数据文件上有一笔修改仍要查提交状态，以及为什么已经提交的数据可以暂时只存在于可重放的日志中。 [ARIES 原论文](https://people.csail.mit.edu/tdanford/6830papers/mohan-aries.pdf)

**加赛实测**覆盖两组实验：一次批量语句失败测试，以及两个时点的强杀对照。

| 加赛实测 | 观察 | 支持的结论 |
| --- | --- | --- |
| 257 行 INSERT 在最后一行失败 | 首块 256 行已应用。大块组已有 1,049,090 字节写入日志文件。失败后日志长度退回语句起点，失败批次无残行，同一事务中前一条成功语句提交并重启后仍可见 | 语句原子性需要覆盖已应用的行和已写出的日志，同时保留前序语句的修改 |
| 写入提交标记前强杀 | 3 次都没有成功回包，重启后都是 0 行 | 这个时点的批次在恢复后不可见 |
| 持久化完成、发出成功回包前强杀 | 诊断记录显示 `fdatasync` 已返回。3 次都没有成功回包，重启后均完整看到 100 行，逐行值一致 | 客户端没有收到确认时，提交状态可能未知。只看是否收到回包，无法决定能否安全重试 |

第一组核对的是日志长度和记录可见性。强杀对照检验了一个初始假设：客户端没收到成功回包，能否按未提交处理？两个时点的回包情况一样，重启结果却分别为 0 行和 100 行，因此应先把提交状态视为未知。应用若要在重连后查证，可以在同一事务里记录唯一业务操作号，再按号查询。实测范围是进程强杀和表内两个时点，外部副作用与重试的幂等性需要另行验证。 [加赛最后一次提测的实验材料](https://github.com/Client-Qv0/cpt-seekdb/blob/813a59ac4f08a9e47712913d2463e4a29c571b5e/agent/conversation.json)

### 1.3 并发时，读到哪个版本由隔离规则决定

假设商品原库存为 5。会话 A 将它改为 4，尚未提交。A 在事务内可以读到自己的修改。在读已提交语义下，会话 B 此时读到已提交的 5，A 提交后 B 的下一条查询可以读到 4。若 B 使用一个继续有效的旧快照，读取则仍以该快照的可见版本为准。MVCC 通过保留多个版本支持这种读取，写写冲突仍需要由锁或冲突检测处理。

例如两个会话一起扣最后一件库存，如果都先读到 1，再各自把库存写成 0，就可能各自都认为扣减成功。改用 `UPDATE product SET stock = stock - 1 WHERE id = ? AND stock > 0`，并把「影响 1 行且事务提交成功」作为扣减成功的条件。冲突时应用还要处理事务失败或重试。这里的关键是让数据库在执行写入时检查条件，这也为后面异步向量的版本校验提供了思路。加赛原型是单客户端，这个两会话例子是对并发语义的推演。 [OceanBase 的 MVCC 与并发控制说明](https://docs.oceanbase.com/oceanbase-database/V4.2.1-data-concurrency-and-consistency-overview)

跨行约束需要另一层保护。假设值班表要求至少留一名工程师。甲乙各自在同一份快照中看到对方在岗，于是各自把自己那行改为离岗。两笔事务修改的是不同记录，快照隔离下可能都提交，最终无人值班。这就是写偏差。可以使用可串行化隔离并处理冲突重试，也可以在班次表维护在岗计数，在同一事务里条件扣减计数并修改个人状态。后一种做法让两笔变更竞争同一条班次记录，并要求所有在岗变更都维护该计数。 [Berenson 等人关于快照隔离和写偏差的论文](https://arxiv.org/abs/cs/0701157)

### 1.4 开发中遇到的问题：大表扫描怎样减少零散读

**加赛实测 · 独立候选。R1 未合入最终提测版本 `813a59ac`。** R1 的 `f533e040` 不是 `813a59ac` 的祖先，最终版 `src/storage.cpp` 也没有 R1 的 512 行暂存、64 KiB 合并间隙和 1 MiB 合并上限。下面的收益对应 R1 候选和各自的测试负载。 [R1 的扫描实现](https://github.com/Client-Qv0/cpt-seekdb/blob/f533e0402eedc54af0392cd14c20594d771f9b88/src/storage.cpp#L793-L830) · [最终提测源码](https://github.com/Client-Qv0/cpt-seekdb/blob/813a59ac4f08a9e47712913d2463e4a29c571b5e/src/storage.cpp)

紧凑视图装不下时，MiniVectorDB 会按主键顺序扫描日志中的行。R1 开发时用 `strace` 观察到，50,000 行的测试表原先每次查询约发出 50,000 次 `pread64`。候选实现先暂存一批记录的位置，把文件内偏移连续或只有小间隔的记录合并到一次读取中，再从缓冲区切出每行，按原来的主键顺序交给查询执行。单个合并区间限制为 1 MiB，向前间隙上限为 64 KiB。按主键相邻的两行如果在日志中物理位置分散，就会更频繁地结束并重新开始读取区间。 [R1 实现与验证报告](https://github.com/Client-Qv0/cpt-seekdb/blob/f533e0402eedc54af0392cd14c20594d771f9b88/validation/r1-coalesced-scan-li-20261113/REPORT.md)

为了看物理布局会不会改变收益，我们对同一份 30,000 行块内乱序数据在 checkpoint 前后分别做了 6 对交替测量。归档记录两边 `(id, v)` 逐行相同，重排后向后跳从 743,200 次降到 0，合并段数从 750,350 降到 2,950。按照团队交接中列出的逐对耗时复算，R1 在重排前**慢 28.8%（0/6 更快）**，重排后**快 37.3%（6/6 更快）**。该结果对应这份数据和两种物理布局。 [布局与逐行比对摘要](https://github.com/Client-Qv0/cpt-seekdb/blob/ea68782a21f89b71a2d2301c54ac3bf1d1b17b8c/agent/conversation.json)

<details>
<summary>复算 30k 布局对照：团队交接记录中的六对耗时</summary>

单位为 ms，每行按列与同一布局下的对应行配对，以 `100 × (1 − 候选 / 基线)` 逐对计算，取中位数。表中保留早期端到端配对口径。恢复和 checkpoint 成本由后续复测单独记录，未从这些逐轮值中统一扣减。公开版本可核对布局与逻辑等价性，逐对耗时来自团队交接记录，原始计时日志的独立归档目前缺失。

| 布局与构建 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| checkpoint 前 · 基线 | 2790 | 2829 | 2961 | 2885 | 2795 | 2796 |
| checkpoint 前 · R1 | 3629 | 3496 | 3534 | 3680 | 3697 | 3738 |
| checkpoint 后 · 基线 | 2646 | 2748 | 2750 | 2730 | 2764 | 2602 |
| checkpoint 后 · R1 | 1697 | 1831 | 1674 | 1631 | 1709 | 1654 |

</details>

同一逻辑数据仅改变物理布局后，候选从落后变为领先，因此采用判断必须考虑具体扫描路径与布局。我们保留 R1 为独立候选。作为补充，10,000 行参考负载命中紧凑视图，20 对原始 JSON 的查询耗时降幅中位数为 **3.72%**，候选 **12/20** 对更快。 [10k 参考负载的 20 对原始测量 JSON](https://github.com/Client-Qv0/cpt-seekdb/tree/f533e0402eedc54af0392cd14c20594d771f9b88/validation/r1-coalesced-scan-li-20261113/reference)

### 1.5 日常办公：报销提交超时，重复点击产生两张单

**设计推演。**

办公室里很容易遇到这种情况。员工在手机上提交报销单，页面一直转圈，于是再点一次。第一笔可能已经入库，只是响应在返回途中丢失。排查时按员工和提交标识关联请求日志及落库记录，确认是同一次提交被重试，还是用户确实录了两份单。仅在前端禁用按钮只能覆盖一部分操作路径。

客户端可为一次提交生成请求号，把 `(employee_id, request_id)` 设成唯一约束。重试时核对金额和附件等内容，一致则返回原单号，内容不同则提示冲突。通知和付款还要按相同业务操作分别去重。 [Stripe 的幂等请求设计](https://docs.stripe.com/api/idempotent_requests)

## 二、向量数据库如何定义检索正确性

### 2.1 把内容表示成可比较的向量

**外部资料。**

Embedding 把文本或图像映射成向量。以 CLIP 为例，文本和图片分别由对应的编码器处理，通过配对训练把匹配的图文映射到可比较的空间。因此「带防雨罩的通勤背包」有机会匹配到对应图片，即使数据库里没有同样的文字描述。向量维度一致只是形状相同，跨模型或跨版本比较还需要确认表示空间和度量兼容。 [CLIP 原论文](https://proceedings.mlr.press/v139/radford21a.html)

L2 衡量欧氏距离，余弦相似度衡量方向的一致程度，内积同时受方向和模长影响。向量都归一化为单位长度时，平方 L2 等于 `2 − 2 × 内积`，所以按 L2 升序和按余弦相似度降序会给出相同的数学排序。实际实现仍需定义浮点误差和并列规则。以 Faiss 为例，L2 索引返回的是平方欧氏距离，排序时可以直接比较平方值，需要输出欧氏距离时再开方。MIPS 指按最大内积找邻居，既可以精确求解，也可以用近似方法加速。 [Faiss 的距离度量说明](https://github.com/facebookresearch/faiss/wiki/MetricType-and-distances)

用两个文档向量就能看出差异。设查询为 `q=(1,0)`，候选为 `A=(10,10)` 和 `B=(2,0)`。内积得分分别为 10 和 2，A 排在前面。余弦相似度分别约为 0.707 和 1，B 排在前面。即使精确扫描，改度量也会改变真值。因此比较不同 ANN 索引时应固定模型、预处理和度量，再单独评估模型选型对业务相关性的影响。

### 2.2 候选集合确定后，再谈精确与近似

设商品按距离由近到远依次为 A、B、C、D。A 和 B 缺货，C 和 D 有货。取全表前两名再检查库存会得到空集。在有货集合中取前两名，则应返回 C 和 D。这个例子里，过滤规定的是答案必须来自哪个集合。执行引擎可以重排物理操作，但最终需要遵守这条语义。

![全表先取两条会选中缺货的 A 和 B，在有货集合内取两条会返回 C 和 D](images/filtered-topk.png)

精确扫描可以逐个计算合格候选的距离，用大小为 K 的堆保留最优结果。若优化能证明某个候选的距离下界已严格大于当前第 K 名的距离，也可以安全略过精算。相等时还要考虑主键决胜。ANN 则容许用有限的索引搜索换性能。以 HNSW 为例，它从较稀疏的高层图导航，再在底层搜索候选。扩大搜索宽度通常会增加探索和距离计算，可能改善召回。过滤很严格且命中集合很小时，可以直接精扫过滤结果。先搜再过滤的近似方案，需要验证实际返回条数及相对过滤后真值的召回，尤其要关注候选预算不足的情况。 [HNSW 原论文](https://arxiv.org/abs/1603.09320)

IVF 则先按聚类中心把向量分桶，查询时只探测一部分相关桶，再在桶内找近邻。如果真正最近的点落在未探测的桶里，末端的精确重排也找不回它。HNSW 的搜索宽度和 IVF 的探测桶数都可用来调节候选预算，应结合具体数据分布测试。OceanSeek 的官方文档还给出了前置过滤、过滤后暴力搜索和后置过滤等执行方式。用相同的过滤条件生成精确真值，才能比较这些路径的实际影响。 [OceanSeek 向量索引](https://docs.oceanbase.com/oceanseek/vector-index-overview) · [HYBRID_SEARCH 搜索参数](https://docs.oceanbase.com/oceanseek/hybrid_search)

向量维度高、内存吃紧时，IVF 还可以结合乘积量化（PQ）。它把一个向量拆成多个子空间，每段以码本编号表示，库向量因而可以用更短的编码保存。压缩近似距离本身也会产生排序误差。想区分误差来自哪里，可以分别比较原向量全扫、同一批候选用原向量重排、同一批候选用 PQ 近似打分。过滤也可以进入索引的设计。Filtered-DiskANN 在构图时同时利用向量位置和标签，以改善按标签导航的能力。论文实验主要讨论单标签过滤，多条件组合仍要单独测试。 [PQ 原论文](https://doi.org/10.1109/TPAMI.2010.57) · [Filtered-DiskANN 原论文](https://harsha-simhadri.org/pubs/Filtered-DiskANN23.pdf)

### 2.3 用独立真值检查并行 TopK

**加赛实测。**

加赛的一个反例构造了 1,025 个候选。唯一最近的 `id=1024` 在候选末尾。接下来有五条等距行，`100、101` 在前一片，`544、545、546` 在后一片。独立参考对合格记录重算距离，并按「距离、主键」排序。取前五名应返回 `1024、100、101、544、545`。

宽度 1 和宽度 2 都返回这个顺序，距离与独立参考逐位一致。诊断计数也确认宽度 1 未进入并行路径，宽度 2 进入了一次。这个用例同时检查了末尾候选是否漏扫、跨切片的等距行是否按主键决胜，以及测试确实走到了目标路径。如果每片按同一全序保留本地前 K 名，片内未入选的行前面已经至少有 K 个更优候选，因此它也不可能进入全局前 K。实现还需保证各片候选覆盖完整，且剪枝规则保留可能胜出的行。 [加赛最后一次提测的实验材料](https://github.com/Client-Qv0/cpt-seekdb/blob/813a59ac4f08a9e47712913d2463e4a29c571b5e/agent/conversation.json)

**合并层小实验。** 原用例的等距候选恰好前片主键更小，因此错误地按片序决胜也可能通过。把距离为 1 的主键 40 放在前片，主键 20 放在后片，将 K 设为 1。Python 对照中，仅按距离合并返回 40，按 `(距离, 主键)` 合并返回 20。这样能单独检验并列决胜；输入是人工排列的切片，结论限于合并层模型。 [脚本和输出](#sqlite-reproduction)

### 2.4 Recall、QPS 和 P99 要在同一负载下读

本文的加赛对照采用严格 ID Recall。先在合格且可见的记录中按「距离、主键」计算真值 TopK，再数近似结果命中了多少个不同的真值 ID，分母为 `min(K, N)`。若 K=1 且 A、B 等距，主键规则选 A，那么返回 B 的严格 ID Recall 为 0；使用距离阈值的评估可以把 B 算作命中。空集合单测是否正确返回空，违反过滤条件单记为正确性失败。用户是否觉得搜出的商品合适，还需要相关性标注。 [ANN-Benchmarks 的召回口径](https://arxiv.org/html/1807.05614#S2.SS1)

QPS 是单位时间内完成的查询数，P99 表示约 99% 的请求在该延迟以内完成。增大索引搜索宽度可能提高 Recall，同时增加计算和排队。比较时固定数据、距离度量、K、查询集、预热和发压方式，分开报告有过滤和无过滤。固定到达速率时，可同时观察成功 QPS、超时率和 P99；按固定并发数发压时，慢请求会延迟下一次发送，要注明这种闭环口径。再扫描搜索宽度或探测桶数，从满足召回要求的配置中比较资源和延迟代价。 [ANN-Benchmarks 论文](https://arxiv.org/abs/1807.05614)

以企业文档为例，可以把查询按三种意图分组：查精确料号、用自然语言查故障描述、按权限查特定文档集。第一组适合检验关键词匹配，第二组可以检验表述变化下的语义检索，第三组还要检查权限违规是否为零。先比较全文、向量和融合三条路径，再在人工分级标注上报告 nDCG@K，检查更相关的文档是否排得更靠前。ANN 的 Recall@K 仍用同度量的精确近邻计算。这样的分组可以解释为什么一个索引的近邻召回提高了，最终找到正确手册的比例却未必同步提高。 [BEIR 跨数据集检索评测论文](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/hash/65b9eea6e1cc6bb9f0cd2a47751a186f-Abstract-round2.html)

### 2.5 迁移到 Agent 长期记忆

**设计推演。**

「这个饼干我能不能吃」可能很难通过相似度找回先前记录的过敏信息。可用来自认证会话的 `user_id` 直接查当前关键限制，再用向量检索补找相关历史。对会更新的属性，记录生效时间和入库时间，同时支持更正与撤回。回归用例应覆盖漏掉关键记录、取错版本、混入他人记录以及证据不足。 [LongMemEval 的时间推理、知识更新与拒答评估](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html)

### 2.6 开发中遇到的问题：向量内核通过单测，端到端收益没有复现

**加赛实测 · 本地候选。**

我们试过让 AVX2 在一组 8 个候选上直接返回一个位掩码，省去把整数分数逐个取出再比较的工作。正确性测试特意让分数等于阈值，确认这类行会进入精算。还测试了乱序候选和非 32 对齐维度，避免测试只覆盖主路径。候选通过 9 项 Release 测试，40 组配对的完整有序回包摘要均与对照一致。

配对负载固定为 10,000 行、128 维、1,000 条 TopK-10 查询，半数为等值过滤。每组用两次相同基线运行之总查询耗时的几何平均作为对照。先按「混合请求耗时中位降幅至少 3%」判断是否采用。首轮达到门槛，确认轮只降 **1.60%**，所以保留了正确性结论，候选退出采用路径。这个反例让我们把判断依据从首轮达标改成相同负载下独立复测也达标。 [40 组逐轮测量字段与复算口径](#q7-pairs)

| 同一负载下的观察 | 首轮 20 组 | 确认轮 20 组 |
| --- | ---: | ---: |
| 查询耗时配对降幅中位数 | 3.40% | 1.60% |
| 候选更快的组数 | 17/20 | 16/20 |
| 聚合查询 QPS 中位数，对照 → 候选 | 8,973.9 → 9,236.0 | 8,864.6 → 9,115.7 |
| 完整有序回包摘要一致 | 20/20 | 20/20 |

这里的 QPS 是 1,000 条查询除以两类查询阶段的累计耗时，范围只包括已计时的查询，不含写入、准备阶段或并发饱和测试。归档可复算这些统计，完整复跑还需要本地保存的候选补丁与 benchmark 驱动。确认轮另有旧基线运行，两轮差异的原因仍待定位。累计耗时无法还原逐请求 P50/P99。回包摘要证明候选与基线一致，这组未逐请求对独立真值计算 Recall。优化目标是精确模式的粗筛成本，因此未对 ANN 参数做扫描。第 2.3 节的独立真值校验属于另一组实验。 [Q7 实验归档与环境](https://github.com/Client-Qv0/cpt-seekdb/blob/5228dbfd66aee4d9b8df57ce105fe193f08f3fab/validation/q7-survivor-mask-li-20261116/REPORT.md)

遇到线上或集成环境中的慢查询，可以把这套方法迁移到可观测的查询阶段。先用固定输入复现，再查看实际过滤路径、候选数量、过滤时间和索引搜索时间，最后用同一请求集测端到端 P99。OceanSeek V4.6.3 的 `DISPLAY_PROFILE()` 提供路径、候选和各阶段耗时字段。并行线程的累计耗时可能高于查询墙钟，部分阶段耗时也互相包含，因此不应直接相加作为端到端结果。 [OceanSeek 向量查询的执行统计](https://docs.oceanbase.com/oceanseek/display_profile)

<a id="q7-pairs"></a>

<details>
<summary>复核 Q7：40 组逐轮计时字段和回包摘要</summary>

下表从本地归档 `q7-survivor-mask-20261116` 的两批 `round-*.json` 直接提取。`base` 与 `repeat` 是同一基线的两次测量，`mapped` 是掩码候选。每次运行的查询总耗时是相应的过滤与无过滤纳秒值之和。设两个基线总耗时为 A1 和 A2，候选为 B，配对降幅为 `100 × (1 − B / sqrt(A1 × A2))`。QPS 以 `10^12 / 查询耗时（ns）` 计算后逐批取中位数，对照组使用上述几何平均。正降幅计作候选胜出。

本地基线二进制 SHA-256 为 `08911f705de0c0430890613c10314f11c91563cf0bf2afbcbde4891ef6c01580`，候选为 `f64dc43d6d0bb738a2cdcead6d849fdc62f8af90dd1b20b138659cf181a24ae6`。为压缩表格，回包 SHA-256 用下列编号表示。

- 1 对应 `a26a75bea3492152b0dc568e573648adfcfb6bd3cffb63e5915fa067fe645fd4`
- 2 对应 `cf6b13e64a3906c45d5b586871c6fbd4b1763f6af8ab25e795d240022f2f5e80`
- 3 对应 `9761ba66df880d3d7f63caba6e3a404871cb7642cc14aaebfcb0468fa6c2e52c`

```csv
phase,round,seed,base_filtered_ns,base_unfiltered_ns,repeat_filtered_ns,repeat_unfiltered_ns,mapped_filtered_ns,mapped_unfiltered_ns,base_hash_id,repeat_hash_id,mapped_hash_id
candidate-ab,1,3179,52754198,62055096,49522498,58828098,55714499,62996596,1,1,1
candidate-ab,2,3181,52509295,61281299,57489696,67000599,51836499,59130196,2,2,2
candidate-ab,3,3187,50961298,59750199,52293698,61344699,51824798,58539398,3,3,3
candidate-ab,4,3179,51849499,59541697,51330798,60491297,49862197,58473797,1,1,1
candidate-ab,5,3181,51801800,60376700,49342500,57520800,50988200,59037900,2,2,2
candidate-ab,6,3187,51556400,60426700,51069900,59622500,49903000,58304900,3,3,3
candidate-ab,7,3179,52888400,60127600,51596300,58908000,49823100,56560200,1,1,1
candidate-ab,8,3181,48860600,57529101,51442500,60479100,47445200,52563000,2,2,2
candidate-ab,9,3187,52896700,60191801,51887300,61262600,48215000,55124300,3,3,3
candidate-ab,10,3179,52134700,61535201,48836800,56789401,48447500,55243902,1,1,1
candidate-ab,11,3181,48868101,56634800,51636900,60246401,50470901,58506901,2,2,2
candidate-ab,12,3187,49441801,55946500,52099798,60361997,50510295,58085898,3,3,3
candidate-ab,13,3179,52329197,58994196,50266600,57535894,50857798,58470097,1,1,1
candidate-ab,14,3181,49622399,57870095,51595298,60342896,49661397,57443096,2,2,2
candidate-ab,15,3187,52874096,61960898,52683795,61327499,49481598,57421798,3,3,3
candidate-ab,16,3179,50482699,59056400,52214000,60277700,48349400,56194900,1,1,1
candidate-ab,17,3181,50088300,59596500,52754000,62298000,51265000,59127100,2,2,2
candidate-ab,18,3187,52889400,61013600,53141300,60785399,50640600,57404199,3,3,3
candidate-ab,19,3179,53796200,60898899,51424699,60640300,50897399,58084700,1,1,1
candidate-ab,20,3181,49331201,57358301,52494001,61223500,47539300,55437702,2,2,2
candidate-confirm,1,3179,51967699,57501799,50662505,59544203,50679002,58607405,1,1,1
candidate-confirm,2,3181,52346104,60650603,54543102,63412604,51135203,59202904,2,2,2
candidate-confirm,3,3187,53523304,61876703,52151401,59404904,60331602,68005702,3,3,3
candidate-confirm,4,3179,57908915,65325815,54905603,63090803,59393904,68141704,1,1,1
candidate-confirm,5,3181,61177419,70466027,49978818,57417017,58232820,65537119,2,2,2
candidate-confirm,6,3187,49539015,57488619,50951821,59875013,51576315,59641815,3,3,3
candidate-confirm,7,3179,51956600,59918500,53017100,61930200,48854300,55335600,1,1,1
candidate-confirm,8,3181,51800800,60458800,52212100,60848900,49445500,57588800,2,2,2
candidate-confirm,9,3187,51394200,59719100,50601700,58266400,50556500,57781500,3,3,3
candidate-confirm,10,3179,50788501,57580001,52540100,61785700,50376800,59309499,1,1,1
candidate-confirm,11,3181,52418000,60333401,52859400,60519800,49107302,56406300,2,2,2
candidate-confirm,12,3187,53480900,61079301,49533502,57259900,51828502,58103400,3,3,3
candidate-confirm,13,3179,53264900,61150001,52211701,59305801,51464401,60339401,1,1,1
candidate-confirm,14,3181,49808601,55538201,52623300,61325502,50585601,58012100,2,2,2
candidate-confirm,15,3187,53039600,61849301,51127801,60738500,48434001,56963701,3,3,3
candidate-confirm,16,3179,55768601,63758400,51905301,59820000,51227700,58488301,1,1,1
candidate-confirm,17,3181,52922302,60903102,49729901,57065601,51174602,57083501,2,2,2
candidate-confirm,18,3187,50564602,57644502,53906601,62140502,49517101,57261902,3,3,3
candidate-confirm,19,3179,53892002,62698402,52828502,61831001,52950502,60709702,1,1,1
candidate-confirm,20,3181,52380706,60216405,51913905,60384104,51991407,58125804,2,2,2
```

</details>

### 2.7 团队 Agent：为什么周报用了别的项目模板

**设计推演。** 项目 A 在 3 月换周报模板，7 月才补录 1 月的旧模板。按入库时间取最新会拿错。应从已授权会话取得项目范围，按属性和目标日期查询生效版本。如果要回答「截至 6 月系统掌握了什么」，还需用入库时间排除 7 月补录的数据。向量检索可用于「上次压测为什么推迟」这类问题，从授权范围内找会议纪要并带回来源。

## 三、多模态 AI 列如何维护和恢复

| 内容 | 证据层级与范围 |
| --- | --- |
| 加赛回滚、进程强杀、并行 TopK | **加赛实测**，记录保存在最终提测 `813a59ac` 的材料中 |
| R1 合并读和 Q7 幸存掩码 | **加赛实测**，独立候选。本节前的测量仅归属于各自负载和候选，R1 未合入最终提测版 |
| 事务写回、版本校验、租约重领、陈旧候选与切换位点 | **SQLite 小实验**，用字符串、候选表和有序变更表验证确定性交错，完整脚本及输出见第 3.3 节 |
| Change Stream、HNSW 和语义索引 | **外部资料**，以官方产品资料和原论文为依据 |
| 真实模型调度、索引追平和重建切换 | **设计推演**，给出待验证的边界与判据 |

### 3.1 从商品图片到混合检索

**外部资料。**

商品表保存主键、标题、类目、库存和图片引用。图片向量作为派生数据，关联到具体的图片版本和模型版本。稳定的图片对象版本也很重要。同一个 URL 的内容可能被覆盖，异步任务应当拿到对应版本的对象或校验内容摘要，才能确认算的是哪张图。

OceanSeek 的语义索引文档给出了从图片 URL 自动生成向量、再用文字查图的实例，并为图片索引列出异步和手动刷新模式。 [OceanSeek V4.6.3 语义检索](https://docs.oceanbase.com/oceanseek/semantic-search)

**设计推演。** 本文把 `image_source_version` 定义为图片模型输入的版本。图片对象或任何改变模型输入的字段发生变化时，该版本递增。库存和类目在本例中只用于过滤，所以单独修改它们时保持图片源版本。模型升级由独立的 `model_version` 标识。

用户输入「雨天通勤背包」时，可以把文本编码后在图片向量索引上搜索，同时在标题和描述的全文索引上查型号、品牌等词。类目、库存和访问条件约束两路候选。两路排序分数的量纲可能不同，可以用倒数排名融合（RRF），对每路中排名为 $r$ 的候选累加 $1/(c+r)$，按总分排序。同一商品在两路都排得靠前，就能积累两路贡献。融合只能处理已经被召回的候选，因此每路候选数和过滤条件仍会影响结果。若用于 RAG，生成模型再使用搜出的证据回答，答案质量还取决于证据是否相关、充分。 [seekdb 混合检索示例](https://github.com/oceanbase/seekdb/blob/2026-competition-final/README.md) · [RRF 原论文](https://doi.org/10.1145/1571941.1572114)

同一种检索设计用于设备手册时，索引的粒度也要重新选。单靠 OCR 文本，可以按型号快速定位页码，但表格行列的对应关系可能在抽取时丢失。ColPali 直接从页面图像生成多个向量，并在查询时做细粒度匹配，能为版式和插图保留更多信息，同时需要维护和比较更多向量。若同时做两路检索，可以先把候选统一到「文档 ID、文档版本、页码」再融合，避免同一页的多个片段占去多个名额，返回答案时也能回到原页核对。 [ColPali 论文与 ViDoRe 评测](https://arxiv.org/abs/2407.01449) · [多模态 RAG 综述](https://aclanthology.org/2025.findings-acl.861/)

### 3.2 把模型调用移出写事务，用版本校验保护写回

**设计推演。**

一种简单做法是同步生成向量，等源数据和派生数据都准备好再提交。它可以提供更直接的可见性语义，但模型调用的延迟和失败可能拖住写路径。我们为商品换图案例选择异步维护，允许新图提交后短时间没有可检索的新图向量。下面是拟议设计。

1. **提交源记录和任务。** 在同一数据库事务中更新图片引用和 `image_source_version`，并插入待处理任务。事务回滚时，两者一起撤销。任务记录包含商品主键、记录代次、图片源版本和目标模型版本。这个做法借鉴了事务发件箱，把待处理任务和业务更新一起持久化。 [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
2. **在事务外计算。** 后台执行器读取已提交的任务，用对应版本的图片生成向量。任务处理可能超时或重试，完成顺序也可能不同于提交顺序。
3. **在短事务里检查并发布。** 写回时原子检查当前记录仍存在，且记录代次、源版本和目标模型版本与任务相符。通过时才写入向量并更新状态。以这些字段组成的键去重，同一个任务重放只产生一份当前可用的结果。若任务表与向量表共用数据库事务，可原子提交结果和完成状态。
4. **查询检查派生版本并继续取候选。** 回表时按同一查询快照检查代次、图片源版本、模型版本和业务过滤，结果按当前记录去重。候选淘汰后可继续索引内过滤或分批取候选。向量已经生成但尚未进索引时，再考虑等待或对未索引部分做精确补查。

**候选被旧版本占满时也要补取。** 设索引按距离依次返回 A 旧版、B 当前版、A 当前版，两个当前向量都已在索引里，K 为 1。脚本中的最小对照显示，取一个再验版本会返回空，继续取下一个才能返回 B。这时只补查未入索引的行没有用。精确模式下，只有候选按最终全序到来或能证明剩余候选无法胜出，才能提前停止。ANN 模式可设置扩搜预算，耗尽时按接口约定回退或报告结果不完整。 [模型对照与运行输出](#sqlite-reproduction)

例如商品先提交图片 `v1`，再提交 `v2`，而 `v2` 的任务先算完。此时写入 `v2` 后，即使 `v1` 任务返回，它在条件写回时也会因为源版本不匹配被拒绝。如果商品删除后又用同一主键创建，新的记录代次与旧任务不同，即使源版本号重新从 1 开始也不会误认。模型升级同样要按版本隔离向量和索引，查询使用与该索引相匹配的模型。

![商品先后提交 v1 和 v2，v2 先完成且成功写回，迟到的 v1 被拒绝](images/ai-column-versioning.png)

**外部资料。** seekdb 决赛分支 README 描述的 Change Stream 从重做日志获取已写入数据的变更，由增量与快照索引共同服务检索。本节的设计还需要处理更早的一个阶段，即模型生成向量后，任务表和条件写回如何确认它属于当前图片。 [seekdb 决赛分支的异步索引说明](https://github.com/oceanbase/seekdb/blob/30a2eac120eb1cbd72fcde64eea02b088cac8e71/README.md#why-seekdb-for-agents)

### 3.3 用事务模型验证乱序与重试

**SQLite 小实验。** [完整复现脚本和运行输出](#sqlite-reproduction)

我们用 SQLite 3.50.4 的临时磁盘数据库执行小实验，启用 WAL 和 `synchronous=FULL`。一张表保存当前商品的代次、源版本、模型版本和派生值，另一张表保存以这组版本标识为键的任务。用字符串代表模型输出，并手动安排任务完成顺序。任务提交和派生结果发布分别用本节描述的事务边界。

```sql
UPDATE product SET image_vector = ?
WHERE id = ? AND generation = ? AND image_source_version = ?
  AND model_version = ? AND image_vector IS NULL
```

新版本在提交时把自己的派生值置空。上述条件更新只允许对应版本首次发布，影响 1 行时在同一事务标记任务已完成。实际观察如下。

| 检查 | SQLite 本地实测 |
| --- | --- |
| 对照组仅按商品主键更新 | v2 已写入后执行 v1，当前派生值被覆盖为 v1 |
| 按主键、代次和版本更新 | v2 更新 1 行，迟到的 v1 更新 0 行，v2 为 `done`，v1 为 `stale` 且不能再领取 |
| 更新至 v3 后回滚 | 商品仍为 v2，v3 任务行数为 0 |
| 删除后用同一主键重建 | 新记录代次为 2，旧代次任务更新 0 行，新记录的派生值仍为空 |
| 源版本相同、目标模型升级 | 旧模型任务更新 0 行 |
| 写回提交后让工作进程直接退出，再重开数据库重放 | 重放更新 0 行，首次提交的派生值和任务完成状态都可读 |
| 领取后未完成，关闭连接再重开，推进模拟时钟 | 到期前无法重领。到期后尝试号从 1 增至 2，旧尝试更新 0 行，新尝试更新 1 行 |

实验验证了单库事务中的版本校验、任务终态和过期租约重领。真实模型调用、多 worker 调度和实际向量索引的可见性仍需在目标环境验证。

<a id="sqlite-reproduction"></a>

<details>
<summary>复核版本校验、任务租约、索引交接和 TopK 对照</summary>

将代码保存为 `sqlite_reproduce.py`，执行 `python sqlite_reproduce.py`。脚本使用 Python 标准库和临时 SQLite 数据库。租约时间为可控的测试时钟，两连接用确定的语句顺序复现交错，索引用候选表和有序变更表模拟。

```python
"""Reproduce the report's deterministic SQLite and TopK counterexamples."""
import os
import sqlite3
import subprocess
import sys
from contextlib import closing
from heapq import merge
from itertools import islice
from pathlib import Path
from tempfile import TemporaryDirectory

SCHEMA = """
CREATE TABLE product(id INTEGER PRIMARY KEY, generation INTEGER,
    image_source_version INTEGER, model_version INTEGER, image_vector TEXT);
CREATE TABLE task(id INTEGER, generation INTEGER, image_source_version INTEGER,
    model_version INTEGER, state TEXT NOT NULL DEFAULT 'pending',
    attempt INTEGER NOT NULL DEFAULT 0, lease_until INTEGER NOT NULL DEFAULT 0,
    PRIMARY KEY(id, generation, image_source_version, model_version));
"""
PUBLISH = """
UPDATE product SET image_vector = ? WHERE id = ? AND generation = ?
  AND image_source_version = ? AND model_version = ? AND image_vector IS NULL
"""
CURRENT = "SELECT generation, image_source_version, model_version, image_vector FROM product"
TASK_KEY = "id=? AND generation=? AND image_source_version=? AND model_version=?"
V1, V2, V3, BEFORE_DELETE, RECREATED, NEW_MODEL = (
    (7, 1, 1, 1), (7, 1, 2, 1), (7, 1, 3, 1), (7, 1, 4, 1), (7, 2, 4, 1), (7, 2, 4, 2)
)


def stage(db, key):
    db.execute("INSERT OR REPLACE INTO product VALUES (?, ?, ?, ?, NULL)", key)
    db.execute("INSERT INTO task(id,generation,image_source_version,model_version) VALUES (?,?,?,?)", key)


def claim(db, key, now):
    with db:
        row = db.execute(f"""UPDATE task SET state='running', attempt=attempt+1, lease_until=?
            WHERE {TASK_KEY} AND (state='pending' OR (state='running' AND lease_until<=?))
            RETURNING attempt""", (now+10, *key, now)).fetchone()
    return row[0] if row else None


def publish(db, key, attempt, now, value):
    with db:
        db.execute("BEGIN IMMEDIATE")
        owned = db.execute(f"""SELECT 1 FROM task WHERE {TASK_KEY}
            AND state='running' AND attempt=? AND lease_until>?""", (*key, attempt, now)).fetchone()
        if not owned:
            return 0
        rows = db.execute(PUBLISH, (value, *key)).rowcount
        current = db.execute(f"SELECT 1 FROM product WHERE {TASK_KEY}", key).fetchone()
        db.execute(f"UPDATE task SET state=? WHERE {TASK_KEY}", ("done" if current else "stale", *key))
    return rows


def state(db, key):
    return db.execute(f"SELECT state FROM task WHERE {TASK_KEY}", key).fetchone()[0]


def transaction_cases(path):
    with closing(sqlite3.connect(path)) as db:
        assert db.execute("PRAGMA journal_mode=WAL").fetchone() == ("wal",)
        db.execute("PRAGMA synchronous=FULL")
        db.executescript(SCHEMA)
        with db:
            stage(db, V1)
        assert claim(db, V1, 0) == 1
        with db:
            stage(db, V2)
        assert claim(db, V2, 1) == 1
        assert (publish(db, V2, 1, 2, "v2"), publish(db, V1, 1, 2, "v1")) == (1, 0)
        assert db.execute(CURRENT).fetchone() == (1, 2, 1, "v2")
        assert (state(db, V2), state(db, V1), claim(db, V1, 20)) == ("done", "stale", None)
        print("out_of_order: affected=1,0; vector=v2; v2=done; v1=stale; reused=None")
        db.execute("SAVEPOINT control")
        db.execute("UPDATE product SET image_vector='v1' WHERE id=7")
        assert db.execute(CURRENT).fetchone()[-1] == "v1"
        db.execute("ROLLBACK TO control")
        db.execute("RELEASE control")
        assert db.execute(CURRENT).fetchone()[-1] == "v2"
        print("id_only_control: vector=v1; savepoint restored v2")
        db.execute("BEGIN")
        stage(db, V3)
        db.rollback()
        assert db.execute(CURRENT).fetchone() == (1, 2, 1, "v2")
        assert db.execute("SELECT count(*) FROM task WHERE image_source_version=3").fetchone() == (0,)
        print("rollback: source=2; vector=v2; v3_tasks=0")
        with db:
            stage(db, BEFORE_DELETE)
        assert claim(db, BEFORE_DELETE, 0) == 1
        with db:
            db.execute("DELETE FROM product WHERE id=7")
            stage(db, RECREATED)
        assert publish(db, BEFORE_DELETE, 1, 2, "old_generation") == 0
        assert state(db, BEFORE_DELETE) == "stale"
        assert db.execute(CURRENT).fetchone() == (2, 4, 1, None)
        print("recreate: affected=0; generation=2; vector=NULL")
        assert claim(db, RECREATED, 0) == 1
        with db:
            stage(db, NEW_MODEL)
        assert publish(db, RECREATED, 1, 2, "old_model") == 0
        assert state(db, RECREATED) == "stale"
        print("model_switch: old_model_affected=0")
    child = subprocess.run([sys.executable, __file__, "--commit-and-exit", str(path)])
    assert child.returncode == 19
    with closing(sqlite3.connect(path)) as db:
        assert publish(db, NEW_MODEL, 1, 2, "duplicate") == 0
        assert db.execute(CURRENT).fetchone()[-1] == "new_model"
        assert db.execute("SELECT state FROM task WHERE model_version=2").fetchone() == ("done",)
    print("process_exit: exit=19; replay_affected=0; vector=new_model; task=done")


def lease_cases(path):
    with closing(sqlite3.connect(path)) as db:
        db.executescript(SCHEMA)
        with db:
            stage(db, V1)
        assert claim(db, V1, 0) == 1
        assert claim(db, V1, 9) is None
    with closing(sqlite3.connect(path)) as db:
        assert claim(db, V1, 10) == 2
        assert publish(db, V1, 1, 11, "late_worker") == 0
        assert state(db, V1) == "running"
        assert publish(db, V1, 2, 11, "reclaimed") == 1
        assert claim(db, V1, 21) is None
        assert state(db, V1) == "done"
    print("lease_reclaim: first=1; before_expiry=None; next=2; old_affected=0; new_affected=1")


def connection_cases(path):
    with closing(sqlite3.connect(path, isolation_level=None)) as front, \
            closing(sqlite3.connect(path, isolation_level=None)) as worker:
        assert front.execute("PRAGMA journal_mode=WAL").fetchone() == ("wal",)
        front.executescript(SCHEMA)
        for initial in ("v2", None):
            for guarded in (False, True):
                front.executescript("DELETE FROM product; INSERT INTO product VALUES (7,1,1,1,NULL);")
                assert worker.execute(CURRENT).fetchone() == (1, 1, 1, None)
                assert not worker.in_transaction
                front.execute("UPDATE product SET image_source_version=2, image_vector=? WHERE id=7", (initial,))
                weak = "UPDATE product SET image_vector=? WHERE id=? AND image_vector IS NULL"
                sql, params = (PUBLISH, ("v1", *V1)) if guarded else (weak, ("v1", 7))
                rows = worker.execute(sql, params).rowcount
                current = front.execute(CURRENT).fetchone()
                expected = (1, "v1") if initial is None and not guarded else (0, initial)
                assert current[1] == 2 and (rows, current[-1]) == expected
                print(f"two_connections: initial={initial}; guarded={guarded}; affected={rows}; vector={current[-1]}")
        front.execute("UPDATE product SET image_vector='v2' WHERE id=7")
        front.executescript("""CREATE TABLE candidate AS SELECT id, generation,
            image_source_version, model_version FROM product WHERE 0;
            INSERT INTO candidate VALUES (7,1,1,1);""")
        join = "SELECT p.id FROM product p JOIN candidate c ON p.id=c.id"
        checked = join + """ AND p.generation=c.generation
            AND p.image_source_version=c.image_source_version AND p.model_version=c.model_version"""
        assert front.execute(join).fetchall() == [(7,)]
        assert front.execute(checked).fetchall() == []
        front.execute("INSERT INTO candidate VALUES (7,1,2,1)")
        assert front.execute(checked).fetchall() == [(7,)]
        print("index_stub: id_only=[7]; version_checked=[]; after_refresh=[7]")


def topk_cases():
    front, back = [(1, 40), (2, 10)], [(1, 20), (2, 30)]
    wrong = list(islice(merge(front, back, key=lambda row: row[0]), 1))
    correct = list(islice(merge(front, back), 1))
    assert (wrong, correct) == ([(1, 40)], [(1, 20)])
    print("tie_merge: distance_only=[40]; distance_and_id=[20]")

    ranked = [(1, "A", 1), (2, "B", 1), (3, "A", 2)]
    current = {"A": 2, "B": 1}
    post_filter = [name for _, name, rev in ranked[:1] if rev == current[name]]
    refill = list(islice((name for _, name, rev in ranked if rev == current[name]), 1))
    assert (post_filter, refill) == ([], ["B"])
    print("stale_topk: filter_only=[]; continue_candidates=['B']")


def commit_change(db, seq, value):
    with db:
        db.execute("UPDATE source SET value=?", (value,))
        db.execute("INSERT INTO changes VALUES (?,?)", (seq, value))


def catch_up(db, generation, head):
    cursor, = db.execute("SELECT seq FROM progress WHERE name=?", (generation,)).fetchone()
    events = db.execute("SELECT seq,value FROM changes WHERE seq>? AND seq<=? ORDER BY seq",
                        (cursor, head)).fetchall()
    assert [seq for seq, _ in events] == list(range(cursor+1, head+1))
    for seq, value in events:
        db.execute("UPDATE index_view SET value=? WHERE name=?", (value, generation))
        db.execute("UPDATE progress SET seq=? WHERE name=?", (seq, generation))


def index_cutover_cases(path):
    active_view = """SELECT route.name, progress.seq, index_view.value FROM route
        JOIN progress USING(name) JOIN index_view USING(name)"""
    with closing(sqlite3.connect(path)) as source, closing(sqlite3.connect(path)) as index:
        assert source.execute("PRAGMA journal_mode=WAL").fetchone() == ("wal",)
        index.executescript("""
            CREATE TABLE source(value TEXT);
            CREATE TABLE changes(seq INTEGER PRIMARY KEY, value TEXT);
            CREATE TABLE progress(name TEXT PRIMARY KEY, seq INTEGER);
            CREATE TABLE index_view(name TEXT PRIMARY KEY, value TEXT);
            CREATE TABLE route(name TEXT);
            INSERT INTO source VALUES('v1');
            INSERT INTO index_view VALUES('old','v1'), ('new','v1');
            INSERT INTO progress VALUES('old',0), ('new',0);
            INSERT INTO route VALUES('old');
        """)
        commit_change(source, 1, "v2")
        with index:
            catch_up(index, "new", 1)
        assert index.execute("SELECT seq FROM progress WHERE name='new'").fetchone() == (1,)
        commit_change(source, 2, "v3")   # W+1 arrives after the readiness check.
        assert source.execute("SELECT value FROM source").fetchone() == ("v3",)

        index.execute("BEGIN IMMEDIATE")
        index.execute("UPDATE route SET name='new'")
        assert index.execute(active_view).fetchone() == ("new", 1, "v2")
        index.rollback()
        print("cutover_control: switch_at_W=1; source=v3; active_value=v2")

        with index:
            index.execute("BEGIN IMMEDIATE")
            head, = index.execute("SELECT max(seq) FROM changes").fetchone()
            assert head == 2
            catch_up(index, "new", head)
            index.execute("UPDATE route SET name='new'")
        assert source.execute(active_view).fetchone() == ("new", 2, "v3")
        print("cutover: checked_W=1; locked_head=2; active=new; cursor=2; value=v3")
        commit_change(source, 3, "v4")
        assert source.execute(active_view).fetchone() == ("new", 2, "v3")
    with closing(sqlite3.connect(path)) as index:
        with index:
            index.execute("BEGIN IMMEDIATE")
            active, = index.execute("SELECT name FROM route").fetchone()
            head, = index.execute("SELECT max(seq) FROM changes").fetchone()
            catch_up(index, active, head)
        assert index.execute(active_view).fetchone() == ("new", 3, "v4")
    print("cutover_reopen: active=new; cursor=3; value=v4")


if __name__ == "__main__":
    if len(sys.argv) == 3 and sys.argv[1] == "--commit-and-exit":
        db = sqlite3.connect(sys.argv[2])
        db.execute("PRAGMA synchronous=FULL")
        assert claim(db, NEW_MODEL, 0) == 1
        assert publish(db, NEW_MODEL, 1, 2, "new_model") == 1
        os._exit(19)
    print(f"SQLite {sqlite3.sqlite_version}")
    with TemporaryDirectory() as folder:
        transaction_cases(Path(folder) / "transactions.sqlite")
        lease_cases(Path(folder) / "leases.sqlite")
        connection_cases(Path(folder) / "interleaving.sqlite")
        topk_cases()
        index_cutover_cases(Path(folder) / "cutover.sqlite")
```

本次运行输出如下。

```text
SQLite 3.50.4
out_of_order: affected=1,0; vector=v2; v2=done; v1=stale; reused=None
id_only_control: vector=v1; savepoint restored v2
rollback: source=2; vector=v2; v3_tasks=0
recreate: affected=0; generation=2; vector=NULL
model_switch: old_model_affected=0
process_exit: exit=19; replay_affected=0; vector=new_model; task=done
lease_reclaim: first=1; before_expiry=None; next=2; old_affected=0; new_affected=1
two_connections: initial=v2; guarded=False; affected=0; vector=v2
two_connections: initial=v2; guarded=True; affected=0; vector=v2
two_connections: initial=None; guarded=False; affected=1; vector=v1
two_connections: initial=None; guarded=True; affected=0; vector=None
index_stub: id_only=[7]; version_checked=[]; after_refresh=[7]
tie_merge: distance_only=[40]; distance_and_id=[20]
stale_topk: filter_only=[]; continue_candidates=['B']
cutover_control: switch_at_W=1; source=v3; active_value=v2
cutover: checked_W=1; locked_head=2; active=new; cursor=2; value=v3
cutover_reopen: active=new; cursor=3; value=v4
```

</details>

### 3.4 崩溃恢复与索引重建

**设计推演。**

**任务怎样结束。** 持久任务从 `pending` 被领取为 `running`，原子设置租约截止时间和递增的尝试号。写回和续租都要核对持有的尝试号及未过期的租约。写回成功将结果和 `done` 一起提交。若已确认图片或记录代次不可能再匹配，持有当前租约的 worker 将任务置为 `stale`，使它退出领取集合。可重试错误回到待重试状态并设置下次运行时间，永久错误或超过重试上限进入 `failed` 并留存错误原因。worker 失联后，未到期的任务继续由原租约保护，到期后才能重新领取。第 3.3 节验证了过期重领和迟到 worker 无法发布，失败退避策略仍属设计。

源事务提交后、领取前进程退出，可以从持久的 `pending` 任务继续。已领取但写回事务没有提交时，等待租约到期即可重跑。结果与 `done` 已提交而确认丢失时，重放读取终态，不再发布第二份结果。模型调用可能重复，幂等边界是数据库内的结果发布。

**索引怎样切换。** 用一致快照和对应日志位置 `S` 启动新索引。它从 `S` 之后消费有序变更，持续保存「已经连续、持久应用到哪里」，记为 `W`。日志要保留到所有相关消费者都已安全越过。若索引和进度分属不同存储，只有确认索引变更落盘后才能推进进度，恢复重放须幂等。删除事件带记录代次，重放旧代次删除时只移除同代次条目。 [PostgreSQL 导出快照与逻辑变更流](https://www.postgresql.org/docs/17/logicaldecoding-explanation.html#LOGICALDECODING-SNAPSHOTS)

检查新索引已追到 `W` 后，仍可能有一次提交 `W+1` 赶在路由切换前。本文选择一个可验证的切换契约：发布前与源写入短暂串行，重新读取提交头部 `H`。新索引持久应用到 `H` 后，才原子发布新索引及其进度。尾部过长可先释放屏障并继续追赶。切换后由新索引的消费者从已持久的 `H` 之后继续读，进程重启也从这个位置续读。旧索引可等已接入的查询退出再回收。要求读到切换后某个提交的查询，需等待进度达到该提交，或合并尚未索引的变更。

**SQLite 小实验。** 用两个连接和有序变更表固定交错。检查时 `W=1`，源连接随后提交 `W+1=2`，值变为 v3。直接切换的对照会读到 v2。加上切换事务后重新读取 `H=2`，应用并发布，立刻读到 v3。切换后源连接再提交序号 3，重开连接按持久路由和进度续读，得到 v4。该模型用一个 SQLite 事务覆盖变更应用、进度与路由，证据范围是这个交错。实际 seekdb 索引文件、崩溃期落盘协议和追平延迟仍待验证。 [切换对照脚本和输出](#sqlite-reproduction)

| 目标环境的回归用例 | 通过条件 |
| --- | --- |
| 确认追到 `W` 后暂停切换，用独立会话提交 `W+1` | 比较源快照和新索引，切换时已纳入 `W+1`，切换后新增更新由新索引继续消费 |
| 重建期间删除商品并以同一主键重建，再重放旧删除 | 新代次仍可检索，旧代次候选被过滤 |
| 索引变更写入后、进度推进前中断 | 重开后能重放该变更，查询无重复，进度不越过遗漏事件 |

这些测试应同时记录源提交位置、索引持久进度、实际命中和查询延迟，才能判断值写对了以后多久可以搜到。

### 3.5 引入新模型时怎样切换索引

**设计推演。**

换模型时，整个集合的向量空间都可能变化。派生表可以用 `(商品 ID, 代次, 图片源版本, 模型版本)` 做键，让新旧向量和各自的索引并存。双运行期间，源更新和删除应用到两套目标。切换前用同一批带人工标注的查询比较新旧模型的检索质量，用各自空间里的精确真值检查 ANN 召回，并记录回填进度和查询 P99。切换时让查询编码器与索引成对生效。旧索引若用于回退，需确认它持续接收了更新，或明确可回退到的状态。第 3.3 节用的是单槽模型，只验证了旧模型任务被拒绝，两套向量并存仍是设计。

### 3.6 开发中遇到的问题：读时版本正确，写回时源记录已经变更

**SQLite 小实验。** 上一版让前台提交图片源版本 2 时同时填入派生值 v2。我们把条件弱化到只验主键和 `image_vector IS NULL` 后，发现仍然更新 0 行，因此原对照无法确定版本谓词是否起作用。这次增加实际异步路径的状态：工作连接先读到版本 1 并结束读语句，前台提交版本 2，但新向量仍为空。随后工作连接尝试写回手中的旧向量 v1。每次对照前重置数据。 [完整复现脚本和运行输出](#sqlite-reproduction) · [SQLite WAL 与连接隔离](https://www.sqlite.org/isolation.html)

| 工作连接写回时，前台已提交的状态 | 主键 + 向量为空 | 加上代次、图片源版本、模型版本 |
| --- | --- | --- |
| 图片源版本 2，向量已是 v2 | 更新 0 行，保留 v2 | 更新 0 行，保留 v2 |
| 图片源版本 2，向量仍为空 | 更新 1 行，把旧 v1 写到版本 2 | 更新 0 行，保持空，等待正确的 v2 |

第二行的两组都满足向量为空，差异来自版本谓词。我们因此保留原子版本校验来阻止错版写回，用空值条件约束同版本首次发布。候选表只含 v1 时，按主键回表得到商品 7，按版本回表为空，补进 v2 后才重新得到商品 7。这个实验验证的是两个连接的确定性交错与版本过滤，候选数不足时还要按第 3.2 节继续取候选。

### 3.7 日常办公：补传清晰票据后，金额又被旧的 OCR 结果改回

**设计推演。** 若补传清晰照片后金额被旧 OCR 结果改回，先按附件版本、字段来源和审核时间查写入日志。可以把模型识别值与人工核定值分别存储，再绑定附件版本。同版重跑 OCR 只能更新识别字段，换附件后重新审核。拟验证旧结果晚到、同版重跑、迟到的旧审核请求三个场景。票据识别精度与审核流程仍需用实际样本验证。 [Google Cloud Document AI 的字段来源与页面位置](https://docs.cloud.google.com/document-ai/docs/handle-response)

## 四、复盘

把这些实验写进同一份报告后，我们发现验证用例可以从独立的判断依据出发。事务看提交记录和重启后的行，搜索看符合条件的精确近邻，派生向量看源版本与模型版本。随后挑一个正常路径掩盖不了的反例，例如持久化完成但回包中断、最近行位于最后一个切片，或旧任务比新任务晚完成。

这些依据也说明了哪些取舍可以交给应用。ANN 可以在明确的召回目标下少查一些候选，异步 AI 列可以在明确的时效约束下暂时缺少新向量。越权返回、读取未提交数据和旧任务覆盖新版本，则需要通过数据模型和执行条件直接约束。只有逐项说明允许的延迟与误差，性能数字才有可比较的含义。
