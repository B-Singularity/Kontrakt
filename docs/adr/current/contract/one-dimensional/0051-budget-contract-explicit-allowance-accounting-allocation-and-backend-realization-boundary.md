# ADR-0051: Budget Contract, Explicit Allowance, Contract-Scoped Resource Limits, and Backend Realization Boundary

## Status

Accepted

## Date

2026-08-03

## Related

- `../../../../the-most-important-thing/what-contract-is.md`
- `../../../../todo/verification/kontrakt-verifier-implementation-plan.md`
- ADR-0054: Policy Contract, Explicit Operating Policies, Self-Contained Contract Worlds, and Interface Binding Boundary
- ADR-0056: Governance Contract, Policy-World Control, Whole-Machine Coordination, and Selection Boundary
- ADR-0052: Capacity Contract and Admission Boundary
- ADR-0050: State, State Transition, Explicit State Machine Manifest, and the State-Machine Axis
- ADR-0049: Flow Contract Processing — Fact, Invariant, Publication, and Output Presentation
- ADR-0048: Flow Contract Processing — Boundary Refinement and Core Entry
- ADR-0047: One-Dimensional Contract Presentations, Pipeline-Slot Selection, and Backend Realization Boundary
- ADR-0046: IDL-First Interface Contract Frontend, Generated Host Interface, and Operation Realization Boundary
- ADR-0045: Contract Pipeline Package Architecture, Explicit State-Machine Axis, and Compiler Realization Mirror
- ADR-0041: Stable Metadata Identity, BLAKE3, HID, and Protocol-Owned Interning
- ADR-0040: Deterministic Frozen Acquisition Pipeline, Explicit Readiness, and Memory-Disciplined Publication
- ADR-0032: Capacity Law, Resource Policy Resolution, Identity Hierarchy, and Zero-Residue Semantics
- `../../../../design/runtime/planner-budget-resolution-and-worker-lifecycle.md`
- `../../../../design/compiler-engine/l1-planner-session-primitive-data-structures.md`

---

## 1. Context

A request can consume substantial resources even when every step is small. For example, processing
a collection can require repeated allocations. Releasing each temporary buffer keeps occupancy low
while the total amount allocated continues to grow.

**Budget limits how much of a resource an activity may consume within a declared boundary.**
In V1 that boundary covers one Flow through an Interaction.

---

## 2. Problem

The user needs a limit that still applies when Kontrakt changes how it executes the pipeline.
An optimizer may fuse two stages or split one calculation across workers. Neither change gives
the work a new allowance.

The compiler must be able to determine which work the limit covers. At execution time the machine
must be able to tell whether the Interaction finished within that limit. A backend that can only
report an overrun after accepting a late result cannot enforce the Contract.

---

## 3. Decision

### 3.1. Foundation

The author declares a finite allowance for a machine resource. Kontrakt establishes its meaning
before producing an executable realization.

The declaration stays fixed in its applicable Contract World. Runtime observations can inform a
later revision. They cannot create or replace an allowance. An active allowance cannot increase
or be redistributed.

Compiler and verification fuel belong to Kontrakt's own resource controls. No deployment setting
supplies a missing user Budget. A heap limit or a worker count carries no Budget authority.

### 3.2. V1 Decisions

The optional `budget` slot in an Operation Manifest selects one Budget declaration. **The limit
covers the entire Interaction**, including work before Operation entry and after the implementation
returns.

| Question                                          | V1 decision                                                             |
|---------------------------------------------------|-------------------------------------------------------------------------|
| What can the author limit?                        | `Relative Elapsed Time` and `Memory Use`. Either may be declared alone. |
| When does a fresh allowance apply?                | At contract processing entry for a new Flow through that Interaction.   |
| What happens if the limit cannot be enforced?     | Compilation fails under Section 4.8.                                    |
| What happens if execution exhausts the allowance? | The Flow ends with `Budget Stop` under Section 4.9.                     |

**Binding alignment.** This decision replaces the Interface-wide Budget selection in the earlier
version of this ADR. ADR-0046 and ADR-0047 still describe that placement and require coordinated
alignment for Budget. The two placements are not alternative sources of authority. This change
does not move the Capacity binding.

---

## 4. Budget Contract

### 4.1. Meaning and Scope

