# Praxis（知行）数据架构文档

> **范围声明（2026-07-21）**：本文档只回答"数据长什么样、存在哪、怎么组织"——数据域、节点schema、物理存储映射、可变性规则。**不覆盖"代码怎么跑、系统怎么部署、LLM怎么被调用"**，这一层单独见[`SYSTEM_ARCHITECTURE.md`](SYSTEM_ARCHITECTURE.md)。本文档原名`ARCHITECTURE.md`，改名是因为原名暗示"覆盖全部架构"，但实际内容一直只是数据模型——先把名字改准确，再把缺的运行时架构补齐，不让一份文档背它管不了的范围。
>
> 历史：此前的架构设计以"融合ex-cort与cognlens2并超越两者"为立项前提，产出见姊妹仓库`ex-cort/archive/APP_ARCHITECTURE_v1_fusion.md`（2026-07-20归档）。本文档不再以那个前提为出发点——见下方§0。本项目于2026-07-20从ex-cort仓库独立出来，成为`D:\AI_workspace`下与`ex-cort`、`cognlens2`并列的独立项目。2026-07-21进行过一轮结构性重写（详见变更记录）：撤掉独立的Domain类型和MentalMap/InnerSelf类型，收敛成Area+Project两种可递归嵌套的节点，内圣内容（motive/belief）变成Resource的两种`kind`，UMG/Profile/Focus三层机制取代此前零散的"心智地图浏览"设想。

## 0. 起点：一个数字分身要做的三件事

不问"两个系统各自做了什么"，只问一个问题：**一个随你使用而不断增值的分身，最基本要做哪几件事？**

1. **记住发生了什么**——你做过的、遇到的、系统自己检查出来的，都是事件。不记这些，分身没有材料可学。
2. **把值得反复用的东西沉淀下来**——不是每件事都要记一辈子，但被验证有效的判断和做法，该被固化，下次直接用，不必每次重新想一遍。
3. **理解你，而不只是记录你**——单纯的流水账不构成"懂你"。分身要在事件背后读出你真正想要什么、相信什么、正在被什么牵制——这是一层需要专门提炼、专门维护的理解，不能指望现算。

这三件事不是三个可以互相替代的抽屉，是三种**不同的保鲜期和修订规则**：

| | 保鲜期 | 能不能被修订 |
|---|---|---|
| 事件 | 永久——历史就是历史 | **不能**。如果之后有新理解，是新增一条记录指回它，不是回头改这一条 |
| 沉淀产出 | 直到被更好的取代 | **能**。今天最好的方法，明天可能被验证出更好的 |
| 内圣理解 | 随认知深化持续校准 | **能，但要谨慎**——修订它牵动的是"我以为我懂你"这件事本身 |

这个"保鲜期/能否修订"的差异，是后面所有存储、确认、检索设计的地基——不是先定了几个类别再找理由分层，是这三件事**天生**就该被区别对待。

## 1. 三个数据域

### 1.1 事件域（Event）——发生过的事，不可篡改

**判据**：内容一旦记下就不再变。事后有新理解，永远是新增一条、指回原事件，从不回头改写。

**三个来源**（任何事件都能归到其中一类）：
- **外部输入自动完成**——一份材料送进来，系统自动处理产生的事件
- **用户输入**——你直接说的、做的、点的
- **系统内部检查**——系统自己运行的巡检、反思、模式发现产生的事件

**内部三种角色**（同为"事件"，但在因果链条里的位置不同，混着记就答不出"为什么会这样""这么做有没有效"）：
- **触发**——引发事情的情境或刺激
- **行动**——主体做出的、有意志参与的反应
- **结果**——事情的客观结局

三者串起来才是一条能被复盘的因果链（触发→行动→结果），单独一种都讲不出故事。

**唯一的例外——用户主权下的整体清除，不是编辑**："不可篡改"约束的是系统自己不能悄悄回写/篡改历史，不是剥夺用户清除自己数据的权利。用户可以对一个具体Session（连同它名下全部Event）发起整体清除——这是一次显式、独立于分身之外的用户操作，跟3.10自省驱动"直接编辑不经确认，主权最大"是同一类原则的延伸（见§4可变性规则）。**物理上就是删除这个Session的两个文件**（`<session_id>.md`+`<session_id>.events.jsonl`，见§3.3/§3.8），不是删目录也不是逐条挑Event删——**清除的粒度锁定在整个Session**，不支持挑着删单条Event，避免选择性删除破坏因果链的可读性（留下的记录如果引用了被删掉的那一条，会读不懂上下文），要清就整个会话一起清。这条例外的现实动机是：PRD 3.2红线2覆盖的是自伤意念、严重创伤披露这类高度敏感的对话，即使这类对话"不生成动机/信念候选"，按§2"持续记录"的要求依然要如实落盘——分身不能因为内容敏感就选择性不记，但用户事后应该保留把这段记录彻底清掉的权利，本地优先不等于没有隐私风险（设备丢失、被他人翻看、用户自己想清掉一段记录）。

**清除后残留的悬空引用，走已有的Compile机制处理，不新造流程，但要分两种引用类型区别对待**：

- **`derived_from`悬空**——某条已`confirmed`的Output指向被清除Session里的Event，这条Output本身不受影响（它已经是独立、确认过的记录，不因为原始出处被清除就失效），Compile按已有规则摘除悬空指针+留痕即可，不碰Output的`content`。**还在`draft`状态、尚未确认的候选，如果其`derived_from`唯一指向被清除的Session，随Session一起清除**——未确认的候选还不是独立的断言，没有必要在源头被抹掉之后继续留着。
- **`parent_cycle_id`悬空**——常见成因就是上游Session被清除，而携带这个`parent_cycle_id`的Event（比如外王/内圣提取循环自己的P/D记录）的`content`/`detail`里经常直接摘引了原始对话内容（PRD §4.2/§4.4"生成候选内容"的一部分）。**这种情况Compile"修"的不只是摘除指针字段，还要清空这条Event自己的`content`/`detail`**（替换成一句"来源已被用户清除"的占位说明，保留event_id/phase/ts等元数据不动，维持因果链形状可读但内容不再残留），否则用户以为已经清除的敏感表述其实还留在提取循环自己的记录里，清除就没有真正达到目的。

两类都走PRD §5.2 Compile已有的"批量兜底扫描"节奏（日常后台巡检，不是清除动作本身实时级联触发），不需要为清除单独设计一套同步清理流程——清除动作本身只删Session自己的两个文件，剩下的不一致交给Compile这个已经存在的、按信号积累节奏运行的后台机制去消除，这也是它"批量兜底"这个角色本来就该覆盖的范围。

### 1.2 沉淀产出域（Resource）——处理事件后，值得反复用的东西

**判据**：不是当次用完就完了，是要留着给未来复用的**沉淀物**。物理上分两层：

- **原始层（Material）**——外部送进来的、还没被提炼的东西，本身不构成"理解"
- **提炼层（Output）**——从原始材料或事件里提炼出来的、有价值的判断/认知，细分六种`kind`（见§2.3）：
  - **外王四种**——`fact`/`insight`/`methodology`/`principle`，陈述性回答"是什么"、程序性回答"该怎么做"
  - **内圣两种**——`motive`/`belief`，回答"为什么想要这个""这揭示了我是什么样的人"

混在一起的代价是检索时分不清"我想知道"还是"我想用"，也分不清"这是关于世界的"还是"这是关于我自己的"——这不是审美偏好，是完全不同的调用场景。**内圣两种kind不再是独立的节点类型（此前叫MentalMap/InnerSelf），而是Output六种kind里的两种**——这是本轮重写的核心变化，理由见§2.3/§2.7。

### 1.3 UMG——分身对"你是谁、想要什么"的持续估计

**判据**：不是一种存储，是一个**聚合查询**——把整棵树上所有`kind∈{motive,belief}`的Output记录（含未confirmed的候选）汇总起来看，就是UMG。它没有自己的物理位置，详见§2.7。

**内部两种**，边界靠"能不能被追问到底"划开：
- **motive（动机）**——驱动某个具体行为/追求的原因，还能继续往下问"为什么"
- **belief（信念）**——追问链走到头、不再有更深层解释的自我断言，**被发现**而非**被选择**（比如"我总是要等到忍无可忍才敢说话"——不是你决定要不要信的，是它已经在那里，只是被看见了）

