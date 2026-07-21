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
| 内圣（InnerSelf） | 随认知深化持续校准 | **能，但要谨慎**——修订它牵动的是"我以为我懂你"这件事本身 |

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

### 1.3 内圣域（InnerSelf）——分身对"你是谁、想要什么"的理解

沿用PRD自己已经在用的"内圣"（跟"外王"相对），不再另造"MentalMap"这个名字——它此前的问题不只是重名风险，是这个名字本身暗示了"这是一张跟IntentGraph平级的图/目录"，但它实际的角色更接近一份贴在目录旁边的索引卡，不是第二个可以逛的地方，见§2。

**判据**：对象是**使用者本人**，不是对世界的理解（那是Output），也不是对事情本身的记录（那是Event）。

**内部三种**，边界靠两个测试划开：
- **能不能被"完成"**：有终点、可达成的是**目标**；恒定、没有终点、只能持续被践行的是**驱力/牵挂**
- **主动认领还是被动发现**：你主动认下的取向是驱力；**被发现**的、关于自己的断言（比如"我总是要等到忍无可忍才敢说话"——这不是你选择要不要信的，是它已经在那里，只是被看见了）是**信念**

## 2. 组织结构：Domain统领IntentGraph，内圣（InnerSelf）是探照灯不是第二个目录

数据域定了"是什么"，这一节定"怎么组织"——用户日常会打交道的、需要持续维护的东西，怎么分类摆放，以及**新来的事件怎么知道该归到哪**。

### 2.1 Domain是顶层，Task/Area/Resource都挂在它下面

这个结构直接借用ex-cort自己跑通过的domain/subdomain/task模型，而不是照搬PARA的平铺四分类——PARA最初的版本（Project/Area各自独立平铺在顶层，只共享一个Resource池）有个实际问题：Project和Area之间没有任何结构性连接，"这个task属于哪个domain"这件事只能靠语义匹配去猜，材料/方法论想要"在同一块业务里互相共享"也没有地方落这条关系。ex-cort已经踩过更极端的坑——曾经在domain之上试过一个全局共享层，2026-07-13验证后明确废除，收敛成"domain是晋升终点，没有更高的全局层"。这次直接采用这个已经验证过的结构：

| 类型 | 判据 | 说明 |
|---|---|---|
| **Domain** | 无终点、持续维护，顶层容器 | ex-cort的domain——比如"客户项目""个人成长"，`status`只有active/dormant，没有completed |
| **Area** | 无终点、持续维护，嵌套在Domain下面 | ex-cort的subdomain——比如某个domain下"长期客户关系维护"这类更细的持续关注；只嵌套一层，不递归（没见过subdomain底下还有sub-subdomain的实践证据，先不做，需要时再加） |
| **Task** | 有终点、会完成，嵌套在Domain下面 | **PRD里"任务/决策驱动"（2.4）产生和维护的"任务"，在这里的实现就是Task**，两个词现在是同一个词，不需要翻译层了；可以有`parent_task_id`，大任务拆成多个小task |
| **Resource** | 复用§1.2的Output + §2.1的Material，不是新类型 | 归属某个Domain（`domain_id`可空，见下），不再是全局漂浮的池子 |
| **Archive** | 不是新类型，是跨类型的状态查询视图 | Task=completed / Area=dormant / Domain=dormant / Resource=archived状态的记录汇总在一起，给用户一个地方看"沉下去的东西" |

**IntentGraph（意图网络）= Domain + Area + Task + 它们之间的从属边**——纯粹是**外王/路由用**的功能性子图：新来的Event该归到哪个Domain/Area/Task（决定Event/Session的`about_id`该填什么），靠语义比对这张图里节点的`term`/`content`来定（PRD 2.4已定的语义关联机制），同domain优先（见2.2）。这张图随Domain/Area/Task的创建自然生长，创建这些节点不需要走§4式的严格确认——它们是路由层的东西，不是身份主张，遵循§2默认自主完成的规则。

**Resource归属Domain，但默认可以是"未认领"状态**——`domain_id`可空：材料/灵感刚捕获时（尤其冷启动阶段）常常还不知道该归哪个domain，先落进未认领的暂存池，等它真正被某个Task使用时（2.1 A阶段"已使用"分支），从触发这次使用的Event.refs.about_id回溯到Task→Domain，回填认领。已提炼的Output同理，`derived_from`指向的完成事件的`about_id`给出它诞生时所在的Task/Domain。