A **Flow** is one actual passage through the selected Interaction. The same declaration governs
each new Flow independently, even when two calls overlap or present equal values.

The Budget covers all work attributable to that passage. A Contract may apply repeatedly under
its own law. Its applications keep their own attribution while their work counts toward the same
limit. Individual 1D Contracts and the Operation body have no separate Budget.

| Event                                                       | Effect on the allowance                                                      |
|-------------------------------------------------------------|------------------------------------------------------------------------------|
| A loop processes another element.                           | The Flow keeps its accumulated use.                                          |
| A helper delegates work or a worker resumes it.             | The same allowance continues across the handoff.                             |
| Kontrakt retries a calculation within the same application. | Prior consumption still counts.                                              |
| A fresh entry starts a distinct Interaction Flow.           | Its declared limits apply independently. The earlier allowance is unchanged. |

A call in the implementation does not by itself establish a new Interaction (ADR-0055 Section 3.1).
If a distinct Flow starts while the caller waits, the caller's elapsed time continues to accrue.
The call relationship alone gives neither Flow access to the other's allowance.

### 4.2. Canonical Material and Uniqueness

Each canonical Budget entry preserves the following meaning.

```text
Budget identity
exact Interaction subject
quantity
allowance magnitude
allowance unit
applicable Contract World
```

The subject fixes the measurement boundary. The quantity determines what is observed. Equivalent
exact units must yield the same canonical allowance after conversion.

Within one applicable Contract World, **at most one entry may govern each
`(Interaction, quantity)` pair**. Even two equal allowances for the same pair conflict.

```text
CalculateInteraction + Relative Elapsed Time = 10 ms
CalculateInteraction + Relative Elapsed Time = 15 ms
```

These entries prevent compilation. A memory limit for the same Interaction can coexist with a
single time limit. Another Interaction may declare its own time limit.

### 4.3. Subject Boundaries

Measurement starts when the machine enters contract processing for the exact Interaction. It ends
when that Interaction establishes its terminal outcome, including a stop. Every applicable axis is
covered within these boundaries.

| Boundary           | Consequence for Budget                                                                                                            |
|--------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Inbound entry      | When Input is selected, measurement begins on entry to Input processing. Work counts even if the judgment returns `Refused`.      |
| Continuation       | The interval includes Admission, whether it follows Input directly or uses a selected Canonicalization result.                    |
| Core entry         | Lowering and the required Fact and Invariant judgments count even if the Operation cannot enter.                                  |
| Operation          | The interval covers the implementation and all required work on its result, even after the host returns (ADR-0088 Section 7.3).   |
| State-Machine axis | Work required by the Flow counts across movement requests and their judgments. Holding a current State creates no separate clock. |
| Outward processing | The interval includes required Publication and Output processing through the Interaction's terminal outcome.                      |

Where Composition permits Explicit Absence of Input or Output, the corresponding role contributes
no processing. The Interaction still has its own entry and terminal boundary. No substitute
Presentation or successful judgment is synthesized.

External acquisition before entry lies outside this Budget. This includes forming the material
presented to Input (ADR-0064 Section 5.1). Delivery after the outward result has been established
remains external under ADR-0059 Section 4.10.

### 4.4. Allowance Magnitude and Units

An allowance pairs one exact non-negative magnitude with one exact unit. Zero permits no consumption
of that quantity. Explicit Absence leaves the pair unconstrained by Budget. A missing or unresolved
reference cannot establish that absence.

Kontrakt applies its deterministic exact-number rules to the source literal. A host floating-point
approximation cannot determine the limit.

| Magnitude                          | V1 interpretation                                                  |
|------------------------------------|--------------------------------------------------------------------|
| `0`, `1.5`, `1e-12`                | Finite integer, decimal and scientific notation are accepted.      |
| Negative values, `NaN` or infinity | Invalid.                                                           |
| Values computed at runtime         | Invalid. The exact magnitude must be available at definition time. |

Units are nominal Kontrakt library symbols. The symbol specifies the unit alone. Naming conventions
cannot encode the magnitude. Users cannot introduce units through inheritance or by parsing strings.

**Time units.** The V1 JVM frontend provides the following SI units.

