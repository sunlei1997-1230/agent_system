# 领域设计：广告召回/精排逻辑最小粒度抽取

## 1. 问题定义

从多个 Java 广告系统代码仓库中，识别并抽取召回（Recall）与精排（Ranking）阶段中
**可独立复用的最小粒度逻辑类**，形成一套可检索、可引用的广告逻辑资产库。

与通用编码 agent 不同：这不是对话式交互，而是**批处理提取流水线**，
agent 只负责其中需要语义判断的节点，其余环节用确定性工具完成。

## 2. 最小粒度单元规格

一个候选单元要进入资产库，需满足：

- 单类或单方法，职责单一。
- 可脱离框架：不强绑定 Spring / gRPC 注解，注解可剥离。
- 外部依赖 ≤ N 且可注入；无静态可变全局状态。
- 输入输出可序列化，能快速构造测试输入。
- 可独立编译，配有通过的 JUnit 测试。

## 3. 领域能力分类体系（Taxonomy）

### 召回原子能力
| 标签 | 说明 |
|---|---|
| request_parse | 请求解析 / 参数归一化 |
| feature_fetch | 用户 / 广告特征获取 |
| index_retrieve | 索引 / 向量检索（ANN / 倒排 / 关键词） |
| candidate_score | 候选粗算分（相关性 / 权重） |
| merge_dedup | 多路合并与去重 |
| filter_rule | 过滤规则（频控 / 曝光 / 黑名单 / 定向 / 预算） |
| topk_truncate | TopK 截断 |
| bid_threshold | 出价 / 门槛判定 |
| ab_split | AB 实验分流 |
| fallback_recall | 兜底 / 默认召回 |

### 精排原子能力
| 标签 | 说明 |
|---|---|
| feature_cross | 特征拼接与交叉特征 |
| feature_norm | 归一化 / 分桶 / 离散化 |
| model_infer | 模型推理封装（TF / ONNX / XGB） |
| score_calibrate | pCTR / pCVR 校准 |
| ecpm_calc | eCPM / bid 计算 |
| rank_truncate | 排序与截断 |
| rerank_diversity | 重排 / 多样性打散 |
| business_rule | 业务规则（广告主预算 / 负反馈） |
| batch_degrade | 批量并发推理与降级 |

## 4. 能力卡片（结构化输出 schema）

每个候选单元由理解层产出：

```
capability_card:
  unit_id: 仓库 + 路径 + 类/方法名
  tags: [taxonomy 标签...]
  intent: 一句话职责
  inputs: [类型, 语义]
  outputs: [类型, 语义]
  deps: [外部依赖]
  side_effects: [无 / 有说明]
  assumptions: [前提条件]
  testability: 可测试 / 需解耦 / 不可抽
  representative_rank: 候选代表度
```

## 5. 流水线

```
多仓库
  │
  ▼ ① 解析层（确定性）
  JavaParser / tree-sitter-java → AST → 类/方法切分 → 依赖图
  收集 Maven / Gradle 构建信息
  │
  ▼ ② 理解层（agent，按能力标签树）
  每个候选单元 → 能力卡片（schema 强约束）
  │
  ▼ ③ 归纳层（embedding + agent 复核）
  跨仓库同能力聚类 → 选 canonical 代表
  │
  ▼ ④ 抽取层（agent，强模型）
  抽成独立模块 + 最小依赖 + 接口 + Javadoc
  │
  ▼ ⑤ 验证层（确定性，关键）
  编译 / 静态检查 / 单测 / 差分特征化测试
  │
  ▼ ⑥ 资产库（可检索）
  Maven 多模块：recall / rank / common
  │
  ▼ ⑦ 人工评审（promote 门）
```

## 6. 领域特有要点

### 6.1 差分特征化测试
抽取最怕数值算错。做法：从原代码路径录制脱敏的 (输入, 输出) 对，
抽出的类跑同样输入，断言输出一致（数值容许容差）。
比让 agent 自写测试可靠得多。

### 6.2 强耦合解耦
广告代码常绑定 AB 实验平台、配置中心、特征服务。
抽取时要把「读配置 / 查实验 / 取特征」抽象成接口，
canonical 库只保留纯逻辑，运行时实现由调用方注入。
无法解耦的单元标记为不可抽，宁缺毋滥。

### 6.3 合规与脱敏
测试数据全部使用合成/脱敏样本，不引入真实用户与广告主数据。

## 7. 系统形态调整

原来的 `architecture.md` 里「终端 REPL 编程 agent」不适合该场景。调整后：

- **编排层**：批处理任务运行器（按仓库/目录分片、断点续跑、进度追踪）。
- **agent 节点**：只负责语义环节（理解/归纳/抽取），输入输出强 schema。
- **确定性节点**：解析、构建、测试执行。
- **模型分级**：理解层用便宜模型，抽取层用强模型，控制成本。
- **资产库**：能力卡片 + 代码 + 向量索引，可搜索。

## 8. 已确认事实

1. 仓库数量：10 个。
2. 单仓库规模：10 万行以上。
3. 有人工抽取结果，可作为评测对比 / 范例。
4. 产物形态：只要代码。
5. 只做 Java。

## 9. 对齐美团广告平台化模型

参考《广告平台化的探索与实践》（美团外卖广告，2022）：
https://tech.meituan.com/2022/03/03/Exploration-and-Practice-of-Advertising-Engine.html

### 9.1 概念映射

| 美团概念 | 定义 | 本项目对应物 |
|---|---|---|
| Action | 最小不可拆分的业务逻辑单元 | 要抽取的最小粒度逻辑类 |
| 基础 Action | 所有业务可复用 | 抽取目标（最高价值） |
| 模块 Action | 多业务线复用 | 抽取目标 |
| 业务 Action / 扩展点 | 单一业务定制 | 抽取目标（标注层级） |
| 工具 | 与业务无关的通用功能 | 无状态工具类 |
| 组件 | 可独立部署的功能模块 | 组件（Prepare/Process/Post） |
| Stage | 多个 Action 的组合 | 流程聚合，不单独抽 |
| Context | Action 执行环境依赖 | 抽取时的标准化输入 |
| Base Action | 所有 Action 统一基类 | 抽出的类继承它 |

### 9.2 两个正交分类维度

- 维度 A（业务能力）：召回 / 精排 / 机制 / 创意 / 通用
- 维度 B（复用层级）：基础 Action / 模块 Action / 业务扩展点 / 工具 / 组件

### 9.3 产物规格（平台化 Action）

抽取出的类应满足：

1. 继承统一 `BaseAction`，实现统一接口。
2. 入参使用标准化 `Context` / `Param`。
3. 带注解元数据：`@LppAbility`（基础/模块能力）或 `@LppExtension`（扩展点），
   字段含 name / desc / param / response / func / cost。
4. 标注 input 字段集合 / output 字段集合（供全图化编排推导依赖）。
5. 组件类按 Prepare / Process / Post 三段模板。

### 9.4 与全图化编排的衔接

美团用 ASM 解析每个 Action 的 input/output 字段集合，按
`input_x ∩ output_y ≠ ∅` 或 `output_x ∩ output_y ≠ ∅` 判定依赖，
反向解析 + 剪枝生成 DAG。我们抽取时直接标注字段集，
后续用确定性程序即可推导依赖图，无需 agent。

### 9.5 现实差距

现有仓库是平台化之前的烟囱代码（无 Action 抽象、强绑定 Spring/实验/配置/特征服务），
本项目本质是「逆向迁移」：识别可抽单元 → 解耦 → 生成标准 Action + 元数据。
这比正向建设更难，也正是 agent 与人工样本校价值所在。
