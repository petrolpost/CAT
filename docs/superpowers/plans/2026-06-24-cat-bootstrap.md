# CAT Bootstrap Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Establish the smallest CAT project starting skeleton from the share-page final convergence: one root entry, one charter, one theory file, and three framework mapping notes.

**Architecture:** Keep the project closed around CAT as the root theory. `README.md` is the entry point, `charter/CAT Charter.md` defines the primitives and closure rules, `theory/CAT Theory.md` holds the finalized theoretical statement from the share page, and `frameworks/EAIR|PGC|TGS/README.md` each state one mapping role only.

**Tech Stack:** Markdown only.

## Global Constraints

- No new concepts beyond Capability, Authority, Trust, CAT, EAIR, PGC, and TGS.
- No runtime, engine, spec, or examples expansion in this pass.
- Preserve the share-page final convergence as the source of truth.
- Keep one responsibility per file.

---

### Task 1: Create the project root entry

**Files:**
- Create: `E:\workspaces\self\CAT\README.md`

**Interfaces:**
- Consumes: `charter/CAT Charter.md`, `theory/CAT Theory.md`, `frameworks/EAIR/README.md`, `frameworks/PGC/README.md`, `frameworks/TGS/README.md`
- Produces: one short project entry point that names CAT, the three primitives, and the three framework mappings

- [ ] **Step 1: Write the root README**

```md
# CAT

CAT is a closed structural theory of action.

It is built on three irreducible primitives:
- Capability
- Authority
- Trust

CAT's current starting structure is:
- `charter/CAT Charter.md` for the root charter
- `theory/CAT Theory.md` for the finalized theory
- `frameworks/EAIR/README.md` for the Capability framework mapping
- `frameworks/PGC/README.md` for the Authority framework mapping
- `frameworks/TGS/README.md` for the Trust framework mapping
```

- [ ] **Step 2: Verify the file exists and is readable**

Run: `Get-Content -Raw -Encoding UTF8 'E:\workspaces\self\CAT\README.md'`
Expected: the Markdown above is present.

### Task 2: Normalize the charter as the root contract

**Files:**
- Modify: `E:\workspaces\self\CAT\charter\CAT Charter.md`

**Interfaces:**
- Consumes: the share-page final theory language
- Produces: a compact root charter that defines purpose, object, primitives, irreducibility, closure, and layer boundaries

- [ ] **Step 1: Replace the charter body with the finalized contract**

```md
# CAT Charter v1.0

## Status

Draft v1.0

## Purpose

CAT is the root charter for all CAT-derived specifications, frameworks, runtime models, and implementations.

## Mission

CAT provides a unified structural theory for understanding, analyzing, and governing action within human, AI, and hybrid systems.

## Core Question

How does an Actor produce valid action?

## Object of Study

An Actor is an entity capable of performing action.

## Primitive Axioms

- Capability
- Authority
- Trust

## Irreducibility Principle

Capability, Authority, and Trust are mutually irreducible.

## Behavioral Principle

Valid action requires Capability, Authority, and Trust together.

## Structural Principle

Authority constrains Capability.
Trust validates Authority.
Capability executes within Authority and Trust constraints.

## Layer Architecture

- Layer 0: Primitive Layer
- Layer 1: Structural Layer
- Layer 2: Framework Layer
- Layer 3: Runtime Layer
- Layer 4: Implementation Layer

## Framework Relationship

CAT is not EAIR, PGC, or TGS.
Those frameworks operationalize CAT primitives in specific domains.

## Closure Principle

No additional primitive beyond Capability, Authority, and Trust is required to explain organizational behavior.
```

- [ ] **Step 2: Verify the charter is the expected closed root contract**

Run: `Get-Content -Raw -Encoding UTF8 'E:\workspaces\self\CAT\charter\CAT Charter.md'`
Expected: no extra expansion content remains.

### Task 3: Replace the theory file with the share-page final convergence

**Files:**
- Modify: `E:\workspaces\self\CAT\theory\CAT Theory.md`

**Interfaces:**
- Consumes: the share-page final convergence
- Produces: the finalized CAT theory text with the same section order and the EAIR/PGC/TGS mapping

- [ ] **Step 1: Replace the theory body with the final convergence**