```text
Nanoseconds
Microseconds
Milliseconds
Centiseconds
Deciseconds
Seconds
Decaseconds
Hectoseconds
Kiloseconds
Megaseconds
Gigaseconds
Teraseconds
Petaseconds
Exaseconds
Zettaseconds
Yottaseconds
Ronnaseconds
Quettaseconds
```

`Nanoseconds` is the smallest V1 authoring unit. Its availability promises neither nanosecond clock
resolution nor nanosecond stop latency. Section 6.3 applies to each declared allowance.

The following smaller SI units remain possible extensions. The V1 JVM frontend excludes them.
Support requires a backend that preserves their meaning for `Relative Elapsed Time`.

```text
Picoseconds
Femtoseconds
Attoseconds
Zeptoseconds
Yoctoseconds
Rontoseconds
Quectoseconds
```

Kontrakt also provides these fixed-duration units.

```text
Minutes
Hours
Days
Weeks
Fortnights
JulianYears
JulianCenturies
```

Calendar and business periods require a separate calendar authority. The following contextual
units may exist in the wider vocabulary but cannot express `Relative Elapsed Time`.

```text
CalendarMonths
CalendarQuarters
CalendarYears
BusinessDays
```

**Memory units.** Both families are available. Decimal and binary scales remain distinct.

| Family     | First unit  | Last unit     |
|------------|-------------|---------------|
| Decimal SI | `Bytes`     | `Quettabytes` |
| Binary IEC | `Kibibytes` | `Quebibytes`  |

### 4.5. Relative Elapsed Time

`Relative Elapsed Time` measures the duration of the single interval in Section 4.3. Time continues
to pass while the Flow waits. Scheduling delays and garbage collection count, as does backend work
within the interval. Diagnostics may explain a delay without deducting it.

If two branches run concurrently for the same 8 ms, those 8 ms contribute once to the elapsed time
of the Flow. Adding their durations would measure a different quantity. An absolute timestamp
cannot serve as an allowance.

### 4.6. Memory Use

`Memory Use` accumulates allocation charges attributable to the Flow. Releasing memory or collecting
an object never subtracts a charge already incurred.

For example, suppose processing one batch requires three separate 4 MiB allocations. Each buffer
is released before the next allocation. These buffers contribute 12 MiB to Memory Use even though
at most 4 MiB of their storage is held at once. If a valid realization reuses a single allocation,
three visits to that buffer do not by themselves establish three allocations.

This example assumes the backend can establish the charges. Section 6.3 governs coverage of the
actual implementation, including user code.

### 4.7. Independent Limits and Accounting

Every declared quantity applies independently. Remaining memory allowance cannot extend the time
limit. If the same observation shows that both limits have been exhausted, retain both
`Budget Stop` results with their own attribution.

#### 4.7.1. Scope and Lifetime

A Flow can use data that another Flow produced. To decide what to charge, distinguish three
questions about Scope.

| Scope       | Question                                   | Budget rule                                                                                                           |
|-------------|--------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Application | Which execution does the allowance govern? | The selected Interaction identifies the subject. Each actual passage has its own allowance.                           |
| Attribution | Which work counts toward that allowance?   | Include work performed on behalf of this Flow, even when a subsystem performs it elsewhere.                           |
| Access      | Who may use the material?                  | Permission to read a result gives the reader no claim on the producer's allowance. A charge confers no access rights. |

The corresponding lifetimes can end at different times.

| Lifetime    | What determines its extent                                                                                                              |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Allocation  | Storage exists from allocation until release. It can outlive the Flow that incurred the charge.                                         |
| Access      | A consumer may use the material only while its access remains valid. Retaining the storage cannot extend that permission.               |
| Application | The allowance governs the interval in Section 4.3. Keeping a result available cannot prolong that interval.                             |
| Attribution | Once incurred, a charge stays with its Flow through the final judgment. Any evidence retained afterward must preserve that attribution. |

#### 4.7.2. Shared Computation

**V1 permits joint consumption within one Interaction Flow.** Count each actual allocation once
against that Flow's Memory Use, regardless of how many parts of its graph use the allocation.
Sharing cannot erase any work the Flow incurred. Section 4.5 governs elapsed time.