**跨Domain复用（"晋升"）本轮不展开设计**——沿用ex-cort的教训，默认Resource只在诞生的Domain内可见/优先检索，跨Domain复用需要证据积累后的独立晋升机制，具体规则留到真正需要时再设计。四种Resource子类型的复用倾向天生不同，值得记录以指导未来设计：

| 子类型 | 跟原始情境的绑定程度 | 跨Task/跨Domain复用倾向 |
|---|---|---|
| Material（原始） | 最紧 | 低——一般不被提炼后挪去别处，顶多被再次检索引用 |
| Fact | 紧——压缩自一批Event | 低——常绑着具体情境，换个domain很难直接套用 |
| Insight | 中——已有一层归纳 | 中——部分insight有domain通用性，但不保证 |
| **Methodology** | 松——设计出来就是要被反复套用的 | **高**——晋升机制主要服务这一类 |
| **Principle**（新增，见3.6） | 最松——比方法论更抽象的判断标准 | **天生倾向全局**——比方法论更高一层，大概率是唯一一种"诞生时就该被认为可能跨Domain"的Resource子类型 |

### 2.2 内圣（InnerSelf）不是第二个目录，是探照灯

**InnerSelf = 目标 + 驱力 + 信念 + 它们之间的`serves`边**——不是跟IntentGraph平级的第二张可以逛的图，是贴在IntentGraph旁边、会发光的索引：它不参与2.4"这条新消息该归到哪个Task"的路由判断（内圣数据不该被路由这种日常机械判断牵动），但**参与Focus的高亮排序**——这是它真正起作用的地方，见2.3。

```
IntentGraph:  Domain ──serves──→ 驱力(InnerSelf)
              Area   ──serves──→ 驱力(InnerSelf)（可选，比Domain更细粒度的持续关注也能挂）
              Task   ──serves──→ 目标(InnerSelf)

InnerSelf内部: 目标 ──serves──→ 目标/驱力（§4递归追问链，同一个serves字段）
```

目标虽然有终点、会挂在Task下，但它的诞生和确认走的是§4"发现→确认，涉及身份定义权"的严格流程，跟驱力信念是一家人，留在InnerSelf里，不因为有终点就被拉去跟Task合并成一张图。信念不参与这条桥接——它是被发现的、关于自己的断言，不是"你能把事情归到它下面"的路由/聚焦目标，只存在于InnerSelf内部。

**浏览入口独立存在，不因为"是探照灯"就变得不可见**——用户依然可以通过2.10自省驱动、设计输入包"用户图谱呈现"直接查看InnerSelf的全貌，探照灯的比喻只是澄清它在信息架构里的**位置**（不是左栏跟Domain并列的一个主目录项），不影响它作为独立内容可以被浏览这件事。

### 2.3 Focus怎么算：活跃度 + 探照灯关联度

左栏Focus区域（2-3项高亮）此前只定义成"自动按活跃度计算"，现在有了`serves`边，需要把探照灯的作用写清楚——排序信号有两个，不是一个：
1. **活跃度**——这个Domain/Area/Task最近有没有Event在动
2. **InnerSelf关联度**——通过`serves`边，这个Domain/Area/Task是不是正服务于一个当前被强调的目标/驱力

一个Task哪怕本周活跃度不是最高，只要它服务的目标正被用户反复关注（比如刚在2.10里深挖过），也该被探照灯拉进Focus；反过来，活跃度很高但跟任何目标/驱力都没关联的东西，排序上不该天然占优。两个信号具体怎么加权本轮不细定（属于后续调参范畴，可能是Tune复盘校准的对象之一），这里只定规则形状：**不是纯活跃度单一信号**。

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
    about_id?        这次处理围绕哪个持久节点（Domain/Area/Task/Resource/InnerSelf记录），可空——Domain/Area/Task的匹配靠IntentGraph（§2）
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

### 3.3 Session——一次可以反复打开的对话线程

