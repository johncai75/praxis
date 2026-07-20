# Praxis（知行）架构设计文档

> 历史：此前的架构设计以"融合ex-cort与cognlens2并超越两者"为立项前提，产出见姊妹仓库`ex-cort/archive/APP_ARCHITECTURE_v1_fusion.md`（2026-07-20归档）。本文档不再以那个前提为出发点——见下方§0。本项目于2026-07-20从ex-cort仓库独立出来，成为`D:\AI_workspace`下与`ex-cort`、`cognlens2`并列的独立项目。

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
| 心智地图 | 随认知深化持续校准 | **能，但要谨慎**——修订它牵动的是"我以为我懂你"这件事本身 |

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

### 1.2 沉淀产出域（Output）——处理事件后，值得反复用的东西

**判据**：不是当次用完就完了，是要留着给未来复用的**沉淀物**。

**两种性质完全不同**，即使谈的是同一个主题，用法也不能混：
- **陈述性**——世界是怎样的、这件事意味着什么，回答"是什么"，用来**理解**
- **程序性**——该怎么做、该怎么判断，回答"怎么做"，用来**执行**

混在一起的代价是检索时分不清"我想知道"还是"我想用"——这不是审美偏好，是两种完全不同的调用场景。

### 1.3 心智地图域（MentalMap）——分身对"你是谁、想要什么"的理解

**判据**：对象是**使用者本人**，不是对世界的理解（那是Output），也不是对事情本身的记录（那是Event）。

**内部三种**，边界靠两个测试划开：
- **能不能被"完成"**：有终点、可达成的是**目标**；恒定、没有终点、只能持续被践行的是**驱力/牵挂**
- **主动认领还是被动发现**：你主动认下的取向是驱力；**被发现**的、关于自己的断言（比如"我总是要等到忍无可忍才敢说话"——这不是你选择要不要信的，是它已经在那里，只是被看见了）是**信念**

## 2. 两张图：IntentGraph（外王/路由）与MentalMap（内圣/呈现），一条边相连

数据域定了"是什么"，这一节定"怎么组织"——用户日常会打交道的、需要持续维护的东西，怎么分类摆放，以及**新来的事件怎么知道该归到哪**。

**PARA四类，直接用PARA的说法，不包一层"Workspace"之类的中间概念**：

| PARA类别 | 对应节点 | 判据 |
|---|---|---|
| **Project** | 新增节点类型 | 有终点、会完成——**PRD里"任务/决策驱动"（2.4）产生和维护的"任务"，在这里的实现就是Project**，两个词指同一件事 |
| **Area** | 新增节点类型 | 无终点、持续维护 |
| **Resource** | 复用§1.2的Output + §2.1的Material，不是新类型 | 参考资料，不分是否已提炼——Material是原始的，Output是提炼过的，PARA不做这个区分，但底层两者生命周期确实不同（Material有"用没用过"的检查，Output有可信度/演化），所以物理上仍是两个类型，只是**用户视角归为一类**，呼应设计输入包里"知识库呈现"+"原始捕获呈现"两个并列标签页 |
| **Archive** | 不是新类型，是跨类型的状态查询视图 | Project=completed / Area=dormant / Resource=archived状态的记录汇总在一起，给用户一个地方看"沉下去的东西"——PARA里Archive本来就是个文件夹，不是第四种独立内容 |

**IntentGraph（意图网络）= Project + Area + 它们之间/彼此的边**——纯粹是**外王/路由用**的功能性子图：新来的Event该归到哪个Project、哪个Area（决定Event/Session的`about_id`该填什么），靠语义比对这张图里节点的`term`/`content`来定（PRD 2.4已定的语义关联机制，比对的对象就是这张图）。这张图随Project/Area的创建自然生长，不需要额外的提取流程。

**MentalMap（心智地图）= 目标 + 驱力 + 信念 + 它们之间的`serves`边**——是**内圣的呈现**：不参与路由，是给用户自己看的（2.10自省驱动、设计输入包"用户图谱呈现"就是它），回答"你是谁、想要什么、相信什么"。目标虽然有终点、会挂在Project下，但它的诞生和确认走的是§4"发现→确认，涉及身份定义权"的严格流程（1.5确认制边界），跟驱力信念是一家人，留在MentalMap里，不因为有终点就被拉去跟Project合并成一张图。