Suppose two branches read a common 4 MiB buffer. One branch also allocates a 1 MiB copy.
Together these allocations contribute 5 MiB. If each branch instead allocates its own 4 MiB
buffer and one still makes the copy, the total is 9 MiB. Equal contents do not make two
allocations one.

| Relationship between Flows                                                                   | Accounting rule                                                                                                                                  |
|----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| One Flow performs work for which it is independently responsible. Another reuses the result. | Keep the original charge with the producer. Charge the consumer for any new work it incurs, including allocations needed to retrieve the result. |
| Several Flows require a common calculation with no independent owner.                        | Charge the indivisible work once to the Budget governing that cooperation. Section 8 defers this wider boundary.                                 |

If the required common boundary is absent, the backend must choose a plan that preserves
independent attribution. Arrival order cannot determine attribution. The backend must neither split an indivisible
charge
nor omit it. Section 4.8 applies if no valid plan exists.

#### 4.7.3. Derived Bounds

When an Interaction has a declared allowance, Kontrakt may derive a tighter upper bound for
planning and verification. If proven bounds for the same quantity cover all the
work and can be added, the following comparison gives the tighter bound.

```text
min(
    Interaction allowance,
    sum of the proven bounds covering the Interaction
)
```

The proof must cover every admitted path, including repeated work. Any cost between the covered
parts must also be accounted for. A sum of stage execution times that omits possible waits cannot
bound total elapsed time.

Without complete coverage the sum has no authority. The derived value cannot change the
allowance, create a new stop condition or assign part of the allowance to a stage.

### 4.8. Compilation Failure

Kontrakt must reject a Budget before producing an executable artifact if any of the following holds.

- A required part of the declaration is missing or invalid.
- The selected subject does not match the Interaction governed by the slot.
- More than one entry claims authority over the same pair under Section 4.2.
- The declared material is contradictory or proves that the allowance cannot be satisfied.
- The selected backend cannot preserve the obligation under Section 6.3.

The diagnostic must identify the affected subject and quantity. If either cannot be resolved, it
must identify the unresolved source. It must explain the conflicting or unsupported material and
the required correction. V1 has no runtime `Budget Refusal` and no fallback to an advisory limit.

### 4.9. Budget Stop

Each allowance is an **inclusive maximum**. The same comparison governs both V1 quantities.

| Established condition                                                        | Budget decision                                                   |
|------------------------------------------------------------------------------|-------------------------------------------------------------------|
| Consumption remains below the allowance.                                     | This limit permits further progress.                              |
| The terminal result is established exactly at the allowance.                 | The result satisfies this limit.                                  |
| Consumption reaches the allowance before the terminal result is established. | Establish `Budget Stop`. No further normal progress is permitted. |
| The next charge would exceed the remaining allowance.                        | Stop before permitting that charge.                               |

The comparison applies at entry when the allowance is zero. Rounding or counter overflow must
never grant extra work.

For example, suppose the Operation returns after 90 ms under a 100 ms limit. If required Output
processing is still pending at 100 ms, the Flow stops. If the Interaction instead establishes its
terminal result at exactly 100 ms, it satisfies the time limit. All other obligations still apply.

`Budget Stop` ends the current Flow without a successful Interaction result. It cannot lead to
successful Publication or later State movement. Its effect on pending work depends on what has
already been established.

| Situation at the stop                             | Required treatment                                                         |
|---------------------------------------------------|----------------------------------------------------------------------------|
| A Fact or movement was independently established. | Preserve it. Stopping the Flow does not roll it back.                      |
| A joint proposal still requires the stopped work. | Do not establish the proposal or expose any part as its successful result. |
| A judgment could not enter or finish.             | Preserve that distinction. Do not invent a refusal or a success.           |

Apply ADR-0057 Section 4.3.3 to obligations that remain independently reachable. It grants no
further use of an exhausted allowance. ADR-0091 Section 9 governs joint establishment involving
a movement.

The stop applies only to this Flow. It does not terminate the host process or affect independent
Flows. Infrastructure decides whether to retry or resubmit and retains responsibility for routing
and recovery. No such decision can revive a stopped passage.

### 4.10. Diagnostic Evidence

For each stopped Flow, Kontrakt must preserve enough evidence to answer these questions.

