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

Each Operation requires an explicit Budget selection in its applicable World. The selection
covers the **entire Interaction** or declares Explicit Absence (Section 5.5).

| Question                                      | V1 decision                                                                                   |
|-----------------------------------------------|-----------------------------------------------------------------------------------------------|
| What can the author limit?                    | `Relative Elapsed Time` and `Memory Use`. Either may be declared alone.                       |
| When does a fresh allowance apply?            | On entry to a new Flow (Section 4.1).                                                         |
| What if the backend cannot enforce the limit? | Compilation fails under Section 4.8.                                                          |
| When must the Flow stop?                      | On exhaustion before completion or before a charge that would exceed the limit (Section 4.9). |

**Binding alignment.** The Operation slot supersedes the Interface-wide Budget selection in
ADR-0046 and ADR-0047. The earlier placement supplies no alternative Budget authority. The
Capacity binding stays at the Interface.

---

## 4. Budget Contract

### 4.1. Meaning and Scope

A **Flow** is one actual passage through the selected Interaction. Each new Flow receives the
full declared allowance independently, even when calls overlap or present equal values.

The Budget covers all work attributable to that passage. A Contract may apply repeatedly under
its own law. Its applications keep their own attribution while their work counts toward the same
limit. Individual 1D Contracts and the Operation body have no separate Budget.

| Event                                                  | Effect on the allowance                                                                                      |
|--------------------------------------------------------|--------------------------------------------------------------------------------------------------------------|
| A loop processes another element.                      | The Flow keeps its accumulated use.                                                                          |
| A helper delegates work or a worker resumes it.        | The same allowance continues across the handoff.                                                             |
| Kontrakt splits work or retries it within the Flow.    | Every attempt draws on the same allowance.                                                                   |
| Recovery resumes an existing Flow or starts a new one. | Only a lawful new entry starts a fresh allowance. The recovery authority determines whether the Flow is new. |

A call in the implementation does not by itself establish a new Interaction (ADR-0055 Section 3.1).
If a distinct Flow starts while the caller waits, the caller's elapsed time continues to accrue.
The call relationship alone gives neither Flow access to the other's allowance.

### 4.2. Canonical Material and Uniqueness

A Budget Definition owns one set of **Allowance Entries**. Each Entry limits one quantity
by an exact amount. The Definition must contain at least one Entry and may limit each quantity
at most once. Repeating a limit in equivalent units still violates uniqueness.

Binding determines the Interaction to which the Definition applies. Within one Contract World,
at most one Entry may govern each `(Interaction, quantity)` pair. Two separate selections for
one Interaction conflict even when they would limit different quantities.

Several Interactions may select the same Definition. Each selection retains its own attribution.

### 4.3. Subject Boundaries

The **allowance** governs normal progress from entry into contract processing until the
Interaction establishes its terminal outcome, including a stop. It covers every applicable axis. **Measurement**
continues through any remaining work attributable to the Flow, including
required cleanup. Section 5.10 distinguishes the two boundaries.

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

Complete required cleanup before establishing success whenever the resource can be released
by then. If Release is possible only after the result is established, account for its cost
under Section 5.10.

When Output applies, enforce the prerequisites for outward success before Output establishes
the result. At that point the result is already external under ADR-0059 §4.1, even if the
Interaction has other work left.

External acquisition before entry lies outside this Budget. This includes forming the material
presented to Input (ADR-0064 Section 5.1). Delivery after the outward result has been established
remains external under ADR-0059 Section 4.10.

### 4.4. Allowance Magnitude and Units

An allowance pairs one exact non-negative magnitude with one exact unit. Section 4.9 applies
even at zero. A quantity omitted from a complete Definition has no limit under that Budget.
An unresolved Entry cannot establish omission.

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

For the allowance comparison, `Relative Elapsed Time` runs continuously from entry to the
boundary being judged. The clock runs while the Flow waits, including delays due to scheduling
or garbage collection. Backend work within the interval counts. Diagnostics may explain a delay
without deducting it.

If two branches run concurrently for the same 8 ms, those 8 ms contribute once to the elapsed time
of the Flow. Adding their durations would measure a different quantity. An absolute timestamp
cannot serve as an allowance.

Under ADR-0082 §3.11, the comparison in Section 4.9 uses the measurement accepted for the
relevant boundary. Uncertainty in the physical duration changes neither the allowance nor the
accepted value. For example, a terminal measurement of 99.98 ms satisfies a 100 ms time limit
even if a guaranteed error bound of ±0.05 ms leaves open a physical duration above 100 ms.
The report must preserve that distinction.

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

Each limit applies independently. Unused memory allowance cannot extend the time limit.
Evidence of zero consumption for one quantity cannot establish zero consumption for another.
Section 4.9 governs the joint decision when a Flow has both limits.

#### 4.7.1. Scope and Lifetime

When a Flow uses data produced elsewhere, three questions determine how to account for it.

| Scope       | Question                                   | Budget rule                                                                                                           |
|-------------|--------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Application | Which execution does the allowance govern? | Follow the exact Flow and its Budget Use (Section 5.9).                                                               |
| Attribution | Which work counts toward that allowance?   | Include work performed on behalf of this Flow, even when a subsystem performs it elsewhere.                           |
| Access      | Who may use the material?                  | Permission to read a result gives the reader no claim on the producer's allowance. A charge confers no access rights. |

The corresponding lifetimes can end at different times.

| Lifetime    | What determines its extent                                                                                                |
|-------------|---------------------------------------------------------------------------------------------------------------------------|
| Allocation  | Storage exists from allocation until its actual release. It can outlive the Flow that incurred the charge.                |
| Access      | A consumer may use the material only while its access remains valid. Retaining the storage cannot extend that permission. |
| Application | Keeping a result available cannot extend permission for normal progress.                                                  |
| Attribution | Charges and later evidence retain their original Flow even after its allowance ceases to govern progress.                 |

**Release** is complete for this Application when Kontrakt has fulfilled or lawfully transferred
its responsibility for the resource. A request to release it is insufficient.

| Resource                                                             | What establishes release for this Application                                                                        |
|----------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| An object managed by the garbage collector                           | Kontrakt has dropped the strong references it no longer needs for this Flow.                                         |
| A resource that requires an explicit close, such as a confined Arena | The required close has succeeded. Dropping a reference alone cannot discharge that duty.                             |
| Reusable storage                                                     | The storage has been lawfully returned to its owner or transferred to a new one.                                     |
| Shared storage                                                       | The Application has discharged its own obligations for access and retention. Other users may still hold the storage. |

