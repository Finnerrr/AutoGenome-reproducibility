# AutoGenome 数据划分与模型版本

以下配置对应 66 服务器上 AutoGenome 使用的三项二分类任务。每个任务的划分在各骨干间共享。训练集用于更新参数，验证集用于架构和检查点选择，测试集用于报告最终 AUROC。服务器文件路径均相对于 `AutoGenomics` 项目根目录。

## 数据集划分

| 实验数据集 | 上游任务 | 输入长度 | 训练集 | 验证集 | 测试集 | 上游数据 |
| --- | --- | ---: | ---: | ---: | ---: | --- |
| GB-Cohn | Genomic Benchmarks 的人类增强子分类 `human_enhancers_cohn` | 500 bp | 18,758 | 2,085 | 6,948 | [Genomic Benchmarks v1](https://zenodo.org/records/15324459) |
| LRB-Enhancer | Genomics Long-Range Benchmark 的增强子分类 | 8,192 bp | 29,426 | 574 | 30,000 | [LRB 数据集](https://huggingface.co/datasets/InstaDeepAI/genomics-long-range-benchmark) · [调控元件数据文件](https://huggingface.co/datasets/InstaDeepAI/genomics-long-range-benchmark/tree/main/regulatory_elements) |
| NTB-H3K36me3 | Nucleotide Transformer Benchmark 的酵母 H3K36me3 分类 | 500 bp | 28,252 | 3,140 | 3,488 | [NTB 原始 H3K36me3 子集](https://huggingface.co/datasets/InstaDeepAI/nucleotide_transformer_downstream_tasks/tree/main/H3K36me3) |

### GB-Cohn

保留上游的 6,948 条官方测试样本。对原训练集的 20,843 条序列按二分类标签分层，使用随机种子 `42` 留出约 10% 作为验证集，其余用于训练。划分记录位于 `datasets/ready/GB/human_enhancers_cohn/split_summary.json`。 [GB-Cohn 划分摘要](datasets/GB-Cohn/split_summary.json)

### LRB-Enhancer

从上游 `enhancer_dataset.csv` 读取标签和 200 bp 目标区间，以该区间为中心从 GRCh38 参考基因组提取 8,192 bp 输入序列。在染色体边界处用 `N` 补齐。

#### 下采样策略

先按染色体划分候选池。从上游训练划分中留出 `chr22` 作验证集，使用 `chr8` 和 `chr9` 作为测试集，排除 `chrX` 和 `chrY`。随后以 `42` 为随机种子，在每个候选池内按二分类标签分层进行蓄水池采样（reservoir sampling），得到固定的 60,000 条序列子集。标签 `0` 和 `1` 分别占最终子集的 47.86% 和 52.14%。

| 划分 | 染色体 | 候选池大小 | 保留样本数 | 标签 0 | 标签 1 |
| --- | --- | ---: | ---: | ---: | ---: |
| 训练 | `chr1`–`chr7`、`chr10`–`chr21` | 1,777,846 | 29,426 | 13,992 | 15,434 |
| 验证 | `chr22` | 36,657 | 574 | 248 | 326 |
| 测试 | `chr8`、`chr9` | 192,201 | 30,000 | 14,475 | 15,525 |
| 合计 | | 2,006,704 | 60,000 | 28,715 | 31,285 |

实验使用 `datasets/ready/LRB/regulatory_element_enhancer_8k/` 中的固定划分。`parquet/` 内含 `train.parquet`、`validation.parquet`、`test.parquet` 和抽样说明 `README.md`。`hf_dataset/` 是同一划分的 Hugging Face Datasets 格式。各模型使用同一份原始序列及标签，再按各自的输入接口处理序列。 [LRB-Enhancer 划分索引](datasets/LRB-Enhancer/dataset_manifest.json)

### NTB-H3K36me3

采用 `nucleotide_transformer_downstream_tasks` 原始版的 H3K36me3 子集。保留 3,488 条官方测试样本，对原训练集的 31,392 条序列按二分类标签分层，使用随机种子 `42` 留出约 10% 作为验证集，其余用于训练。划分记录位于 `datasets/ready/NTB/H3K36me3/split_summary.json`。 [NTB-H3K36me3 划分摘要](datasets/NTB-H3K36me3/split_summary.json)

## 预训练模型与权重

| 模型 | 实验所用版本 | 项目内权重位置 | 官方权重 |
| --- | --- | --- | --- |
| NTv3 | Nucleotide Transformer v3 650M 预训练版，`NTv3_650M_pre` | `GLMs/pretrained_weights/NTv3/NTv3_650M_pre/` | [InstaDeepAI/NTv3_650M_pre](https://huggingface.co/InstaDeepAI/NTv3_650M_pre) |
| SUCCEED | 131,072 bp 输入、128 bp 预训练输出分辨率 | `GLMs/pretrained_weights/SUCCEED/131072bp.pth` | [131072bp.pth 权重](https://drive.google.com/file/d/1oxs7fAf_UQyQifieRX6S8ONW9n0vBgrS/view?usp=drive_link) · [SUCCEED 官方仓库](https://github.com/bioczsun/SUCCEED#2-fine-tuning-on-new-dataset) |
| Genos | Genos-1.2B，Hugging Face PyTorch 检查点 | `GLMs/pretrained_weights/Genos-1.2B/` | [BGI-HangzhouAI/Genos-1.2B](https://huggingface.co/BGI-HangzhouAI/Genos-1.2B) |

SUCCEED 的 `.pth` 文件约 138 MB，包含模型权重和优化器状态。服务器下游实验配置中，SUCCEED 冻结骨干的参数量为 11,474,701。

## 补充图

### GB-Cohn 的 AUROC 与可训练 PEFT 参数量

![GB-Cohn 上各方法的测试 AUROC 与可训练 PEFT 参数量，包含三个骨干和跨骨干平均结果](figures/AutoGenome_performance_parameters_final.png)

图中比较了 AutoGenome、LoRA、单一模块搜索空间和不同搜索算法。横轴以百万参数为单位并采用对数刻度，最右栏为三个骨干的算术平均。

图中 SUCCEED 的 LoRA 点采用 0.853 M 个可训练 PEFT 参数，对应的运行记录尚待核验。Average 栏的 LoRA 点包含此数值。

### 选定架构的模块与插入位置

![NTv3 在 GB-Cohn 和 NTB-H3K36me3 上及 Genos 在 GB-Cohn 上选出的 PEFT 架构](figures/AutoGenome_selected_architecture_insertions_final.png)

图中三个实例给出了所选模块类型、插入的 Transformer 区块、适配器瓶颈宽度或前缀长度，以及相应的测试 AUROC。
