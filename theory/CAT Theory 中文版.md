# CAT 理论定稿 v2.0

## 1. 定位

### 定义

CAT（Capability-Authority-Trust，能力-权限-信任）是一套用于描述行动主体（Actor）行为形成机制的结构理论。

CAT 不研究具体业务。

CAT 不研究具体技术。

CAT 研究：

> 行动是如何被产生、约束、授权和接受的。

---

## 2. 对象公理

CAT 的研究对象不是企业。

CAT 的研究对象是：

Actor

定义：

Actor = An entity capable of action.

Actor 可以是：

* Individual
* Team
* Department
* Enterprise
* AI Agent
* Multi-Agent System
* Human-Agent Team

---

## 3. 原语公理

CAT 建立在三个不可约简原语之上：

### Capability

回答：

What can be done?

定义：

The potential to perform action.

---

### Authority

回答：

What is allowed to be done?

定义：

The legitimacy to authorize action.

---

### Trust

回答：

Why should the action be accepted?

定义：

The confidence that an action and its outcome are acceptable.

---

## 4. 不可约简公理

三个原语不可相互还原：

Capability ≠ Authority

Authority ≠ Trust

Trust ≠ Capability

任何组织理论若缺失其中之一，都会产生解释缺口。

即，任何尝试"合并三者"的模型：

> 都会退化为不完整组织理论

---

## 5. 行为公理

任何 Actor 行为都满足（行为发生条件）：

An organizational action occurs iff:
EAIR ∧ PGC ∧ TGS are simultaneously satisfied.

行为不是能力的结果。

也不是权力的结果。

更不是信任的结果。

而是三者共同满足后的结果。

---

## 6. 约束定理

CAT 的核心不是三者本身，而是：

> 三者之间的约束结构

三者形成约束网络：

Authority constrains Capability

Trust validates Authority

Capability executes within
Authority + Trust constraints

形成：

Trust
   ↓
Authority
   ↓
Capability
   ↓
Outcome
   ↓
Trust

闭环。

---

## 7. 稳定性定理

### 稳定性条件

```plaintext
A stable organization exists iff: Trust feedback compensates Authority rigidity and Capability drift.
```

稳定系统满足：

Capability evolves

Authority stabilizes

Trust adapts

其中：

Capability = fastest changing

Trust = continuously adjusting

Authority = slowest changing

---

## 8. 失效定理

三种典型失稳（不可持续结构）状态：

### 仅有能力而无权限

Chaos execution (uncontrolled capability)

---

### 仅有权限而无信任

Legitimacy collapse (compliance without belief)

---

### 仅有信任而无能力

Illusion system (belief without execution)

---

## 9. 分层架构

### 第 0 层

原语层

Capability
Authority
Trust

---

### 第 1 层

结构层

CAT

---

### 第 2 层

框架层

EAIR
PGC
TGS

---

### 第 3 层

运行时层

Signal
Event
Policy
Workflow
Agent

---

### 第 4 层

实现层

Engine
Platform
Application

---

## 10. 框架映射

CAT 不等于 EAIR/PGC/TGS。

EAIR/PGC/TGS 是 CAT 原语在组织与 AI 场景中的参考实现。

### EAIR

Capability Framework

How capability is developed.

### PGC

Authority Framework

How authority is allocated.

### TGS

Trust Framework

How trust is established.

---

## 11. 闭合定理

CAT 是封闭理论。

No additional primitive beyond Capability, Authority, Trust is required to explain organizational behavior.

新增概念必须映射到：

Capability
Authority
Trust

之一或其组合。

例如：

| 概念       | 映射                    |
| ---------- | ----------------------- |
| 治理       | Authority               |
| 技能       | Capability              |
| 风险       | Trust                   |
| 合规       | Authority + Trust       |
| 文化       | Trust + Authority       |
| 创新       | Capability + Trust      |
| 领导力     | Authority + Trust       |
| 战略       | Capability + Authority  |

---

## 12. 最终定义

CAT is a closed structural theory of action that explains how Actors generate behavior through the interaction of Capability, Authority, and Trust.