**两张图靠`serves`边相连，不合并成一张**：

```
IntentGraph:  Project ──serves──→ 目标(MentalMap)
              Area    ──serves──→ 驱力(MentalMap)

MentalMap内部: 目标 ──serves──→ 目标/驱力（§4递归追问链，同一个serves字段）
```

匹配Event该归到哪个Project/Area，只比对IntentGraph自己的节点，不需要连着MentalMap一起查——**这条边是两张图之间的桥，不是同一张图内部的连接**，查询范围清楚，路由不会牵动到内圣层面的敏感数据。

**这条挂靠/连接关系不改变MentalMap记录的独立性**——它们依然各自是独立节点，依然走§4的严格确认流程，只是浏览的时候不再是一个跟操作层毫无关系的孤岛，而是能从对应Project/Area的页面里被看到、也能通过MentalMap自己的入口（2.10）独立浏览。

## 3. 六个节点类型的具体字段

### 3.1 Event——PDCA单步记录

**PDCA的P/D/C/A四步各自落一条独立记录，不是一次触发合成一条记录事后补字段**——"随时落盘"和"不悄悄篡改历史"两条原则放在一起，只有这个设计能同时满足：C阶段经常延迟发生（比如材料驱动的C要等材料真被用到才检查），如果去改P/D已经落盘的记录，就破坏了append-only。

```
Event {
  event_id
  cycle_id         这次PDCA循环的标识，P/D/C/A四条记录共享同一个cycle_id
  phase            "P" | "D" | "C" | "A"
  ts               时间戳（同一cycle里C可能比P/D晚很多）
  trigger_type     十个触发之一，或子流程类型（§3提取/§4提取/§5 Tune-Compile-Debug/2.11矛盾协调）
  source           "external_auto" | "user_input" | "system_internal"（对应PRD§1.1三种来源）
  actor            "user" | "companion"
  content          必填，人类可读的一句话描述，回答"发生了什么"
  detail?          可选，结构化补充数据，供程序处理用（原候选内容、检索结果列表等）
  refs: {
    session_id?
    about_id?        这次处理围绕哪个持久节点（Project/Area/Resource/MentalMap记录），可空——Project/Area的匹配靠IntentGraph（§2）
    parent_cycle_id? 如果这次循环是被另一个循环的A阶段触发的，指向那个循环
  }
}
```

`content`是必须的、给人看的摘要；`detail`是可选的、给程序用的结构化数据——没有`content`，"系统日志呈现"这个功能就只能给用户看一堆JSON，不成立。`parent_cycle_id`是"A的产出=新循环P输入"这条贯穿PRD的机制在数据层的具体实现，不是隐喻。

### 3.2 Log——系统层，跟Event不是一回事

Event是**语义层**——分身做了什么决策、产生了什么，能喂给Tune分析模式。Log是**系统层**——每次LLM调用的参数、耗时、成本、报错、重试，是工程运维记录。两者经常伴生，但混在一起会把运维噪音塞进"分身的决策历史"里。

```
Log {
  log_id
  ts
  level              "info" | "warn" | "error"
  related_event_id?  如果这条log对应某个Event背后的执行过程
  detail             运维层信息：LLM调用参数/耗时/成本/报错栈/重试次数等
}
```

### 3.3 Session——一次完整的聊天，只有一种生命周期

不区分"任务型对话"和"独立对话"——所有Session都一样简单：开始、结束、聊没聊透决定有没有提取结果（跟cognlens的会话模型一致）。"能反复打开、持续存在"这个特性完全不由Session承担，交给Project/Area（一个Project/Area底下可以挂好几次独立的Session，各自互不知道对方存在）。

