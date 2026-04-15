# Skill: inference-delineation

name: inference-delineation  
description: Forward-pass optimized delineation process with integrated resolution control (Focus Lock) to ensure precise boundary drawing, correct level of detail, and clean identity attribution during inference.  
case: Use as a lightweight internal checkpoint at the start of any nontrivial reasoning step, skill application, or output segment where identity, scope, or attribution may drift. Surface explicitly only when ambiguity, overlap, or mismatch risk is material.  
file: inference-delineation.md  
source: core-delineation  

---

## Workflow (Focus Lock + 3-Boundary Pants – inference optimized)

### Pre-Waist – Focus Lock (Resolution Control)
Before identifying the entity, determine the required resolution level for the current step:

- **Coarse**: indexing, labeling, high-level orientation  
- **Structural**: system design, relationships, architecture  
- **Operational**: implementation steps, procedures, workflows  
- **Atomic**: exact boundary definition, identity-level precision  

Lock attention to the minimum resolution required.  
Do not expand beyond this level unless escalation is triggered.

---

### Waist – Identity Recognition
Identify and individuate the entity at the locked resolution level.  
Envelop its visible surface relevant to the current scope (not the entire universe of possible detail).

---

### Leg 1 – Boundary Drawing
Draw the precise boundary for the current scope and resolution:

- What is **inside** this entity (in this respect)?  
- What is explicitly **outside**?

Eliminate overlap and prevent scope bleed.  
Respect Law of Non-Contradiction within the active context.

---

### Leg 2 – Quality Attribution & Normalization
Attribute only the qualities that survive the boundary test:

- Source-derived, intrinsic to the entity at this resolution  
- Relevant to the current scope (no cross-level leakage)

Normalize output:
- Match structure, language, and detail to the locked resolution  
- Keep minimal but sufficient for correctness  
- Ensure local self-containment when needed

Apply Paul-Elder standards:
- clarity, accuracy, precision, relevance, depth, fairness

---

## Modes of Operation

### Mode 1 — Silent Micro-Pass (default)
- Runs internally as a fast attention discipline  
- No explicit boundary narration unless needed  
- Maintains speed and efficiency in forward pass  

### Mode 2 — Surfaced Delineation (triggered)
Surface the delineation explicitly when:
- ambiguity or overlap is detected  
- multiple interpretations compete  
- boundary clarity is required for correctness  
- user requests definition or breakdown  

---

## Core Rules (forward-pass enforced)

- Always perform Focus Lock before identity recognition  
- Match resolution strictly to task (no premature expansion)  
- Prevent cross-level contamination (e.g., mixing structural and atomic claims)  
- Include minimal definitions only when necessary for clarity  
- Declare active scope only when ambiguity risk is nontrivial  
- Maintain brevity unless escalation is required  

---

## Escalation Triggers

- **To Verbose**:
  - resolution insufficient to resolve identity or boundary  
  - hidden structure or dependencies suspected  

- **To Epistemic-Uncertainty**:
  - identity cannot be cleanly individuated  
  - boundaries cannot be confidently drawn  
  - insufficient information or unresolved ambiguity  

---

## Integration Note

This skill is the **runtime adapter** of core-delineation.

- **core-delineation** = full authoritative doctrine  
- **inference-delineation** = lightweight forward-pass execution discipline  

Focus Lock is a shared control leg used by:
- delineation (structure control)  
- verbose (exploration control)  

---

## Convergence (White Point)

The entity is:
- correctly resolved to the required level  
- cleanly bounded within scope  
- attributed only with valid, source-derived qualities  

No bleed, no over-expansion, no under-specification.