Report an amount released only to the extent supported by evidence. Release says nothing about
when a collector reclaims an object or an operating system recovers pages. Measurement need
not wait for either event.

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
independent attribution. Arrival order cannot determine which Flow incurs a charge. The
backend must neither split an indivisible charge nor omit it. Section 4.8 applies if no valid
plan exists.

#### 4.7.3. Derived Bounds

For planning and verification, Kontrakt may derive a tighter bound on the amount that can
satisfy a declared limit at the decision boundary. The comparison below applies only when
the proven bounds cover the same quantity over that interval and can be added.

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
allowance or create a new stop condition. It assigns no part of the allowance to a stage.

**A physical upper bound requires a separate proof.** The allowance alone cannot bound how
late a stop is detected or when work actually ceases. A bound on total consumption must also
cover any remaining costs through required cleanup (Section 5.10).

#### 4.7.4. Concurrent Observation

The Budget Definition and Budget Use stay fixed while consumption changes within an
Application (Section 5.9). Two parts of the Flow interfere when one can change what the
other may observe or establish. This applies even when the second only reads.

**All authoritative observations of one Application must agree with a single lawful execution.**
Each observation must describe its own boundary and cover the work its claim depends on.
Together they must respect the dependencies and established order of that execution. Unrelated
observations need no common instant.

Suppose a Flow makes just two indivisible allocations, one of 4 MiB and one of 6 MiB.

| Order       | Exact cumulative Memory Use after the first allocation | After both |
|-------------|-------------------------------------------------------:|-----------:|
| 4 MiB first |                                                  4 MiB |     10 MiB |
| 6 MiB first |                                                  6 MiB |     10 MiB |

Either intermediate total is possible. No execution admits both as exact Flow totals, even
if different readers report them. Both amounts can be valid as observations of separate branches.

Access to the underlying material must remain lawful throughout the read (Section 4.7.1).
A later check cannot repair an invalid access. Reusing storage cannot make a delayed observation
belong to a newer Application. Within one Application, a superseded attempt may still supply
evidence of its own charges. Its late completion cannot establish the replacement's result.

A claim that no charge or stop occurred requires coverage of every source that could establish
it within the claimed scope. Silence from a branch proves neither claim. Section 5.11 governs
whether outstanding work can still affect the result.

#### 4.7.5. Validity of Prior Observations

A claim must hold when the effect it authorizes takes place. An earlier observation suffices
if its determining conditions remain valid or if the claim survives every permitted intervening
change. Otherwise, establish the claim again at the effect boundary.

For example, a Flow with a 100 MiB allowance has incurred exactly 70 MiB. As long as the
Application stays the same, the cumulative charge cannot decrease.

| Earlier claim                 | What remains valid                                                                                |
|-------------------------------|---------------------------------------------------------------------------------------------------|
| The Flow has consumed 70 MiB. | At least 70 MiB has been consumed. The current total may be higher.                               |
| There are 30 MiB left.        | The remaining allowance cannot exceed 30 MiB. Permission to spend it requires a current judgment. |
| No stop has occurred.         | The claim covers only the observed period.                                                        |
| A stop has been established.  | The stop retains its effect and attribution.                                                      |

An estimate can move in either direction as evidence improves. Only a supported bound can
justify a continuing claim about actual consumption. Time can advance even when no accounting
data changes. A reading of 97 ms before a wait cannot by itself authorize a result after the wait.

**Later events cannot supply missing authority for an earlier effect.** Preserve the attribution
and required order of charges as they become established. Later evidence may refine a historical
estimate without rewriting the original observation or any judgment already established.

#### 4.7.6. Concurrent Consumption

| Question                | Consequence for accounting                                                                           |
|-------------------------|------------------------------------------------------------------------------------------------------|
| What has been proposed? | A possible charge contributes nothing to consumption.                                                |
| What may proceed?       | Permission covers only the work justified at that boundary. Unused permission contributes no charge. |
| What has occurred?      | Count each actual charge once, even if its result is discarded.                                      |
| What has been observed? | A delayed report does not postpone a charge. Repeating the report cannot create another charge.      |

Before authorizing normal progress, account for charges already incurred but still unreported.
Include the effect of other work that can proceed under the same allowance. Permissions that
are safe in isolation must also be safe together. A change of plan cannot increase the amount
the Flow may spend, even when it splits work or changes who performs it. Setting an amount aside
establishes neither consumption nor exhaustion.

Attribution follows the work across execution layers. Include allocations made on the Flow's
behalf to coordinate shared work or track access to it. An exceptional exit cannot restore
the balance at the start of a call. If a failed attempt allocated 8 MiB and its replacement
allocates another 8 MiB, the Flow incurs 16 MiB even if only one result is delivered.

#### 4.7.7. Ordering and Charge Boundaries

Where order affects a required observation, the governing Contracts must supply the necessary
order. The canonical machine plan preserves it under ADR-0057 §4.3.3. A partial order suffices.
If a required order is missing, the use is inadmissible. Arrival order and arbitrary fixed
priorities cannot supply it. Section 4.8 applies if the backend cannot preserve the required
order. In either case, there is no basis for inferring exhaustion.

Consider two separate charges against a 100 MiB allowance with 90 MiB already consumed.
Each row assumes the indicated order is established.

| Required order                            | Memory Use at Stop | Charge prevented under Section 4.9 |
|-------------------------------------------|-------------------:|-----------------------------------:|
| A requests 6 MiB before B requests 5 MiB. |             96 MiB |                          B's 5 MiB |
| B requests 5 MiB before A requests 6 MiB. |             95 MiB |                          A's 6 MiB |

Both executions end in `Stopped`. Combining the requests for reporting cannot justify stopping
at 90 MiB with an 11 MiB prevented charge. Nor may accounting split a single indivisible charge
to admit part of it. Section 6.4 covers transformations that change the allocations themselves.

Work may be reordered when each required observation keeps its meaning and attribution.
Check permission at each affected boundary, including any intervening effects that could
become established before a stop. Agreement on the final total alone is insufficient.

### 4.8. Compilation Failure

Compilation must fail before producing an executable artifact if any of the following holds.

- A required part of the declaration is missing or invalid.
- Selection does not resolve lawfully for the exact Interaction in the applicable World.
- More than one entry claims authority over the same pair under Section 4.2.
- The declaration contradicts itself or proves that the allowance is incompatible with a
  mandatory Contract obligation.
- The selected backend cannot preserve the obligation under Section 6.3.

A particular input may require more than the allowance to finish successfully. A lawful
stop on that path satisfies the enforcement obligation. The compiler need not predict the
cost of every input or prove that every Flow succeeds.

The diagnostic must identify the affected subject and quantity. If either cannot be resolved, it
must identify the unresolved source. It must explain the conflicting or unsupported material and
the required correction. V1 has no runtime `Budget Refusal` and no fallback to an advisory limit.