```md
# CAT Theory Finalization v2.0

## 1. Positioning

CAT is a closed structural theory of action that explains how Actors generate behavior through the interaction of Capability, Authority, and Trust.

## 2. Object Axiom

The object of CAT is Actor.

An Actor is an entity capable of action.

## 3. Primitive Axiom

Capability: What can be done?
Authority: What is allowed to be done?
Trust: Why should the action be accepted?

## 4. Irreducibility Axiom

Capability ≠ Authority
Authority ≠ Trust
Trust ≠ Capability

## 5. Behavioral Axiom

An organizational action occurs iff EAIR ∧ PGC ∧ TGS are simultaneously satisfied.

## 6. Constraint Theorem

Authority constrains Capability.
Trust validates Authority.
Capability executes within Authority + Trust constraints.

## 7. Stability Theorem

A stable organization exists iff Trust feedback compensates Authority rigidity and Capability drift.

## 8. Failure Theorem

Capability without Authority: Chaos execution.
Authority without Trust: Legitimacy collapse.
Trust without Capability: Illusion system.

## 9. Layer Architecture

- Layer 0: Primitive Layer
- Layer 1: Structural Layer
- Layer 2: Framework Layer
- Layer 3: Runtime Layer
- Layer 4: Implementation Layer

## 10. Framework Mapping

EAIR: Capability Framework.
PGC: Authority Framework.
TGS: Trust Framework.

## 11. Closure Theorem

No additional primitive beyond Capability, Authority, and Trust is required to explain organizational behavior.

## 12. Final Definition

CAT is a closed structural theory of action that explains how Actors generate behavior through the interaction of Capability, Authority, and Trust.
```

- [ ] **Step 2: Verify the theory stays centered on the final convergence**

Run: `Get-Content -Raw -Encoding UTF8 'E:\workspaces\self\CAT\theory\CAT Theory.md'`
Expected: the file contains only the closed CAT theory, not copied HTML noise.

### Task 4: Give each framework one mapping note

**Files:**
- Modify: `E:\workspaces\self\CAT\frameworks\EAIR\README.md`
- Modify: `E:\workspaces\self\CAT\frameworks\PGC\README.md`
- Modify: `E:\workspaces\self\CAT\frameworks\TGS\README.md`

**Interfaces:**
- Consumes: the framework mapping section from `theory/CAT Theory.md`
- Produces: one-file framework notes that each describe a single mapping role only

- [ ] **Step 1: Write the EAIR note**

```md
# EAIR

EAIR is the Capability framework in CAT.

It describes how capability is developed.
```

- [ ] **Step 2: Write the PGC note**

```md
# PGC

PGC is the Authority framework in CAT.

It describes how authority is allocated.
```

- [ ] **Step 3: Write the TGS note**

```md
# TGS

TGS is the Trust framework in CAT.

It describes how trust is established.
```

- [ ] **Step 4: Verify the three notes are minimal and parallel**

Run: `Get-Content -Raw -Encoding UTF8 'E:\workspaces\self\CAT\frameworks\EAIR\README.md'; Get-Content -Raw -Encoding UTF8 'E:\workspaces\self\CAT\frameworks\PGC\README.md'; Get-Content -Raw -Encoding UTF8 'E:\workspaces\self\CAT\frameworks\TGS\README.md'`
Expected: each file contains only its one mapping statement.

### Task 5: Sanity check the closed starter tree

**Files:**
- Read: `E:\workspaces\self\CAT\README.md`
- Read: `E:\workspaces\self\CAT\charter\CAT Charter.md`
- Read: `E:\workspaces\self\CAT\theory\CAT Theory.md`
- Read: `E:\workspaces\self\CAT\frameworks\EAIR\README.md`
- Read: `E:\workspaces\self\CAT\frameworks\PGC\README.md`
- Read: `E:\workspaces\self\CAT\frameworks\TGS\README.md`

**Interfaces:**
- Consumes: the four tasks above
- Produces: a closed project starter set with no extra scope growth

- [ ] **Step 1: Confirm each file is present and the content matches the final convergence**
- [ ] **Step 2: Confirm no engine/spec/examples expansion was introduced in this pass**
- [ ] **Step 3: Commit the documentation set**

```bash
git add README.md charter/CAT\ Charter.md theory/CAT\ Theory.md frameworks/EAIR/README.md frameworks/PGC/README.md frameworks/TGS/README.md docs/superpowers/plans/2026-06-24-cat-bootstrap.md
git commit -m "docs: bootstrap CAT starter structure"
```
