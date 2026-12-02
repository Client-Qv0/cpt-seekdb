# 数据库、多模态检索与派生数据的一致性

数据库确定一条记录何时提交、对谁可见。向量数据库进一步要定义候选集合、相似度和搜索误差。把向量用于图文检索以后，系统还得维护向量、索引和源数据之间的版本关系。我们从这三个问题出发，结合 MiniVectorDB 加赛中的故障注入和 TopK 实测，再通过并发排班、文档检索和模型升级考察这些机制的适用边界。商品搜图和 Agent 长期记忆分别用于说明跨模态匹配与事实版本维护。

加赛最后一次提测提交为 `813a59ac4f08a9e47712913d2463e4a29c571b5e`。该提交的 Prompt 材料保留了回滚、强杀恢复和并行 TopK 实验记录。R1、Q7 属于各自的候选实验，版本及复核材料见第 1.4、2.6 节。

## 一、数据库如何确定哪些数据可见

### 1.1 一条 SQL 如何变成读写操作

以商品表为例，主键标识商品，类目和库存参与过滤，向量参与相似度计算。一条“筛选有货商品，再按距离取前十”的查询，先经过解析和名称、类型检查，再由执行计划决定怎样访问数据。比如，计划可以先用类目索引找出一批主键，再检查库存并对剩余行计算距离。类目覆盖了表中大部分行时，大量回表可能抵消索引收益，全表扫描也可能是合理选择。无论访问路径怎样变化，返回的行都要满足同一条查询的过滤、可见性和排序要求。