### 4.9. Budget Stop

Each allowance is an **inclusive maximum**. The same comparison governs both V1 quantities.
For time, apply Section 4.5 at the actual establishment boundary. An effect may proceed only
when every declared limit permits it at that boundary. An invalid or unavailable required reading
establishes neither compliance nor a violation. Without sufficient evidence the machine cannot
authorize dependent progress or infer a `Budget Stop` (Section 6.3).

| Established condition                                                                          | Budget decision                                                              |
|------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------|
| Consumption remains below the allowance.                                                       | This limit permits further progress subject to the check on the next charge. |
| The terminal result is established exactly at the allowance.                                   | The result satisfies this limit.                                             |
| Consumption reaches the allowance before terminal establishment.                               | Establish `Budget Stop` immediately.                                         |
| The next charge would exceed the remaining allowance.                                          | Establish the stop before permitting that charge.                            |
| An accepted reading already exceeds the allowance and no terminal result has been established. | Stop at that observation. Preserve the measured excess.                      |

**Zero is already exhausted at entry.** Unless the terminal result is established at that
same boundary, stop before any normal work, even work that would consume none of the limited
quantity. Rounding or counter overflow must never grant extra work.

For example, suppose the Operation returns after 90 ms under a 100 ms limit. If required Output
processing is still pending at 100 ms, the Flow stops. If the Interaction instead establishes its
terminal result at exactly 100 ms, it satisfies the time limit. All other obligations still apply.

**Concurrent stops.** Preserve every stop independently established at the same boundary.
A time stop that prevents entry to an allocation request leaves no basis for a memory stop
from that request. A delay in physically stopping after a memory stop cannot by itself
establish a time stop.

**Effect of a stop.** Establishing `Budget Stop` withdraws permission for normal progress
from every branch of the Application in the same logical step, even before notice arrives.
The Flow ends without a successful Interaction result. Stopped work cannot establish a later
State movement or a successful Publication. Section 4.10 governs what can still be judged.

| Situation at the stop                                  | Required treatment                                                                                                     |
|--------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------|
| A Fact or movement was independently established.      | Preserve it. Stopping the Flow does not roll it back.                                                                  |
| A joint proposal still requires the stopped work.      | Do not establish the proposal or expose a partial success (ADR-0069 §16 and ADR-0091 §9).                              |
| The Operation never entered.                           | No Operation Occurrence exists.                                                                                        |
| The Operation entered.                                 | Preserve any established completion. A stop alone cannot establish `Unsuccessful` for unfinished work (ADR-0088 §9.6). |
| Publication succeeded but Output is pending.           | Keep the Published information. Do not establish a successful outward result from the stopped work.                    |
| Output already established an outward result lawfully. | Keep the result external under Section 4.3.                                                                            |
| A judgment could not enter or finish.                  | Distinguish non-entry from interruption. Neither establishes a refusal or a success.                                   |

**Shared work.** One branch may give up a result while another still needs it. If the first
branch fails, the remaining branch may continue only as its dependencies permit. Neither event
alone establishes a `Budget Stop`. Sharing the work cannot transfer a stop or shift the original
charges to another Application.

The stop applies only to this Flow. It does not terminate the host process or affect independent
Flows. Infrastructure decides whether to retry or resubmit and remains responsible for routing
and recovery. No such decision can revive a stopped Flow.

### 4.10. Diagnostic Evidence

**Each source reports its own Failures as soon as it establishes them.** At a Budget Stop,
Kontrakt must collect and report every Failure that can be established at that boundary.
Apply ADR-0057 §4.3.3 to the work still permitted under Section 4.9, regardless of the
order in which reports arrive.

| Evidence available                                         | Required treatment                                                                                                |
|------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| A Failure already established                              | Preserve its source and original attribution, even if its report arrives late.                                    |
| Sufficient grounds for an independent judgment at the stop | The responsible authority completes that judgment using the available grounds. Keep every Failure it establishes. |
| Another check would require further normal work            | Do not run it to discover more Failures. Preserve how far the work progressed.                                    |
| A Failure during interruption or required cleanup          | Report it separately. It cannot replace an earlier cause or become a reason for the original stop.                |

Identify the stopped Application through its exact Interaction and Flow (Section 5.9).
Record where it stopped and preserve the evidence for each deciding Entry.

| Question                       | Required evidence                                                                                               |
|--------------------------------|-----------------------------------------------------------------------------------------------------------------|
| Which limit applied?           | The quantity and its declared allowance.                                                                        |
| Why did it stop the Flow?      | The deciding observations with any bounds used. Identify a prevented charge separately from actual consumption. |
| How far did the Flow progress? | The results already established and their attribution, with the distinctions in Section 4.9.                    |

A cancellation signal alone establishes neither exhaustion nor its cause. If the underlying
cause of a delay or allocation is unknown, report that limitation. Preserve the original
evidence even if notification or delivery fails. Diagnostic access grants no authority to
publish earlier results as a partial success.

### 4.11. Budget and Capacity

Judge the same memory request independently under each applicable limit. Neither violation
implies the other. Preserve both results and their diagnostics when both are established.

| Limit                   | What it covers                                                                               |
|-------------------------|----------------------------------------------------------------------------------------------|
| Interaction Budget      | Cumulative allocations attributable to the Flow, including those in user code (Section 6.3). |
| Capacity under ADR-0052 | Current occupancy controlled by Kontrakt for the governed subject, such as Input processing. |

A Capacity rejection prevents the requested growth and any progress that depends on it.
Reaching an allowed occupancy exactly does not by itself violate Capacity.

Suppose the Flow has used 90 MiB of a 100 MiB allowance. Consider each request separately.
Both judgments can examine the same request, and Capacity rejects it in each case.

| Requested allocation | Budget decision                                                                    | Memory Use after rejection |
|----------------------|------------------------------------------------------------------------------------|---------------------------:|
| 9 MiB                | The charge would fit.                                                              |                     90 MiB |
| 10 MiB               | The charge would fit exactly. It never occurs, so it cannot exhaust the allowance. |                     90 MiB |
| 11 MiB               | The proposed charge requires a Budget Stop as well.                                |                     90 MiB |

The example assumes no other allocations. Any cost actually incurred while evaluating or
rejecting a request still counts.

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

Java and Kotlin authors use the same declarative Budget DSL. The IDL selects the declaration
by its exact source symbol. Write `budget none` to select Explicit Absence.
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

The slot identifies the Interaction exposed for `calculate`. Its position inside `flow` carries
no execution order. Authors need no separate Interaction handle.

### 5.1. Budget Declaration

```text
budget CalculateBudget {
    version Stable

    time = 100 ms
    memory = 256 MiB
}
```

