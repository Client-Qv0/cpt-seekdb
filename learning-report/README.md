# 数据库、多模态检索与派生数据的一致性

数据库决定记录何时提交、对谁可见。向量检索还要定义候选集合、相似度和搜索误差。图文检索需要继续维护向量、索引与源数据之间的版本关系。本文结合 MiniVectorDB 加赛实测、图文检索教学样例和 SQLite 模型，检验这三个环节的边界。

加赛最终提测为 `813a59ac4f08a9e47712913d2463e4a29c571b5e`。回滚、强杀恢复和并行 TopK 记录见该提交的材料。R1 和 Q7 属于各自的候选实验。 [R1 逐对耗时](#r1-pairs) · [Q7 逐轮数据](#q7-pairs) · [SQLite 脚本与输出](#sqlite-reproduction)

## 阅读摘要与证据边界

写入侧从源记录提交、向量任务写回走到索引消费。读取侧先确定查询能看到的数据快照，再在与该快照相容的候选中取 TopK。一次查询可以在更新之前就已开始。

三个贯穿全文的不变量是：

1. **提交、回包与可见性不是同一事件。** 强杀实验说明，没有成功回包时提交状态可能未知。
2. **TopK 的候选集合属于查询语义。** 先全表取 K 再过滤会改变答案，并行的每一片也必须共同遵守 `(距离, 主键)` 全序。
3. **派生数据必须绑定版本。** 图片版本、记录代次、模型版本和索引位点共同决定旧任务能否写回、旧候选能否返回，以及新索引何时可以接管查询。

本报告使用四类证据，不把这些层级混用：

| 标记 | 含义 | 报告中的位置 |
| --- | --- | --- |
| **加赛实测** | 在 MiniVectorDB 候选或最终提测材料中实际执行 | 1.2、1.4、2.3、2.5 |
| **本地小实验（SQLite / Python）** | 用确定性事务交错或小规模反例验证机制模型 | 1.1、2.3、3.2、3.3、3.4 |
| **外部资料** | 论文、官方文档或产品说明，用于解释通用机制 | 第 1–3 部分 |
| **设计推演 / 教学样例** | 给出可验证的设计与反例，尚未在真实多模索引中完成 | 1.3、2.2、2.4、3.1、3.2、3.4、3.5 |

加赛提交中的验证归档可以记录独立候选。某项优化的收益归属于当次实际运行的二进制和负载。

## 一、数据库如何确定哪些数据可见

### 1.1 一条 SQL 如何变成读写操作

一条「查有货商品，按距离取前十」的 SQL，先解析并检查名称和类型，再由计划选择访问路径。可以先用类目索引缩小范围，回表查库存后算距离。类目命中大部分记录时，回表开销可能让顺序扫描更划算。不同路径必须遵守同一过滤、可见性和排序规则。主键索引定位记录，普通索引处理等值和范围，全文倒排索引按词找文档，向量索引缩小近邻候选。索引也增加写入和维护成本。 [seekdb 决赛分支的查询与索引示例](https://github.com/oceanbase/seekdb/blob/2026-competition-final/README.md)

验证访问路径时，可以准备同一张商品表的两个过滤条件，一个只命中少数行，一个覆盖大部分行。用 `EXPLAIN` 看优化器选了什么，再用运行时 profile 核对实际路径、访问行数和耗时。估计与实际相差很大时，应检查统计信息和谓词相关性。比如雨具类目的库存分布可能与全表不同，用两个条件各自的平均比例相乘容易估错交集。 [CMU 15-445/645 查询优化讲义](https://15445.courses.cs.cmu.edu/fall2026/notes/15-optimization1.pdf) · [OceanSeek 运行时统计](https://docs.oceanbase.com/oceanseek/V4.6.3-display_profile)

同一快照上执行同一条精确 SQL，若排序和并列决胜规则已确定，两条访问路径可以有不同的读入行数、打分次数和中间候选集合，最终有序结果应相同。SQLite 对照中，有货的 ID 2 和 3 距离相等，距离索引内同距项按 ID 降序。明确写 `ORDER BY distance, id` 后，两条路径都返回 `[2, 3]`，Top1 都是 2。仅按距离排序时，本次库存索引路径先返回 2，距离索引路径先返回 3。若把 LIMIT 提到库存过滤之前，则返回空集，因为全表最近的一条缺货。 [访问路径对照脚本](#sqlite-reproduction)

### 1.2 写入、提交和恢复是不同的时点

WAL 要求相应日志先于数据页持久化。以 ARIES 为例，未提交的脏页可以落盘，已提交的修改也可能还在日志里。恢复时先分析，再重做缺失的修改，最后撤销未完成事务，补偿日志让撤销本身可以重做。检查点帮助分析，重做的起点仍可能早于检查点。 [ARIES 原论文](https://people.csail.mit.edu/tdanford/6830papers/mohan-aries.pdf)

OceanBase 的 LSM 存储先写 MemTable，冻结后转储为有序 SSTable，再合并不同层的数据。以连续写入的设备遥测为例，批量转储节省零散写，查询可能需要读多份文件，合并也会重写数据。压测应同时看写入吞吐、实际磁盘字节和读延迟。 [OceanBase 存储架构](https://docs.oceanbase.com/oceanbase-database/oceanbase-architecture) · [LSM-Tree 原论文](https://dsf.berkeley.edu/cs286/papers/lsm-acta1996.pdf)

**OceanBase 集群实现。** 表的物理分区由 Tablet 存储，一个日志流可承载多个 Tablet 的重做日志。日志流主副本通过 Multi-Paxos 在副本间复制日志，多数派持久化确认后日志才算持久。这样可以从其他副本恢复已复制的日志，同时写入需要等待网络传输和副本确认。跨日志流的事务还要由协调者通过两阶段提交统一各参与方的提交结果。下表的 MiniVectorDB 实验观察的是单进程强杀后的本地恢复。 [OceanBase 开发者手册的日志流架构](https://oceanbase.github.io/oceanbase/architecture/#log-stream) · [OceanBase 复制层与事务层](https://docs.oceanbase.com/oceanbase-database/oceanbase-architecture)

数据页上出现修改、提交记录达到约定的持久化点、客户端收到确认，是三个可分别中断的时点。对第一种情况，恢复还要根据提交状态决定保留什么。对第二种情况，数据页即使尚未落盘，也可能通过日志恢复。对第三种情况，客户端只有观察到通信结果。判断应用能否安全重试时，需要拿到该业务操作的可核对状态。

**加赛实测**包含三个观察，归为两类实验：一次批量语句失败测试，以及两个时点的强杀对照。

| 加赛实测 | 观察 | 支持的结论 |
| --- | --- | --- |
| 257 行 INSERT 在最后一行失败 | 首块 256 行已应用。大块组已有 1,049,090 字节写入日志文件。失败后日志长度退回语句起点，失败批次无残行，同一事务中前一条成功语句提交并重启后仍可见 | 语句原子性需要覆盖已应用的行和已写出的日志，同时保留前序语句的修改 |
| 写入提交标记前强杀 | 3 次都没有成功回包，重启后都是 0 行 | 这个时点的批次在恢复后不可见 |
| 持久化完成、发出成功回包前强杀 | 诊断记录显示 `fdatasync` 已返回。3 次都没有成功回包，重启后均完整看到 100 行，逐行值一致 | 客户端没有收到确认时，提交状态可能未知。只看是否收到回包，无法决定能否安全重试 |

我们原先想用有无回包判断是否提交。两个强杀时点都没回包，重启却分别见到 0 行和 100 行，因此超时后应先把提交结果视为未知。例如报销表可在同一事务记录唯一业务操作号，重试时按号核对并复用原结果，付款等外部操作还需各自去重。实测限于表内状态与进程强杀。 [加赛最后一次提测的实验材料](https://github.com/Client-Qv0/cpt-seekdb/blob/813a59ac4f08a9e47712913d2463e4a29c571b5e/agent/conversation.json) · [幂等请求示例](https://docs.stripe.com/api/idempotent_requests)

### 1.3 并发时，读到哪个版本由隔离规则决定

假设商品原库存为 5。会话 A 将它改为 4，尚未提交。A 在事务内可以读到自己的修改。在读已提交语义下，会话 B 此时读到已提交的 5，A 提交后 B 的下一条查询可以读到 4。若 B 使用一个继续有效的旧快照，读取则仍以该快照的可见版本为准。OceanBase 集群用租户内的全局时间戳服务 GTS 为读已提交的每条语句、可重复读的每个事务获取读版本，让跨分区读取采用统一的快照点。写写冲突仍需要由锁或冲突检测处理。 [OceanBase 隔离机制](https://docs.oceanbase.com/oceanbase-database/oceanbase-architecture)

例如两个会话一起扣最后一件库存，如果都先读到 1，再各自把库存写成 0，就可能各自都认为扣减成功。改用 `UPDATE product SET stock = stock - 1 WHERE id = ? AND stock > 0`，并把「影响 1 行且事务提交成功」作为扣减成功的条件。冲突时应用还要处理事务失败或重试。这里的关键是让数据库在执行写入时检查条件，这也为后面异步向量的版本校验提供了思路。加赛原型是单客户端，这个两会话例子是对并发语义的推演。 [OceanBase 的 MVCC 与并发控制说明](https://docs.oceanbase.com/oceanbase-database/V4.2.1-data-concurrency-and-consistency-overview)

跨行约束需要另一层保护。假设值班表要求至少留一名工程师。甲乙各自在同一份快照中看到对方在岗，于是各自把自己那行改为离岗。两笔事务修改的是不同记录，快照隔离下可能都提交，最终无人值班。这就是写偏差。可以使用可串行化隔离并处理冲突重试，也可以在班次表维护在岗计数，在同一事务里条件扣减计数并修改个人状态。后一种做法让两笔变更竞争同一条班次记录，并要求所有在岗变更都维护该计数。 [Berenson 等人关于快照隔离和写偏差的论文](https://arxiv.org/abs/cs/0701157)

验证时可让两个会话都读完再各自写入，最后核对在岗人数和两次提交的结果。只看每条 UPDATE 是否成功，会漏掉跨行约束在提交后才被破坏的情况。

### 1.4 开发中遇到的问题：大表扫描怎样减少零散读

**加赛实测 · 独立候选。R1 未合入最终提测版本 `813a59ac`。** R1 的 `f533e040` 不是 `813a59ac` 的祖先，最终版 `src/storage.cpp` 也没有 R1 的 512 行暂存、64 KiB 合并间隙和 1 MiB 合并上限。下面的收益对应 R1 候选和各自的测试负载。 [R1 的扫描实现](https://github.com/Client-Qv0/cpt-seekdb/blob/f533e0402eedc54af0392cd14c20594d771f9b88/src/storage.cpp#L793-L830) · [最终提测源码](https://github.com/Client-Qv0/cpt-seekdb/blob/813a59ac4f08a9e47712913d2463e4a29c571b5e/src/storage.cpp)

紧凑视图装不下时，MiniVectorDB 按主键顺序读日志。R1 把偏移连续或向前间隙较小的记录合并读取，随后从缓冲区切出每行，保持主键顺序。逻辑上相邻的记录如果物理上分散，合并区间就频繁中断。 [R1 实现与验证报告](https://github.com/Client-Qv0/cpt-seekdb/blob/f533e0402eedc54af0392cd14c20594d771f9b88/validation/r1-coalesced-scan-li-20261113/REPORT.md)

为了看物理布局会不会改变收益，我们对同一份 30,000 行块内乱序数据在 checkpoint 前后分别做了 6 对交替测量。归档记录两边 `(id, v)` 逐行相同，重排后向后跳从 743,200 次降到 0，合并段数从 750,350 降到 2,950。按照团队交接中列出的逐对耗时复算，R1 在重排前**慢 28.8%（0/6 更快）**，重排后**快 37.3%（6/6 更快）**。该结果对应这份数据和两种物理布局。 [布局与逐行比对摘要](https://github.com/Client-Qv0/cpt-seekdb/blob/ea68782a21f89b71a2d2301c54ac3bf1d1b17b8c/agent/conversation.json)

<a id="r1-pairs"></a>

<details>
<summary>复算 30k 布局对照：团队交接记录中的六对耗时</summary>

单位为 ms，每行按列与同一布局下的对应行配对，以 `100 × (1 − 候选 / 基线)` 逐对计算，取中位数。表中保留早期端到端配对口径。恢复和 checkpoint 成本由后续复测单独记录，未从这些逐轮值中统一扣减。公开版本可核对布局与逻辑等价性，逐对耗时来自团队交接记录，原始计时日志的独立归档目前缺失。

| 布局与构建 | 1 | 2 | 3 | 4 | 5 | 6 |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| checkpoint 前 · 基线 | 2790 | 2829 | 2961 | 2885 | 2795 | 2796 |
| checkpoint 前 · R1 | 3629 | 3496 | 3534 | 3680 | 3697 | 3738 |
| checkpoint 后 · 基线 | 2646 | 2748 | 2750 | 2730 | 2764 | 2602 |
| checkpoint 后 · R1 | 1697 | 1831 | 1674 | 1631 | 1709 | 1654 |

50,000 行绕过紧凑视图的测试中，两次基线耗时为 8.46 s、9.04 s，R1 为 5.15 s、4.87 s。10,000 行参考负载命中紧凑视图，20 对 JSON 复算的中位降幅为 3.72%，R1 在 12/20 对中更快。两组负载与资源口径有别。 [50k 验证报告](https://github.com/Client-Qv0/cpt-seekdb/blob/f533e0402eedc54af0392cd14c20594d771f9b88/validation/r1-coalesced-scan-li-20261113/REPORT.md) · [10k 的 20 对原始 JSON](https://github.com/Client-Qv0/cpt-seekdb/tree/f533e0402eedc54af0392cd14c20594d771f9b88/validation/r1-coalesced-scan-li-20261113/reference)

</details>

同一份逻辑数据在重排前后呈现相反收益。这个结果把采用判断收窄到实际扫描路径和物理布局，R1 因此保留在实验分支。

排查类似改动，应分别数系统调用、每个合并区间覆盖的行数和实际读字节。只看到调用减少，仍可能漏掉读取间隙增加的字节或拆分缓冲区的成本。

## 二、向量数据库如何定义检索正确性

### 2.1 把内容表示成可比较的向量

**外部资料。**

Embedding 把文本或图像映射成向量。以 CLIP 为例，文本和图片分别由对应的编码器处理，通过配对训练把匹配的图文映射到可比较的空间。因此「带防雨罩的通勤背包」有机会匹配到对应图片，即使数据库里没有同样的文字描述。向量维度一致只是形状相同，跨模型或跨版本比较还需要确认表示空间和度量兼容。 [CLIP 原论文](https://proceedings.mlr.press/v139/radford21a.html)

L2 衡量欧氏距离，余弦相似度衡量方向的一致程度，内积同时受方向和模长影响。向量都归一化为单位长度时，平方 L2 等于 `2 − 2 × 内积`，所以按 L2 升序和按余弦相似度降序会给出相同的数学排序。实际实现仍需定义浮点误差和并列规则。以 Faiss 为例，L2 索引返回的是平方欧氏距离，排序时可以直接比较平方值，需要输出欧氏距离时再开方。MIPS 指按最大内积找邻居，既可以精确求解，也可以用近似方法加速。 [Faiss 的距离度量说明](https://github.com/facebookresearch/faiss/wiki/MetricType-and-distances)

用两个文档向量就能看出差异。设查询为 `q=(1,0)`，候选为 `A=(10,10)` 和 `B=(2,0)`。内积得分分别为 10 和 2，A 排在前面。余弦相似度分别约为 0.707 和 1，B 排在前面。即使精确扫描，改度量也会改变真值。因此比较不同 ANN 索引时应固定模型、预处理和度量，再单独评估模型选型对业务相关性的影响。

### 2.2 候选集合确定后，再谈精确与近似

设商品按距离由近到远依次为 A、B、C、D。A 和 B 缺货，C 和 D 有货。取全表前两名再检查库存会得到空集。在有货集合中取前两名，则应返回 C 和 D。这个例子里，过滤规定的是答案必须来自哪个集合。执行引擎可以重排物理操作，但最终需要遵守这条语义。

![全表先取两条会选中缺货的 A 和 B，在有货集合内取两条会返回 C 和 D](images/filtered-topk.png)

精确扫描可以逐个计算合格候选的距离，用大小为 K 的堆保留最优结果。堆满后，保守距离下界严格超过第 K 名即可剪枝；下界相等时，只有主键也注定落后才可跳过精算。过滤后集合很小时可直接精扫。ANN 用有限搜索换速度，具体损失取决于索引省掉了哪一步。

- HNSW 先在较稀疏的上层图导航，再到底层搜索。增加搜索宽度通常会访问更多候选。 [HNSW 原论文](https://arxiv.org/abs/1603.09320)
- IVF 先聚类分桶，再探测部分桶。若漏掉近邻所在的桶，末端重排也找不回来。后置过滤还可能耗尽候选预算。 [OceanSeek 向量索引](https://docs.oceanbase.com/oceanseek/V4.6.3-vector-index-overview)
- PQ 用子空间码本编号压缩向量。诊断时按同一度量和决胜规则比较三份 TopK：**合格全集用原向量精扫 → 固定候选集用原向量精排 → 同一候选集按 PQ 近似分排序**。前两份的差异可暴露真值近邻在召回时被遗漏，后两份的差异可暴露候选内部的打分误差。若最近邻 A 已被漏掉，后两种排序即使完全一致也找不回 A。 [PQ 原论文（公开 PDF）](https://rutgers-db.github.io/cs541-fall19/paper/pqscan.pdf)

过滤时还要决定何时缩小候选。有少量合格记录，可先走普通索引再精扫。允许近似、且候选范围很大时，可以让索引遍历利用过滤条件，或分批扩搜后过滤。后一条路径应记录实际拿到多少合格候选与扩搜次数。若不同过滤条件都用相同预算，稀有条件可能先耗尽预算。比较前置和后置过滤，应对照同一个过滤后的精确真值。 [OceanSeek 向量索引过滤策略](https://docs.oceanbase.com/oceanseek/V4.6.3-vector-index-hints)

### 2.3 用独立真值检查并行 TopK

**加赛实测。**

加赛的一个反例构造了 1,025 个候选。唯一最近的 `id=1024` 在候选末尾。接下来有五条等距行，`100、101` 在前一片，`544、545、546` 在后一片。独立参考对合格记录重算距离，并按「距离、主键」排序。取前五名应返回 `1024、100、101、544、545`。

宽度 1 和宽度 2 都返回这个顺序，距离与独立参考逐位一致。诊断计数也确认宽度 1 未进入并行路径，宽度 2 进入了一次。这个用例同时检查了末尾候选是否漏扫、跨切片的等距行是否按主键决胜，以及测试确实走到了目标路径。如果每片按同一全序保留本地前 K 名，片内未入选的行前面已经至少有 K 个更优候选，因此它也不可能进入全局前 K。实现还需保证各片候选覆盖完整，且剪枝规则保留可能胜出的行。 [加赛最后一次提测的实验材料](https://github.com/Client-Qv0/cpt-seekdb/blob/813a59ac4f08a9e47712913d2463e4a29c571b5e/agent/conversation.json)

**合并层小实验。** 原用例的等距候选恰好前片主键更小，因此错误地按片序决胜也可能通过。把距离为 1 的主键 40 放在前片，主键 20 放在后片，将 K 设为 1。Python 对照中，仅按距离合并返回 40，按 `(距离, 主键)` 合并返回 20。这样能单独检验并列决胜；输入是人工排列的切片，结论限于合并层模型。 [脚本和输出](#sqlite-reproduction)

检查引擎结果时还要区分候选是否找全、输出是否按约定排序。如果只比较返回 ID 的集合，同一批等距记录被打乱也可能通过。如果只比较并行与串行结果，两条路径共享的距离计算错误也可能被掩盖，这正是独立参考的用途。

### 2.4 Recall、QPS 和 P99 要在同一负载下读

本文的加赛对照采用严格 ID Recall。先在合格且可见的记录中按「距离、主键」计算真值 TopK，再数近似结果命中了多少个不同的真值 ID，分母为 `min(K, N)`。若 K=1 且 A、B 等距，主键规则选 A，那么返回 B 的严格 ID Recall 为 0；使用距离阈值的评估可以把 B 算作命中。空集合单测是否正确返回空，违反过滤条件单记为正确性失败。用户是否觉得搜出的商品合适，还需要相关性标注。 [ANN-Benchmarks 的召回口径](https://arxiv.org/html/1807.05614#S2.SS1)

QPS 是单位时间内完成的查询数，P99 表示约 99% 的请求在该延迟以内完成。增大索引搜索宽度可能提高 Recall，同时增加计算和排队。比较时固定数据、距离度量、K、查询集、预热和发压方式，分开报告有过滤和无过滤。固定到达速率时，可同时观察成功 QPS、超时率和 P99；按固定并发数发压时，慢请求会延迟下一次发送，要注明这种闭环口径。再扫描搜索宽度或探测桶数，从满足召回要求的配置中比较资源和延迟代价。 [ANN-Benchmarks 论文](https://arxiv.org/abs/1807.05614)

**设计推演。** 固定过滤条件与真值，以相同到达速率比较低、高两档搜索宽度，按常见和稀有条件分别记录 Recall、成功 QPS、超时率和 P99。应用还要查业务真值。例如团队 Agent 取当前周报模板，应先限定授权项目、按生效时间查版本。向量近邻的 Recall 再高，也不能代替这些检查。 [LongMemEval 的知识更新和时序评测](https://proceedings.iclr.cc/paper_files/paper/2025/hash/d813d324dbf0598bbdc9c8e79740ed01-Abstract-Conference.html)

**OceanSeek V4.6.3 的复验入口。** HNSW 的会话变量 `ob_hnsw_ef_search` 控制图搜索的邻居数量，IVF 的 `ob_ivf_nprobes` 控制探测多少聚类中心。可以逐项改变搜索预算，并在同一过滤条件和快照上记录 Recall 与延迟。用执行计划或运行时统计确认走了目标索引。以 IVF 为例，即使写了 `APPROXIMATE`，查询距离函数与建索引时的度量不匹配也可能绕开索引。 [OceanSeek 的 HNSW 搜索参数](https://docs.oceanbase.com/oceanseek/V4.6.3-ob_hnsw_ef_search) · [OceanSeek 的 IVF 使用说明](https://docs.oceanbase.com/oceanseek/V4.6.3-ivf-index)

对企业手册，可分别用精确料号、自然语言故障描述和受权限约束的查询测试全文、向量及融合三条路径。用人工分级标注算 nDCG@K，观察真正相关的页面排在多前面。这里的业务相关性和 ANN 对同一向量度量的近邻召回是两条测量轴。发现结果变差时，可以先查模型和度量，再查索引是否漏掉近邻。 [BEIR 检索评测论文](https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/hash/65b9eea6e1cc6bb9f0cd2a47751a186f-Abstract-round2.html)

### 2.5 开发中遇到的问题：向量内核通过单测，端到端收益没有复现

**加赛实测 · 本地候选。**

我们尝试让 AVX2 直接为 8 个候选生成位掩码并按置位收集结果。等阈值候选仍进入精算，40 组有序回包摘要与对照一致。相同的 10,000 行、128 维、1,000 条 TopK-10 本地负载中，查询中位降幅从首轮 **3.40%** 回落到确认轮 **1.60%**。确认轮未达到事先设定的 3%，因此弃用。归档可复算，完整复跑还需要本地候选补丁和驱动。累计耗时可算聚合 QPS，逐请求 P50/P99 和同批独立真值 Recall 缺测。 [Q7 实验归档](https://github.com/Client-Qv0/cpt-seekdb/blob/5228dbfd66aee4d9b8df57ce105fe193f08f3fab/validation/q7-survivor-mask-li-20261116/REPORT.md) · [逐轮计时与复算口径](#q7-pairs)

第一次达标只说明那一轮的耗时下降。确认轮之后，采用标准仍以实际请求的重复测量为准。用 OceanSeek 的 `MONITOR` 提示和 `DBMS_XPROFILE.DISPLAY_PROFILE()` 可查看实际过滤路径、切换原因、候选数量和各阶段耗时。并行线程的累计时间和重叠阶段的统计可用于定位，端到端时间要单独计时。 [OceanSeek 向量查询的执行统计](https://docs.oceanbase.com/oceanseek/V4.6.3-display_profile)

<a id="q7-pairs"></a>

<details>
<summary>复核 Q7：40 组逐轮计时字段和回包摘要</summary>

| 同一负载下的观察 | 首轮 20 组 | 确认轮 20 组 |
| --- | ---: | ---: |
| 查询耗时配对降幅中位数 | 3.40% | 1.60% |
| 候选更快的组数 | 17/20 | 16/20 |
| 聚合查询 QPS 中位数，对照 → 候选 | 8,973.9 → 9,236.0 | 8,864.6 → 9,115.7 |
| 完整有序回包摘要一致 | 20/20 | 20/20 |

两批均有半数查询含等值过滤。QPS 只计算已计时的查询阶段，不含写入和准备。确认轮另有旧基线运行，差异原因未定位。优化针对精确粗筛，未扫描 ANN 参数。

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

## 三、多模态 AI 列如何维护和恢复

### 3.1 从商品图片到混合检索

**外部资料。** 图文路用兼容的文本与图片编码器生成向量，再按相似度召回。全文路按标题和描述中的词召回。倒数排名融合（RRF）对每路第 r 名加 `1/(c+r)`，只对入选的候选计分。OceanSeek V4.6.3 的实验性图片语义索引用 `VARCHAR` 保存图片 URL，可自动生成向量并以文搜图。图片索引支持异步或手动刷新。 [OceanSeek 图片语义索引](https://docs.oceanbase.com/oceanseek/V4.6.3-semantic-search) · [pyseekdb 的 RRF 示例](https://github.com/oceanbase/pyseekdb/blob/develop/docs/guide/dql.md#53-hybrid-search)

seekdb 把库存等关系字段、商品描述和向量放在同一引擎内，支持在一条 SQL 中组合标量条件、全文与向量检索。对本例，应用可以少维护一套跨库复制和拼接结果的流程。使用融合时，仍需明确每路过滤条件、候选数量和打分方式。 [seekdb 混合检索概述](https://docs.seekdb.ai/seekdb/seekdb-overview/)

**教学样例。** 查询「雨天通勤背包」，只看有货商品。缺货 X 在图文向量路和全文路均排第一。固定全量顺序分别为 `X、A、B、C` 和 `X、C、B、A`，每路取两条，等权 RRF 设 `c=60`。下表为手算结果，另需在真实产品上核对两路候选、融合结果和刷新时序。

| 操作 | 图文向量路 | 全文路 | 融合结果 |
| --- | --- | --- | --- |
| 各取 Top2，再去掉缺货 X | X、A → A | X、C → C | 只剩 A 和 C，B 无法参与 |
| 在有货集合中各取 Top2 | A、B | C、B | B 得 `2/62` 居首，A、C 各 `1/61` |
| B 换图已提交，新向量待刷新，标题和描述未变 | A、C，B 的旧向量退出 | C、B | C 得 `1/61+1/62`，A 得 `1/61`，B 只从全文得 `1/62` |

B 的新向量进入索引后，应按新图与查询的相似度重新排序。本文的 `image_source_version` 只随图片对象或影响模型输入的字段变化，库存变化由查询直接过滤。图片引用应指向稳定对象版本或可核对的内容摘要，模型升级由独立的 `model_version` 标识。

产品复验固定四件商品、过滤条件和每路返回数，以 B 的新图提交为起点。每次比较全文路、向量路和融合排名时，三组结果须取自同一读快照，避免把数据版本变化误判为索引或融合策略的效果。

| 观测项 | 怎么记录 | 证据范围 |
| --- | --- | --- |
| 新版向量写回 | 记录写回成功的时间及图片版本 | 确认该版本的向量已写入。检索可见性还要用索引探针确认 |
| 向量索引命中新版 B | 用已确认能命中新版 B 且无并列的固定查询探测，核对执行路径、索引命中条目的 ID、图片版本与首次命中时间。轮询时记录上次未命中的时间 | 确认新版可通过向量索引检出。原业务查询的排名另测 |
| 原业务查询的排名 | 在同一读快照中记录两路候选和融合排名 | 确认用户实际看到的结果。要区分索引和融合的影响，需对照两路候选及其名次 |

B 可以在图片索引刷新前靠全文路返回，也可能在刷新后因相似度降低而掉出原查询的向量 Top2。预生成向量可用于复验过滤与融合，模型生成时延另测。

这里有两个独立的数量：每路允许送进融合的候选数，以及最终展示给用户的结果数。只增加最终展示数，无法把已经被各路 Top2 丢掉的 B 找回来。如果融合结果用于生成回答，还应返回命中商品及图片版本，方便追溯依据。

### 3.2 把模型调用移出写事务，用版本校验保护写回

**设计推演。**

同步生成会把模型耗时和失败带进写路径。样例选择异步维护，允许新图提交后短时间只有全文命中。

1. **提交源记录和任务。** 在同一数据库事务中更新图片引用和 `image_source_version`，并插入待处理任务。事务回滚时，两者一起撤销。任务记录包含商品主键、记录代次、图片源版本和目标模型版本。这个做法借鉴了事务发件箱，把待处理任务和业务更新一起持久化。 [Transactional Outbox](https://microservices.io/patterns/data/transactional-outbox.html)
2. **在事务外计算。** 后台执行器读取已提交的任务，用对应版本的图片生成向量。任务处理可能超时或重试，完成顺序也可能不同于提交顺序。
3. **在短事务里检查并发布。** 写回时原子检查当前记录仍存在，且记录代次、源版本和目标模型版本与任务相符。通过时才写入向量并更新状态。以这些字段组成的键去重，同一个任务重放只产生一份当前可用的结果。若任务表与向量表共用数据库事务，可原子提交结果和完成状态。
4. **查询检查派生版本并继续取候选。** 回表时按同一查询快照检查代次、图片源版本、模型版本和业务过滤，结果按当前记录去重。候选淘汰后可继续索引内过滤或分批取候选。向量已经生成但尚未进索引时，再考虑等待或对未索引部分做精确补查。

**候选被旧版本占满时也要补取。** 设索引按距离依次返回 A 旧版、B 当前版、A 当前版，两个当前向量都已在索引里，K 为 1。脚本中的最小对照显示，取一个再验版本会返回空，继续取下一个才能返回 B。这时只补查未入索引的行没有用。精确模式下，只有候选按最终全序到来或能证明剩余候选无法胜出，才能提前停止。ANN 模式可设置扩搜预算，耗尽时按接口约定回退或报告结果不完整。 [模型对照与运行输出](#sqlite-reproduction)

商品删除再以同一主键创建时，记录代次用于区分两条记录，即使图片源版本重新从 1 开始也能识别旧任务。同一机制可迁移到票据补传：旧附件的 OCR 结果退出当前版本，人工核定值另存并关联其附件。

![商品先后提交 v1 和 v2，v2 先完成且成功写回，迟到的 v1 被拒绝](images/ai-column-versioning.png)

图中 v2 已写回，此时仅检查向量为空也会拒绝 v1。第 3.3 节检验版本条件的那组让 v2 已提交、向量仍为空。弱条件误写 1 行，完整版本条件更新 0 行。

**seekdb 的索引维护。** v1.3.0 发布说明中，Change Stream 从提交日志组装事务变更，分派器按行键路由，同键串行、不同键可并行。决赛分支的 README 描述了查询同时访问增量 HNSW 与快照索引。异步模式让主表写入与索引维护分开，代价是提交后可能要等索引追平。本节任务表处理更早一步，确认外部模型返回的向量属于当前图片。 [seekdb v1.3.0 异步索引发布说明](https://github.com/oceanbase/seekdb/releases/tag/v1.3.0) · [决赛分支的两级 HNSW 说明](https://github.com/oceanbase/seekdb/blob/30a2eac120eb1cbd72fcde64eea02b088cac8e71/README.md#why-seekdb-for-agents)

产品复验可用 pyseekdb 的 `Collection.refresh_index()` 建立显式刷新后对照。测自然追平时间时，沿用 §3.1 的向量探针观察后台刷新，单独记录写回与索引命中的间隔。 [seekdb SDK 刷新说明](https://docs.seekdb.ai/seekdb/changelog/)

### 3.3 用事务模型检验版本校验、乱序与重试

**SQLite 小实验。** 旧对照先让前台提交图片版本 2 并写入了新向量。此时仅检查主键和向量为空也会返回 0 行，看不出版本条件是否起作用。改用两个连接，让前台提交版本 2 但向量仍为空，工作连接再写回旧 v1。两组都满足向量为空，只有完整条件检查记录代次、图片源版本和模型版本。

| 检查 | 观察结果 |
| --- | --- |
| 图片版本 2 已有向量，迟到的 v1 写回 | 仅验主键和空值、以及完整版本检查，均更新 0 行 |
| **新图已提交，向量仍空，迟到的 v1 写回** | **仅验主键和空值更新 1 行，写入旧 v1。完整检查更新 0 行，等待正确向量** |
| v2 先完成，v1 晚到 | v2 为 `done`，v1 更新 0 行并成为 `stale`，无法再次领取 |
| 更新至 v3 后回滚 | 保留 v2，v3 任务数为 0 |
| 同主键删除重建，或模型版本升级 | 旧代次和旧模型写回均更新 0 行 |
| 写回提交后子进程直接退出，重开后重放 | 已发布向量和 `done` 仍可读，重放更新 0 行 |
| 领取后连接关闭，重开并推进测试时钟 | 到期前不能重领。到期后尝试号从 1 增至 2，旧尝试更新 0 行，新尝试更新 1 行 |

版本条件保护写回的对象，空值条件约束同一版本首次发布。脚本用字符串表示模型输出，提交后退出用例开启 WAL 和 `synchronous=FULL`。租约用例以可控时间模拟期限，生产应在持有写锁后用统一时间源核对。 [复现脚本和运行输出](#sqlite-reproduction) · [SQLite 写事务](https://www.sqlite.org/lang_transaction.html)

这里的写回只在一条条件更新中完成。工作连接最初读到的版本可以用来生成结果，发布时仍要重新核对该版本是否有效。如果任务已经失去租约，即使它终于算出了与当前行匹配的向量，也由新的租约持有人完成发布。

<a id="sqlite-reproduction"></a>

<details>
<summary>复核版本校验、任务租约、索引交接和 TopK 对照</summary>

将代码保存为 `sqlite_reproduce.py`，执行 `python sqlite_reproduce.py`。脚本使用 Python 标准库和临时 SQLite 数据库。租约用例使用新库默认日志模式，两连接按确定的语句顺序复现交错，索引用候选表和有序变更表模拟。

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


def access_path_cases():
    with closing(sqlite3.connect(":memory:")) as db:
        db.executescript("""
            CREATE TABLE item(id INTEGER PRIMARY KEY, stock INTEGER, distance INTEGER);
            INSERT INTO item VALUES (1,0,1),(2,1,2),(3,1,2);
            CREATE INDEX by_stock ON item(stock);
            CREATE INDEX by_distance ON item(distance,id DESC);
        """)
        distance_only_top1 = {}
        for name in ("by_stock", "by_distance"):
            base_sql = f"SELECT id FROM item INDEXED BY {name} WHERE stock=1"
            ordered = base_sql + " ORDER BY distance,id"
            assert any(name in row[3] for row in db.execute("EXPLAIN QUERY PLAN " + ordered))
            assert db.execute(ordered + " LIMIT 2").fetchall() == [(2,), (3,)]
            assert db.execute(ordered + " LIMIT 1").fetchall() == [(2,)]
            # With no tie-breaker, the first ID is an observation, not an SQL guarantee.
            distance_only_top1[name] = db.execute(
                base_sql + " ORDER BY distance LIMIT 1"
            ).fetchone()[0]
        wrong = db.execute("""SELECT id FROM
            (SELECT id,stock FROM item ORDER BY distance,id LIMIT 1) WHERE stock=1""").fetchall()
        assert wrong == []
        print(f"exact_sql: both_ordered=[2,3]; both_top1=2; "
              f"distance_only_top1={distance_only_top1}; limit_before_filter=[]")


def reader_snapshot_case(path):
    with closing(sqlite3.connect(path)) as reader, closing(sqlite3.connect(path)) as writer:
        assert writer.execute("PRAGMA journal_mode=WAL").fetchone() == ("wal",)
        writer.executescript("""
            CREATE TABLE source(id TEXT PRIMARY KEY, rev INTEGER, x REAL);
            CREATE TABLE latest(id TEXT PRIMARY KEY, rev INTEGER, x REAL);
            INSERT INTO source VALUES ('A',1,0.1),('B',1,0.2);
            INSERT INTO latest SELECT * FROM source;
        """)
        scan = "SELECT id FROM source ORDER BY abs(x),id LIMIT 1"
        all_candidates = "SELECT id,rev FROM latest ORDER BY abs(x),id"
        reader.execute("BEGIN")
        assert reader.execute(scan).fetchone() == ("A",)  # First read pins S.
        with writer:
            writer.execute("UPDATE source SET rev=2,x=0.9 WHERE id='A'")
            writer.execute("UPDATE latest SET rev=2,x=0.9 WHERE id='A'")
        assert writer.execute(scan).fetchone() == ("B",)
        newer = writer.execute(all_candidates).fetchall()
        assert newer == [("B",1), ("A",2)]
        same_snapshot = reader.execute(all_candidates).fetchall()
        assert same_snapshot == [("A",1), ("B",1)]

        def checked_ids(candidates):
            return [key for key, revision in candidates if reader.execute(
                "SELECT 1 FROM source WHERE id=? AND rev=?", (key,revision)).fetchone()]

        latest_checked = checked_ids(newer)
        same_checked = checked_ids(same_snapshot)
        assert latest_checked == ["B"]  # Every latest entry was checked.
        assert same_checked == ["A", "B"] and same_checked[0] == "A"
        assert reader.execute(scan).fetchone() == ("A",) # Snapshot scan recovers the true winner.
        reader.rollback()
        assert reader.execute(scan).fetchone() == ("B",)
        print("reader_snapshot: exact_S=A; latest_checked_in_S=[B]; "
              "same_checked_in_S=[A,B]; same_top1=A; scan_S=A; fresh=B")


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


def index_cutover_cases(path, guarded):
    active_view = """SELECT route.name, progress.seq, index_view.value FROM route
        JOIN progress USING(name) JOIN index_view USING(name)"""
    with closing(sqlite3.connect(path, timeout=0)) as source, closing(sqlite3.connect(path)) as index:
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

        with index:
            if guarded:
                index.execute("BEGIN IMMEDIATE")
            head, = index.execute("SELECT max(seq) FROM changes").fetchone()
            assert head == 2
            assert source.execute("SELECT name FROM route").fetchone() == ("old",)
            try:
                commit_change(source, 3, "v4")
                write_result = "committed"
            except sqlite3.OperationalError as error:
                if error.sqlite_errorcode != sqlite3.SQLITE_BUSY:
                    raise
                write_result = "SQLITE_BUSY"
            assert write_result == ("SQLITE_BUSY" if guarded else "committed")
            assert not source.in_transaction
            source_head, = source.execute("SELECT max(seq) FROM changes").fetchone()
            assert source_head == (2 if guarded else 3)
            catch_up(index, "new", head)
            index.execute("UPDATE route SET name='new'")
        assert source.execute(active_view).fetchone() == ("new", 2, "v3")
        source_value, = source.execute("SELECT value FROM source").fetchone()
        assert source_value == ("v3" if guarded else "v4")
        print(f"cutover: barrier={guarded}; read_H=2; seq3_before_route={write_result}; "
              f"source_at_switch={source_value}; cursor=2; indexed=v3")
        if guarded:
            commit_change(source, 3, "v4")
            assert source.execute("SELECT seq,value FROM changes WHERE seq=3").fetchone() == (3, "v4")
            print("cutover_retry: seq3_after_route=committed")
    with closing(sqlite3.connect(path)) as index:
        with index:
            index.execute("BEGIN IMMEDIATE")
            active, = index.execute("SELECT name FROM route").fetchone()
            head, = index.execute("SELECT max(seq) FROM changes").fetchone()
            catch_up(index, active, head)
        assert index.execute(active_view).fetchone() == ("new", 3, "v4")
    print(f"cutover_reopen: barrier={guarded}; active=new; cursor=3; value=v4")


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
        index_cutover_cases(Path(folder) / "cutover_control.sqlite", guarded=False)
        index_cutover_cases(Path(folder) / "cutover_barrier.sqlite", guarded=True)
        access_path_cases()
        reader_snapshot_case(Path(folder) / "reader_snapshot.sqlite")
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
cutover: barrier=False; read_H=2; seq3_before_route=committed; source_at_switch=v4; cursor=2; indexed=v3
cutover_reopen: barrier=False; active=new; cursor=3; value=v4
cutover: barrier=True; read_H=2; seq3_before_route=SQLITE_BUSY; source_at_switch=v3; cursor=2; indexed=v3
cutover_retry: seq3_after_route=committed
cutover_reopen: barrier=True; active=new; cursor=3; value=v4
exact_sql: both_ordered=[2,3]; both_top1=2; distance_only_top1={'by_stock': 2, 'by_distance': 3}; limit_before_filter=[]
reader_snapshot: exact_S=A; latest_checked_in_S=[B]; same_checked_in_S=[A,B]; same_top1=A; scan_S=A; fresh=B
```

</details>

### 3.4 崩溃恢复与索引重建

**设计推演。** 任务领取时原子记录租约和递增的尝试号，续租和写回均核对尝试号和有效期。成功则将结果和 `done` 一起提交，确认过期的任务置为 `stale`，永久失败或超过重试上限的任务置为 `failed`。暂时失败按退避时间再领取，worker 失联时等租约到期重领。确认丢失可按终态去重，模型调用本身仍可能重复。当前模型验证的是发布时发现过期，若要节省旧任务的模型调用，还应在领取后、调用前检查。

新索引从一致快照和对应日志位置 `S` 起步，持久记录连续应用到的位点 `W`。切换时与源写入短暂串行，打开屏障后重新读取提交头 `H`，追到 `H` 后发布新路由和进度。尾部过长则释放屏障继续追赶。切换后由新索引消费者从持久位置续读。实际索引和进度分处两套存储时，应先让索引变更落盘，再推进进度，重放须幂等。删除事件还要带记录代次，避免旧删除误伤重建后的记录。 [PostgreSQL 导出快照与逻辑变更流](https://www.postgresql.org/docs/17/logicaldecoding-explanation.html#LOGICALDECODING-EXPLANATION-EXPORTED-SNAPSHOTS)

决赛分支源码也区分两种恢复位置。Change Stream 分派器恢复时加载已持久化的应用进度 `applied_scn`，读取器结合持久化的 `min_dep_lsn` 与日志可读区间选择扫描起点。前者回答变更已应用到哪里，后者回答日志从哪里继续读。按 OceanSeek V4.6.3 文档，全量重建期间仍可使用旧索引，新索引构建成功后接管，构建失败时继续使用旧索引。下方用 SQLite 模型复验报告里的切换屏障。 [分派器恢复进度](https://github.com/oceanbase/seekdb/blob/30a2eac120eb1cbd72fcde64eea02b088cac8e71/src/observer/change_stream/ob_change_stream_dispatcher.cpp#L91-L124) · [读取器恢复位置](https://github.com/oceanbase/seekdb/blob/30a2eac120eb1cbd72fcde64eea02b088cac8e71/src/observer/change_stream/ob_change_stream_fetcher.cpp#L119-L157) · [OceanSeek 索引运维说明](https://docs.oceanbase.com/oceanseek/V4.6.3-vector-index-monitor-and-maintain)

**SQLite 小实验。** 新索引检查到 `W=1` 后，源连接提交序号 2（v3）。切换连接读到 `H=2` 后暂停，路由仍为旧索引。此时让第二个、零等待的写连接尝试提交序号 3（v4）。

| 对照 | 尝试切换前提交序号 3 | 路由切换瞬间 |
| --- | --- | --- |
| 不加写屏障 | 提交成功 | 源已是 v4，新索引只有 v3 |
| 加 `BEGIN IMMEDIATE` | 收到 `SQLITE_BUSY` | 源与新索引都为 v3，切换后重试提交成功 |

两组重开消费者后均从持久进度续到序号 3、读到 v4。差异发生在读头部到发布路由的窗口。实验验证的是同一个 SQLite 数据库内的写屏障和确定性交错。真实 seekdb 索引交接仍待验证，重点是不同持久化边界的故障重放和实际追平延迟。 [可执行对照与输出](#sqlite-reproduction)

切换完成后，后续查询仍可能要求读到比 H 更新的提交。可以按请求要求的位点等待消费者，或合并尚未索引的日志尾部。若采用短时缺失策略，客户端应能区分这段等待和永久无结果。验收时可以在应用索引变更后、推进进度前中断，再检查重放是否幂等。对删除重建，还应重放一条旧代次的删除并确认新代次仍可搜到。

**SQLite 双连接模型：混用快照可能漏掉旧最近邻。** 读连接先固定快照 S，对查询点 0，A、B 的距离分别为 0.1、0.2，真值为 A。另一连接把 A 的距离更新为 0.9，并在同一事务更新只留当前版本的候选表。用最新连接的完整候选流在 S 回表，只有 B 通过，因为 A 旧版已经退出这条流。

对照组在同一读连接的 S 中取候选，再执行相同的版本校验，A、B 都通过，Top1 恢复为 A，与 S 内精扫一致。这个结果验证的是 SQLite 候选表的快照错配，真实 seekdb 索引路径仍待验证。若接口承诺 S 上的精确 TopK，候选生成与回表校验都须与 S 相容。固定索引代次后，还要确认该代次能提供 S 可见的候选。回表校验无法找回候选流里缺失的 A 旧版，此时可回退到 S 内精扫。 [脚本与输出](#sqlite-reproduction)

![同一个快照 S 校验两种完整候选流。最新候选流缺少 A 的旧向量，Top1 为 B。从 S 取候选，Top1 为 A，与 S 内精扫一致。](images/snapshot-top1.png)

图中距离为 SQLite 模型设定的一维输入。两组校验使用同一个 S，差异来自候选流是否含有 A 的旧向量。

### 3.5 引入新模型时怎样切换索引

**设计推演。** 用 `(商品 ID, 代次, 图片源版本, 模型版本)` 让两套向量与索引并存，并向两套目标回放增删改。用同一批人工标注查询比较业务效果，再按各自空间的真值测 ANN 召回和 P99。切换时编码器与索引成对发布，旧索引若要回退仍须保持更新。第 3.3 节的单槽模型只验证了旧模型写回被拒绝。

例如新模型即使输出维度相同，坐标空间也可能已经变了。上线前应分别检查新索引的回填完成率、追平位置和业务查询质量。若新模型只覆盖了部分商品，需要明确等到何时再切换，避免上线后把回填缺口误判为新模型质量下降。

## 四、复盘

我们原先在三处做了错误的简化，实验结果使判断发生了变化：

- **我们原先把“没有成功回包”当成“没有提交”。** 两个强杀时点都没有回包，重启后却分别看到 0 行和 100 行，因此只能把结果视为未知，并在应用层留下可查询的业务操作号。
- **我们原先容易用首轮收益判断一个优化是否有效。** Q7 的首轮是 3.40%，确认轮只有 1.60%，所以采用标准必须以相同真值、相同负载下的重复测量为准。
- **我们原先把图片写回成功当成马上可搜索。** 版本写回、索引追平和查询快照可见是三个时点，候选被旧版本占满时还必须继续取候选。

## 五、尚未验证的边界

- R1、Q7 的性能结论限于各自负载和硬件，测量口径见对应小节。
- SQLite 脚本验证单库事务与确定性交错。真实模型延迟、跨存储提交、索引追平、读快照兼容性及多 worker 恢复仍需目标环境验证。
- 第 3.1、3.5 节的混合检索、回填和模型切换是设计与验收方案，不能视为已经在 seekdb 上完成实现。

正文中的可复算入口集中在 [R1 逐对耗时](#r1-pairs)、[Q7 逐轮数据](#q7-pairs) 和 [SQLite 脚本与输出](#sqlite-reproduction)。没有原始记录的数值不用于证明最终提测版的收益。