几种索引解决的问题不同。主键索引回答“这条记录在哪里”，普通索引支持等值和范围等谓词，全文倒排索引从词找到文档，向量索引则帮助找到近邻候选。索引为查询节省工作，也会增加写入、存储与维护成本。更新类目要处理普通索引里的旧键，更新商品图则还要考虑派生向量及其索引何时跟上。 [seekdb 决赛分支的查询与索引示例](https://github.com/oceanbase/seekdb/blob/2026-competition-final/README.md)

验证访问路径时，可以准备同一张商品表的两个过滤条件，一个只命中少数行，一个覆盖大部分行。用 `EXPLAIN` 确认是否命中索引、哪个算子负责过滤，再执行查询并采集实际访问行数和端到端时间。计划上的访问行数是估计值，如果它与实际相差很大，应检查统计信息和谓词相关性。比如雨具类目的库存分布可能与全表不同，用两个条件各自的平均比例相乘容易估错交集。 [CMU 15-445/645 查询优化讲义](https://15445.courses.cs.cmu.edu/fall2026/notes/15-optimization1.pdf) · [OceanSeek 向量索引执行计划示例](https://docs.oceanbase.com/oceanseek/vector-index-hints)

### 1.2 写入、提交和恢复是不同的时点

一个数据库可以先把变更追加到日志，再把内存中的状态整理成更适合长期读取的磁盘布局。写前日志（WAL）的原则是让用于恢复的日志先持久化，再允许对应数据页持久化，提交确认也要满足约定的持久化条件。检查点用于界定恢复可从哪里开始，缩短需要重放的日志范围。以 OceanBase 的 LSM 存储架构为例，写入先进入 MemTable，冻结后可转储为磁盘上的 SSTable，后续再合并多个版本的数据。加赛原型采用自己的追加日志和检查点，两者的具体实现不同。 [OceanBase 存储架构](https://docs.oceanbase.com/oceanbase-database/oceanbase-architecture) · [OceanBase 重做日志](https://docs.oceanbase.com/oceanbase-database/V4.4.2-redo-logs)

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

两类负载的结果分别读。50,000 行、128 维、100 次查询的大表测试没有设 cgroup 限额，两次基线耗时为 **8.46 s、9.04 s**，候选为 **5.15 s、4.87 s**。10,000 行、128 维、1,000 次查询的参考负载能使用紧凑视图，按归档的 20 对原始 JSON 重算，候选查询耗时的相对降幅中位数为 **3.72%**，在 **12/20** 对中更快。前一组展示了绕过视图时合并读的潜力，后一组衡量视图可用时的整段查询收益。 [20 对原始测量 JSON](https://github.com/Client-Qv0/cpt-seekdb/tree/f533e0402eedc54af0392cd14c20594d771f9b88/validation/r1-coalesced-scan-li-20261113/reference)

R1 最初要检验的是，少发小读能否让整段查询明显变快。大表两次观测支持这个方向，紧凑视图命中时的 20 对结果则只在 12 对中更快。两组负载和资源设置不同，不能据此单独量化视图的影响。我们把结论收窄到实际路径和布局，并把 R1 保留为独立候选。评估采用条件时，应记录合并区间长度、实际读取字节和请求耗时，分别覆盖视图命中和绕过视图的路径。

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

### 2.4 Recall、QPS 和 P99 要在同一负载下读

对每条合格集合非空的查询，先对满足过滤条件且对查询可见的记录计算精确 TopK，再比较近似结果命中了多少个不同的真值 ID。设合格记录数为 $N$，分母取 `min(K, N)`。例如真值为 `{C, D}`，返回 `{C, E}`，命中率为 1/2。如果 E 违反过滤条件，还要记录正确性失败。遇到空集合，则另测引擎是否正确返回空结果。Recall 衡量对所选度量下精确近邻的复现程度。用户是否觉得搜出的商品合适，需要另用相关性标注来判断。

QPS 是单位时间内完成的查询数，P99 表示约 99% 的请求在该延迟以内完成。增大索引搜索宽度可能提高 Recall，同时增加计算量和排队时间。有过滤和无过滤应分开报告。比较不同方案时固定数据、距离度量、K、查询集、并发和预热口径，分档纳入常见和稀有类目，再在同一负载上并列给出三个指标。测试先在相同并发下比较延迟和吞吐，再逐步提高并发，观察在指定 P99 上限下能支撑多少 QPS。还可以扫描搜索宽度或探测桶数，绘制 Recall 与吞吐的曲线，从满足召回要求的配置中选择资源与延迟代价合适的一组。 [ANN-Benchmarks 论文](https://arxiv.org/abs/1807.05614)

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

这里的 QPS 是 1,000 条查询除以两类查询阶段的累计耗时，范围只包括已计时的查询，不含写入、准备阶段或并发饱和测试。该归档保存的是每组累计耗时，无法还原逐请求 P50/P99。回包摘要证明候选与基线一致，这组未逐请求对独立真值计算 Recall。优化目标是精确模式的粗筛成本，因此未对 ANN 参数做扫描。第 2.3 节的独立真值校验属于另一组正确性实验。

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
| 事务写回、乱序、回滚、删除重建、模型版本和陈旧候选 | **SQLite 小实验**，使用字符串和候选表模拟，完整脚本及输出见第 3.3 节 |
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
4. **查询检查派生版本。** 如果索引独立刷新，结果回表时要按查询可见的源版本校验候选。向量已经写入但索引尚未覆盖时，可以等索引追上，也可以对满足过滤条件、已生成但尚未索引的少量记录做精确补查。回表校验会排除过期结果，是否补齐新结果取决于这项查询策略。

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
| 按主键、代次和版本更新 | v2 更新 1 行，迟到的 v1 更新 0 行，当前派生值为 v2 |
| 更新至 v3 后回滚 | 商品仍为 v2，v3 任务行数为 0 |
| 删除后用同一主键重建 | 新记录代次为 2，旧代次任务更新 0 行，新记录的派生值仍为空 |
| 源版本相同、目标模型升级 | 旧模型任务更新 0 行 |
| 写回提交后让工作进程直接退出，再重开数据库重放 | 重放更新 0 行，首次提交的派生值和任务完成状态都可读 |

实验支持的是单库事务中的版本校验和幂等发布。检索可见性、真实模型耗时和多执行器下的调度仍需在实际索引环境测量。

<a id="sqlite-reproduction"></a>

<details>
<summary>复核第 3.3 和 3.6 节：完整 SQLite 脚本与运行输出</summary>

将代码保存为 `sqlite_reproduce.py`，执行 `python sqlite_reproduce.py`。脚本用 Python 标准库，在临时磁盘数据库中检查表格里的结果。最后三行对应第 3.6 节。

```python
"""Reproduce the SQLite observations in sections 3.3 and 3.6."""
import os
import sqlite3
import subprocess
import sys
from contextlib import closing
from pathlib import Path
from tempfile import TemporaryDirectory

SCHEMA = """
CREATE TABLE product(id INTEGER PRIMARY KEY, generation INTEGER,
    image_source_version INTEGER, model_version INTEGER, image_vector TEXT);
CREATE TABLE task(id INTEGER, generation INTEGER, image_source_version INTEGER,
    model_version INTEGER, state TEXT DEFAULT 'pending',
    PRIMARY KEY(id, generation, image_source_version, model_version));
"""
PUBLISH = """
UPDATE product SET image_vector = ? WHERE id = ? AND generation = ?
  AND image_source_version = ? AND model_version = ? AND image_vector IS NULL
"""
CURRENT = "SELECT generation, image_source_version, model_version, image_vector FROM product"
V1, V2, V3, RECREATED, NEW_MODEL = (
    (7, 1, 1, 1), (7, 1, 2, 1), (7, 1, 3, 1), (7, 2, 1, 1), (7, 2, 1, 2)
)


def stage(db, key):
    db.execute("INSERT OR REPLACE INTO product VALUES (?, ?, ?, ?, NULL)", key)
    db.execute("INSERT INTO task VALUES (?, ?, ?, ?, 'pending')", key)


def publish(db, key, value):
    with db:
        rows = db.execute(PUBLISH, (value, *key)).rowcount
        if rows:
            db.execute("""UPDATE task SET state = 'done' WHERE id = ?
                AND generation = ? AND image_source_version = ? AND model_version = ?""", key)
    return rows


def transaction_cases(path):
    with closing(sqlite3.connect(path)) as db:
        assert db.execute("PRAGMA journal_mode=WAL").fetchone() == ("wal",)
        db.execute("PRAGMA synchronous=FULL")
        db.executescript(SCHEMA)
        for key in (V1, V2):
            with db:
                stage(db, key)
        assert (publish(db, V2, "v2"), publish(db, V1, "v1")) == (1, 0)
        assert db.execute(CURRENT).fetchone() == (1, 2, 1, "v2")
        print("out_of_order: affected=1,0; vector=v2")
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
            db.execute("DELETE FROM product WHERE id=7")
            stage(db, RECREATED)
        assert publish(db, V1, "old_generation") == 0
        assert db.execute(CURRENT).fetchone() == (2, 1, 1, None)
        print("recreate: affected=0; generation=2; vector=NULL")
        with db:
            stage(db, NEW_MODEL)
        assert publish(db, RECREATED, "old_model") == 0
        print("model_switch: old_model_affected=0")
    child = subprocess.run([sys.executable, __file__, "--commit-and-exit", str(path)])
    assert child.returncode == 19
    with closing(sqlite3.connect(path)) as db:
        assert publish(db, NEW_MODEL, "duplicate") == 0
        assert db.execute(CURRENT).fetchone()[-1] == "new_model"
        assert db.execute("SELECT state FROM task WHERE model_version=2").fetchone() == ("done",)
    print("process_exit: exit=19; replay_affected=0; vector=new_model; task=done")


def connection_cases(path):
    with closing(sqlite3.connect(path, isolation_level=None)) as front, \
            closing(sqlite3.connect(path, isolation_level=None)) as worker:
        assert front.execute("PRAGMA journal_mode=WAL").fetchone() == ("wal",)
        front.executescript(SCHEMA)
        for guarded in (False, True):
            front.executescript("DELETE FROM product; INSERT INTO product VALUES (7,1,1,1,NULL);")
            assert worker.execute(CURRENT).fetchone() == (1, 1, 1, None)
            assert not worker.in_transaction
            front.execute("UPDATE product SET image_source_version=2, image_vector='v2' WHERE id=7")
            sql = PUBLISH if guarded else "UPDATE product SET image_vector=? WHERE id=?"
            params = ("v1", *V1) if guarded else ("v1", 7)
            rows = worker.execute(sql, params).rowcount
            current = front.execute(CURRENT).fetchone()
            assert (rows, current[-1]) == ((0, "v2") if guarded else (1, "v1"))
            assert current[1] == 2
            print(f"two_connections: guarded={guarded}; affected={rows}; source=2; vector={current[-1]}")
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


if __name__ == "__main__":
    if len(sys.argv) == 3 and sys.argv[1] == "--commit-and-exit":
        db = sqlite3.connect(sys.argv[2])
        db.execute("PRAGMA synchronous=FULL")
        assert publish(db, NEW_MODEL, "new_model") == 1
        os._exit(19)
    print(f"SQLite {sqlite3.sqlite_version}")
    with TemporaryDirectory() as folder:
        transaction_cases(Path(folder) / "transactions.sqlite")
        connection_cases(Path(folder) / "interleaving.sqlite")
```

本次运行输出如下。

```text
SQLite 3.50.4
out_of_order: affected=1,0; vector=v2
id_only_control: vector=v1; savepoint restored v2
rollback: source=2; vector=v2; v3_tasks=0
recreate: affected=0; generation=2; vector=NULL
model_switch: old_model_affected=0
process_exit: exit=19; replay_affected=0; vector=new_model; task=done
two_connections: guarded=False; affected=1; source=2; vector=v1
two_connections: guarded=True; affected=0; source=2; vector=v2
index_stub: id_only=[7]; version_checked=[]; after_refresh=[7]
```

</details>

### 3.4 崩溃恢复与索引重建

**设计推演。**

源事务提交后、模型调用前崩溃，重启可以从持久任务恢复。模型已经算完、向量尚未提交时，任务仍可重跑。如果向量和任务完成状态已经提交，但外部确认未送达，重放会再次检查版本和唯一键。这样可以允许一次任务被执行多次，同时只发布一份匹配当前版本的向量。本文考虑的是数据库状态的恢复，外部模型调用仍可能重复并产生额外开销。

索引重建可以先在一个一致快照上扫描可用向量，再补齐快照之后的增删改，追到切换点后发布新索引。重建期间收到的删除和更新要一同追赶，否则切换后的候选集合可能遗漏新向量或包含已删除的记录。查询端仍要核对可见版本。新图片还没有可用向量时，本例允许保留商品的文本检索结果，并明确这一条商品暂时缺少当前图片的向量检索能力。

| 索引层待验证场景 | 观察点与通过条件 |
| --- | --- |
| 异步索引仍含旧版本或已删除的候选 | 查询按可见版本回表，旧版本或旧代次的候选被排除 |
| 派生向量已发布，但索引尚未消费相应变更 | 记录索引追平前后的返回结果，验证等待、补查或暂缺三种策略各自的查询承诺 |
| 源提交后强杀，或派生写回后、外部确认前强杀 | 重启后持久任务可恢复，重放后当前版本只对应一份可用结果，索引最终追平 |
| 重建索引时继续更新和删除 | 切换时追平变更，按切换对应的快照对照精确扫描核验候选，再分别测量 ANN 的召回 |

实际验证时，除了检查最终向量，还应记录从源提交到能被向量检索命中的延迟，以及这段期间查询返回的记录版本。这能区分任务已经完成、索引已经更新与用户已经能够搜到这三个时点。

### 3.5 引入新模型时怎样切换索引

**设计推演。**

换模型与日常换图的区别在于，整个集合的向量空间都可能变化。可以为新模型建独立索引，在一个快照上回填，持续接收此后的更新和删除。切换前用同一批带人工标注的查询比较新旧模型的检索质量，用各自空间里的精确真值检查 ANN 的近邻召回，并记录回填完成率、追平位置和查询 P99。切换时让查询编码器与索引作为一组生效。若部署时保留旧模型作为回退路径，还要确认旧索引仍在接收更新，或明确回退能提供哪个数据时点的结果。

### 3.6 开发中遇到的问题：读时版本正确，写回时源记录已经变更

**SQLite 小实验。** 初始假设是，任务开始时读到正确版本，算完就可以按主键写回。两个连接按确定的顺序执行：工作连接读到代次 1、图片源版本 1、模型版本 1，结束读语句。前台连接随后提交图片源版本 2 和派生值 v2，工作连接再尝试写回手里的 v1。每次对照前都重置初始状态。 [完整复现脚本和运行输出](#sqlite-reproduction) · [SQLite WAL 与连接隔离](https://www.sqlite.org/isolation.html)

| 写回方式 | 影响行数 | 最终看到的源版本与派生值 |
| --- | ---: | --- |
| 任务开始时查版本，返回后只按主键写回 | 1 | 源版本 2，派生值 v1 |
| 在同一条 UPDATE 中核对主键、代次、源版本、模型版本和未发布状态 | 0 | 源版本 2，派生值 v2 |

第一种写法让 v2 的行显示 v1 的派生值，说明任务开始时的检查无法约束发布时的状态。我们把检查放进写回语句，并把相同的版本身份用于回表校验。候选表只含 v1 时，按主键回表得到商品 7，按版本回表结果为空。候选表补进 v2 后才重新得到商品 7。实验覆盖的是两个连接的确定性交错和用表模拟的索引候选。实际索引的追平时间，以及「暂缺、等待、补查」对尾延迟和结果完整性的影响，需要在目标环境验证。

### 3.7 日常办公：补传清晰票据后，金额又被旧的 OCR 结果改回

**设计推演。** 若补传清晰照片后金额被旧 OCR 结果改回，先按附件版本、字段来源和审核时间查写入日志。可以把模型识别值与人工核定值分别存储，再绑定附件版本。同版重跑 OCR 只能更新识别字段，换附件后重新审核。拟验证旧结果晚到、同版重跑、迟到的旧审核请求三个场景。票据识别精度与审核流程仍需用实际样本验证。 [Google Cloud Document AI 的字段来源与页面位置](https://docs.cloud.google.com/document-ai/docs/handle-response)

## 四、复盘

把这些实验写进同一份报告后，我们发现验证用例可以从独立的判断依据出发。事务看提交记录和重启后的行，搜索看符合条件的精确近邻，派生向量看源版本与模型版本。随后挑一个正常路径掩盖不了的反例，例如持久化完成但回包中断、最近行位于最后一个切片，或旧任务比新任务晚完成。

这些依据也说明了哪些取舍可以交给应用。ANN 可以在明确的召回目标下少查一些候选，异步 AI 列可以在明确的时效约束下暂时缺少新向量。越权返回、读取未提交数据和旧任务覆盖新版本，则需要通过数据模型和执行条件直接约束。只有逐项说明允许的延迟与误差，性能数字才有可比较的含义。