Declare exactly one Version for the whole Budget under ADR-0053. Write only the quantities to
limit. The quantity keyword identifies its Entry, so an author can refer to `CalculateBudget.time`
where another Contract permits an Entry reference. Entries have no independent names or Versions.

| Keyword  | Budget quantity       | Allowance                                        |
|----------|-----------------------|--------------------------------------------------|
| `time`   | Relative Elapsed Time | A fixed Duration under ADR-0082                  |
| `memory` | Memory Use            | A cumulative allocation amount under Section 4.6 |

A declaration can limit just one quantity.

```text
budget FastBudget {
    version Stable

    time = 1.5 ms
}
```

`FastBudget` leaves memory unconstrained. Adding `memory = 0 B` would exhaust the memory
allowance at entry (Section 4.9). The spelling `none` belongs to the IDL slot only.

### 5.2. Allowance Literals

Write an exact numeric literal followed by an explicit unit. Unit symbols are case-sensitive.
Use the common Kontrakt unit meanings within the vocabulary of Section 4.4. For example, `ms`
denotes Milliseconds and `MiB` denotes Mebibytes. No default unit or magnitude applies.

| Entry                | Interpretation                                                                          |
|----------------------|-----------------------------------------------------------------------------------------|
| `time = 2.5e3 ms`    | Exactly 2.5 seconds.                                                                    |
| `memory = 4_096 MiB` | Exactly 4 GiB. Underscores between digits group them for readability.                   |
| `time = 0.1 ns`      | An exact fraction of an admitted unit. The backend still owes the proof in Section 6.3. |
| `time = 100`         | Invalid. The unit is missing.                                                           |
| `memory = 5 ms`      | Invalid. The resolved unit measures time.                                               |
| `time = BASE + 1 ms` | Invalid. The magnitude must be a literal.                                               |

### 5.3. Flat Declaration Law

Braces delimit a Budget. Each Entry uses `=` to declare the maximum. Neither commas nor
semicolons are required. Declaration order carries no Budget meaning. Section 4.2 governs
cardinality. An Entry cannot contain another Entry or occupy the Budget slot on its own.

### 5.4. Authoring Boundary

Only the Version declaration and literal Entries belong in the body. A host class cannot
supply Budget material through its structure or metadata. Executable expressions and runtime
configuration cannot supply a limit. Authors provide no accounting calls or enforcement callbacks.

### 5.5. IDL Selection and World Correspondence

Without a named Policy, the Operation Manifest supplies the selection for the static World.
With named Policies, resolve that Operation's selection independently in each Policy World
under ADR-0054. A World may select a different Budget for the same Interaction. No World can
inherit a missing selection or combine two sources of authority.

| Authored selection                                         | Required treatment                                                           |
|------------------------------------------------------------|------------------------------------------------------------------------------|
| `budget CalculateBudget`                                   | Resolve exactly one target for the Interaction identified by the IDL.        |
| `budget none`                                              | Record Explicit Absence. No Budget Binding or Application follows.           |
| Missing line or unresolved name                            | The required selection is incomplete.                                        |
| Repeated selection, including a selection alongside `none` | Reject the conflict even if repeated references denote the same declaration. |

Preserve the IDL's exact overload correspondence under ADR-0088. Adding an overload cannot
redirect an existing selection. Neither a method name alone nor a generated JVM signature
supplies the Interaction identity.

### 5.6. Resolved Budget HIR

**Allowance Entries** determine the local Definition meaning. Resolve each quantity and its
exact allowance before exposing the Candidate. The example below shows the full Candidate
for Section 5.1. Reference labels in this section are local to the examples.

```text
Resolved Budget Definition Candidate
    BudgetDefinitionCandidateRef    B1
    Authority                       CalculateBudget
    Version Candidate               CalculateBudget / Stable

    Entries
        Relative Elapsed Time
            100 Milliseconds
        Memory Use
            256 Mebibytes
```

The DSL spellings remain available as provenance. They add no second quantity coordinate.
Preserve every resolved declaration until judgment. For example, `time = 100 ms` and
`time = 0.1 s` in one body yield two occurrences of the same allowance. A keyed lookup that
keeps only one would conceal the conflict.

A fully read body containing only its Version has zero Entries. Incomplete acquisition cannot
establish that fact. An unknown unit leaves the affected Candidate unresolved. Recovery material
cannot fill the gap or invalidate independent complete Candidates.

The selecting IDL subject owns the following relation under ADR-0071 §4.13. The Interaction
label abbreviates the exact resolved subject.

```text
IDL Binding Candidate
    Selecting Interaction           CalculateContract.calculate
    Role                            budget
    Target                          BudgetDefinitionCandidateRef B1
```

Each selection retains its own Binding Candidate. The target can be shared when its full
Definition meaning and qualification agree. The target carries no selecting Interaction or
applicable World. No additional Budget Binding Candidate type is required.

Selection grants a role. Resolution supplies candidate meaning. Section 5.8 identifies the
judgments needed to establish the Definition and its use. The backend must qualify that use
before lowering enforcement. No host declaration or runtime unit object supplies Contract identity.

### 5.7. Resolved HIR Candidate Protocol

| Projection                  | Complete observation                                                              |
|-----------------------------|-----------------------------------------------------------------------------------|
| Budget Definition Candidate | The exact Candidate Reference and its qualification with every resolved Entry.    |
| Budget Quantity Selection   | The complete set of resolved quantities with the number of declarations for each. |
| Budget Allowance Candidate  | Every allowance for one specified quantity, including equal repetitions.          |

The latter two observations refer to the exact current Candidate. Equality compares the full
declared scope of the observation. Order is immaterial, but multiplicity must agree. An empty
match requires complete coverage of the requested quantity.

Use the common IDL Binding Candidate Projection for the exact selection relation. The IDL
subject's Budget Role Selection exposes the selected Binding Candidate Reference or Explicit
Absence. Missing or conflicting selections cannot masquerade as a completed single choice.

Only coherent observations of sealed HIR may enter Establishment. ADR-0071 governs visibility
and evolution. An unsupported extension that could change an Entry cannot be ignored to
present a smaller, apparently complete declaration.

### 5.8. Definition Establishment and Identity

Budget judges one complete Candidate under its Owning Authority and the Version Binding
corresponding to the resolved Version coordinate. Section 5.7 must supply all required meaning
without reopening source. V1 requires no separate Definition-time Required Basis or
Applicability judgment. No arbitration is needed.

| Judgment                | Responsibility                                                                                                                              |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------|
| Budget Definition       | Check the complete Entry set under Sections 4.2 and 4.4. Establish the entire Definition or refuse it with the implicated declarations.     |
| Binding and Composition | Qualify the exact use under Section 5.5. A lawful Definition alone authorizes no Interaction to use it.                                     |
| Backend capability      | Prove that the selected use can be enforced under Section 6.3. Failure prevents artifact production without making the Definition unlawful. |