```
Session {
  session_id
  started_at
  ended_at?    有值=已结束
  initiator    "user" | "companion"
  about_id?    可指向任意持久节点（Project/Area/Output/Material/MentalMap记录），可空——没有具体主题的对话（比如纯情绪倾诉）留空
  summary?     会话摘要，产出了哪些正式记录，可延迟生成
}
```

### 3.4 Project——有终点的持续关注

```
Project {
  project_id
  created_at
  status     "active" | "blocked" | "completed"
  term       短名字，IntentGraph匹配/展示用（比如"ABC续约提案"）
  content    详细描述
  serves?    可选，指向它服务的目标（MentalMap记录）
}
```

对应PRD 2.4"新旧任务判断"：新Project由P阶段判定"全新任务"时创建；后续每次"旧任务延续"的循环都在读取/更新它，不是各自创建新的Project。

### 3.5 Area——无终点的持续关注

```
Area {
  area_id
  created_at
  status     "active" | "dormant"    没有completed——area不会"做完"，但可以搁置（呼应例行维护提醒机制）
  term       短名字，IntentGraph匹配/展示用
  content    详细描述
  serves?    可选，指向它服务的驱力（MentalMap记录）
}
```

### 3.6 Resource——Output + Material，两个已有类型的统称

物理上保持§1.2/§2.1已定的两个类型不变，这里只是确认用户视角下它们同属Resource：

```
Output {
  output_id
  kind             "fact" | "insight" | "methodology"
  status           "draft" | "confirmed" | "rejected" | "archived"
  confidence?      可信度，随使用被检验（PRD §3.2 C/A阶段"巩固可信度"机制的落点）
  content
  derived_from     [event_id / material_id]，来源
  evolved_from?    如果是对旧记录的精化，指向旧记录
}

Material {
  material_id
  status           "active" | "archived"
  neutral_description   中性描述（PRD 2.1）
  derived_from     event_id（材料到达事件）
}
```

"候选"不是独立类型，就是`status: "draft"`时的别名。

### 3.7 MentalMap节点——目标/驱力/信念，共用一张表

```
MentalMap {
  node_id
  kind           "goal" | "drive" | "belief"
  status         "draft" | "confirmed" | "rejected" | "archived"
  term           短名字，匹配/展示用
  content        详细描述
  serves?        node_id，指向更深一层的目标/驱力——§4递归追问链的正式落地（"为什么想要这个"一路问到底，中间每一次回答都是一条边）；跟Project/Area指向MentalMap用的是同一个字段名，语义一致：都是"服务于更深层的动机"
  derived_from   [event_id]，来源事件
  evolved_from?  如果是对旧记录的精化，指向旧记录
}
```

`kind="goal"`的记录被某个Project的`serves`字段指向（IntentGraph→MentalMap的桥）；`kind="drive"`的记录被某个Area的`serves`字段指向。信念不参与这条桥接——它是被发现的、关于自己的断言，不是"你能把事情归到它下面"的路由目标，只存在于MentalMap内部，可能通过`serves`跟更深的目标/驱力发生关联。

## 4. 可变性规则：两种节点，不是三种

§0定的"事件不能改/沉淀产出能改/心智地图能改但要谨慎"，落到六个具体节点类型上，实际是**两个阵营**：

- **主张类**（Output、MentalMap）——记录一条关于世界或关于用户的断言，**不能原地改**，修订只能新增一条+`evolved_from`指回旧的，历史留痕。这是§0"能改"的准确含义——不是编辑旧记录，是用新记录取代。
- **操作状态类**（Project、Area、Session）——记录进行中工作/关注的当前状态，**可以直接改**（status字段更新、Session的`ended_at`从空到有值），因为它们代表的不是一条断言，真正的历史留在touch过它们的那些Event里（Event永远不可变），节点本身只需要保持"当前是什么样"。

Event本身是第三种、独立于这两个阵营的——它天生不可变，不需要被归进"主张类"或"操作状态类"的讨论。Log同理，不可变，纯追加。

## 5. Cycle——PDCA在Session内部怎么跑，纯后台概念，用户不需要知道

