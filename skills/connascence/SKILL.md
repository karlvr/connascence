---
name: connascence
description: "Use when you design, write, refactor or review code and must judge coupling between components — function signatures, shared constants, related fields, call-order rules, protocols, or state shared across classes or modules. Gives the connascence taxonomy (name, type, meaning, position, algorithm, execution, timing, values, identity), how to rank severity by strength, locality and degree, and how to convert strong forms into weaker ones. Triggers: coupling, connascence, refactor, code review, API design, magic values, positional arguments, related state."
---

# Connascence

Two software components are **connascent** if a change in one would require the other to change in order to maintain correctness. It is a taxonomy of coupling: the lower the connascence, the better.

## Properties (used to judge severity)

- **Strength** — how hard the connascence is to discover and refactor away. Static < dynamic.
- **Locality** — how close the components are (same function < same class < same module < across system). Distant connascence is worse.
- **Degree** — how many components share it. Higher degree is worse.

## Static forms (visible in source)

Listed weakest to strongest.

1. **Name (CoN)** — components must agree on a name (e.g. a method's name and its callers). Trivially fixed by rename.
2. **Type (CoT)** — components must agree on the type of an entity.
3. **Meaning / Convention (CoM)** — components must agree on the meaning of particular values (e.g. `1` means admin, `0` means guest). Fix by replacing magic values with named constants.
4. **Position (CoP)** — components must agree on the order of values (e.g. positional arguments). Fix by introducing a named record/struct.
5. **Algorithm (CoA)** — components must agree on a particular algorithm (e.g. both sides of a checksum, hash, or handshake).

## Dynamic forms (visible only at runtime)

Stronger and harder to detect than any static form.

6. **Execution (CoEx)** — order of execution matters (e.g. `open()` must precede `read()`).
7. **Timing (CoTm)** — timing of execution matters (e.g. race conditions, deadlines).
8. **Values (CoV)** — several values must change together to remain consistent (e.g. the four corners of a rectangle, or denormalised data). Fix by encapsulating the related state in one type.
9. **Identity (CoI)** — components must reference the exact same entity (not just an equal one). Strongest form; aliasing bugs live here.

## Guiding rules

- **Minimise overall connascence** by breaking the system into encapsulated elements.
- **Minimise connascence across encapsulation boundaries** by maximising it within them — strong connascence is acceptable when local, intolerable when distant.
- **Convert stronger forms to weaker ones** where possible (e.g. CoP → CoN by using named parameters; CoM → CoN by using an enum; CoV → encapsulated state).

## How to apply

### When you write or refactor code

1. Find each place where two components must change together.
2. Identify the form. Ask: "What must the two sides agree on?"
3. Judge the severity from strength, locality and degree.
4. If the connascence crosses an encapsulation boundary, change it to a weaker form, or move the components inside one boundary.
5. If the connascence is strong but local (for example, inside one method or one small class), accept it. Do not add abstraction only to remove local connascence.
6. Do not make a change that converts a weak form into a stronger one. For example, do not replace a named parameter object with positional arguments.

### When you review code

For each finding about coupling, state:

- the **form** (for example, CoM),
- the **locality** (for example, "across two modules"),
- the **degree** (for example, "five call sites"),
- the **conversion** that you propose (for example, "CoM → CoN: replace the integer codes with an enum").

Report a finding only if the connascence is distant, has a high degree, or is a dynamic form that the code does not make explicit. Local, weak connascence is normal and is not a finding.

### Dynamic forms need extra care

Dynamic forms do not show in the source. When you cannot remove one, make it explicit:

- **Execution** — enforce the order in the type system (for example, a builder or a state type), or document the precondition on the method.
- **Timing** — document the threading or timing contract, and protect it with a lock or a single owner.
- **Values** — put the related values in one type that keeps them consistent.
- **Identity** — document when callers must share one instance, and prefer immutable values where equality is enough.