**目标不再是独立的kind**——一个具体的、显性的追求，直接由Project自己的`term`/`content`表达（Project本身就是"要做成的事"），不需要在Resource里再重复记一份；`motive`承接的是Project/Area背后"为什么要做这个"这一层，不是"要做什么"那一层。**驱力这个说法也退休**——它原来"恒定无终点、主动认领"的含义，被`motive`统一承接（是否已被用户主动认领，靠`status`字段区分，不需要单独的kind）。

## 2. 组织结构：Area与Project递归嵌套，UMG是聚合视图不是第三张图

数据域定了"是什么"，这一节定"怎么组织"。

### 2.1 只有两种节点：Area（无终点）与Project（有终点），都可以递归嵌套

不引入"Domain"这样的第三种顶层类型——顶层的"领域"就是**没有父节点的Area**，跟嵌套在深处的Area在结构上完全一样，只是没有父节点。这个决定来自一轮真实的踩坑：最初照搬PARA平铺出Project+Area两个各自独立的顶层类型，导致"这个task属于哪个domain"这类关系没有结构性的边可以表达，只能靠语义匹配去猜；改成"Domain统领Task/Area"的三层模型后，又发现Domain和Area其实是同一种东西在不同深度的表现——一个够大的Area自然会长出子Area和子Project，看起来就是"一个领域"，不需要为"顶层"单独发明一个类型。

| 类型 | 判据 | 说明 |
|---|---|---|
| **Area** | 无终点、持续维护 | ex-cort的domain/subdomain——比如"工作""客户交付"；`status`只有`active`/`dormant`，没有`completed`；可以递归嵌套子Area |
| **Project** | 有终点、会完成 | **PRD"任务/决策驱动"（3.4）产生和维护的"任务"，在这里的实现就是Project**，两个词现在指同一件事；可以有`parent_project_id`，大Project拆成多个子Project |

**包含关系不对称，理由是生命周期兼容性**：

| 容器 | 能装 | 不能装 |
|---|---|---|
| Area（无终点） | 子Area、Project、Resource、Session | — |
| Project（有终点） | 子Project、Resource、Session | **子Area** |

一个会终结的容器装不下一个定义上不会终结的东西——Project完成后进入归档态，如果里面嵌套了一个"无终点"的Area，这个Area该何去何从就成了逻辑上讲不通的问题。真正需要长期盯着的事，该挂在Project的父级Area下面作为平级的持续关注，不该被塞进bounded的Project内部。

### 2.2 物理存储：保留字槽位 + 惰性创建

每个Area/Project节点，最多带五个保留槽位，**惰性创建**（有内容才建对应文件夹，没有就不存在），Project没有`areas/`这一项：

| 槽位 | 装什么 |
|---|---|
| `areas/` | 子Area（仅Area可用） |
| `projects/` | 子Project |
| `resources/` | 这个容器自己产出/使用的Resource（六个kind平铺，见2.3） |
| `sessions/` | 直接以这个容器本身为对象的会话（不是子节点的会话冒泡上来的） |
| `materials/` | 原始材料，独立于`resources/`之外（原始层跟提炼层物理分开） |

加上容器自己的元数据文件`_area.md`/`_project.md`。这七个名字（`areas`/`projects`/`resources`/`sessions`/`materials`/`_area.md`/`_project.md`）是保留字，子节点命名不能跟它们重复。

**`sessions/`槽位内部是flat文件，不是一个session一个文件夹**：每个Session对应两个用`session_id`做文件名前缀、绑在一起的sibling文件——`<session_id>.md`（元数据）和`<session_id>.events.jsonl`（这个Session自己的Event日志），直接平铺在`sessions/`下，不额外嵌套目录。这跟`resources/{kind}/`、`materials/`里每条记录都是flat文件的既有惯例一致——整个schema里没有哪个叶子记录需要自己再开一层文件夹；给Session单独开文件夹除了徒增一层嵌套没有实际收益，还会因为Session是所有节点类型里数量增长最快的一种，把"巨量小文件"问题提前恶化成"巨量小文件夹"（呼应§3.8的长期文件规模预案）。清除一个Session＝删掉`sessions/<session_id>.*`匹配到的这两个文件，不涉及目录递归删除，具体规则见§1.1。

**唯一的硬性数量约束：Project至少有一个Session**——因为PRD 3.4"任务/决策驱动"的输入本来就是"用户描述的一件事"，Project的诞生天然对应至少一次交互。除此之外所有槽位对Area和Project都完全可选，没有下限——一个Area完全可以永远不长出`projects/`，只靠对话和沉淀维持（比如一个纯粹的持续关注）；一个Project也完全可以没有`resources/`（沿用祖先链里已有的沉淀，自己不产生新的）。

**Session的归属规则**：物理位置只看`about_id`指向哪个具体节点，放进那个节点自己的`sessions/`——不因为是"某个子节点的会话"就往上冒泡。`about_id`为空的会话（比如没有明确对象的情绪表达）默认落进默认领域骨架里"修心"分支下的"情绪与反思"子Area（见2.6），**不落进`.wai`**——`.wai`不装任何原始内容，只装摘要和索引，见2.4。

**Resource的归属与检索规则**：物理位置留在产生它的那个容器（`derived_from`追溯到的事件的`about_id`），**跨容器复用靠沿祖先链查询，不靠物理位置**——一个子Project检索可复用内容时，查询范围是自己的`resources/`→父级Area的`resources/`→一路到根，不是只看直属父级。共享是查询时发生的，不是文件摆放位置决定的。

### 2.3 Resource的六个kind，平铺存放，不设Layer子目录

`resources/`下面直接是六个平级文件夹，用kind命名，不套用任何"第几层"这种分析用的中间概念（那是讨论时用来分析抽象梯度的脚手架，不该出现在用户看到的任何地方）：

```
resources/
├── fact/
├── insight/
├── methodology/
├── principle/
├── motive/
└── belief/
```

`materials/`是独立于`resources/`之外的另一个槽位（原始层，见2.2），不混进这六个里。

**四种外王kind的跨容器复用倾向天生不同**，值得记录以指导未来的跨领域复用（"晋升"）机制设计，本轮不展开具体规则：

| kind | 跟原始情境的绑定程度 | 跨Project/跨Area复用倾向 |
|---|---|---|
| Material（原始） | 最紧 | 低——一般不被提炼后挪去别处 |
| fact | 紧——压缩自一批Event | 低——常绑着具体情境 |
| insight | 中——已有一层归纳 | 中——部分有通用性，不保证 |
| methodology | 松——设计出来就是要被反复套用的 | 高 |
| principle | 最松——比方法论更抽象 | **天生倾向全局**——大概率是唯一一种"诞生时就该被认为可能跨Area"的子类型 |
| motive / belief | 见2.7 UMG，横跨全树聚合，不适用"归属单一容器"的复用逻辑 | — |

**跨容器复用（"晋升"）本轮不展开设计**——沿用ex-cort的教训（domain之上曾试过一个全局共享层，2026-07-13验证后明确废除），默认Resource只在诞生的容器及其祖先链内优先检索，跨支路复用需要证据积累后的独立晋升机制，留到真正需要时再设计。

### 2.4 `.wai`——摘要与索引层，不装任何原始内容

`.wai`（Who Am I的缩写）**不是内容的落点，是关于内容的元信息**——不存原始的Session、不存原始的motive/belief记录，只存**从全树L2-L4信息合成出的摘要，和指向这些原始记录实际物理位置的索引**：

```
.wai/
├── profile.md           # 摘要——综合L2-L4信息给出的"我是谁"叙述，见2.8
├── self_facts.md        # 轻量自我事实（身份/年龄/职业），Profile合成的输入之一，不走完整确认仪式
├── intent_graph.jsonl    # 意图网络的编译产物——motive/belief节点+Project/Area锚点+全部双向边，见2.7/§3.7（原umg_index.md，本轮升级改名）
├── semantic_cache.jsonl  # 意图网络引擎语义层的判断缓存（合并/冲突判断结果，按source_hash对做钥匙），见§3.7
├── events_index.jsonl    # 索引——指向全部Event实际物理位置的加速结构（session-scoped的在各自的sessions/<session_id>.events.jsonl，系统级的在根目录system_events.jsonl），见2.7/3.7/3.8
└── tune_overrides.md     # §5 Tune确认后产出的措辞偏好/判断阈值覆盖，只对这个用户生效，见SYSTEM_ARCHITECTURE §2.1
```