一次Session（一次实时互动窗口）内部，可能发生一个或多个Cycle（一次完整的P→D→C→A），也可能因为触发了内部处理（比如§3的提取循环）而衍生出**跟这次Session完全无关**的新Cycle——纯内部处理不需要Session，因为没有跟用户实时对话。

Cycle不是一个需要用户理解的概念，纯粹是Event.cycle_id/parent_cycle_id这两个字段表达出来的技术结构，不出现在任何用户可见的界面里。

## 6. 术语对照：PRD ↔ 架构

| PRD用词 | 架构实现 |
|---|---|
| 任务（2.4"任务/决策驱动"） | Project |
| 候选 | Output/MentalMap记录的`status="draft"`状态 |
| 目标/驱力/信念（§4） | MentalMap记录，`kind`字段区分 |
| Fact/Insight/方法论（§3） | Output记录，`kind`字段区分 |
| 灵感（2.3）、材料（2.1） | Material记录（灵感是更轻量的一种，物理上不单独建类型） |
| "A的产出=新循环P输入" | Event.refs.parent_cycle_id |
| "会话由用户自己管理" | Session列表，靠`about_id`/`initiator`筛选分组，不需要额外机制 |
| （PRD未直接命名，隐含在2.4"新旧任务判断"的语义关联机制里） | IntentGraph = Project + Area + serves边，外王/路由用 |
| （新增，PRD未明确点名过） | MentalMap = 目标+驱力+信念+serves边，内圣/呈现用，跟IntentGraph靠`serves`桥接不合并 |
| §4"对候选连续追问为什么想要这个" | MentalMap节点间的`serves`边（递归追问链） |

## 变更记录

- 2026-07-21：PRD↔ARCHITECTURE深度review落地——术语对照表"意图网络"行订正为"（PRD未直接命名，隐含在2.4语义关联机制里）"，此前的写法容易让人误以为PRD原文用过"意图网络"这个词，实际这个概念是架构设计讨论中提炼出来的。PRD侧同步把全篇"心智模型"改名"心智地图"、订正2.11资源型张力检测机制（应长在任务/持续关注层，不是目标/驱力层）、§2.9补齐监控对象清单；DESIGN_INPUT侧补上此前完全没有入口的Area（持续关注）浏览位置，并入左栏"任务列表"混排展示。
- 2026-07-21：**IntentGraph与MentalMap拆分为两张图**——此前一轮曾把"意图网络"和MentalModel合并成一个"IntentGraph"，模糊了外王/内圣的区分；现拆开：IntentGraph=Project+Area+serves边（纯路由功能，Event匹配只查这张图）；MentalMap=目标/驱力/信念+serves边（内圣呈现，§4严格确认流程，不参与路由）。两图靠`serves`边桥接（Project/Area→目标/驱力）不合并。MentalMap节点新增`term`字段（匹配/展示）与`serves`字段（递归追问链，复用跟Project/Area相同的字段名而不是另造`derives_from`，避免与`derived_from`同名易混）。Project/Area同步补`term`字段。全篇"MentalModel"改名"MentalMap"，"心智理解"改名"心智地图"。术语对照表补充IntentGraph/MentalMap两行。
- 2026-07-21：完整确定组织性节点骨架——直接借PARA四类命名（Project/Area/Resource/Archive），不设"Workspace"中间概念；Session统一为单一生命周期，"持续存在"的特性完全交给Project/Area承担，去掉此前设想的会话间`continues_session_id`链接；心智理解按"有无终点"分别挂靠Project（目标）/Area（驱力信念），保持独立节点身份不被吞并；Cycle确认为纯后台概念，不与Session/Project/Area并列讨论。补齐Event（content/detail分离、cycle_id/parent_cycle_id）、Log（系统层，跟Event分开）、Session、Project、Area、Output、Material、MentalModel八个节点的具体字段。新增"两种可变性阵营"规则（主张类不可原地改/操作状态类可直接改），取代逐个节点单独讨论能不能改。新增PRD↔架构术语对照表。
- 2026-07-20：从"数字分身要做的三件事"重新推导数据域骨架（事件/沉淀产出/心智理解），不再引用融合叙事。