| Question                       | Required evidence                                                                                                                                 |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Which execution stopped?       | The exact Interaction and attribution to this Flow.                                                                                               |
| Which limits stopped it?       | Every violated Budget entry with its quantity and allowance.                                                                                      |
| What established each stop?    | Preserve the supporting observations and any bounds used to establish the stop. Distinguish a prevented charge from consumption already incurred. |
| How far did the Flow progress? | Completed Contract results and their attribution. Distinguish unfinished work from Contracts never entered.                                       |

Earlier results remain available for diagnosis. They cannot be published as a partial success.

### 4.11. Budget and Capacity

Apply individual occupancy limits through Capacity under ADR-0052. A local limit can, for example,
restrict memory held during Input processing while the Interaction Budget covers cumulative
allocation across the pipeline.

| Limit                          | Question                                     |
|--------------------------------|----------------------------------------------|
| Interaction Budget             | How much has the Flow consumed since entry?  |
| Capacity at a governed subject | How much may this subject admit or hold now? |

Each judgment stands on its own evidence. Neither violation implies the other. Preserve both
results and both diagnostics when both are established.

The size of an input value is distinct from the memory consumed while processing it. Limits on
acceptable data and on result cardinality stay with their owning Contracts. Business values such
as an account balance are likewise outside Budget. Exhaustion does not make an Input malformed
or establish an Admission refusal.

### 4.12. V1 Boundary

The V1 slot governs only the Interaction selected within its enclosing Interface. It cannot name a
subject from another Interface or group independent Flows. Implementation lifetimes cannot
supply a Budget subject.

The following controls are outside V1 Budget material.

| Area                 | Excluded controls                                                   |
|----------------------|---------------------------------------------------------------------|
| Execution lifetime   | Runs and sessions, including the lifetime of a process or executor. |
| Execution placement  | Threads, workers, call stacks and backend tasks.                    |
| Allowance management | Distribution, renewal and borrowing against another allowance.      |
| Accounting           | User-selected accounting methods or implementation work units.      |
| Enforcement          | User-selected enforcement levels and cancellation modes.            |

Section 8 separates these limits on the current authoring surface from possible future scopes.

---

## 5. V1 User Authoring API and Processing Boundary

In each applicable Contract World the slot selects one exact source symbol or has Explicit Absence.
The following IDL excerpt shows only the Budget selection for `calculate`.

```text
interface CalculateContract {
    operation calculate(command: CalculateCommand): CalculateRecorded {
        manifest {
            flow:
                budget  CalculateBudget
        }
    }
}
```

The position of the line inside `flow` carries no execution order. Each entry in `CalculateBudget`
must identify the Interaction exposed for this Operation by `CalculateContract`. The slot supplies
no missing subject and cannot redirect an entry that names a different Interaction.

### 5.1. Kotlin Budget Declaration

The selected V1 Kotlin source is one uninstantiable class. Each direct nested entry class declares one exact Budget
entry inside that selected Budget source.

```kotlin
package example.calculate.contract

import io.kontrakt.contract.budget.Mebibytes
import io.kontrakt.contract.budget.MemoryUse
import io.kontrakt.contract.budget.Milliseconds
import io.kontrakt.contract.budget.RelativeElapsedTime

class CalculateBudget private constructor() {

    class InteractionElapsed private constructor(
        subject: CalculateInteraction,
        quantity: RelativeElapsedTime,
        allowance: Milliseconds = Milliseconds(100),
    )

    class InteractionMemory private constructor(
        subject: CalculateInteraction,
        quantity: MemoryUse,
        allowance: Mebibytes = Mebibytes(4_096),
    )
}
```

`CalculateInteraction` represents the exact frontend handle of the selected Interaction. Each entry
class must also be uninstantiable. Kontrakt reads both levels without executing a constructor.

The three non-property constructor parameters carry exactly four coordinates.

| Source evidence                                        | Resolved meaning         |
|--------------------------------------------------------|--------------------------|
| Exact type of `subject`                                | The governed Interaction |
| Exact type of `quantity`                               | The resource quantity    |
| Exact type of `allowance`                              | The unit                 |
| Numeric source literal in the typed default expression | The magnitude            |

The entry class gives other Contract frontends a nominal source symbol they may reference when their
binding laws allow it. Such a reference must resolve to canonical Budget material. Renaming the entry
while preserving its resolved coordinates and references does not change its meaning.