**没有`sessions/`，也没有`resources/`**——任何原始内容（会话、候选记录）该在哪个具体Area/Project下面就在哪，不会因为"内容比较私密/关于自我"就被特殊搬进这个目录。原来设想的"无about_id会话默认落进`.wai`"是错的定位；正确的落点是一个真实存在、可以被浏览的Area，见2.6"情绪与反思"。`intent_graph.jsonl`/`events_index.jsonl`不是例外——它们是从原始记录**编译**出来的衍生产物，不是原始内容本身。

**为什么还要隐藏（dotfile约定）**：`profile.md`/`intent_graph.jsonl`/`semantic_cache.jsonl`/`events_index.jsonl`/`tune_overrides.md`都是系统持续维护的衍生产物，不是用户直接创作或需要手动整理的内容，标记成隐藏是为了不干扰常规的Area浏览体验——用户依然可以通过Profile查看入口（2.10、设计输入包）访问这些内容，只是它们不出现在左栏"任务列表"这样的常规目录浏览里。

### 2.5 `inbox`——未认领材料的落点

```
inbox/
└── materials/
```

冷启动阶段或任何时候，一份材料还不知道该归到哪个Area/Project时，先落进这里（对应ex-cort已经验证过的inbox概念）；真正被某个Project使用时（2.1 A阶段"已使用"分支），从触发这次使用的事件回溯，认领归属，移入对应容器的`materials/`。不用下划线前缀标记——inbox是用户会主动去翻的地方（对应设计输入包"原始捕获呈现"），跟`.wai`那种要藏起来的内容性质不同。

### 2.6 默认领域骨架：成事（对外）+ 修心（对内）

冷启动时，系统提供一份可以直接用、也可以随手改掉的起点（不是深度访谈），围绕"对外做事"和"对内理解自己"两条主干展开——直接呼应外王/内圣这条贯穿全文档的分类，但用更日常的说法命名，不在界面上暴露"外王/内圣"这种分析性术语：

```
areas/
├── 成事/                    # 对外——跟世界打交道、要做成的事
│   └── areas/
│       └── 工作/
│
└── 修心/                    # 对内——关于自己的持续照看
    └── areas/
        ├── 健康/
        ├── 情绪与反思/        # 无about_id的会话默认落这（见2.2）
        └── 自我成长/
```

用户可以直接采纳、改名、删除、重组、新增——一旦创建，所有Area走同一套规则，没有"默认的"和"用户建的"这种特殊身份区分，包括"成事"/"修心"这两个顶层分支本身也能被改名或拍平。**这几个默认Area的创建本身也走Event**（`source: system_internal`）——不是App安装时凭空写死的数据，是冷启动流程触发的一次系统内部处理产生的记录，跟"Event队列是运行骨架，一切节点变化都留痕"这条原则保持一致，不搞特殊。具体机制描述见PRD §2冷启动部分。

**"成事/修心"这两个默认Area的名字，跟DESIGN_INPUT左栏"成事/修心"两个Tab是同一套措辞，但两者是不同层面的东西，不要混为一谈**——默认Area是数据组织结构里的两个具体节点，用户可以改名/拍平/删除；左栏Tab归属靠的是内容种类（Project/外王kind→成事Tab，情绪驱动/内圣kind→修心Tab），不是"这条内容挂在哪个Area底下"。这条特意设计成互相独立，是因为如果Tab归属跟着这两个默认Area走，用户一旦重组Area结构（比如把"成事"拍平、把"工作"提到顶层），Tab归属判据就没有着落了——UI层的Tab划分具体机制见DESIGN_INPUT §1。

### 2.7 UMG与意图网络：聚合查询 + 编译产物`intent_graph.jsonl`

**UMG = 对整棵树执行`**/resources/{motive,belief}/**`聚合查询的结果**，不是一个单独维护的完整副本。含未confirmed的候选，允许不精确——它是持续在动的**估计层**，不追求每一条都准确，只追求整体上足够贴近。

**意图网络 = UMG的全部节点 + 全部`serves`边 + Project/Area的锚点边**——比UMG多出来的是"边"这一维：motive→更深motive→belief的追问链，加上Project/Area通过`serves`挂进网络的入口。这张图是检索联想（意图邻域查询）、提取比对（新候选跟谁比）、合并候选发现、Debug语义扫描分簇、Focus链传导这五类操作共同的运行基础——**是整个系统的核心数据结构，不是一个附属的加速缓存**。

**`intent_graph.jsonl`（原`umg_index.md`，本轮升级改名）是这张图的编译产物，类比代码编译**：原始记录（motive/belief的frontmatter、`_project.md`/`_area.md`的`serves`字段）是源代码，永远是唯一权威；`intent_graph.jsonl`是从源码编译出的符号表+交叉引用表，被所有图操作重度依赖，但**任何时候都可以从源码全量重编译再生**——"索引不是权威数据源"这条原则不变，只是它的角色从"可有可无的缓存"升级为"必须存在、丢了就重编译的编译产物"。两种编译模式见§3.7；具体的引擎组件（独立开发、独立验证）见SYSTEM_ARCHITECTURE §4.2。

**统一的抽取入口，不按触发来源人为拆开**：§3/§4的提取循环共享同一份输入列表（=§2里所有会催生提取信号的A阶段产出：材料已用、任务完成、对话问题已解决、缺口反复出现、多次同类接管），P阶段同时问两个问题——"这次信号有没有值得往外王方向（fact/insight/methodology/principle）提炼的东西"和"有没有值得往内圣方向（motive/belief）提炼的东西"，两个都要问，一次信号可能同时产出两个方向的候选，也可能都没有，不按信号来源预先分配好只走一条路。

**`derived_from`必须能一路追溯到原始层**——不管一条motive/belief记录抽象到什么程度，`derived_from`这条链必须能查回具体的Event/Session/Material，不允许任何抽象内容脱离证据存在。这是UMG"索引到底层"的具体机制，不需要额外字段，是对已有`derived_from`字段的一条硬性约束。

**默认对用户不可见**——UMG是原始估计层，包含未confirmed、甚至互相冲突的候选，不直接展示。用户看到的是下面两层加工过的东西：Focus（实时快照）和Profile（确认过的摘要）。**UMG内部出现矛盾（比如两条推断互相打架，或新信号跟已confirmed内容冲突）走已有机制**——走§2.11矛盾协调或§2.6请求授权确认，不新造第三条流程。

### 2.8 Profile：确认过的事实层，跟UMG的估计层性质不同

UMG允许偏差；**Profile必须是被确认过的**——两者的更新规则不一样，不能混。

**两个来源**：
1. **自我事实**——身份/年龄/职业这类，直接从对话里识别，低歧义，轻量捕捉，不需要走完整的Output确认仪式
2. **UMG里已confirmed的部分**——只取已经被验证过的motive/belief内容，不取draft/推测阶段的候选

**更新必须走确认，不是自动覆盖**——Profile合成产出的是候选新版本，走§2.6请求授权确认（呈现时最好能看出哪部分变了），用户确认或修改措辞之后，新版本才正式替换旧的。这跟"内圣产出几乎总要确认，因为涉及身份定义权"是同一条原则的延伸——Profile恰恰是身份定义最集中的地方，更不该跳过确认。

**触发方式两条**：信号积累驱动的后台合成（跟§5 Tune同样"信号积累不是固定周期"的节奏原则），加上用户可以主动要求"刷新"（类似2.10自省驱动，用户主动发起）。

**物理存储**：`.wai/profile.md`，直接覆盖式更新（新版本确认生效后替换旧版本），不是`evolved_from`版本链——历史靠Event轨迹追溯，因为Profile本身不是一条独立的主张记录，是一份持续被重写的摘要，见§4的可变性规则补充说明。

### 2.9 Focus：不落盘，实时查询

Focus（左栏2-3项高亮、2.5状态报告驱动的快照）**不是持久化的文件**，是请求时对"`.wai`里的Profile/意图网络 + Area/Project活动信号"现算出来的结果——它依赖的数据（Profile、`intent_graph.jsonl`）物理上存在`.wai`，但Focus结果本身从不落盘，每次要用就现算，不产生新文件。排序信号有两个：

1. **活跃度**——这个Area/Project最近有没有Event在动
2. **UMG关联度**——通过`serves`边，这个Area/Project是不是正服务于一个当前被强调的motive/belief——**判断时沿`serves`链一路传导，不是只看直接一跳**：一个Project直接服务的motive哪怕本身不算"当前被强调"，只要这条链再往下几层连到了一个被强调的belief或更深motive，也该算数，避免多跳链条中间的节点拿不到该有的助推。**链传导直接在`intent_graph.jsonl`的边上遍历**——此前索引条目没有边，链传导实际要逐个打开原始记录文件才能拿到`serves`，按那个设计Focus根本跑不快，本轮索引升级顺带修好这一点