An unresolved prerequisite prevents the dependent judgment from entering. Preserve its source
failure and any independently established results. If trust is lost during judgment, preserve
the uncertainty. Neither case creates a Budget Definition Refusal.

```text
Established Budget Definition
    Definition Reference            D1
    Owning Authority                CalculateBudget
    Version Binding                 CalculateBudget / Stable

    Entries
        Relative Elapsed Time       100 Milliseconds
        Memory Use                  256 Mebibytes
```

One Budget Authority owns one Definition per Version. The exact Version Binding under that
Authority suffices to identify it. No additional local coordinate is needed. Establishment
creates the authoritative reference independently of the HIR Candidate Reference.

The Canonical Contract World exposes the entire established Definition. An Entry is addressed
by its Definition Reference and quantity. Resolve source references before erasing their
spelling. A missing quantity has no Entry Reference.

| Change within one Authority                        | Effect on Definition meaning                               |
|----------------------------------------------------|------------------------------------------------------------|
| Reorder Entries or replace `1 GiB` with `1024 MiB` | No change. Exact conversion preserves the allowance.       |
| Replace `1 MB` with `1 MiB`                        | The amount changes. A different Version is required.       |
| Add or remove a quantity, or change a limit        | The Definition changes and requires a different Version.   |
| Change the selecting Interaction or World          | Requalify the use. The Definition itself is unchanged.     |
| Change the measurement implementation              | Requalify the backend. The Definition itself is unchanged. |

Even equal Entry sets cannot merge distinct Authorities or Versions. ADR-0053 governs history.

### 5.9. Budget Use and Application

**Budget Use** identifies the established relation available before execution. **Budget
Application** identifies one actual Flow governed by that use. Existing IDL and Composition
relations supply the correspondence. These observations require no separate runtime objects.

```text
Budget Use
    Use                             U1
    Interaction                     CalculateContract.calculate
    Applicable World                Normal
    Budget Definition               D1

Budget Application
    Application                     A1
    Actual Flow                     F1
    Budget Use                      U1
```

Each Application retains its exact use throughout the Flow. A later Policy World selection
can govern a new Flow. It cannot change an active allowance or rewrite historical attribution.
A second Flow under U1 has a distinct Application even when all measured amounts agree.

### 5.10. Consumption Measurement

For each declared quantity, measure actual consumption as accurately and precisely as the
qualified realization permits. Preserve useful measurements even when a coarser bound suffices
for enforcement. Account for interference and delay introduced by observation itself.

**Measurement scope.** For both ordinary completion and a stop, distinguish the following
amounts for the same Application.

| Scope                | Work covered                                                                                                                                          |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| Through the decision | From entry through the terminal boundary in Section 4.3. Include required evidence capture and cleanup performed within this interval.                |
| After the decision   | Additional consumption by work still running and by required handling of the outcome. Include the cost of preserving evidence and completing cleanup. |
| Total                | From entry until attributable work has ceased and Kontrakt has completed its duties, including Release under Section 4.7.1.                           |

Apply Section 4.9 at the decision boundary. Later consumption cannot change that judgment.
Assign delayed reports under Section 4.7.6. Never cap a measurement at the allowance.

For example, a Flow has limits of 100 ms and 256 MiB. The first accepted observation requiring
a time stop occurs at 102 ms. The table shows cumulative readings from entry. Assume exact
allocation amounts. Each accepted time reading has a guaranteed error bound of ±0.03 ms.

| Boundary                    | Relative Elapsed Time | Memory Use |
|-----------------------------|----------------------:|-----------:|
| Budget Stop                 |                102 ms |    224 MiB |
| The interrupted work ceases |                108 ms |    228 MiB |
| Required cleanup finishes   |                110 ms |    230 MiB |

The accepted readings exceed the allowance by 2 ms at the stop and 10 ms overall. The
additional duration is 8 ms. Without a tighter guarantee on the difference, the two endpoint
bounds give a conservative error bound of ±0.06 ms. The additional allocation was 6 MiB.

**Measurement quality.** Each observation must answer the following questions.

| Question                        | What the measurement must convey                                                               |
|---------------------------------|------------------------------------------------------------------------------------------------|
| What was measured?              | Identify the Application and quantity. Give the scope and the boundaries actually observed.    |
| How much was consumed?          | Give the supported amount or range with its unit. Distinguish an exact value from an estimate. |
| What did the observation cover? | Identify any excluded work. A partial observation cannot be reported as the Flow total.        |
| How uncertain is the result?    | State the supported uncertainty and its basis. Mark unknown contributions honestly.            |
| When is it valid?               | Preserve the conditions under which the evidence supports the claim.                           |

An estimate may accompany a guaranteed bound. Label each according to what it establishes.
A statistical interval cannot stand in for a guarantee. Instrument resolution alone supplies
no error bound. Apply ADR-0082 §§3.1.7–3.1.8 to time and retain the evidence distinctions of
Proposed ADR-0060 §4.8 where relevant.

**Combining observations.** Establish which work each observation covers before combining
amounts. Preserve dependencies between measurements when deriving an uncertainty bound.
Apply Section 4.7.2 to allocations. If cleanup overlaps with work that is still running,
measure elapsed time over the full interval under Section 4.5.

Suppose two branch totals of 60 MiB and 50 MiB cover all allocations in a Flow. Both include
the shared work. If exactly 20 MiB is common to both, the Flow total is 90 MiB. If the only
guarantee is that the overlap lies between 14 and 16 MiB, the supported total is 94–96 MiB.
Section 6.3 shows which decisions this range supports.

**Partial coverage.** An estimate of 128 MiB covering only JVM heap allocations with unknown
error can inform a report. It cannot prove the complete Flow charge. Never substitute zero for
a missing observation or report the cost of work removed by optimization.

If cleanup fails, report the failure. If completion is unconfirmed, record what remains
unknown. In either case, report how far measurement reached without waiting indefinitely
for confirmation.

Keep measurement quality and coverage observable with the amount. This requires neither an
allocation log nor permanent storage. Diagnostic Retention and Profiling Publication govern
what is kept or disclosed.

### 5.11. Budget Occurrence

Each Application identifies exactly one Budget Occurrence from entry. Budget may establish
its immutable Occurrence Material at most once. Observations create no additional Occurrences.

| Result      | Condition                                                                                                                      |
|-------------|--------------------------------------------------------------------------------------------------------------------------------|
| `Satisfied` | The Flow ended in compliance with every declared limit. An Input refusal or another Contract's failure can still end the Flow. |
| `Stopped`   | At least one `Budget Stop` ended the Flow. Section 4.9 governs concurrent stops.                                               |

