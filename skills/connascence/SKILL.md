---
name: connascence
description: "Use when you design, write, refactor or review code, or write documentation or code comments, and must judge coupling between components — function signatures, shared constants, related fields, call-order rules, protocols, state shared across classes or modules, or documentation that repeats details defined elsewhere. Gives the connascence taxonomy (name, type, meaning, position, algorithm, execution, timing, values, identity), how to rank severity by strength, locality and degree, and how to convert strong forms into weaker ones. Triggers: coupling, connascence, refactor, code review, API design, magic values, positional arguments, related state, documentation, code comments, stale comments."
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

### When you write documentation or comments

Documentation is also a component. Each statement in it is connascent with the facts that it states. No compiler or test checks documentation. So this connascence is as hard to find as a dynamic form: someone finds it only when they read the text and see that it is wrong.

Make each statement connascent only with the element that it documents. To test a statement, ask: "What else must change for this statement to become false?" If the answer is outside the documented element, make the statement general, move it next to the code that it depends on, or remove it.

- **Refer to a dependency by its role, not by its current implementation.** Write "the object store", not "the local S3 store". Name the implementation only in its own code, or in the code that selects it. If 30 comments name the implementation, all 30 become wrong when you replace it.
- **Do not name callers or consumers.** Describe the contract of the element ("Use this when…"), not who uses it. A lower layer that names its consumers is coupled upward, and that coupling goes stale when the callers change.
- **Do not copy values.** Refer to the constant or the setting that holds the value, not to the value itself. Or describe the constraint, for example "fewer retries than the server permits", not "three retries".
- **Do not describe the algorithm in a contract.** The documentation of a class or method states what the element does and what a caller must know. Put notes about the implementation inside the implementation, next to the code that they describe.
- **Refer to code with references that tools check.** A documentation link, such as `{@link #name}` in Javadoc, is connascence of name that refactoring tools update. A name in plain text is connascence that no tool checks.
- **Describe the code as it is, not the change that made it.** Do not write "now uses", "previously", "was changed to" or "fixed the bug where". The change is not visible after the merge. The commit message describes the change.

Specific detail is acceptable when it is local. A comment inside a method can describe the exact code of that method, because a change to that code is in the same place. A comment that explains why the code is as it is, for example a behaviour of an external system or a historical decision, is valuable. Keep it next to the code that it explains.