一个Project哪怕本周活跃度不是最高，只要它背后的链条上有正被反复关注的内容，也该被拉进Focus；反过来，活跃度很高但跟任何motive/belief都没关联的东西，排序上不该天然占优。两个信号具体怎么加权本轮不细定，这里只定规则形状：不是纯活跃度单一信号。不落盘意味着不需要操心"什么时候该刷新"这类问题——每次要用就现算。

## 3. 节点类型的具体字段

**这些字段块基本就是对应物理文件的frontmatter schema**——`_project.md`的frontmatter对应Project{...}的字段，`resources/{kind}/*.md`每个文件的frontmatter对应Output{...}的字段，`_area.md`对应Area{...}，以此类推。**两类例外**：①Event和Log不是"一个节点一个文件"，是JSONL文件里的一行，每行是一个匹配该schema的JSON对象，不是frontmatter形式——一个是"大量、高频、需要顺序追加"的日志类数据，一个是"少量、需要独立浏览/编辑"的记录类数据，物理存储形式跟着这个差异走，不强行统一成一种格式；**Event具体落在哪个JSONL文件，按有没有`session_id`分流**——带`session_id`的落进对应Session自己的`<session_id>.events.jsonl`，不带的（系统自主工作产生的）落进根目录`system_events.jsonl`，见3.8；②Project/Area的`parent_area_id?`/`parent_project_id?`是逻辑字段而非真实frontmatter字段，文件backend里父子关系由文件夹嵌套路径表达，见3.4/3.5的具体说明。

**每个节点/Event都预留一个`schema_version`字段，为未来的schema演化占位**——这份设计过程本身就是"schema会变"的活证据（`serves`语义中途从单指belief扩展成多跳、Domain类型整个退休、kind枚举改了不止一次，都发生在设计阶段本身）；产品定位又是"随使用而增值"，用户本地会积累经年累月的数据，App自身还会持续演化。现在不需要设计完整的迁移工具链，但每个frontmatter节点和Event/Log的JSON行都该带一个`schema_version`（当前版本恒为1），把"以后一定会变"这件事在数据层面先承认掉——没有这个字段，未来任何一次调整都只能默默假设旧数据兼容，或者第一次读到旧数据报错时才现场补规则。

### 3.1 Event——PDCA单步记录

```
Event {
  event_id
  cycle_id         这次PDCA循环的标识，P/D/C/A四条记录共享同一个cycle_id
  phase            "P" | "D" | "C" | "A"
  ts               时间戳（同一cycle里C可能比P/D晚很多）
  trigger_type     十个触发之一，或子流程类型（PRD§4.2外王提取/§4.4内圣提取/§5 Tune-Compile-Debug/PRD 3.11矛盾协调/§4.5 Profile合成）
  source           "external_auto" | "user_input" | "system_internal"
  actor            "user" | "companion"
  content          必填，人类可读的一句话描述，回答"发生了什么"
  detail?          可选，结构化补充数据（原候选内容、检索结果列表、applied_output_id等）
  refs: {
    session_id?
    about_id?        这次处理围绕哪个持久节点（Area/Project/Resource记录），可空——Area/Project的匹配靠§2的容器结构+祖先链检索
    parent_cycle_id? 如果这次循环是被另一个循环的A阶段触发的，指向那个循环
  }
}
```

`content`是必须的、给人看的摘要；`detail`是可选的、给程序用的结构化数据。`parent_cycle_id`是"A的产出=新循环P输入"这条贯穿PRD的机制在数据层的具体实现。

### 3.2 Log——系统层，跟Event不是一回事

```
Log {
  log_id
  ts
  level              "info" | "warn" | "error"
  related_event_id?
  detail             运维层信息：LLM调用参数/耗时/成本/报错栈/重试次数等
  llm_call?          仅LLM调用类的Log才有，事后复现/诊断一次具体判断用：
                       prompt_core_version   这次用的固定核心是哪个编译版本（SYSTEM_ARCHITECTURE §2.1）
                       tune_overrides_version 这次叠加的.wai/tune_overrides.md是哪个版本（同上，per-user delta）
                       dynamic_context        这次实际组装的动态部分（场景标记+场景数据+期望产出格式）
                       raw_response           LLM的原始返回（未经工具调用解析前）
}
```

**`llm_call?`是这个字段块新增的**——没有它，一次被用户指出"判断错了"的交互，事后没有任何办法复现：不知道当时用的是哪个版本的固定核心、这个用户当时的Tune调整层是什么内容、组装出的动态场景数据具体是什么、LLM原始返回是什么，只能靠猜。有了这份记录，才能把一次报告的问题变成"重放这次调用，对着这几个具体版本的输入去定位"，而不是永久停留在黑箱里。`related_event_id?`已经把这条Log跟对应的Event关联起来，`llm_call?`是在这基础上补足"这次LLM调用本身长什么样"这一层。

### 3.3 Session——一次可以反复打开的对话线程

参考Claude Code/claude.ai的会话模型：Session是一条可以随时被重新打开、继续聊下去的线程，没有"关闭"这个动作。"最近活不活跃"是纯粹的时间派生属性，不需要节点自己维护状态字段。

```
Session {
  session_id
  started_at
  initiator    "user" | "companion"
  about_id?    可指向任意持久节点（Area/Project/Resource记录），可空——留空时默认落进"修心/情绪与反思"（见§2.6）
  summary?     滚动摘要，随对话进展可以重新生成/追加，不是一次性锁定
}
```

**连带简化**：PRD§3.2情绪驱动A阶段"效果不好→跟用户商量是否续聊"，如果用户选择直接重开这个Session，上下文天然都在，不需要`parent_cycle_id`这类跨会话承接机制；只有用户明确选择"另起一个"时才用得上——两条路径并存。

**物理存储：两个用`session_id`绑定的sibling文件，不开子文件夹**——`sessions/<session_id>.md`（这份Session{...}schema的frontmatter）+`sessions/<session_id>.events.jsonl`（这个Session自己的Event日志，只收`refs.session_id`等于这个session_id的Event）。两个文件平铺在`sessions/`下，跟`resources/{kind}/`、`materials/`里每条记录都是flat文件的惯例一致（见§2.2）。**建议`session_id`本身用自带时间排序性的ID格式**（比如ULID/KSUID而非随机UUID），这样`sessions/`目录按文件名字典序天然就是时间序，不用额外维护排序索引。

### 3.4 Project——有终点，可以递归嵌套

```
Project {
  project_id
  parent_area_id?      逻辑字段，可选，直接挂在哪个Area下面（跟parent_project_id二选一，不会同时有值）
  parent_project_id?   逻辑字段，可选，如果这是某个更大Project拆出来的子Project
  created_at
  status     "active" | "blocked" | "completed"
  term       短名字，匹配/展示用（比如"ABC续约提案"）
  content    详细描述——Project自身就是显性目标的表达，不需要额外的"目标"记录
  serves?    可选，指向它背后的motive（Resource记录）
}
```

**`parent_area_id?`/`parent_project_id?`是逻辑schema，不是文件backend里真实存在的frontmatter字段**——在§3.8的文件物理存储里，父子关系已经由文件夹嵌套路径表达（`_project.md`在哪个文件夹下面，就是它的父节点），不需要在frontmatter里冗余记一份、也不需要维护"路径和字段两边要保持一致"这种额外约束；这两个字段只在改用数据库一类没有"路径"概念的backend时才需要真正落成存储字段，这里保留是为了给出完整的逻辑关系定义，不代表文件backend也要物理写出这两行。

对应PRD 3.4"新旧任务判断"：新Project由P阶段判定"全新任务"时创建，同时判断该挂在哪个已有Area下（没有合适的才新建，见§2.6）。**父Project的完成状态不从子Project完成度自动计算**——子Project都完成了，父Project该不该结项由PRD 3.9例行维护提醒去提示，不做强制的进度条逻辑。

### 3.5 Area——无终点，可以递归嵌套

```
Area {
  area_id
  parent_area_id?   逻辑字段，可选，如果嵌套在另一个Area下面（顶层Area这个字段为空），跟Project同理，文件backend里由路径表达，不是真实frontmatter字段
  created_at
  status     "active" | "dormant"    没有completed——area不会"做完"，但可以搁置
  term       短名字，匹配/展示用
  content    详细描述
  serves?    可选，指向它背后的motive（Resource记录）
}
```

### 3.6 Resource——Material + Output，六个kind