不区分"任务型对话"和"独立对话"，但也不再假设"结束=不可逆终态"——参考Claude Code/claude.ai的会话模型：Session是一条可以随时被重新打开、继续聊下去的线程，没有"关闭"这个动作。"最近活不活跃"是纯粹的时间派生属性（看最近一条挂在这个Session下的Event时间戳），不需要节点自己维护一个状态字段。"能反复打开、持续存在"这个特性由两层共同支撑：**同一个Session本身现在就能被重开**（不需要另起一个）；**长期的持续关注**依然交给Domain/Area/Task承担（一个Domain/Area/Task底下可以挂好几个独立的Session，用户也可以选择另起一个而不是重开旧的，两种模式都支持）。

```
Session {
  session_id
  started_at
  initiator    "user" | "companion"
  about_id?    可指向任意持久节点（Domain/Area/Task/Output/Material/InnerSelf记录），可空——没有具体主题的对话（比如纯情绪倾诉）留空
  summary?     滚动摘要，随对话进展可以重新生成/追加，不是一次性锁定
}
```

**连带简化**：PRD§2.2情绪驱动A阶段"效果不好→跟用户商量是否续聊"，如果用户选择直接重开这个Session，上下文天然都在，不需要`parent_cycle_id`这类跨会话承接机制；只有用户明确选择"另起一个"讨论相关话题时，才用得上这套承接机制——两条路径并存，不是二选一。

### 3.4 Task——有终点的持续关注，挂在Domain下面

```
Task {
  task_id
  domain_id        必填，属于哪个Domain
  parent_task_id?  可选，如果这是某个更大Task拆出来的子task
  created_at
  status     "active" | "blocked" | "completed"
  term       短名字，IntentGraph匹配/展示用（比如"ABC续约提案"）
  content    详细描述
  serves?    可选，指向它服务的目标（InnerSelf记录）
}
```

对应PRD 2.4"新旧任务判断"：新Task由P阶段判定"全新任务"时创建，同时判断该挂在哪个已有Domain下（没有合适的Domain才新建一个，见2.1）；后续每次"旧任务延续"的循环都在读取/更新它，不是各自创建新的Task。**父Task的完成状态不从子task完成度自动计算**——沿用§4.1"目标进度不自动计算，是要被回访的判断"同一个原则，子task都完成了，父Task该不该结项由§2.9例行维护提醒去提示，不做强制的进度条逻辑。

### 3.5 Area——无终点的持续关注，嵌套在Domain下面

```
Area {
  area_id
  domain_id  必填，属于哪个Domain
  created_at
  status     "active" | "dormant"    没有completed——area不会"做完"，但可以搁置（呼应例行维护提醒机制）
  term       短名字，IntentGraph匹配/展示用
  content    详细描述
  serves?    可选，指向它服务的驱力（InnerSelf记录）
}
```

### 3.6 Domain——顶层的、无终点的持续关注

```
Domain {
  domain_id
  created_at
  status     "active" | "dormant"    没有completed，理由跟Area一样
  term       短名字，IntentGraph匹配/展示用（比如"客户项目""个人成长"）
  content    详细描述
  serves?    可选，指向它服务的驱力（InnerSelf记录）
}
```

### 3.7 Resource——Output + Material，两个已有类型的统称，归属某个Domain

物理上保持§1.2/§2.1已定的两个类型不变，这里只是确认用户视角下它们同属Resource；新增`domain_id`可空字段（未认领状态，见2.1），新增`kind: "principle"`承接PRD 3.1此前留的坑（比方法论更抽象的判断标准，具体提取规则本轮不展开，留待方法论积累出跨方法共性时再设计）：

```
Output {
  output_id
  domain_id?       可空——未认领状态；诞生/被使用后从触发事件的about_id回填
  kind             "fact" | "insight" | "methodology" | "principle"
  status           "draft" | "confirmed" | "rejected" | "archived"
  confidence?      可信度，随使用被检验（PRD §3.2 C/A阶段"巩固可信度"机制的落点）
  content
  derived_from     [event_id / material_id]，来源
  evolved_from?    如果是对旧记录的精化，指向旧记录
}

Material {
  material_id
  domain_id?       可空，同上
  status           "active" | "archived"
  neutral_description   中性描述（PRD 2.1）
  derived_from     event_id（材料到达事件）
}
```

"候选"不是独立类型，就是`status: "draft"`时的别名。**是否用过哪个Output不需要在Task上另开字段维护**——2.4 D阶段"若用了已有方法，记一次使用"、2.10"应用到当前任务"，都在Event.detail里写一个约定字段`applied_output_id`，查询"这个Task用过哪些方法"就是`WHERE about_id=task_id AND detail.applied_output_id存在`，反过来按`applied_output_id`分组就是Output的使用计数——一条Event记录同时喂给两个需求，不需要在Task/Output节点上各加一个互相同步的数组字段。