### 5.2. Typed Allowance Literal

Only `allowance` has a default expression. It must pair the declared Kontrakt unit type with the
same unit symbol applied to one numeric source literal. Section 4.4 governs the exact value.

These are alternative constructor parameter fragments.

```kotlin
allowance: Milliseconds = Milliseconds(100)
allowance: Mebibytes = Mebibytes(256)
allowance: Seconds = Seconds(1.5)
allowance: Microseconds = Microseconds(2.5e3)
```

The frontend reads the literal directly. It does not execute the unit constructor or apply Kotlin
default-argument semantics.

| Rejected fragment                                     | Reason                                          |
|-------------------------------------------------------|-------------------------------------------------|
| `allowance: Milliseconds`                             | Missing typed default expression.               |
| `allowance: Milliseconds = Milliseconds(BASE)`        | A named value replaces the literal.             |
| `allowance: Milliseconds = Milliseconds(50 + 50)`     | Arithmetic replaces the literal.                |
| `allowance: Milliseconds = Milliseconds(readLimit())` | A call supplies the value.                      |
| `allowance: Milliseconds = Milliseconds(-1)`          | The magnitude is negative.                      |
| `allowance: Milliseconds = Seconds(1)`                | The declared and supplied unit symbols differ.  |
| `val allowance: Milliseconds = Milliseconds(100)`     | A constructor property would introduce storage. |

Neither a name such as `allowance_100` nor a type such as `Milliseconds100` establishes a magnitude.

### 5.3. Flat Declaration Law

The Manifest selects only the outer Budget class. That class contains only direct entry classes.
They form one flat set with no second membership declaration.

```text
CalculateBudget
    InteractionElapsed
    InteractionMemory
```

An entry is one row of the selected declaration. It cannot be selected as an independent Contract
or contain another entry. Its only declaration is the constructor specified in Sections 5.1–5.2.
Additional parameters and defaults on `subject` or `quantity` are invalid.

### 5.4. Prohibited Authoring Authority

Kontrakt rejects every member outside the flat declaration form and every expression outside
the typed literal in Section 5.2.

| Area       | Excluded sources of authority                                                                                            |
|------------|--------------------------------------------------------------------------------------------------------------------------|
| Storage    | Constructor properties declared with `val` or `var`, fields and property initializers.                                   |
| Metadata   | Annotations and their arguments. Class or package names cannot substitute for symbol resolution.                         |
| Structure  | Inheritance, subtype discovery and structural matching. Membership wrappers and recursive composition are invalid.       |
| Behavior   | Functions, callbacks or lambdas. Control flow and mutable state are prohibited.                                          |
| Resolution | Overload-based meaning, package scanning and reflection order.                                                           |
| Runtime    | Instances, registration and dynamic lookup. Environment reads and backend configuration cannot supply Contract material. |

### 5.5. Refinement and Erasure

```text
Operation Manifest Budget selection
    -> exact Budget source and direct entry symbols
    -> resolved entry coordinates and Interaction correspondence
    -> validation and establishment
    -> canonical Budget Contract in the applicable World
    -> backend capability proof
    -> lowered enforcement
```

Resolution must preserve all entries for judgment, including conflicting ones. Completing a
resolved Candidate does not grant Budget authority. The applicable judgments establish the
declaration and its correspondence to the selected Interaction (ADR-0063 and ADR-0071).

Kontrakt must resolve every reference to an entry symbol before it erases the following host
material from the Contract representation.

- The selected host class and direct entry class names
- Private constructors and their source parameters
- Kotlin default-argument machinery and the typed-literal call shape
- Runtime unit objects

Canonical identity and the applicable World must follow from established material. Users do not
implement Budget through reporting calls or supply an enforcement callback.

---

## 6. Contract and Implementation Boundary

### 6.1. Contract Authority

Section 4 determines the observable obligation. The backend chooses how to measure consumption
and prevent further progress. The choice of instrumentation or scheduler cannot define
the Contract boundary. Replacing a mechanism must preserve the result for the same established
observation.

### 6.2. Pipeline Control

Kontrakt may place guards wherever the lowered pipeline can enforce Section 4.9. A generated
function boundary does not determine when to start or stop measuring. Moving a callback or
changing the lifetime of an allocator cannot move the Contract boundary either.