```
Material {
  material_id
  status           "active" | "archived"
  neutral_description   中性描述（PRD 3.1）
  derived_from     event_id（材料到达事件）
}

Output {
  output_id
  kind             "fact" | "insight" | "methodology" | "principle" | "motive" | "belief"
  status           "draft" | "confirmed" | "rejected" | "archived"
  origin?          "stated" | "inferred"——用户明说的，还是系统从反复出现的模式里推断出来的；belief几乎总是inferred，fact/motive两种都可能
  confidence?      净使用信号计数（正向使用次数−负向使用次数），不是归一化概率，随使用被检验（PRD §4.2 C/A阶段"巩固可信度"机制的落点）；具体计算/判断规则见SYSTEM_ARCHITECTURE §2.5
  term?            短名字，匹配/展示用——motive/belief需要，fact/insight/methodology/principle一般不用但字段通用
  content
  derived_from     [event_id / material_id]，来源，必须能一路追溯到原始层（§2.7）
  evolved_from?    如果是对旧记录的精化，指向旧记录
  serves?          **kind=motive时结构上必须给值**——指向追问链的下一环，可能是更深一层的motive（"为什么想要这个"往往要问好几轮才到底），也可能直接是链条终点的belief；**不要求这个值一次就准**，可以是提取时的粗猜测，靠`serves_confidence?`表达猜得有多准、靠背景收敛过程逐步修正（见下、SYSTEM_ARCHITECTURE §4.2）。**kind=belief时必须为空**——belief是追问链终点，定义上不再指向更深处，这条连粗猜测都不该有
  serves_confidence? 仅kind=motive且serves有值时有意义——**这条挂点猜得准不准的独立置信度，跟上面的`confidence`是两个维度**：`confidence`回答"这条记录本身有没有被使用验证过是真实存在的"，`serves_confidence`回答"我们确定它服务于这个具体目标吗"——一个动机可能已经被充分验证真实存在（`confidence`高），但它到底服务于哪个更深层的动机依然不确定（`serves_confidence`低），两者互不代表。初始值是提取时的粗猜测；背景收敛过程反复确认同一个目标就调高，改指别处就重置，机制见SYSTEM_ARCHITECTURE §4.2的`refine_provisional_links()`
}
```

**物理位置就是产生它的那个容器**（Area/Project自己的`resources/{kind}/`），跨容器复用靠§2.2的祖先链查询规则，不新增归属字段。"候选"不是独立类型，是`status: "draft"`时的别名。

**"有没有边"和"边指得对不对"是两条不同性质的规则，不能用同一种严格程度要求**——`serves`字段本身的有无（motive必须有、belief必须没有）是**结构规则**：图要能被正确遍历（DAG不出现空悬节点），这条不容商量，但强制的对象是系统自己（提取时必须给出至少一个猜测，不是逼用户当场答对）；`serves`具体指向哪个目标对不对，是**语义估计**，天生不追求一次写对，靠`serves_confidence`和背景收敛过程慢慢逼近，全程不需要用户参与，除非收敛本身发现了值得汇报的模式。这条区分呼应§0"三种不同的保鲜期和修订规则"——结构正确性是"事件"那种不能含糊的东西，`serves`目标准确性是"内圣理解"那种"能改但要谨慎、也允许暂时不准"的东西。

**是否用过哪个Output不需要在Project上另开字段维护**——PRD 3.4 D阶段"若用了已有方法，记一次使用"、3.10"应用到当前任务"，都在Event.detail里写一个约定字段`applied_output_id`，查询"这个Project用过哪些方法"就是`WHERE about_id=project_id AND detail.applied_output_id存在`，反过来按`applied_output_id`分组就是Output的使用计数——一条Event记录同时喂给两个需求。

### 3.7 `.wai`六个文件：self_facts / Profile / 意图网络 / 语义判断缓存 / Event索引 / Tune调整层

```
self_facts.md（.wai/self_facts.md）
  轻量的身份类事实（年龄/职业等），直接捕捉更新，不走完整确认流程，作为Profile合成的输入之一

Profile（.wai/profile.md）
  持久化的叙述性摘要，综合self_facts + UMG里已confirmed的motive/belief
  更新走确认流程（候选版本→§2.6确认→替换旧版本），不是自动覆盖
  历史靠Event轨迹追溯，不用evolved_from版本链

意图网络（.wai/intent_graph.jsonl，原umg_index.md，本轮升级改名换格式）
  意图网络的编译产物，每行一个图节点。节点范围：全部motive/belief记录 + 有serves边的Project/Area（锚点节点）。
  第一版不把外王四kind（fact/insight/methodology/principle）收进来做全量节点，它们靠derived_from挂在网络边缘。

  节点条目 {
    id, path, kind, status, confidence?, term?
    serves_out: target_id?        # 出边——这个节点serves谁，单值不是列表（镜像源记录的serves?字段，
                                  #   每个节点最多一条出边）；motive结构上必须有值，belief结构上必须为空
    serves_confidence?            # 仅motive且serves_out有值时有意义——这条出边猜得准不准，独立于上面的confidence
                                  #   （confidence回答"这条记录本身是否被验证真实存在"），初始是提取时的粗猜测，
                                  #   经背景收敛（§4.2 refine_provisional_links）逐步调整
    serves_in:  [source_id]       # 入边——谁serves这个节点；反向边是联想查询的命脉（"哪些Project在服务这条
                                  #   动机"全靠它，否则要扫全部_project.md），源码里没有这个字段，编译时反推生成，
                                  #   天然是列表（多个节点可以serves同一个目标）
    evolved_from? / evolved_by?   # 版本链，双向（evolved_by同样是编译时反推的）
    derived_from: [evidence_id]   # 证据链（Event/Session/Material），Session清除的级联清理靠它定位受牵连节点
    tensions: [{peer_id, resolution}]  # 3.11裁决留痕——张力共存/合并/二选一的关系标注
    source_hash                   # 源记录的内容指纹，增量编译判断"源变没变"用
  }

  两种编译模式：
  ①增量编译——所有写入都经过SYSTEM_ARCHITECTURE §2.3的领域动作工具（LLM没有原始文件写入权限），
    增量编译挂在工具实现里天然不漏：propose_output落draft→插节点；确认/拒绝→status翻转；
    3.11合并→被并节点的serves_in整批重指向幸存节点+归档标记；Session清除→按derived_from定位级联标记
  ②全量重编译——扫**/resources/{motive,belief}/ + 全部_project.md/_area.md，从源码重建整张图，
    索引丢失/损坏的恢复路径，任何时候可行；"增量编译结果≡全量重编译结果"是引擎的核心不变量
    （SYSTEM_ARCHITECTURE §4.2的property测试专门验证这条）
  权威数据源永远是分散各处的原始记录（源代码），intent_graph.jsonl是编译产物——被重度依赖，但可再生

语义判断缓存（.wai/semantic_cache.jsonl）
  意图网络引擎语义层（SYSTEM_ARCHITECTURE §4.2）的判断结果缓存，每行一条：
  {id_a, id_b, source_hash_a, source_hash_b, judgment("duplicate"|"conflict"|"unrelated"), judged_at}
  两个节点的源码指纹都没变就不重判，变了才重新经LLM判断——Debug周期性重扫时避免每轮全额重付判断成本
  衍生数据，可删除重生成，但重生成要付LLM调用成本（跟intent_graph"重编译免费"不同，如实区分）

Event索引（.wai/events_index.jsonl）
  指向全部Event实际物理位置的索引条目：{event_id, session_id?, path, cycle_id, phase, trigger_type, ts}
  `record_event`落盘时（不管落进哪个session的<session_id>.events.jsonl还是根目录system_events.jsonl）顺带追加一条
  查询/调度侧（SYSTEM_ARCHITECTURE §3 Event处理Runtime）跨Session做信号积累判断、Compile/Debug/Tune全库扫描时走这份索引，不用逐个打开每个Session的Event文件
  索引丢失/损坏时退化成全量遍历（走遍所有sessions/*.events.jsonl+system_events.jsonl）依然能得到正确结果——是加速结构，不是权威数据源，跟intent_graph.jsonl同一个"源码权威、产物可再生"原则

Tune调整层（.wai/tune_overrides.md）
  §5.2 Tune确认后产出的措辞偏好/判断阈值覆盖，只对这一个用户生效，不回写共享的固定编译prompt
  拼装系统提示词时紧跟固定核心之后、动态场景数据之前追加，保持固定核心作为prompt缓存前缀不被打断，见SYSTEM_ARCHITECTURE §2.1
  Tune"处理逻辑/算法"这类没法表达成prompt片段的调整不写在这里，走单独的改进信号记录，留给未来版本迭代，见SYSTEM_ARCHITECTURE §2.1
```