### 3.8 InnerSelf节点（原MentalMap）——目标/驱力/信念，共用一张表

```
InnerSelf {
  node_id
  kind           "goal" | "drive" | "belief"
  status         "draft" | "confirmed" | "rejected" | "archived"
  term           短名字，匹配/展示用
  content        详细描述
  serves?        node_id，指向更深一层的目标/驱力——§4递归追问链的正式落地（"为什么想要这个"一路问到底，中间每一次回答都是一条边）；跟Domain/Area/Task指向InnerSelf用的是同一个字段名，语义一致：都是"服务于更深层的动机"
  derived_from   [event_id]，来源事件
  evolved_from?  如果是对旧记录的精化，指向旧记录
}
```

`kind="goal"`的记录被某个Task的`serves`字段指向（IntentGraph→InnerSelf的桥）；`kind="drive"`的记录被某个Domain或Area的`serves`字段指向。信念不参与这条桥接——它是被发现的、关于自己的断言，不是"你能把事情归到它下面/它照亮它"的对象，只存在于InnerSelf内部，可能通过`serves`跟更深的目标/驱力发生关联。

## 4. 可变性规则：两种节点，不是三种

§0定的"事件不能改/沉淀产出能改/内圣能改但要谨慎"，落到具体节点类型上，实际是**两个阵营**：

- **主张类**（Output、InnerSelf）——记录一条关于世界或关于用户的断言，**不能原地改**，修订只能新增一条+`evolved_from`指回旧的，历史留痕。这是§0"能改"的准确含义——不是编辑旧记录，是用新记录取代。
- **操作状态类**（Domain、Area、Task、Session）——记录进行中工作/关注的当前状态，**可以直接改**（status字段更新），因为它们代表的不是一条断言，真正的历史留在touch过它们的那些Event里（Event永远不可变），节点本身只需要保持"当前是什么样"。Session现在连status字段都不需要——"活不活跃"直接从关联Event的时间戳派生，不在节点上冗余存一份。

Event本身是第三种、独立于这两个阵营的——它天生不可变，不需要被归进"主张类"或"操作状态类"的讨论。Log同理，不可变，纯追加。

## 5. Cycle——PDCA在Session内部怎么跑，纯后台概念，用户不需要知道

一次Session（一次实时互动窗口）内部，可能发生一个或多个Cycle（一次完整的P→D→C→A），也可能因为触发了内部处理（比如§3的提取循环）而衍生出**跟这次Session完全无关**的新Cycle——纯内部处理不需要Session，因为没有跟用户实时对话。

Cycle不是一个需要用户理解的概念，纯粹是Event.cycle_id/parent_cycle_id这两个字段表达出来的技术结构，不出现在任何用户可见的界面里。

## 6. 术语对照：PRD ↔ 架构

| PRD用词 | 架构实现 |
|---|---|
| 任务（2.4"任务/决策驱动"） | Task（现在字面相同，不再需要翻译层） |
| 候选 | Output/InnerSelf记录的`status="draft"`状态 |
| 目标/驱力/信念（§4） | InnerSelf记录，`kind`字段区分 |
| Fact/Insight/方法论（§3）/原则 | Output记录，`kind`字段区分，`principle`对应3.1留的坑 |
| 灵感（2.3）、材料（2.1） | Material记录（灵感是更轻量的一种，物理上不单独建类型） |
| "A的产出=新循环P输入" | Event.refs.parent_cycle_id |
| "会话由用户自己管理" | Session列表，靠`about_id`/`initiator`筛选分组，可重开，不需要额外机制 |
| （PRD未直接命名，隐含在2.4"新旧任务判断"的语义关联机制里） | IntentGraph = Domain + Area + Task + 从属边 + serves边，外王/路由用 |
| （PRD未明确点名过，此前讨论中曾叫MentalMap） | InnerSelf = 目标+驱力+信念+serves边，内圣/探照灯用，不是跟IntentGraph平级的第二个目录，只参与Focus排序不参与2.4路由 |
| §4"对候选连续追问为什么想要这个" | InnerSelf节点间的`serves`边（递归追问链） |
| ex-cort"domain共享材料/方法论" | Resource的`domain_id`归属 + 同domain优先检索（2.1） |