A JVM backend may be unable to interrupt arbitrary user code at an exact instant. It must still
prevent a stopped passage from establishing later Contract-visible consequences. Discarding a
late return is insufficient if an effect that the Contract forbids can already escape.

The runtime remains responsible for required cleanup and evidence preservation. Cleanup cannot
restart the Flow. Resources still held after a stop remain subject to Capacity until released.

### 6.3. Backend Capability and Fail-Closed Compilation

For each selected entry the backend must establish that it can meet all of the following obligations.

| Proof obligation | What the backend must show                                                                                         |
|------------------|--------------------------------------------------------------------------------------------------------------------|
| Coverage         | Observation spans the full boundary, including attributable work in user code.                                     |
| Fidelity         | The selected representation and measurement precision preserve the exact comparison.                               |
| Attribution      | The Flow keeps its consumption across delegated work. Independent Flows cannot gain or lose charges through reuse. |
| Enforcement      | The backend can prevent prohibited progress and preserve each required stop.                                       |

**Partial observation.** The backend may combine observations with proven bounds. At each
required decision, the evidence must establish the same outcome for every consumption history
still consistent with it. A missing observation cannot be treated as zero.

For a 100 MiB allowance, suppose the backend can prove only that the Flow has consumed
between 94 and 96 MiB. Consider each proposed allocation separately.

| Proposed allocation | What the evidence establishes                                                                         |
|---------------------|-------------------------------------------------------------------------------------------------------|
| 3 MiB               | Even the upper bound stays below the limit. This entry permits the allocation.                        |
| 5 MiB               | The total could be below, at or above the limit. The backend needs stronger evidence before deciding. |
| 7 MiB               | Even the lower bound would exceed the limit. Prevent the allocation and establish Budget Stop.        |

An upper bound alone cannot prove exhaustion merely because it reaches the limit. If the
evidence establishes equality, Section 4.9 still requires the order of exhaustion and terminal
establishment to be resolved. A shared clock reading does not prove that two events coincided.

For example, analyzing an Operation does not by itself establish coverage of allocations in user
code. A backend that observes only generated allocations must account for the remainder by other
means. A nanosecond literal may likewise exceed the guarantees of the selected JVM clock.
Compilation must fail under Section 4.8 if the backend cannot guarantee a decision in time on
every admitted path.

### 6.4. Deterministic Realization

For the same canonical Budget, implementation inputs and established observations, lowering and
judgment must produce the same Contract-visible result. Determinism is mandatory. It is not a
user-selectable Budget coordinate.

Physical conditions can change the observed duration. A valid optimization can also remove an
allocation. Before using a transformed graph, the backend must show that the resulting
plan preserves the following obligations.

- Keep distinct Flow identities and Contract applications distinguishable even when they share a calculation.
- Account for the work the transformed plan actually performs under Section 4.7. A cache hit cannot transfer a prior
  Flow's remaining allowance or its completion authority.
- Enforce each limit at the point required by Section 4.9. A fused step must not hide exhaustion between two effects.
- Preserve the distinction between an independently established result and a pending joint proposal when a stop
  intervenes.

---

## 7. Verification

The verifier must check the complete declaration against its selected Interaction and the
capabilities of the chosen backend. The following cases distinguish errors that can otherwise
produce plausible results.

| Check                   | Required coverage                                                                                                                                        |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Selection               | One valid source and Explicit Absence. Reject an unresolved selection, a second selection and a former Interface-wide Budget binding.                    |
| Subject                 | Reject a different Interaction even in the same Interface. Also reject a cross-Interface target, an individual 1D target and an implementation lifetime. |
| Source form             | Check the complete constructor shape and every exclusion in Sections 5.1–5.4. Reject a property even when its literal is valid.                          |
| Uniqueness              | Reject duplicate pairs under different entry names, including equal values in different units. Permit time and memory together.                          |
| Units                   | Exercise every V1 family in Section 4.4. Check exact conversions and distinguish decimal from binary byte units.                                         |
| Magnitudes              | Cover zero and finite decimal and scientific literals. Reject negative or non-finite material and hidden value acquisition.                              |
| Time vocabulary         | Reject sub-nanosecond authoring on the V1 JVM frontend and contextual periods in elapsed-time entries.                                                   |
| Unsupported obligations | Reject insufficient observation or enforcement before producing an executable artifact.                                                                  |