**"意图邻域"——图上的一等查询概念**：给定任意节点（Project/Area/motive/belief），沿`serves_out`/`serves_in`双向走k跳可达的节点集合。检索（物理祖先链∪意图邻域）、提取比对（新候选跟提议挂点的邻域内同kind节点比）、Debug扫描（邻域分簇、簇内比对）、Focus链传导，四类操作引用的都是这同一个定义，不各自另造范围概念。具体机制见SYSTEM_ARCHITECTURE §4。

### 3.8 物理存储映射（新增，把讨论中定下的目录约定固化下来）

```
data/
├── system_events.jsonl       # 系统级Event日志（无session_id，自主工作产生），append-only，见§1.1/§3.7
├── logs.jsonl                # 系统层Log
│
├── .wai/                     # 隐藏目录，摘要与索引层，不装原始内容，见§2.4
│   ├── profile.md
│   ├── self_facts.md
│   ├── intent_graph.jsonl
│   ├── semantic_cache.jsonl
│   ├── events_index.jsonl
│   └── tune_overrides.md
│
├── areas/                    # 可见、可递归嵌套的组织结构，见§2.1-2.3
│   ├── 成事/                  # 默认骨架，对外，见§2.6
│   │   └── areas/
│   │       └── 工作/
│   │           ├── _area.md
│   │           ├── sessions/
│   │           │   ├── <session_id>.md
│   │           │   └── <session_id>.events.jsonl
│   │           ├── materials/
│   │           ├── resources/{fact,insight,methodology,principle,motive,belief}/
│   │           └── projects/<project_name>/
│   │               ├── _project.md
│   │               ├── sessions/         （至少一个，同上"<session_id>.md"+"<session_id>.events.jsonl"配对）
│   │               ├── materials/
│   │               ├── resources/{fact,insight,methodology,principle,motive,belief}/
│   │               └── projects/<sub_project_name>/...
│   │
│   └── 修心/                  # 默认骨架，对内，见§2.6
│       └── areas/
│           ├── 健康/...
│           ├── 情绪与反思/     # 无about_id会话默认落这
│           │   ├── _area.md
│           │   ├── sessions/
│           │   └── resources/{motive,belief}/
│           └── 自我成长/...
│
└── inbox/                    # 未认领材料，见§2.5
    └── materials/
```

**`sessions/`下不再是空文件夹占位，而是每个Session一对flat文件**（`<session_id>.md`+`<session_id>.events.jsonl`，见§2.2/§3.3）——这是本轮为配合"用户可清除单个Session"这条数据主权规则（§1.1）而定的物理形状：Event不再全局挤在一个文件里，而是跟着产生它的Session走，清除时删这一对文件即可，不需要碰其他Session、也不需要给全局Event日志加锁。

上面的"成事/工作""修心/情绪与反思"只是默认骨架的示例展开——用户可以改名、拍平、新增任意多个平级或嵌套的Area，不受这个示例结构约束，实际的层级形状由用户自己的实际情况决定。

**长期积累后的文件规模，现在不处理，但先留一句预案**——"每条Output/Material一个独立文件"的设计，用满几年的用户在单个`resources/{kind}/`目录下积累到几千甚至上万个文件是完全可能的，这类"巨量小文件平铺一个目录"在不少文件系统/工具链上是已知的性能痛点。不需要现在设计分片方案，但值得记一句预案：数据量大到一定阈值后，可以考虑按创建时间给对应kind目录加一层年月子目录（比如`resources/fact/2027-03/`），不改变检索逻辑（沿祖先链查询本来就要遍历，多一层子目录不影响正确性，只是分散单目录文件数），真到需要时再动手，不提前做。

## 4. 可变性规则：三种模式，不是两种

§0定的"事件不能改/沉淀产出能改/内圣能改但要谨慎"，落到具体节点类型上，实际是**三种模式**：

- **主张类**（Output的六个kind）——记录一条关于世界或关于用户的断言，**不能原地改**，修订只能新增一条+`evolved_from`指回旧的，历史留痕。
- **操作状态类**（Area、Project、Session）——记录进行中工作/关注的当前状态，**可以直接改**（status字段更新），因为它们代表的不是一条断言，真正的历史留在touch过它们的那些Event里，节点本身只需要保持"当前是什么样"。Session不需要status字段，"活不活跃"直接从关联Event的时间戳派生。
- **确认后覆盖类**（Profile，仅此一例）——**跟操作状态类的区别是：更新前必须走一次确认**（不能像Area/Project的status那样被直接、无声地改掉），**跟主张类的区别是：确认后直接替换，不保留版本链**（不像Output那样新增一条+`evolved_from`）。这是因为Profile不是一条独立的断言记录，是一份不断被重写的摘要，但它承载的内容（"你是谁"）足够敏感，改动前必须让用户看一眼。

Event/Log本身独立于这三种模式之外——天生不可变，纯追加，**唯一的例外是用户发起的整个Session清除，见§1.1**。

## 5. Cycle——PDCA在Session内部怎么跑，纯后台概念，用户不需要知道

一次Session（一次实时互动窗口）内部，可能发生一个或多个Cycle（一次完整的P→D→C→A），也可能因为触发了内部处理（比如§3的提取循环）而衍生出**跟这次Session完全无关**的新Cycle——纯内部处理不需要Session，因为没有跟用户实时对话。

Cycle不是一个需要用户理解的概念，纯粹是Event.cycle_id/parent_cycle_id这两个字段表达出来的技术结构，不出现在任何用户可见的界面里。

## 6. 术语对照：PRD ↔ 架构

| PRD用词 | 架构实现 |
|---|---|
| 任务（3.4"任务/决策驱动"） | Project（现在字面相同，不再需要翻译层） |
| 候选 | Output记录的`status="draft"`状态 |
| 内圣产出（§4.3-4.4，动机/信念） | Output记录，`kind∈{motive,belief}` |
| Fact/Insight/方法论/原则（§4.1-4.2） | Output记录，`kind∈{fact,insight,methodology,principle}` |
| 灵感（3.3）、材料（3.1） | Material记录（灵感是更轻量的一种，物理上不单独建类型） |
| "A的产出=新循环P输入" | Event.refs.parent_cycle_id |
| "会话由用户自己管理" | Session列表，靠`about_id`/`initiator`筛选分组，可重开 |
| （PRD未直接命名，隐含在3.4"新旧任务判断"的语义关联机制里） | Area/Project的容器结构+祖先链检索，外王/路由用 |
| UMG | 对整棵树`resources/{motive,belief}`的聚合查询，见§2.7 |
| 意图网络（编译产物） | `.wai/intent_graph.jsonl`——UMG节点+serves边+Project/Area锚点，检索联想/提取比对/合并/Debug/Focus共同的运行基础，见§2.7/§3.7 |
| Profile | `.wai/profile.md`，确认过的事实层摘要，见§2.8 |
| Focus | 不落盘的实时排序结果，读取`.wai`里的数据现算，见§2.9 |
| §4"对候选连续追问为什么想要这个" | Output(kind=motive)的`serves`边（追问链，最终收敛到belief） |
| ex-cort"domain共享材料/方法论" | Resource物理留在产生它的容器，跨容器复用靠祖先链查询 |
| ex-cort的inbox | `inbox/materials/`，未认领材料 |
| "成事"/"修心" | 默认领域骨架的两个顶层Area，对应外王/内圣但用日常措辞命名，见§2.6 |