## 变更记录

- 2026-07-21：**结构性重写——引入Domain顶层，Project改名Task，MentalMap改名InnerSelf**。①借用ex-cort已验证的domain/subdomain/task模型（domain是晋升终点，ex-cort已在2026-07-13废除过更高的全局共享层，直接吸取这条教训）：新增Domain节点类型（顶层、无终点），Area/Task都嵌套挂在Domain下（`domain_id`必填），Task新增`parent_task_id?`支持大任务拆小任务，Resource新增`domain_id?`（可空，未认领状态，用完/被使用后从触发事件回填归属）；②Project全篇改名Task，跟PRD自己的"任务"用词统一，术语对照表删掉这条翻译；③MentalMap改名InnerSelf（内圣），重新定位为"探照灯"而不是跟IntentGraph平级的第二个目录——不参与2.4路由匹配，但参与Focus排序（新增§2.3，排序信号=活跃度+InnerSelf关联度，取代此前"纯活跃度"的单一定义）；④Session取消`ended_at`，改为可反复重开的持续线程（参考Claude Code/claude.ai会话模型），"活跃与否"从关联Event时间戳派生，不再节点自维护；`about_id`可选目标新增Domain；⑤新增Output的`applied_output_id`约定字段（记在Event.detail里），同时支撑"Task详情显示已用方法"和"Output使用计数巩固可信度"两个需求，不新增持久化的双向数组字段；⑥Output新增`kind="principle"`，承接PRD 3.1此前留的坑，并记录四种Resource子类型跨Domain复用倾向的差异（方法论/原则高，事实/原始材料低），指导未来"跨Domain晋升"机制的设计优先级。
- 2026-07-21：PRD↔ARCHITECTURE深度review落地——术语对照表"意图网络"行订正为"（PRD未直接命名，隐含在2.4语义关联机制里）"，此前的写法容易让人误以为PRD原文用过"意图网络"这个词，实际这个概念是架构设计讨论中提炼出来的。PRD侧同步把全篇"心智模型"改名"心智地图"、订正2.11资源型张力检测机制（应长在任务/持续关注层，不是目标/驱力层）、§2.9补齐监控对象清单；DESIGN_INPUT侧补上此前完全没有入口的Area（持续关注）浏览位置，并入左栏"任务列表"混排展示。
- 2026-07-21：**IntentGraph与MentalMap拆分为两张图**——此前一轮曾把"意图网络"和MentalModel合并成一个"IntentGraph"，模糊了外王/内圣的区分；现拆开：IntentGraph=Project+Area+serves边（纯路由功能，Event匹配只查这张图）；MentalMap=目标/驱力/信念+serves边（内圣呈现，§4严格确认流程，不参与路由）。两图靠`serves`边桥接（Project/Area→目标/驱力）不合并。MentalMap节点新增`term`字段（匹配/展示）与`serves`字段（递归追问链，复用跟Project/Area相同的字段名而不是另造`derives_from`，避免与`derived_from`同名易混）。Project/Area同步补`term`字段。全篇"MentalModel"改名"MentalMap"，"心智理解"改名"心智地图"。术语对照表补充IntentGraph/MentalMap两行。
- 2026-07-21：完整确定组织性节点骨架——直接借PARA四类命名（Project/Area/Resource/Archive），不设"Workspace"中间概念；Session统一为单一生命周期，"持续存在"的特性完全交给Project/Area承担，去掉此前设想的会话间`continues_session_id`链接；心智理解按"有无终点"分别挂靠Project（目标）/Area（驱力信念），保持独立节点身份不被吞并；Cycle确认为纯后台概念，不与Session/Project/Area并列讨论。补齐Event（content/detail分离、cycle_id/parent_cycle_id）、Log（系统层，跟Event分开）、Session、Project、Area、Output、Material、MentalModel八个节点的具体字段。新增"两种可变性阵营"规则（主张类不可原地改/操作状态类可直接改），取代逐个节点单独讨论能不能改。新增PRD↔架构术语对照表。
- 2026-07-20：从"数字分身要做的三件事"重新推导数据域骨架（事件/沉淀产出/心智理解），不再引用融合叙事。