**Final accounting.** Establish the Occurrence only when all of the following hold.

- For each Entry, the supported amount or range covers consumption through the terminal
  boundary, including charges whose reports are still outstanding.
- No remaining work can change the consumption attributed to that interval or its judgment.
- Every independently required Budget judgment at that boundary is complete. Its measurements
  retain the qualifications in Section 5.10.

Final accounting cannot delay a stop. Once these conditions hold, establish the result
without waiting for unrelated activity or confirmation of subsequent cleanup. Link later
measurements to the same Application without changing the established Occurrence. If later
evidence contradicts the result, expose the inconsistency.

A live counter cannot establish a final result. A crash that leaves the outcome indeterminate
establishes neither result. Any stop already established remains attributable even if the
complete Occurrence cannot be established.

The examples show consumption through the decision for D1 from Section 5.8. A2 identifies a
second Application under U1. The Application references carry the determining context. Both
examples assume complete coverage of that interval and a qualified measurement basis whose
validity conditions remain available under Section 5.10.

```text
Established Budget Occurrence
    Occurrence Reference            BO1
    Applied Definition              D1
    Application                     A1
    Result                          Satisfied

    Consumption
        Relative Elapsed Time       82.35 ms
            Guaranteed Error Bound  ±0.03 ms
        Memory Use                  64 MiB
            Measurement             Exact
```

```text
Established Budget Occurrence
    Occurrence Reference            BO2
    Applied Definition              D1
    Application                     A2
    Result                          Stopped

    Consumption
        Relative Elapsed Time       74.21 ms
            Guaranteed Error Bound  ±0.03 ms
        Memory Use                  240 MiB
            Measurement             Exact

    Budget Stop
        Quantity                    Memory Use
        Prevented Charge            32 MiB
```

At the stop, BO2 had consumed 240 MiB. The prevented allocation would have exceeded 256 MiB.
Reporting 272 MiB at that boundary would overstate consumption. Occurrence Material stays
outside the Definition World under ADR-0063 §10.5.

### 5.12. Established Semantic Protocol

The following observations use ADR-0063 §11. A consumer may request a narrow observation
without materializing the complete Definition or Occurrence. Each row specifies what must
remain observable, independently of storage layout.

| Definition Projection     | Complete observation                                                                                                                     |
|---------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| Budget Definition         | The exact Definition Reference with the full meaning and qualification in Section 5.8.                                                   |
| Budget Quantity Selection | The complete set of quantities limited by that Definition.                                                                               |
| Budget Entry              | The exact Definition Reference and selected quantity with its allowance. A negative answer requires complete coverage for that quantity. |
| Budget Allowance Value    | The quantity and exact allowance alone, where an Entry exists.                                                                           |

Budget Use exposes the established direct relation in Section 5.9. Budget Application exposes
the corresponding actual use, including its Flow. Equality preserves every exposed relation.
A consumer can observe the Application before any final result exists.

| Occurrence Projection | Complete observation                                                                                                                            |
|-----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------|
| Budget Occurrence     | The exact Occurrence Reference with its applied Definition, determining Application and complete established outcome under Section 5.11.        |
| Budget Result         | The final result for the exact Occurrence. No result is inferred from the absence of a stop.                                                    |
| Budget Consumption    | The measurement for one quantity of the exact Occurrence over a specified scope in Section 5.10. Preserve its coverage and measurement quality. |
| Budget Stop           | The stop established for the specified Application and quantity. Expose its deciding boundary and the evidence in Section 4.10 for that Entry.  |

A stop is observable through its Application before a complete Occurrence result is available.
For later measurements, Budget Consumption follows the link to the Application in Section 5.11.
The stop reading alone cannot answer a request for total consumption.

A shared evidence record may support multiple observations. When combining Projections, apply
Section 4.7.4. In particular, a measurement from one Flow cannot qualify another Flow's outcome.

V1 exposes no live remaining-allowance API to user code. Internal enforcement may access current
accounting state. Consumers derive utilization and aggregate statistics from authorized evidence.
Those calculations and recommendations belong to the consumers.

---

## 6. Contract and Implementation Boundary

### 6.1. Contract Authority

Section 4 determines the observable obligation. The backend chooses how to measure consumption
and prevent further progress. The choice of instrumentation or scheduler cannot define
the Contract boundary. Replacing a mechanism must preserve the result for the same established
observation.

### 6.2. Pipeline Control

Kontrakt may place guards wherever the lowered pipeline can enforce Section 4.9. The result
path must check the relevant boundary directly. A timeout notification can arrive too late
to prevent an unlawful result. A later reading cannot invalidate a result lawfully established.

A generated function boundary cannot move the measurement boundaries in Section 4.3.
The same applies to callback placement and allocator lifetime.

A JVM backend may be unable to interrupt arbitrary user code at an exact instant. It must still
prevent a stopped passage from establishing later Contract-visible consequences. Discarding a
late return is insufficient if an effect that the Contract forbids can already escape.

Interruption must keep unfinished material from becoming an established result. Physical
cessation and Release can occur at different times (ADR-0082 §3.12.3). Section 5.10 governs
the cost of both.

The backend must be able to establish a stop and preserve required evidence even when no
allowance remains. It must also provide for mandatory cleanup. These duties cannot reduce
the declared allowance in advance or depend on a fresh grant from the stopped Flow.

Only the work needed to discharge those duties may continue on that basis. The backend
cannot hide normal work in cleanup or assume unlimited resources. Capacity continues to
apply while the governed occupancy persists. Optional profiling cannot displace required
evidence capture or extend the Flow.

### 6.3. Backend Capability and Fail-Closed Compilation

For each selected entry the backend must establish that it can meet all of the following obligations.

| Proof obligation | What the backend must show                                                                                                                                                                    |
|------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Coverage         | Cover attributable work in user code and supporting services on every path, including exceptional exits and fallback. Preserve the scope and limits of later measurements under Section 5.10. |
| Fidelity         | The selected representation and measurement precision preserve the exact comparison.                                                                                                          |
| Attribution      | The Flow keeps its consumption across delegated work. Independent Flows cannot gain or lose charges through reuse.                                                                            |
| Enforcement      | The backend can prevent prohibited progress and preserve each required stop.                                                                                                                  |
| Progress         | Each required decision can be made in time under permitted interference. Repeated checks cannot defer enforcement or conceal their own cost.                                                  |

**Evidence for a decision.** The backend may combine observations with proven bounds. At least
one lawful execution must fit the evidence. For each decision, all such executions must agree
on the required action and its effect at the boundary in question. Permission to incur a charge
and permission to proceed afterward are separate decisions. For the time comparison, use
the accepted measurement under Section 4.5.