- 2026-07-23：**"有没有边"和"边指得对不对"拆成结构规则和语义估计两条独立规则，`serves_confidence`新字段承载后者，回应"不希望频繁打断用户，意图网络该在背景逐步逼近"这条方向**。①Output schema订正：`serves`字段对`kind=motive`结构上必须给值（但允许低置信度粗猜测，不追问用户），对`kind=belief`结构上必须为空——此前"必须提议挂点或声明新根"这个规则里的"声明新根"选项被撤销，因为PRD §4.3的motive判据本身就要求"还能往下问"，一个真正没有更深处的候选该被分类为belief而不是"声明为新根的motive"，不需要第三种状态；②新增`serves_confidence?`字段，专门表达"这条边猜得准不准"，跟已有的`confidence`（这条记录本身有没有被使用验证）是两个独立维度，不复用同一个字段；③`intent_graph.jsonl`节点schema订正`serves_out`为单值不是列表（镜像源记录`serves?`字段本来就是单值，此前的列表写法是我自己没核对源schema就类比`serves_in`加上的，属于我自己的错误）；④新增一段说明呼应§0"三种保鲜期"框架——结构正确性属于"事件"那种不容含糊的东西，`serves`目标准确性属于"内圣理解"那种"能改但要谨慎、也允许暂时不准"的东西，两者不该用同一种严格程度要求。运行时的收敛机制（`refine_provisional_links`）见SYSTEM_ARCHITECTURE §4.2，提取/对话结束时的顺带修正见PRD §4.4。
- 2026-07-23：**新增`.wai/semantic_cache.jsonl`，配合SYSTEM_ARCHITECTURE意图网络引擎补LLM接口（语义层）**。合并判断、冲突检测需要LLM参与，不是纯结构操作；判断结果按`(id_a, id_b, source_hash_a, source_hash_b)`缓存，两边源码指纹都没变就不重新调用LLM——Debug周期性重扫尤其受益，避免每轮全额重付判断成本。明确这份缓存是衍生数据（可删除重生成），但重生成要实际付LLM调用成本，跟`intent_graph.jsonl`结构层"重编译免费"的性质不同，如实区分不能混为一谈。`.wai`同步更新为六个文件，§3.8物理存储映射同步补目录项。
- 2026-07-23：**意图网络升级为一等数据结构，`umg_index.md`退役，改名换格式为`intent_graph.jsonl`——类比代码编译**。起因是用户指出"基于意图的检索、提取、合并、debug是整个设计的核心，但没有完全设计好"，诊断确认：serves链构成的意图图谱此前"存了但没在用"——检索只走物理祖先链、提取的"与已有内容比对"机制悬空、合并只有出路没有候选发现入口、Debug字面上是O(n²)全库比对，且旧索引条目`{output_id, path, kind, status, confidence}`没有任何边，连已定义的Focus链传导实际都要逐个开文件才能跑。本轮落地：①索引条目升级为带双向边的图节点（`serves_out`/`serves_in`/`evolved_from`/`evolved_by`/`derived_from`证据链/`tensions`裁决留痕/`source_hash`），`serves_in`反向边编译时反推生成，是"哪些Project服务这条动机"类联想查询的命脉；②节点范围=全部motive/belief+有serves边的Project/Area锚点，外王四kind第一版不做全量节点；③明确编译类比——原始记录是源代码（唯一权威），`intent_graph.jsonl`是编译产物（被重度依赖但永远可全量重编译再生），"索引非权威"原则不变，角色从可有可无的缓存升级为必须存在的编译产物；④两种编译模式：增量编译挂在§2.3领域动作工具的实现里（所有写入过工具这个瓶颈口，天然不漏），全量重编译作为恢复路径，"增量≡全量"是核心不变量；⑤新增"意图邻域"一等查询概念（沿双向边k跳可达集合），检索/提取比对/Debug分簇/Focus传导四类操作共用同一定义；⑥§2.9 Focus补充链传导直接跑图（旧设计实际跑不快，顺带修复）。引擎组件（独立开发验证）见SYSTEM_ARCHITECTURE §4.2，配套的PRD机制修订见PRD变更记录。
- 2026-07-22：**§2.6补充说明，配合DESIGN_INPUT左栏拆成"成事/修心"两个Tab**——明确默认Area"成事/修心"（数据组织结构里的具体节点，可改名可拍平）跟左栏"成事/修心"两个Tab（UI导航层面的划分）是两回事：Tab归属靠内容种类（Project/外王kind、情绪驱动/内圣kind），不靠"挂在哪个Area底下"，这样用户重组Area结构时Tab划分不会跟着散架。不涉及schema变动，纯粹是防止两套同名概念被读者混为一谈。
- 2026-07-22：**从实现和验证视角review落地3处，配合SYSTEM_ARCHITECTURE同轮修复**。①Output的`confidence?`字段补上具体语义——净使用信号计数（正向−负向），不是归一化概率，此前只说"随使用被检验"没有给出可实现的计算方式，具体机制见SYSTEM_ARCHITECTURE §2.5；②`§3.2` Log schema新增`llm_call?`字段（`prompt_core_version`/`tune_overrides_version`/`dynamic_context`/`raw_response`），让一次被质疑的判断事后能被复现/诊断，此前Log只记运维层信息（耗时/成本/报错），没有留存足以重放一次具体LLM调用的内容；③`.wai`新增第五个文件`tune_overrides.md`（§2.4/§3.7/§3.8同步更新）——§5 Tune确认后的措辞/阈值调整只对单个用户生效的物理落点，解决"固定核心构建时编译共享、Tune按用户运行时产出调整"这两者此前没有存储层落点的问题。
- 2026-07-22：**收尾Session清除功能最后遗留的连带问题——提取循环Event可能残留被清除Session的原文**。用户确认方向："需要清理，但也会有日常的后台服务来消除这些不一致"——不需要清除动作本身做实时级联删除，走已有的PRD §5.2 Compile"批量兜底扫描"节奏即可。①§1.1原有的"悬空引用走Compile处理"拆成两类分别说明：`derived_from`悬空（Output独立不受影响，只摘指针）与`parent_cycle_id`悬空（携带这个字段的Event的`content`/`detail`经常直接摘引原始对话，必须连内容一起清空，不能只摘指针，否则清除没有真正达到目的）；②两类都维持"日常后台巡检消除，不是清除时同步级联"这条节奏，不新增机制。至此Session清除功能（存储分片+清除机制+残留内容清理）三个环节全部定稿。
- 2026-07-22：**Event物理存储从单一全局文件改成按Session分片，敲定上一轮"用户视角"新增的Session清除功能该怎么落地**（架构师视角review的第7处，此前一直在讨论，本轮定稿）。①`sessions/`槽位内部改成flat文件对——每个Session是`<session_id>.md`+`<session_id>.events.jsonl`两个平铺文件，不开子文件夹（讨论过"要不要给Session开专属文件夹"，结论是不需要：跟`resources/{kind}/`/`materials/`的flat文件惯例一致，且Session是所有节点类型里数量增长最快的，开文件夹会把§3.8已经记录的"巨量小文件"预案提前恶化成"巨量小文件夹"）；②没有`session_id`的Event（Compile/Debug/Tune/外王内圣提取/Profile合成等自主工作产生的）不再挤进同一份全局文件，改名`system_events.jsonl`留在根目录，跟`logs.jsonl`同级同性质，不需要专门文件夹；③新增`.wai/events_index.jsonl`——跟`umg_index.md`同一个设计模式（加速索引、非权威数据源、丢失退化成全量遍历依然正确），供Runtime做跨Session的信号积累查询/Compile-Debug-Tune全库扫描用，不用逐个打开每个Session的Event文件；④§1.1清除机制的描述同步收紧——"清除Session"具体就是删除这两个sibling文件，不是删目录；⑤§3.8物理存储映射、§3.3/§3.7/§2.2相应位置同步更新。跟这轮定稿联动的SYSTEM_ARCHITECTURE.md（Runtime怎么用这份索引做调度、并发锁粒度、清除操作的具体实现）改动见该文档变更记录。
- 2026-07-22：**从架构师视角review落地2处**（另有1处events.jsonl分片存储的具体设计仍在讨论，见SYSTEM_ARCHITECTURE变更记录对应条目）。①`§3`intro补充`schema_version`字段，为frontmatter节点和Event/Log的未来schema演化预留版本占位，当前恒为1，不设计完整迁移工具链，只是不让"以后一定会变"这件事在数据层面处于完全没占位的状态；②`§3.8`补充长期文件规模的预案——"每条Output/Material一个独立文件"用满几年可能在单个kind目录下积累数千上万文件，属于已知的文件系统性能痛点类别，现在不处理，先记一句"数据量大到阈值后按年月加子目录分片"的应对预案。
- 2026-07-22：**从用户视角review发现的问题落地——新增Event不可篡改原则的唯一例外：用户主权下的Session整体清除**。①§1.1新增说明：用户可以对一个具体Session连同其名下全部Event发起整体物理清除，跟3.10"直接编辑不经确认，主权最大"是同一类原则的延伸，粒度锁定在整个Session（不支持挑单条Event删，避免破坏因果链可读性）；②动机是PRD 3.2红线2覆盖的高危对话（自伤意念、严重创伤披露）即使不生成动机/信念候选，按"持续记录"要求依然要如实落盘，用户理应保留事后彻底清除的权利，本地优先不等于没有隐私风险；③清除后残留的悬空`derived_from`引用不新造机制，直接复用PRD §5.2 Compile"批量兜底扫描"已有的悬空引用自动摘除+留痕能力，draft状态的候选如果唯一来源被清除则随之清除；④§4可变性规则补一句指回§1.1这条例外。跟这轮修复联动的PRD.md（免打扰/批量归档/持续记录条款说明）、SYSTEM_ARCHITECTURE.md（清除是UI-only路径不给LLM工具）、DESIGN_INPUT.md（设置入口/全局搜索/会话清除按钮/移动捕捉缺口/导出功能）改动见各自变更记录。
- 2026-07-21：**文档改名`ARCHITECTURE.md`→`DATA_ARCHITECTURE.md`，新增姊妹文档`SYSTEM_ARCHITECTURE.md`**——原名暗示"覆盖全部架构"，但内容一直只是数据域/节点schema/物理存储这一层，没有系统怎么运行、LLM怎么被调用、Event总线怎么实现这些运行时架构。改名让文档名字精确反映实际范围，运行时这一层单独开新文档，不塞进这份已经很长的数据模型文档里。
- 2026-07-21：**三份文档深度review落地（6处）**：①术语对照表4行残留PRD重编号前的旧章节号（"任务(2.4)"应为3.4，"Fact/Insight(§3)"应为§4.1-4.2，"灵感(2.3)/材料(2.1)"应为3.3/3.1，"2.4新旧任务判断"应为3.4），逐一订正；②Project/Area的`parent_area_id?`/`parent_project_id?`字段补充说明：这是逻辑schema，文件backend里父子关系已经由文件夹路径表达，不是真实写出的frontmatter字段，避免跟§3.8的物理存储设计打架，§3intro同步补这条例外；③Output的`serves?`字段注释订正——此前只说"指向belief"，但追问链常常要经过好几层motive才到belief，改成"指向下一环，可能是更深一层motive也可能直接是belief"；④Focus的"UMG关联度"补充"沿serves链传导，不是只看直接一跳"，避免多跳链条中间节点拿不到该有的助推；⑤默认领域骨架的创建补一句"本身也走Event（system_internal）"，保持跟"Event队列是运行骨架"这条核心原则一致，不是凭空写死的数据；⑥DESIGN_INPUT侧会话列表的"Project/Area标签"设计遗漏了`about_id`可以指向Resource记录这种情况（比如自省驱动深挖某条方法论/信念产生的会话），补充标签定义和分组时的处理方式。
- 2026-07-21：跟随PRD章节重组（十个触发+矛盾协调从§2.x移到新的§3.1-3.11；外王/内圣提取+UMG/Profile合成从原§3/§4合并重编为新§4.1-4.5）同步更新本文档里所有引向PRD具体小节的交叉引用；架构文档自己的§2.x编号不受影响。
- 2026-07-21：**`.wai`重新定位为摘要与索引层，默认领域骨架改为"成事/修心"**。①`.wai`不再存放任何原始内容（去掉`sessions/`和`resources/{motive,belief}/`），只存`profile.md`（摘要）、`self_facts.md`（轻量自我事实）、`umg_index.md`（指向全树motive/belief原始记录物理位置的索引，加速查询用，不是权威数据源）；②无`about_id`的会话不再默认落进`.wai`，改落进默认骨架"修心"分支下的"情绪与反思"子Area——这是一个真实、可浏览的Area，不是隐藏目录的一部分；③默认领域骨架从"工作/生活/自我提升"三个并列分类，改为"成事（对外）/修心（对内）"两条主干各自展开子Area（成事→工作；修心→健康/情绪与反思/自我成长），直接呼应外王/内圣的分类但用日常措辞命名；④Focus明确读取`.wai`里的Profile/索引作为计算输入，但Focus结果本身依然不落盘；⑤§3新增说明：节点字段块即对应物理文件的frontmatter schema，Event/Log是唯一例外（JSONL逐行，不是frontmatter）；⑥§3.8物理存储映射同步展开默认骨架的实际目录形状。
- 2026-07-21：**第二轮结构性重写——撤掉Domain和MentalMap/InnerSelf两个独立类型，收敛成Area/Project递归嵌套+UMG聚合查询**。①Domain退休：不再是独立类型，顶层"领域"就是没有父节点的Area；Area/Project都改为可递归嵌套（`parent_area_id`/`parent_project_id`），包含关系不对称——Project不能包含子Area（有终点装不下无终点）；②Task改名回Project（讨论后期确认这个名字更贴合"可能递归包含自身"这个特性，不像Task那样带"原子不可再分"的语感）；③MentalMap/InnerSelf彻底撤销为独立节点类型，`goal`/`drive`两个kind被移除（Project自身的term/content就是显性目标，不需要单独记录；驱力被motive吸收），只保留`motive`/`belief`两个kind，成为Output的`kind`枚举的一部分，不再是独立类型；④Resource的六个kind（fact/insight/methodology/principle/motive/belief）平铺存放在`resources/`下，不设"层"这种中间目录（那是分析用的脚手架，不是存储结构）；⑤materials独立于resources之外，成为容器的第五个槽位；⑥新增`.wai`隐藏目录（纯内省内容默认落点）、`inbox`（未认领材料，原`_unclaimed`改名去掉下划线）、默认领域骨架（工作/生活/自我提升，冷启动建议）；⑦新增UMG/Profile/Focus三层机制：UMG是对全树`resources/{motive,belief}`的聚合查询（不是新存储，含未confirmed候选，允许偏差）；Profile是持久化的、确认过的事实层摘要（只取UMG里已confirmed的部分+轻量自我事实，更新走确认不是自动覆盖）；Focus不落盘，是活跃度+UMG关联度的实时查询结果；⑧§3/§4提取循环的输入列表合并统一，一次信号同时检查外王/内圣两个方向，不按触发来源预先分流；⑨新增§3.8物理存储映射，把讨论中定下的完整目录约定固化进文档；⑩可变性规则从两种模式扩展为三种，新增"确认后覆盖类"专门描述Profile的更新方式。
- 2026-07-21：PRD↔ARCHITECTURE深度review落地——术语对照表"意图网络"行订正为"（PRD未直接命名，隐含在2.4语义关联机制里）"，此前的写法容易让人误以为PRD原文用过"意图网络"这个词，实际这个概念是架构设计讨论中提炼出来的。PRD侧同步把全篇"心智模型"改名"心智地图"、订正2.11资源型张力检测机制（应长在任务/持续关注层，不是目标/驱力层）、§2.9补齐监控对象清单；DESIGN_INPUT侧补上此前完全没有入口的Area（持续关注）浏览位置，并入左栏"任务列表"混排展示。
- 2026-07-21：**IntentGraph与MentalMap拆分为两张图**——此前一轮曾把"意图网络"和MentalModel合并成一个"IntentGraph"，模糊了外王/内圣的区分；现拆开：IntentGraph=Project+Area+serves边（纯路由功能，Event匹配只查这张图）；MentalMap=目标/驱力/信念+serves边（内圣呈现，§4严格确认流程，不参与路由）。两图靠`serves`边桥接（Project/Area→目标/驱力）不合并。MentalMap节点新增`term`字段（匹配/展示）与`serves`字段（递归追问链，复用跟Project/Area相同的字段名而不是另造`derives_from`，避免与`derived_from`同名易混）。Project/Area同步补`term`字段。全篇"MentalModel"改名"MentalMap"，"心智理解"改名"心智地图"。术语对照表补充IntentGraph/MentalMap两行。
- 2026-07-21：完整确定组织性节点骨架——直接借PARA四类命名（Project/Area/Resource/Archive），不设"Workspace"中间概念；Session统一为单一生命周期，"持续存在"的特性完全交给Project/Area承担，去掉此前设想的会话间`continues_session_id`链接；心智理解按"有无终点"分别挂靠Project（目标）/Area（驱力信念），保持独立节点身份不被吞并；Cycle确认为纯后台概念，不与Session/Project/Area并列讨论。补齐Event（content/detail分离、cycle_id/parent_cycle_id）、Log（系统层，跟Event分开）、Session、Project、Area、Output、Material、MentalModel八个节点的具体字段。新增"两种可变性阵营"规则（主张类不可原地改/操作状态类可直接改），取代逐个节点单独讨论能不能改。新增PRD↔架构术语对照表。
- 2026-07-20：从"数字分身要做的三件事"重新推导数据域骨架（事件/沉淀产出/心智理解），不再引用融合叙事。