For each quantity, verify completion below and exactly at the limit. Reaching the allowance first
must stop the Flow. Test an allocation larger than the remaining allowance. Also test a single observation
that establishes both time and memory stops.

| Execution case                                                                                | Required observation                                                                                                           |
|-----------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Input refuses after consuming resources.                                                      | Accounting started before the judgment. Admission never enters.                                                                |
| A legal Interaction omits Input or Output.                                                    | The actual boundaries still apply without a synthetic role.                                                                    |
| The implementation returns before result-side work finishes.                                  | The clock continues through the remaining required work.                                                                       |
| Repetition, suspension and resumption                                                         | Earlier charges survive. The clock includes waits and counts overlapping intervals once.                                       |
| Two calls overlap with identical inputs.                                                      | Each Flow remains subject to its own allowance.                                                                                |
| Two branches share a buffer or allocate equal buffers separately.                             | Verify both totals in Section 4.7.2. Repeat with the order of the readers reversed.                                            |
| A cached result outlives its producer's Flow.                                                 | Keep the original charge with the producer. Count any fresh allocation on a hit against the reader.                            |
| Independent Flows race to start a shared calculation.                                         | Worker scheduling cannot determine which Flow incurs the charge. Reject a plan that needs an unavailable cooperation boundary. |
| Partial evidence                                                                              | Exercise all three comparisons in Section 6.3. Include a clock reading compatible with both a timely result and a late one.    |
| Two branches propose charges that fit separately but exceed the remaining allowance together. | Prevent the combined overrun even if both branches observed the same remaining amount.                                         |
| Allocation followed by release                                                                | Consumption remains charged. Check independent Capacity results and simultaneous violations.                                   |
| Stop during joint establishment                                                               | Preserve prior independent results and every stop. Prevent the pending joint change and any later dependent entry.             |
| Late physical completion                                                                      | No later movement or successful Publication escapes. Diagnostic evidence distinguishes partial work from success.              |

Backend conformance must compare optimized and unoptimized realizations under Section 6.4.
Generated fixtures and property-based tests should exercise both the closed Contract material and
the lowered enforcement boundary.

---

## 8. Deferred Decisions

**Wider applications.** The following extensions require independent decisions. Neither is
selected by the V1 slot.

| Possible extension                              | Meaning that must first be established                                                                                                                                                                           |
|-------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| A shared allowance for cooperating Interactions | A Scope identifies eligible Interactions. A separate rule must identify the Flows that actually participate in one execution. Define when that execution begins and ends so the rule in Section 4.7.2 can apply. |
| Time-based control of continuing activity       | The owning law must define the rate or interval total and its renewal rule. Rejecting work and asking a producer to slow down have different effects.                                                            |

A wider Scope could cover a declared group or an entire Whole Machine. Membership in the same
Contract World alone establishes no shared consumption. Any future use of Governance must respect
its Policy-World selection boundary (Proposed ADR-0056). This ADR assigns no ownership of rate
control or backpressure.

**Other open decisions**

| Area        | Deferred work                                                                                                                         |
|-------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Frontend    | Java parity and the spelling of Explicit Absence. The public spelling and generation of Interaction subject handles also remain open. |
| Identity    | Canonical identity bytes and Version qualification.                                                                                   |
| Quantities  | Additional machine-resource profiles.                                                                                                 |
| Realization | The exact JVM proof for `Memory Use`. Backend APIs and enforcement across several runtimes remain open.                               |
| Reporting   | Profiling Publication shape and Diagnostic linkage.                                                                                   |
| Failure     | Mapping Budget results into the common Failure model.                                                                                 |

---

## 9. Consequences

### Positive

The author can bound a complete call without predicting how often the implementation visits each
part of the pipeline. The same declaration remains usable when Kontrakt changes the execution plan.

### Negative

A valid declaration may rule out a backend that cannot control enough of the execution. The slot
also gives the author no way to assign a separate limit to one stage.

### Neutral

A server can receive many individually compliant calls whose combined demand exceeds what it
can sustain. Controlling traffic before entry or limiting consumption across calls requires a
separately established boundary.