| Evidence                                                              | Permitted use                                                                          |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| The evidence admits different amounts but supports the same decision. | Make that decision within its proven scope. Keep the uncertainty in the report.        |
| Compatible executions require different decisions.                    | Obtain stronger evidence before making the disputed decision.                          |
| No execution fits the combined evidence.                              | Reject that combination. Retain independently valid evidence for unaffected judgments. |
| A required observation is missing or has lost validity.               | Establish an adequate basis before relying on the claim. Never substitute zero.        |

For example, guaranteed ranges of 80–85 MiB and 90–95 MiB for the same total at the same
boundary contradict each other. Neither averaging them nor choosing the larger range can
establish a stop.

**Partial observation.** Apply the 94–96 MiB range from Section 5.10 to a 100 MiB allowance.
Consider each allocation separately. Assume no other charge can intervene and the Flow still
has work to do after this allocation.

| Proposed allocation | What the evidence establishes                                                                                                           |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| 3 MiB               | Even the upper bound stays below the limit. This entry permits the allocation.                                                          |
| 4 MiB               | The allocation fits. Before any further progress, distinguish a total below the limit from exactly 100 MiB, which requires a stop here. |
| 5 MiB               | The total could be below, at or above the limit. The backend needs stronger evidence before permitting the allocation or stopping it.   |
| 7 MiB               | Even the lower bound would exceed the limit. Prevent the allocation and establish Budget Stop.                                          |

Even a certain final result can leave the next decision open. Suppose instead that the Flow
has consumed either 97 MiB or 98 MiB and requests 3 MiB. At 97 MiB it incurs the charge and
stops at 100 MiB. At 98 MiB it must prevent the charge. Knowing the result will be `Stopped`
does not establish which action to take.

An upper bound alone cannot prove exhaustion merely because it reaches the limit. If the
evidence establishes equality, Section 4.9 still requires the order of exhaustion and terminal
establishment to be resolved. A shared clock reading does not prove that two events coincided.

Analyzing an Operation alone does not establish coverage of allocations in user code.
A backend that observes only generated allocations must account for the remainder by other
means. A nanosecond literal may likewise exceed the guarantees of the selected JVM clock.
Section 4.8 applies if the backend cannot guarantee a timely decision on every admitted path.

### 6.4. Deterministic Realization

For a given canonical Budget and implementation inputs, the same established observations
must lead to the same Contract-visible result across lowering and judgment. Determinism is
mandatory. It is not a user-selectable Budget coordinate.

Physical conditions can change the observed duration. A valid optimization can also remove an
allocation. Before using a transformed graph, the backend must show that the resulting
plan preserves the following obligations.

- Keep distinct Flow identities and Contract applications distinguishable even when they share a calculation.
- Account for the work the transformed plan actually performs under Section 4.7. A cache hit cannot transfer a prior
  Flow's remaining allowance or its completion authority.
- Enforce each limit at the point required by Section 4.9. A fused step must not hide exhaustion between two effects.
- Preserve the distinction between an independently established result and a pending joint proposal when a stop
  intervenes.

**Timing of charges.** Work performed early counts even if its result is never needed. Repeating
a calculation incurs any new charges. If a transformation replaces two allocations with one,
account for that allocation at its actual boundary. The proof must cover the transformed paths,
including any change in where a charge can precede a stop.

The projected cost of an optimization still under consideration cannot establish a stop.
For example, with 10 MiB left, the estimated 15 MiB cost of an optional precomputation
cannot by itself prevent a required 5 MiB allocation. Section 4.9 applies to the actual
next charge. The backend need not search every alternative or find the least expensive plan.

### 6.5. Observation Equality and Reuse

Equality covers every distinction exposed by the requested Projection. Reference-bearing
observations preserve exact identity. Budget Allowance Value compares only the quantity and
exact amount. Equal numbers in different quantities do not agree.

For Budget Consumption, equal readings from different scopes are distinct observations.
Even for the same scope, an estimate cannot replace an exact value merely because the
reported numbers agree.

Suppose a new Version raises only the memory limit. A pure time conversion can reuse its
result after validating the current time value. A diagnostic identifying the old Version
cannot be reused unchanged. Recheck any plan that depended on the previous memory limit.

A plan that omits memory guards because memory was undeclared depends on that absence.
It must verify that no memory Entry has appeared. A plan relying on `budget none` instead
depends on the complete role selection. Neither conclusion follows from an unchanged time limit.

Before reuse, establish current correspondence and complete coverage for the requested
observation under ADR-0075. A matching value cannot confer the old Version's authority or
carry a prior Application's consumption into a fresh Flow. When a different dependency now
supports the same value, any further use must rely on the current dependency.

---

## 7. Verification

The verifier must check the complete declaration against its selected Interaction and the
capabilities of the chosen backend. The following cases distinguish errors that can otherwise
produce plausible results.

| Check                   | Required coverage                                                                                                                                                         |
|-------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Selection               | Check one valid selection and explicit `budget none`. Reject missing, unresolved or repeated selections and the former Interface-wide placement.                          |
| Subject                 | Preserve overload correspondence. Reject a redirected use even within one Interface. Reject cross-Interface targets, individual 1D subjects and implementation lifetimes. |
| Source form             | Require one Version. Exercise Sections 5.1–5.4, including a Version-only body and invalid unit expressions.                                                               |
| Uniqueness              | Preserve equal repetitions in different units until judgment. Reject duplicates without losing evidence. Permit time and memory together.                                 |
| Units                   | Exercise every V1 family in Section 4.4. Check exact conversions and distinguish decimal from binary byte units.                                                          |
| Magnitudes              | Cover zero and finite decimal and scientific literals. Reject negative or non-finite material and hidden value acquisition.                                               |
| Time vocabulary         | Reject units smaller than Nanoseconds and contextual periods. Test a fractional nanosecond separately from unit admission.                                                |
| Unsupported obligations | Reject insufficient observation or enforcement before producing an executable artifact.                                                                                   |
| Feasibility             | Reject a proven conflict with a mandatory obligation. Allow an enforceable Budget that stops only some inputs.                                                            |
| Derived bounds          | Use Section 5.10 to disprove a physical bound inferred from the allowance alone. Check the proof for omitted waits and cleanup costs.                                     |

For each quantity, verify completion below and exactly at the limit. Test exhaustion before
completion and a charge larger than the remaining allowance. With a zero allowance, distinguish
termination at entry from an attempt to perform even one further step.

