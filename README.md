# Praxis（知行）

一个数字分身——不是助手，是随使用而增值的自己。

## 定位

不裁决用户意图的真伪，不代替用户做决定；观察自由落地，意志过手确认。核心机制是一条永续运转的Event队列：事件触发→PDCA循环处理→产出新事件，循环不停。三类沉淀产出——外王（知识/能力，让用户更好地做事）、内圣（目标/驱力/信念，让用户成为更好的自己）、App自我进化（分身自己变得更懂怎么运作）。

## 项目历史

2026-07-20之前，这个项目以"融合ex-cort与cognlens2并超越两者"为立项前提，作为姊妹项目`ex-cort`（个人知识管理skill系统）的下一步演进被设计。当时的产出归档在`ex-cort/archive/`（`APP_PRD_v1_fusion.md`、`APP_ARCHITECTURE_v1_fusion.md`、`APP_DESIGN_v0_fusion.md`）。

放下融合叙事的原因：设计过程中反复被"要不要跟cognlens的既有实现兼容""要不要照顾ex-cort现有目录结构"这类约束牵制，而不是纯粹为这个App的真实需求服务。经过独立重新推导验证——UMG本体的8角色/7边等逻辑形状不预设任何一方的既有实现，仍然收敛到同样的结构——证明这套逻辑本身是真实需求逼出来的，不是为了兼容拼凑的，值得作为参考起点保留，但命名、兼容性硬约束、物理存储、乃至立项前提本身都从零重新设计。

本项目于2026-07-20正式独立成`D:\AI_workspace`下与`ex-cort`、`cognlens2`并列的项目。

## 文档

- [`PRD.md`](PRD.md)——产品需求：十个核心触发点、PDCA处理框架、外王/内圣产出提取规则、App自我优化、路线图、用户旅程
- [`DESIGN_INPUT.md`](DESIGN_INPUT.md)——界面设计输入包：左中右三栏信息架构、文案清单、组件级约束清单
- [`ARCHITECTURE.md`](ARCHITECTURE.md)——架构设计（待展开，PRD先行）

## 命名

"知行"（Praxis）——知行合一/Praxis都独立地讲"理解与行动的统一"，这个名字不依赖任何立项前提。

## 变更记录

- 2026-07-20：项目独立成立，从`ex-cort`仓库迁出`PRD.md`（原`PRAXIS_PRD.md`）、`ARCHITECTURE.md`（原`PRAXIS_ARCHITECTURE.md`）、`DESIGN_INPUT.md`（原`PRAXIS_DESIGN_INPUT.md`），文件内交叉引用同步更新。