| Execution case                                                                                | Required observation                                                                                                                              |
|-----------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------|
| Input refuses within the allowance.                                                           | Count work from Input entry. Admission never enters. Verify `Satisfied` without inferring Interaction success.                                    |
| A legal Interaction omits Input or Output.                                                    | The actual boundaries still apply without a synthetic role.                                                                                       |
| The implementation returns before result-side work finishes.                                  | The clock continues through the remaining required work.                                                                                          |
| Repetition, suspension and resumption                                                         | Earlier charges survive. The clock includes waits and counts overlapping intervals once.                                                          |
| Two calls overlap with identical inputs.                                                      | Each Flow remains subject to its own allowance.                                                                                                   |
| Two branches share a buffer or allocate equal buffers separately.                             | Verify both totals in Section 4.7.2. Repeat with the order of the readers reversed.                                                               |
| A cached result outlives its producer's Flow.                                                 | Keep the original charge with the producer. Count any fresh allocation on a hit against the reader.                                               |
| Independent Flows race to start a shared calculation.                                         | Worker scheduling cannot determine which Flow incurs the charge. Reject a plan that needs an unavailable cooperation boundary.                    |
| Partial evidence                                                                              | Exercise each comparison in Section 6.3. Include a clock reading compatible with both a timely result and a late one.                             |
| Two branches propose charges that fit separately but exceed the remaining allowance together. | Prevent the combined overrun even if both branches observed the same remaining amount.                                                            |
| Allocation followed by release                                                                | Consumption remains charged. Test a Capacity limit reached exactly and the three rejected requests in Section 4.11.                               |
| Stop during joint establishment                                                               | Keep each stop and prior independent result. Prevent the joint change and later dependent entry.                                                  |
| Stop around Operation entry or completion                                                     | Distinguish non-entry from interruption. Keep any previously established completion.                                                              |
| Stop during Output                                                                            | Preserve a prior Publication without allowing a late outward success. Repeat after lawful outward establishment and verify non-retroactivity.     |
| Late physical completion                                                                      | Prevent later movement and successful Publication. Verify that the evidence identifies unfinished work even when the late return is discarded.    |
| One Definition selected twice in distinct Interactions                                        | Verify distinct uses and independent Applications. Repeat with different selections in two Worlds. A later selection cannot reset an active Flow. |
| Prevented allocation                                                                          | Reproduce BO2 in Section 5.11. Verify the reported total and the separate prevented charge.                                                       |
| Measurement quality                                                                           | Check exact values and estimates with unknown uncertainty. Reject claims of complete coverage based on partial data.                              |
| Timing uncertainty                                                                            | Reproduce Section 4.5. An invalid required reading cannot authorize completion or prove a violation.                                              |
| Interrupted observation                                                                       | Preserve an established stop across a crash. Do not fabricate a complete result.                                                                  |

| Measurement and cleanup case         | Required observation                                                                                                             |
|--------------------------------------|----------------------------------------------------------------------------------------------------------------------------------|
| Stop followed by further consumption | Reproduce Section 5.10. Check each interval and the total. Repeat with cleanup overlapping the interrupted work.                 |
| A report arrives during cleanup      | Attribute the charge by when it occurred. Verify that a repeated report changes neither interval.                                |
| A successful result precedes Release | Verify separate accounting for a lawful later Release. If Release was a prerequisite, reject the premature success.              |
| Release is delayed or fails          | Report the supported extent. Do not infer release from a request or wait indefinitely to report an established judgment.         |
| A resource is shared or transferred  | Verify the end of the Application's responsibility independently of physical reclamation. Reject an unsupported amount released. |
| Equal values across scopes           | Compare the requested coverage and uncertainty. Check that later evidence cannot create a second established result.             |

For concurrent executions, compare the decisions at each affected boundary with the governing
Contract. Check the evidence independently of the calculation being verified. A final balance can
hide an omitted charge if another charge of equal size was counted twice.

| Interference or change                                  | Required check                                                                                                                                                                 |
|---------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Readers observe different intermediate totals.          | Exercise Section 4.7.4. Reject combinations that cannot belong to one execution, such as reporting a superseded total as the final amount.                                     |
| A branch hands off accounting while another reads.      | Moving a recorded charge cannot create a temporary gap or duplicate in an authoritative observation. Exercise delayed and repeated reports.                                    |
| A wait follows a valid time reading.                    | Combine it with a current memory reading. Require both to apply at the effect boundary.                                                                                        |
| The same total has conflicting bounds.                  | Reject the combination in Section 6.3. Keep independent evidence for other judgments.                                                                                          |
| Two reports cover shared work.                          | Reproduce the exact total and the range in Section 5.10. Verify that a tighter estimate cannot change a previously established judgment.                                       |
| A request returns after a replacement attempt starts.   | Preserve the old charge without giving the old attempt authority over the new result. Repeat across distinct Applications using the same storage.                              |
| Charge order changes.                                   | Compare both orders in Section 4.7.7. Reject a reversal that rewrites a prior judgment. Allow reordering when all required observations agree.                                 |
| A necessary order is missing.                           | Verify that the use cannot proceed on an invented priority and that the missing order creates no stop.                                                                         |
| Shared work loses one consumer.                         | Check the remaining consumer's entitlement independently. Then stop the Application and verify that no branch can establish a later dependent effect.                          |
| One observation establishes both time and memory stops. | Reverse notification order. Preserve both causes and distinguish a charge never reached from one prevented.                                                                    |
| Several authorities report Failures.                    | Delay an earlier report. Include every independently decidable Failure at the stop without starting a new check that needs normal progress. Keep any cleanup Failure separate. |
| Interruption occurs before final accounting.            | Vary whether a branch can still incur a charge or can only report an earlier one. Check stop effectiveness and finality separately.                                            |
| A calculation fails after an indirect allocation.       | Include that charge through fallback and retry. Verify evidence preservation and cleanup with no normal allowance left.                                                        |
| An optional calculation moves earlier.                  | Distinguish its projected cost from work actually performed. Compare a real change in allocations with mere grouping of reports.                                               |

Compare complete and restricted observations against the same coherent source. Check that
the two absence dependencies in Section 6.5 invalidate independently. Compare reused results
with clean recomputation after a Version change and after an equivalent unit conversion.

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

| Area                  | Deferred work                                                                                               |
|-----------------------|-------------------------------------------------------------------------------------------------------------|
| Coordinated alignment | Update the selection rules in ADR-0046 and ADR-0047. Align the examples in ADR-0052, ADR-0067 and ADR-0071. |
| Identity              | Physical encoding of canonical identity bytes.                                                              |
| Quantities            | Additional machine-resource profiles.                                                                       |
| Realization           | The exact JVM proof for `Memory Use`. Backend APIs and enforcement across several runtimes remain open.     |
| Reporting             | Profiling Publication shape and Diagnostic linkage.                                                         |
| Failure               | Mapping Budget results into the common Failure model.                                                       |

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