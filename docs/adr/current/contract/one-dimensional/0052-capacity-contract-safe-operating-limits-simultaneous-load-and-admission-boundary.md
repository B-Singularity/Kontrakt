# ADR-0052: Capacity Contract, Explicit Safe Operating Memory Limits, and Realization Boundary

## Status

Accepted

## Date

2026-08-08

## Related

- `../../../../the-most-important-thing/what-contract-is.md`
- `../../../../todo/verification/kontrakt-verifier-implementation-plan.md`
- ADR-0054: Policy Contract, Explicit Operating Policies, Self-Contained Contract Worlds, and Interface Binding Boundary
- ADR-0056: Governance Contract, Policy-World Control, Whole-Machine Coordination, and Selection Boundary
- ADR-0051: Budget Contract, Explicit Allowance, Contract-Scoped Resource Limits, and Backend Realization Boundary
- ADR-0050: State, State Transition, Explicit State Machine Manifest, and the State-Machine Axis
- ADR-0049: Flow Contract Processing — Fact, Invariant, Publication, and Output Presentation
- ADR-0048: Flow Contract Processing — Boundary Refinement and Core Entry
- ADR-0047: One-Dimensional Contract Presentations, Pipeline-Slot Selection, and Backend Realization Boundary
- ADR-0046: IDL-First Interface Contract Frontend, Generated Host Interface, and Operation Realization Boundary
- ADR-0045: Contract Pipeline Package Architecture, Explicit State-Machine Axis, and Compiler Realization Mirror
- ADR-0041: Stable Metadata Identity, BLAKE3, HID, and Protocol-Owned Interning
- ADR-0040: Deterministic Frozen Acquisition Pipeline, Explicit Readiness, and Memory-Disciplined Publication
- ADR-0032: Capacity Law, Resource Policy Resolution, Identity Hierarchy, and Zero-Residue Semantics

---

## 1. Context

**Capacity limits how much of a resource a subject may hold at once.** Budget limits
cumulative consumption within its governed boundary. Successive allocations can keep
occupancy low even as cumulative allocation grows.

V1 defines one Capacity quantity, **Memory Occupancy**. Kontrakt already uses bounded structures
whose sizes it can resolve in advance. This makes some limits provable before execution without
exposing physical layout in the Contract.

---

## 2. Problem

Ordinary work can exhaust memory when several individually valid results must coexist. A small
input can also expand into a large intermediate result. The machine must enforce its limit before
either kind of growth crosses it, including under deliberate pressure.

Checking each request in isolation misses shared limits. Counting every reference separately
overstates the cost of shared storage. Both errors can change which work succeeds.

---

## 3. Decision

### 3.1. Foundation

Each Operation Manifest must select one Capacity or declare `capacity none` in the
applicable World. Section 5 defines the selection. No heap setting or deployment size
supplies a missing declaration. Profiling and backend defaults cannot establish one either.

This placement supersedes the Interface-wide Capacity binding in ADR-0046 and ADR-0047
and the placement retained in ADR-0051 Section 3.2. The earlier location supplies no
second authority.

### 3.2. V1 Enforcement Boundary

V1 covers memory whose occupied extent and lifetime the selected backend can establish and
whose growth it can control before the limit is crossed. Authorship alone decides neither question.
Kontrakt can inspect and transform eligible user code under the realization work described in
ADR-0070. Visibility into that code does not establish control over arbitrary JVM allocations.

### 3.3. No Implementation-Stage Allocation

Changing how the backend divides work creates no additional Capacity. Splitting an Application
across workers leaves one limit. Fusing stages preserves every applicable limit.

---

## 4. Capacity Contract

### 4.1. Declaration Scope and Subject

The Operation's `flow` slot identifies the Interaction. An Entry limits either one passage
through that Interaction (a **Flow**) or each Application of a named one-dimensional
Contract within it. V1 excludes cross-Interface authority.

| Entry            | Apply the limit to                                  | Include                                                         |
|------------------|-----------------------------------------------------|-----------------------------------------------------------------|
| `memory`         | Each Flow independently                             | The Flow's own regions and all covered work across its branches |
| `memory[Target]` | Each actual Application of the specified Definition | All regions for which that Application is responsible           |

For example, two independent applications of the same Invariant can each hold 6 MiB under a
10 MiB limit. If the regions are distinct and coexist, their Flow bears 12 MiB. Two workers
holding those regions for **one** application would exceed its 10 MiB limit. Repeating a
physical calculation cannot create another application. The owning law determines multiplicity
as in ADR-0069 Section 21 and ADR-0091 Section 8.

Two Interactions may limit the same 1D Definition differently. A fresh Flow starts with
its own application of the selected limits, even when its inputs equal those of a concurrent
Flow. Sharing a Definition or physical backing creates no shared Capacity across Flows.

### 4.2. Memory Occupancy

At a given boundary, count the distinct bytes currently held under the subject's responsibility.
For each applicable scope, take the union of the covered regions before measuring their size.
Overlapping views contribute their shared bytes once. Independent copies count separately
even when their contents agree.

Count the data and the memory required to realize it together. Temporary workspaces count
while held. A candidate can occupy memory before publication. Include attributable bookkeeping
and any unusable padding within the assigned extent. JVM object shape alone cannot establish
that extent.

#### 4.2.1. Occupied and Available Space

A storage block can contain both occupied and available space. **Placement in a common slab
does not assign the whole slab to its first user.** Space still available to compatible work
within the same scope and lifetime remains unoccupied even when other scopes cannot use it.

Suppose a backend obtains a 64 KiB slab for one Flow. Three Applications hold disjoint regions
at the same time. Assume no additional attributable costs.

| Region                                    | Occupancy in the Flow |
|-------------------------------------------|----------------------:|
| Canonicalization                          |                 4 KiB |
| Admission                                 |                 8 KiB |
| Lowering                                  |                12 KiB |
| 40 KiB still available to compatible work |                 0 KiB |
| **Total**                                 |            **24 KiB** |

The runtime accounts for the full 64 KiB of physical backing. Changing the slab size or the
first allocator cannot by itself change the 24 KiB judgment. External fragmentation caused by placement stays with the
backend.

If a subject must actually hold an entire region for exclusive use, count that extent even
when only part contains data. A backend's choice to group lifetimes supplies no such obligation.
Acquiring space from a preallocated pool can increase occupancy without a new allocation.
Returning it for lawful reuse can decrease occupancy while the pool remains allocated.

#### 4.2.2. Simultaneous Peak

The peak is the greatest combined occupancy at any one boundary. Peaks from different times
cannot simply be added. If two regions jointly occupy 80 + 10 MiB and later 10 + 70 MiB,
the greater of those two observations is 90 MiB.

Include every intermediate overlap. Replacing 60 MiB with 80 MiB under a 100 MiB limit would
require 140 MiB if both full regions coexist. A lawful in-place extension by 20 MiB fits.
Releasing the old region first is available only when all other obligations permit it.

For a copy-on-write replacement, suppose two generations each use four 16 MiB chunks and share
three. Their combined occupancy is 80 MiB before metadata. Removing the old generation from
lookup leaves that amount unchanged while its distinct chunk must still be held. Releasing
that chunk brings the total to 64 MiB.

### 4.3. Growth Judgment

Judge each affected scope before an increase takes effect. For an exact current occupancy
`O` within limit `C`, a non-negative additional extent `g` fits when

```text
g <= C - O
```

Use compatible units and exact arithmetic. Check the operands before subtraction. Overflow,
underflow and narrowing must never turn an invalid change into permission. Determine growth
from the change in covered regions, including any temporary peak under Section 4.2.2.
A zero net change at completion proves nothing about intermediate occupancy.

A bounded growth schedule must cover its required peak before the new region becomes usable.
Section 4.12 governs other work that can proceed at the same time.

#### 4.3.1. Capacity Stop

Judge the actual change at the boundary where it would take effect. Compare the required
peak for each affected subject with the limit of its applicable Entry.

| Result      | Established meaning                                                                                          |
|-------------|--------------------------------------------------------------------------------------------------------------|
| `Satisfied` | The required peak fits this limit. Other obligations can still prevent the change.                           |
| `Stopped`   | The required peak would exceed this limit. A **Capacity Stop** prevents the change before the excess occurs. |

A Capacity Stop blocks progress that depends on the change. It neither ends the subject
permanently nor grants authority to stop an entire Flow. Section 4.12.2 covers independent
work at the same boundary. A Stop implies neither deferral nor cancellation. It provides
no automatic reset or right to resume. A later lawful request receives its own judgment
without erasing the earlier Stop.

A proposed optimization or an unsuccessful attempt to acquire internal credit cannot
establish a Stop. If the available evidence cannot decide the comparison, withhold the
effect until it can be justified. An unentered or interrupted judgment supplies no result
of its own. Preserve any results already established.

Capacity supplies the exact cause and attribution under Section 5.11. It cannot establish
another Contract's outcome, including an Admission decision or a State change. ADR-0057
owns the mapping to Failures and their handling. Diagnostic policy governs evidence
requirements, retention and presentation. Publication and Output govern outward disclosure.

### 4.4. Attribution

Fix the rules for responsibility before runtime enforcement begins. Actual Applications and
sizes can become known later. The allocating worker cannot select the owner. Neither cache
placement nor collection changes responsibility.

| Use of a region                                      | Responsibility                                                                               |
|------------------------------------------------------|----------------------------------------------------------------------------------------------|
| Workspace needed only for one Canonicalization       | That Application                                                                             |
| Work common to several branches of one Flow          | The independently responsible Application, or the Interaction for work the Flow owns jointly |
| Operation work attributable directly to a Flow       | That Interaction in the Flow. Operation adds no subject under ADR-0088.                      |
| Shared backend infrastructure with no contract owner | Physical resource management under Section 6.2                                               |

A common scope may assume responsibility only when it has an independent duty to hold the
material. Moving an Invariant's private scratch into a shared cache cannot remove it from the
Invariant's limit. A missing local limit cannot justify a transfer either. Indivisible work
cannot be split by arbitrary percentages. If no lawful attribution exists for a proposed
sharing plan, use a plan with independent responsibility or reject that realization.

#### 4.4.1. Access and Retention

Reading or borrowing existing material gives the reader no automatic charge for its backing.
Count any additional protection or retrieval storage where it belongs. A copy creates its own
extent. Permission to read, responsibility for storage and authority over meaning remain distinct.
For example, Publication and Output may share representation under ADR-0059 Section 6.2 without
granting the recipient control over internal storage.

**Resolve an extension of lifetime before granting the use that requires it.** A producer may
remain responsible if its duty lawfully continues. Otherwise arrange a valid transfer, use an
established common responsibility or make an independently accounted copy. If the consumer
will inevitably need a transfer later, establish that the handoff can succeed or that another
lawful path can discharge the obligation. An expectation of future free space is insufficient.

Suppose a consumer needs 4 KiB after the lifetime of a 64 MiB slab. If that use alone would
keep the whole slab unavailable, resolve the extra retention before allowing the reference to
escape. The backend may isolate the range or copy it. Retaining the entire slab requires lawful
responsibility for that extent and compliance with all affected limits. The last reader cannot
suddenly acquire a 64 MiB charge merely because its peers finished.

#### 4.4.2. Release

Remove only the extent for which responsibility has actually ended or passed lawfully to
another subject. Apply each discharge once to the exact responsibility it ends. An Application
can finish while its storage still counts. A Budget Stop does not release memory.

| Evidence                                          | Effect on occupancy                                                                                                                                   |
|---------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cancellation, timeout or a queued release request | No deduction follows from the signal alone.                                                                                                           |
| Removal from publication or a cache               | Existing readers and required retention still count.                                                                                                  |
| Last protected use ends                           | Check any remaining duty to close or return the region.                                                                                               |
| Required explicit close succeeds                  | Remove the responsibility discharged by that close. A failed close gives no such evidence.                                                            |
| Reusable storage is returned                      | Remove the returned extent once the owner can lawfully reuse it.                                                                                      |
| A Flow ends its own use of shared storage         | Other continuing obligations remain.                                                                                                                  |
| GC-managed storage                                | Once required retention ends and Kontrakt drops the relevant strong references, discharge the proven extent without waiting for GC or OS reclamation. |

A delayed report keeps the attribution of the original use. Reuse of the same address and size
cannot make an old release apply to a later holder. Section 6.2 covers physical reclamation
after contract responsibility ends.

#### 4.4.3. Transfer

Verify the current holder and the exact transferable extent. The recipient must be entitled
to assume the duty. Preserve existing lawful accesses and immutability throughout the change.
Judge the recipient's increase even if no byte is allocated. Change responsibility without
an observable gap or double charge. A failed handoff leaves the original responsibility intact.

For example, A holds 30 MiB and B holds 45 MiB. Each has a 50 MiB limit. Moving 10 MiB from
A to B would leave their common Flow at 75 MiB but take B to 55 MiB. B's Capacity Stop
leaves the holdings at 30 and 45 MiB. Storage transfer alone grants no authority over the value.

### 4.5. Flow and Application Limits

Apply every covering limit independently. An undeclared lower limit leaves the covered work
in the enclosing total. The same bytes can count once in each applicable scope. A local limit
reserves no share of a wider limit. V1 provides no user-visible pool or redistribution of
unused Capacity.

For example, a Flow holds 95 MiB in distinct regions under a 100 MiB limit. An Invariant
Application with no prior holdings requests 8 MiB under a 10 MiB limit. Its own judgment
is `Satisfied`. The Flow would reach 103 MiB, so its Capacity Stop prevents the increase.
Neither subject acquires the 8 MiB.

A local maximum may exceed the Flow maximum. Either may also exceed the Budget's memory
allowance. These comparisons alone establish no conflict. A transfer can increase local
occupancy without allocating a single byte (Section 4.4.3).

### 4.6. Capacity Limit

The limit is inclusive. Reaching it permits continued use at that occupancy. Zero permits
no positive occupancy. A negative limit is invalid. Absence imposes no limit on that exact
subject. The declared maximum does not promise available memory on every deployment.
A deployment may reject a realization it cannot safely support.

### 4.7. Capacity and Budget

Apply ADR-0051 Section 4.11 independently to the same request. A Flow that allocates and
releases three successive 4 MiB buffers incurs 12 MiB of Memory Use with a peak of 4 MiB
if none overlap. A local Capacity can prevent an allocation that the Budget allows.

A prevented increase contributes no new occupancy or allocation charge. Count the actual
costs of checking and cleanup. With 90 MiB already used under a 100 MiB Budget, suppose
Capacity independently stops each of three alternative requests. A request for 9 or 10 MiB
causes no Budget Stop, since even the exact remaining 10 MiB was never consumed. A request
for 11 MiB establishes both Stops. With no other costs, Memory Use stays at 90 MiB in all
three cases.

A Budget Stop immediately removes normal progress from every branch of that Flow.
Preserve each established Capacity Stop and complete independent judgments decidable
from grounds already available at that boundary. Never resume stopped work to discover
another cause. A delayed report of an earlier Stop retains its original boundary. A new
problem during required cleanup belongs to the later change.

### 4.8. Capacity and Invariant

Capacity does not define whether established Facts or relations are true. A cardinality rule belongs to Invariant when
crossing the number makes the factual world invalid.

V1 does not introduce an `Established Contract Material Population` Capacity quantity. If a large amount of contract
material threatens the machine because of the memory it occupies, Memory Occupancy is the Capacity concern. This avoids
turning domain cardinality or backend representation counts into a second resource vocabulary.

### 4.9. External Load and Infrastructure

Capacity does not claim authority over traffic that has not entered Kontrakt's controllable machine boundary. Traffic
pressure rejected before contract processing remains a responsibility of the surrounding infrastructure.

Likewise, V1 does not define an `In-Flight Contract Application Population` Capacity quantity. Execution counts are not
used as proxies for memory pressure. If a later execution model establishes an independent contract-native population,
its Capacity meaning must be decided separately rather than inferred from the backend.

### 4.10. Canonical Material

A Capacity Definition owns a nonempty set of Entries. Each pairs one subject and quantity
with an exact limit. The Flow subject takes its Interaction from the selection. An individual
target designates an exact Versioned Definition (Section 5.8). Physical layout and growth
schedules remain outside this meaning.

Each pair may occur only once, even through aliases or equivalent units. The applicable
World qualifies each use separately. Duplicate authority for the same subject and quantity
within that use fails compilation. Repeated Applications do not duplicate authority.

### 4.11. Concurrent Observation

#### 4.11.1. What Must Agree

All authoritative observations and changes that can affect one another must admit **one
lawful execution**. Each observation must describe its own boundary in that execution.
Preserve the required order and joint obligations. Unrelated observations need no common instant.

This includes readers that never change occupancy. During a transfer from (30, 40) to (20, 50) MiB, either complete pair
describes a total of 70 MiB. Combining 30 with 50 could
cause a false Capacity Stop. Combining 20 with 40 could authorize an excess. Atomic reads of the
individual amounts alone establish neither combined observation.

Cover the full dependency of the claim. A branch can rely on a coherent Flow total without
reading every sibling's internal material. That total must still reflect each sibling's relevant
effects. A claim that no holder remains must cover every source that can establish a holder.
Silence from a worker cannot prove absence.

Access must remain lawful throughout the read. A validated total cannot repair an earlier
access to reclaimed storage. Coordinate acquisition of reader protection with retirement so
that a reader cannot start using an old region after the last-use check has permitted reuse.

#### 4.11.2. When an Earlier Observation Suffices

An earlier reading of 70 MiB supplies neither an upper nor a lower bound on present occupancy.
A later release can invalidate an earlier shortage just as growth can invalidate earlier room.
An established judgment still belongs to its original request.

Use a prior observation only while its determining conditions hold or when the conclusion
survives every permitted intervening change. Otherwise revalidate the affected dependencies
at the boundary where the judgment takes effect. This applies to both possible results.

Suppose occupancy is proven to remain between 60 and 75 MiB through that boundary under a
100 MiB limit. Assume an independent increase with no other change.

| Increase | What the bounds establish                           |
|----------|-----------------------------------------------------|
| 25 MiB   | Even the upper bound fits exactly.                  |
| 30 MiB   | The bounds cannot decide. Obtain stronger evidence. |
| 45 MiB   | Even the lower bound would exceed the limit.        |

A bound can prove a conclusion without supplying an exact reading. Preserve any separately
required exact observation. A sample or an unproven estimate cannot settle the judgment.

### 4.12. Concurrent Changes

#### 4.12.1. Joint Safety

Before granting progress, include actual occupancy even when its report is delayed. Account
for all work already free to proceed. No permitted combination may cross a covering limit.
Costs proven mutually exclusive need not coexist in the calculation.

With 10 MiB available, any two of three 4 MiB requests fit. All three together do not.
Pairwise checks miss the shared constraint even if every worker writes to a different region.

Distinguish the following effects even when one implementation step realizes several of them.

| Event                               | Meaning for Capacity                                                                          |
|-------------------------------------|-----------------------------------------------------------------------------------------------|
| Proposal                            | No occupancy arises from asking.                                                              |
| Internal commitment                 | Prevent another grant from spending the same room. Unused permission alone occupies no bytes. |
| Actual holding                      | Count the region when responsibility begins, even if a later result is discarded.             |
| Result establishment or publication | Neither event substitutes for the judgment required before growth.                            |

Converting a commitment into occupancy must neither count it twice nor make it temporarily
available again. A cancellation can free unused permission only when the old work can no
longer exercise it. Section 4.4.2 governs memory already held.

#### 4.12.2. One Indivisible Change

Judge every applicable limit on a coherent basis. **The judgments are independent. The
proposed effect requires all of them.** Complete every independently reachable judgment at
the active boundary under ADR-0057 Section 4.3.3. One Stop cannot suppress another or
justify continuing work that requires a failed prerequisite.

Suppose one indivisible change `G1` needs two disjoint increases for separate Applications
of the same Invariant. The Flow's current 56 MiB already includes both holdings. Each
Application uses the same 8 MiB Entry.

| Subject      | Current | Increase | Required peak |  Limit | Result      |
|--------------|--------:|---------:|--------------:|-------:|-------------|
| Flow F1      |  56 MiB |   10 MiB |        66 MiB | 64 MiB | `Stopped`   |
| Invariant V3 |   3 MiB |    4 MiB |         7 MiB |  8 MiB | `Satisfied` |
| Invariant V4 |   4 MiB |    6 MiB |        10 MiB |  8 MiB | `Stopped`   |

Preserve both Stops and V3's independent result. Judge the combined growth once for F1.
All three occupancies remain unchanged. Physical batching cannot turn independent changes
into `G1`. No request may observe partial preparation as a completed change. A later
reversal cannot repair a false Stop already established on that basis.

This guarantee covers the indivisible change. It grants no authority to roll back an entire
Flow or invalidate earlier established results. A broader atomic boundary requires its own
governing relation.

### 4.13. Order and Interference

#### 4.13.1. Required Order

Where order affects a required observation, the governing Contracts must supply the necessary
order and its scope. A partial order suffices. Composition checks the dependencies and the
canonical machine plan preserves them. A shared Flow limit establishes no priority among branches.

| Initial occupancy under 100 MiB | First effect        | Second effect                                 |
|---------------------------------|---------------------|-----------------------------------------------|
| 70 MiB                          | A adds 20 MiB       | B cannot add 15 MiB.                          |
| 70 MiB                          | B adds 15 MiB       | A cannot add 20 MiB.                          |
| 90 MiB                          | A releases 20 MiB   | B can add 25 MiB.                             |
| 90 MiB                          | B cannot add 25 MiB | A releases 20 MiB if independently reachable. |

Each row assumes the indicated order is established. A completed release counts at its proper
boundary even if reported late. An expected release supplies no present room.

If a necessary order is missing, the use is inadmissible. Neither the first successful atomic
update nor a fixed ordering of names can select the winner. Stopping every contender would
also invent a result. Missing order establishes no Capacity Stop. Section 6.3 covers a
backend unable to preserve an order that **is** supplied.

#### 4.13.2. Equivalent Execution

Reordering must preserve each required observation at every affected boundary. This includes
which requests take effect and which subsequent work remains reachable. Preserve the exact
Stops with their attribution and required evidence.

Suppose a local limit has 5 MiB free and its enclosing limit has 8 MiB free. A needs 6 MiB
under both limits. B needs 3 MiB under the enclosing limit alone. Assume both requests remain
independently reachable.

| Order    | A                  | B           | Remaining room in enclosing scope |
|----------|--------------------|-------------|----------------------------------:|
| A then B | Local Stop only    | `Satisfied` |                             5 MiB |
| B then A | Both limits stop A | `Satisfied` |                             5 MiB |

The same work succeeds and the final occupancy agrees. The two histories still supply
different causes to Failure. Comparing only totals or per-request success would miss
this difference.

The backend can let two independent 60 MiB workspaces use a 100 MiB limit successively if
their lifetimes may lawfully be separated. Optional parallel execution cannot manufacture
a Capacity Stop. Conversely, if a judgment requires both regions together, scheduling alone
cannot erase that overlap. Delaying work must preserve all other obligations, including Budget.

---

## 5. V1 User Authoring and Processing Boundary

Java and Kotlin authors use the same declarative Capacity DSL. The following IDL excerpt
shows the selections relevant to the examples. The Operation Manifest places Capacity
beside Budget. Their order has no execution meaning.

```text
interface CalculateContract {
    facts : invariants {
        CalculateCommand : ValidCalculateCommand
        CalculateRecorded
    }

    operation calculate(command: CalculateCommand): CalculateRecorded {
        manifest {
            flow:
                input             CalculateInput
                canonicalization  CalculateCanonicalization
                admission         CalculateAdmission
                lowering          CalculateLowering
                publication       CalculatePublication
                output            CalculateOutput
                budget            CalculateBudget
                capacity          CalculateCapacity
        }
    }
}
```

### 5.1. Capacity Declaration

```text
capacity CalculateCapacity {
    version Stable

    memory = 64 MiB
    memory[CalculateInput] = 4 MiB
    memory[CalculateCanonicalization] = 16 MiB
    memory[ValidCalculateCommand] = 8 MiB
}
```

Declare one Version for the entire Capacity under ADR-0053. Each line after the Version
states one maximum. The brackets name the target at declaration time. They perform no
runtime lookup. The slot already supplies the Interaction, so the author writes its
signature only in the IDL.

Either form in Section 4.1 may stand alone. The following declaration leaves the Flow
total unconstrained. Conversely, keeping only the unqualified `memory` Entry in
`CalculateCapacity` would cover the entire Flow without imposing individual limits.

```text
capacity InputCapacity {
    version Stable

    memory[CalculateInput] = 4 MiB
}
```

### 5.2. Limit Literals

Use the exact numeric literals and memory units of ADR-0051 Sections 4.4 and 5.2. Write
a finite non-negative magnitude followed by a case-sensitive unit. Decimal SI and binary
IEC scales remain distinct. There is no implicit unit.

| Declaration                      | Interpretation                                                          |
|----------------------------------|-------------------------------------------------------------------------|
| `memory = 4_096 KiB`             | Exactly 4 MiB. Underscores between digits aid reading.                  |
| `memory = 1.5e3 kB`              | Exactly 1,500,000 bytes.                                                |
| `memory = 0.5 B`                 | Preserve the exact fraction. No positive whole-byte holding fits.       |
| `memory = 0 B`                   | The Entry exists and permits zero occupancy only.                       |
| `memory = 64` or `memory = 5 ms` | The required memory unit is missing or belongs to a different quantity. |
| `memory = BASE + 1 MiB`          | An expression cannot supply the magnitude.                              |

Host floating-point approximation cannot determine a limit. A backend comparing integral
byte counts may simplify the comparison only when it preserves every result and the exact
declared value remains observable.

### 5.3. Flat Declaration Law

Braces delimit the declaration. Each Entry uses `=`. Commas and semicolons are unnecessary.
Entry order has no meaning. Section 4.10 governs uniqueness. Entries have no independent
names or Versions and cannot contain further Entries or occupy a slot on their own.
The spelling `none` belongs to the IDL slot only.

### 5.4. Authoring Boundary

Only the Version and literal Entries belong in the body. Authors supply no accounting calls
or enforcement callbacks. V1 exposes no live remaining-Capacity API to user code.

The frontend must resolve the declaration without executing it. Reject any form that derives
authority from the following sources.

- An annotation or inherited role.
- A runtime object, constructor state or property.
- A callback, control-flow branch or runtime lookup.
- A hidden default or a magnitude computed from the environment or user code.

The authoring surface cannot enlarge the enforcement boundary in Section 3.2.

### 5.5. IDL Selection and World Correspondence

For a static World, take each Operation's selection from its Manifest. With named Policies,
resolve the selection independently in every Policy World under ADR-0054. A World cannot
inherit a missing choice or combine two sources of authority.

| Selection                                          | Treatment                                                                    |
|----------------------------------------------------|------------------------------------------------------------------------------|
| `capacity CalculateCapacity`                       | Resolve one declaration for the Interaction corresponding to this Operation. |
| `capacity none`                                    | Record Explicit Absence. No Capacity Binding or Application follows.         |
| Missing line or unresolved reference               | The required selection is incomplete.                                        |
| Repeated selection, including one alongside `none` | Reject the conflict even if both names resolve to the same declaration.      |

Preserve the exact IDL overload correspondence under ADR-0088 Section 5.1. A method name
alone cannot redirect a selection when an overload is added. Generated JVM signatures
supply no additional authority.

### 5.6. Resolved Capacity HIR

Resolve each literal and each direct target before exposing the Candidate. The full
Candidate for Section 5.1 follows. Labels throughout Section 5 are local to the examples.

```text
Resolved Capacity Definition Candidate
    CapacityDefinitionCandidateRef             C1
    Authority                                  CalculateCapacity
    Version Candidate                          CalculateCapacity / Stable

    Entries
        Flow
            Memory Occupancy                   64 Mebibytes
        InputDefinitionCandidateRef I1
            Memory Occupancy                    4 Mebibytes
        CanonicalizationDefinitionCandidateRef K1
            Memory Occupancy                   16 Mebibytes
        InvariantDefinitionCandidateRef V1
            Memory Occupancy                    8 Mebibytes
```

`CapacityDefinitionCandidateRef` identifies one complete resolved Candidate in the current
HIR generation, qualified by its Authority and resolved Version coordinate. Equal Entry
values cannot merge distinct Candidates. Each direct reference denotes the target
producer's exact Candidate, including its Version qualification. The Flow subject carries
no selecting Interaction or World.

Keep every declaration through judgment. For example, two lines limiting the same Input
to `4 MiB` and `4_096 KiB` yield two equal limits at one coordinate. A lookup retaining
only the last line would conceal the conflict. Original spellings remain provenance.

The IDL owns the selection relation. The Interaction label abbreviates its full resolved
identity. Each selection has its own Binding Candidate even when several select C1.

```text
IDL Binding Candidate
    Selecting Interaction                      CalculateContract.calculate
    Role                                       capacity
    Target                                     CapacityDefinitionCandidateRef C1
```

### 5.7. Resolved HIR Candidate Protocol

| Capacity Projection  | Complete observation                                                                                                                                                |
|----------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Definition Candidate | The exact qualified Candidate Reference with every resolved Entry in Section 5.6.                                                                                   |
| Entry Selection      | Every subject and quantity pair in that Candidate with its declaration count. Restrict this observation to direct 1D targets when only those references are needed. |
| Limit Candidate      | All limits for one specified pair in that Candidate, including equal repetitions.                                                                                   |

Compare the entire requested scope, preserving multiplicity regardless of order. A fully
read body containing only a Version has zero Entries. A lookup with no matches supports
absence only if it covers the requested pair completely. An unresolved target or unit
cannot disappear from the body to produce a smaller Candidate.

The IDL subject's **Capacity Role Selection** exposes one selected Binding Candidate
Reference or Explicit Absence. The common IDL Binding Candidate Projection supplies the
relation in Section 5.6 for a present selection. A missing or conflicting choice cannot
produce either completed observation.

Use coherent, sealed HIR under ADR-0071. Recovery material cannot fill a gap. An unsupported
extension that may alter an Entry prevents a complete answer for the affected scope.
Independent complete Candidates remain available. Establishment cannot reopen source to
reconstruct missing meaning.

### 5.8. Definition Establishment and Identity

#### 5.8.1. Required Basis and Judgment

Capacity judges the entire Candidate under its Owning Authority with the Version Binding
corresponding to the resolved Version coordinate. Each distinct direct 1D target requires
one exact Established Definition for this judgment, even if several declarations refer
to it. A Flow-only declaration has no Capacity-specific Definition-time Required Basis.

Resolve each requirement through the target's own protocol. Bind the exact Definition
designated by the Candidate, including any authority-local coordinate. A Candidate Reference
or a different Version cannot satisfy the requirement. Each binding must be valid for this use. Complete Basis
requires every such relation, with no additional Applicable Context or arbitration.
The Definition needs neither the selecting Interaction nor an actual target result.

| Judgment                | Capacity-specific obligation                                                                                                 |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------|
| Capacity Definition     | Check the whole Entry set against Sections 4.6, 4.10 and 5.2. Check the target conditions in Section 5.8.2.                  |
| Binding and Composition | Establish whether the exact selection can govern this Interaction under Sections 5.5 and 5.9.                                |
| Backend qualification   | Establish whether the selected use can be enforced under Section 6.3. An unsupported realization cannot produce an artifact. |

A lawfully entered Definition judgment establishes the entire Definition or returns
`Capacity Definition Refusal` for a demonstrated violation, preserving the implicated
declarations. No subset acquires authority. A missing prerequisite blocks dependent entry
and retains its own attribution. Interruption or loss of trust cannot manufacture a
Refusal. Later failure of a use leaves independently established Definitions intact.

#### 5.8.2. Individual Targets

An individual target must provide a Definition whose owning law distinguishes an actual
Application and permits its storage responsibility to be identified. Capacity must be
able to judge growth before the target produces the result that needs that memory.
The target need not issue an independent Occurrence Reference.

| Target                               | Relevant boundary                                                                                                                     |
|--------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Input, Canonicalization or Admission | The individual processing Application, including the workspace needed before its result exists.                                       |
| Lowering or Fact                     | The attributable formation under the owning law. Equal factual values cannot supply formation identity (ADR-0068).                    |
| Invariant                            | Each standing application, including separately attributable constituent judgments (ADR-0069).                                        |
| Publication or Output                | The respective outward processing Application, even if both share storage.                                                            |
| Machine                              | The Machine Application in the Flow (ADR-0091 Section 8).                                                                             |
| State or Transition                  | A separately attributable State Judgment or Movement Application under ADR-0089 or ADR-0090, where its own responsibility is defined. |

Capacity cannot target itself. A reference to a Policy or Governance scope grants no
ordinary Flow Application. Section 8 records the remaining target questions. A qualifying
Definition must still pass the use-specific correspondence in Section 5.9.

#### 5.8.3. Established Material

```text
Established Capacity Definition
    EstablishedCapacityDefinitionRef            D1
    Owning Authority                             CalculateCapacity
    Version Binding                              CalculateCapacity / Stable

    Entries
        Flow
            Memory Occupancy                     64 Mebibytes
        EstablishedInputDefinitionRef I2
            Memory Occupancy                      4 Mebibytes
        EstablishedCanonicalizationDefinitionRef K2
            Memory Occupancy                     16 Mebibytes
        EstablishedInvariantDefinitionRef V2
            Memory Occupancy                      8 Mebibytes
```

One Capacity Authority owns one Definition per Version. Its Version Binding suffices
without an additional local coordinate. Establishment supplies D1 independently of C1.
The Canonical Contract World exposes the whole Definition with its direct target
relations. A consumer can address one Entry by D1 and the pair in Section 4.10. An absent
pair has no Entry Reference.

| Change under a continuing Capacity Authority                        | Effect                                                                                      |
|---------------------------------------------------------------------|---------------------------------------------------------------------------------------------|
| Reorder Entries or replace `1 GiB` with `1024 MiB`                  | The exact meaning is unchanged.                                                             |
| Add or remove an Entry, or change its limit                         | A different Capacity Version is required. Replacing `1 MB` with `1 MiB` changes the amount. |
| Change the referenced target's Authority, local identity or Version | A different Capacity Version is required even if the numeric limit stays equal.             |
| Introduce an unreferenced target Version                            | No change to this Definition.                                                               |
| Select the same Definition in a different Interaction or World      | Qualify the new use separately.                                                             |
| Change the physical layout or measurement implementation            | Requalify the realization where affected.                                                   |

Equal meanings under different Authorities or Versions retain distinct identities.
ADR-0053 governs historical continuity.

### 5.9. Capacity Use and Application

**Composition qualifies the use.** Every named target must correspond to an eligible
Application in the selected Interaction's lawful contract structure. Naming a target
cannot activate it. The relation may be indirect. In Section 5 the Fact selection for
`CalculateCommand` supplies the standing relation to `ValidCalculateCommand`. Include
applicable constituent relations under ADR-0069 Section 19.9.4. Scanning the Operation's
local slots alone would miss them.

A target outside every lawful path makes this use invalid. An Input refusal that
prevents an otherwise eligible Invariant from running on one particular Flow does not
invalidate the selection. Incomplete information cannot prove the absence of a path.

**Capacity Use** exposes the established relation before execution. Each actual Flow
under that Use has one **Capacity Application**. The example follows D1 into a World
named `Normal`.

```text
Capacity Use
    Use                                 U1
    Interaction                         CalculateContract.calculate
    Applicable World                    Normal
    Capacity Definition                 D1

Capacity Application
    Application                         A1
    Actual Flow                         F1
    Capacity Use                        U1

Actual subject correspondence within A1
    F1                                  Flow
    Input Application I3                Input Definition I2
    Canonicalization Application K3     Canonicalization Definition K2
    Invariant Application V3            Invariant Definition V2
    Invariant Application V4            Invariant Definition V2
```

Establish each subject's correspondence before its first required growth. The owning
Invariant judgments distinguish V3 from V4 even though both use V2. No complete runtime
list or user-provided identifier is required.

A1 keeps U1 for its lifetime. A later World selection may govern a new Flow. It cannot
replace the limits or attribution of A1. Preserve the correspondence while responsibility
continues after processing ends (Section 4.4.2). Retaining that relation grants no further
execution rights.

Shared calculation across Flows must preserve each Flow's applicable limits. A plan that
requires several Flows to own one common contractual Application lacks a V1 scope. Use
independent responsibility or reject the plan under Section 4.4.

### 5.10. Occupancy Observations

A consumer must be able to tell what actually happened from what a change would require.
Identify the exact Application and covered subject for each observation. State the
boundary or interval covered and preserve the unit and validity conditions of the amount.

| Observation       | Meaning                                                                                                          |
|-------------------|------------------------------------------------------------------------------------------------------------------|
| Current Occupancy | The extent actually held at the specified boundary.                                                              |
| Required Peak     | The greatest simultaneous holding required by the proposed change, including temporary overlap.                  |
| Observed Peak     | The greatest actual simultaneous occupancy over the specified interval.                                          |
| Actual Change     | The effect on responsibility that took place for the identified change, including a confirmed absence of effect. |

In the replacement in Section 4.2.2, suppose the subject starts at 60 MiB and needs both
regions together. If the 100 MiB limit stops the replacement before it starts, the required
peak is 140 MiB. With no other changes, the observed peak stays at 60 MiB. No new region
was acquired.

Retain any uncertainty and the supporting basis of a bound. A guaranteed range that decides
a comparison need not determine a precise reading. With the 25 MiB increase in Section
4.11.2, the required peak lies between 85 and 100 MiB. The result is `Satisfied`. Neither
endpoint becomes an exact measurement.

Observe a combined peak from compatible boundaries in one lawful execution. Preserve
overlap information under Section 4.2. Partial coverage cannot support a whole-lifetime
peak. Starting or resetting one consumer's observation must leave other intervals intact.
A new Application inherits no old peak. Reading a value creates no Capacity Occurrence.

Enforcement must obtain sufficient grounds for every required judgment. Where no consumer
requires a lifetime peak, enforcement alone does not require recording one. No allocation
log or permanent measurement history is prescribed.

### 5.11. Capacity Occurrence

#### 5.11.1. Identity and Establishment

Within a Capacity Application, **one Entry applied to one actual subject for one distinct
proposed change** identifies a Capacity judgment. Its completed result is an Established
Capacity Occurrence. The Flow has no additional summary Occurrence.

Identify the change by the actual processing boundary that requests it and the distinct
obligation there. For example, acquiring 4 MiB, releasing it and later requesting 4 MiB
again gives two growth requests even if both start at zero. Rechecking the first request
after interference is still work on that request. Neither an allocation address nor a
worker's attempt number identifies the change.

The determining basis connects the exact use to the responsible subject under Section
5.9. The judgment also needs the proposed effect and a valid observation of the affected
occupancy. Each application uses the already qualified correspondence. It requires no
completed target result or additional runtime Basis selection.

Establish the immutable result at most once, when the comparison is conclusive and its
basis is valid at the deciding boundary under Section 4.11. Tentative calculations carry
no authority. An established Stop is available immediately to entitled consumers. It
does not wait for the other judgments or for Flow completion. Preserve each independent
result under Section 4.12.2 even if the joint effect never occurs.

Duplicate computations and reports preserve the same result. Different requests retain
distinct results even when the evidence agrees. Later release cannot rewrite a judgment.
Contradictory evidence exposes an inconsistency without supplying a replacement result.

#### 5.11.2. Judgment and Effect

Each Occurrence includes the **limit used** so a consumer can read it without a second
lookup through the Definition. This value must agree exactly with the referenced Entry.
It has no independent Version or authority.

For G1 in Section 4.12.2, A1 supplies the actual Flow F1 and links it to U1 in World
`Normal`. The example expands V4's Stop. All readings are exact.

```text
Established Capacity Occurrence
    EstablishedCapacityOccurrenceRef    CO2
    Applied Definition                  D1
    Capacity Application                A1
    Entry                               Invariant V2 / Memory Occupancy
    Limit                               8 MiB
    Actual Subject                      Invariant Application V4
    Change                              G1
    Judgment Basis
        Occupancy Before                4 MiB
        Required Increase               6 MiB
        Required Peak                   10 MiB
    Result                              Stopped
```

CO1 and CO3 also apply D1 within A1 for G1. Each column completes one Occurrence.

```text
EstablishedCapacityOccurrenceRef    CO1                 CO3
Entry subject                       Invariant V2        Flow
Quantity                            Memory Occupancy    Memory Occupancy
Limit                               8 MiB               64 MiB
Actual Subject                      Invariant V3        Flow F1
Judgment Basis
    Occupancy Before                3 MiB               56 MiB
    Required Increase               4 MiB               10 MiB
    Required Peak                   7 MiB               66 MiB
Result                              Satisfied           Stopped
```

**Attribute the actual effect once to G1.** Here the proposed change acquired zero bytes.
CO1 remains `Satisfied`. In a successful change, one extent can affect both a local
holding and the Flow total without creating two acquisitions. Even unanimous satisfaction
cannot prove that physical acquisition succeeded. Until the effect is known, its absence
cannot be inferred from a missing report.

The references above express semantic correspondence. They require neither one object per
judgment nor repeated physical reads of the Definition. Actual Applications and their
observations remain outside the Canonical Contract World's Definition material (ADR-0063 Section 10.5).

### 5.12. Established Semantic Protocol

A consumer may request any complete observation below without materializing the full
source. Equality preserves every exposed distinction. A reference-bearing observation
requires the exact qualified reference. A narrower value observation has only the
meaning specified for it.

| Definition Projection    | Complete observation                                                                                                |
|--------------------------|---------------------------------------------------------------------------------------------------------------------|
| Capacity Definition      | The exact Definition Reference and all material in Section 5.8.3.                                                   |
| Capacity Entry Selection | All subject and quantity pairs in that Definition.                                                                  |
| Capacity Entry           | The specified pair and limit under the exact Definition. A negative answer requires complete coverage of that pair. |
| Capacity Limit Value     | The quantity and exact amount alone for an existing Entry.                                                          |

Use the common Direct Established Relation Projection (ADR-0063 Section 11.4) to follow
a named Entry from its Definition to the exact target Definition. The Flow subject has
no such target relation. A failed lookup on a required target cannot turn it into Flow.

| Application observation     | Complete observation                                                                                                                 |
|-----------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Capacity Use                | The established selection and correspondence for one Interaction in one World.                                                       |
| Capacity Application        | The actual Flow and its exact Use, observable before any Capacity judgment completes.                                                |
| Applicable Capacity Entries | Every applicable Entry with the actual subject it covers for the specified change. Preserve distinct Applications of the same Entry. |

The last observation exposes the relations already established under Section 5.9.
Determining reachability or constructing an enforcement plan remains with the respective
consumer. A claim of full coverage must include every affected subject. One valid Entry
cannot prove that no other limit applies.

| Occurrence Projection   | Complete observation                                                                                                         |
|-------------------------|------------------------------------------------------------------------------------------------------------------------------|
| Capacity Occurrence     | The exact Occurrence Reference and applied Definition with the determining relations and established result in Section 5.11. |
| Capacity Result         | The judgment for the specified Occurrence. Silence cannot establish `Satisfied`.                                             |
| Capacity Stop           | The established Stop for the precise Entry and actual subject, with its change, deciding boundary and grounds.               |
| Capacity Judgment Basis | The applicable limit and comparison inputs for that judgment, including any bounds and their qualifications.                 |

Combine these observations with Section 5.10 only through the matching Application and
change or observation interval. Distinguish unavailable evidence from an established
absence. The right to observe a result supplies no authority to alter it.

### 5.13. Consumption and Reuse

| Consumer                                     | Capacity information needed                                                                                           |
|----------------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Relation preparation (ADR-0077 Section 14.6) | The selection and direct target observations needed to prepare correspondence. No live accounting passes through CRI. |
| Analysis and Execution Formation             | Qualified limits and complete coverage of the obligations affected by a transformation.                               |
| Backend                                      | The selected use and attributed changes at each required enforcement boundary.                                        |
| Reference judgments and generated tests      | Exact Entries and the independently checkable comparisons for each affected subject.                                  |
| Failure and Diagnostic                       | Established Stops with their original attribution and legally available grounds under Section 4.3.1.                  |
| Profiling                                    | Authorized occupancy observations with their actual scope and measurement quality.                                    |

Under ADR-0075, validate the current correspondence and coverage of the observation
before reuse. A pure conversion of 4 MiB to bytes can be shared across two targets.
An enforcement plan that applies that limit to Input cannot automatically apply it to
Admission. Even if a recomputed value agrees, future reuse must depend on the relations
that now justify it. Resolve current references before using a result across HIR generations.

A plan that omits a check depends on the specific absence that justified the omission.

| Claim                                             | Evidence to revalidate                                                                            |
|---------------------------------------------------|---------------------------------------------------------------------------------------------------|
| This Interaction selects `capacity none`.         | The IDL subject's complete role selection in the applicable World.                                |
| No local limit covers this target.                | The relevant pair is absent from the selected Definition. Any Flow limit still applies.           |
| This processing boundary has no such Application. | The current Composition and the complete relevant application relations, including indirect uses. |

A new Entry or newly applicable subject can invalidate a plan even if every previously
read limit is unchanged. A matching historical result supplies no current occupancy or
permission to grow.

---

## 6. Contract and Implementation Boundary

### 6.1. Contract Authority

The contract owns the governed subject and Memory Occupancy limit. The backend owns measurement, memory-region design,
preallocation, growth control, and physical enforcement.

Changing an arena into primitive arrays, changing a table capacity schedule, or fusing several implementation stages
must not change the canonical Capacity law.

### 6.2. Kontrakt-Owned Memory

The backend may use resolved sizes of bounded structures to prove that a realization fits.
Combine the physical extents that must coexist under Section 4.2. Count a shared region once
within the relevant physical total.

Physical accounting must also cover backing that remains after contract responsibility ends.
A handoff to a reclaimer requires actual acceptance of the remaining duty. The original
subject's access and retention obligations must be discharged. Track the outstanding backing
until it can safely be reused or returned. Enqueueing cleanup cannot hide continuing retention
or make future reuse available early.

For example, retiring 128 MiB/s while returning 96 MiB/s accumulates 32 MiB/s of distinct
backing. With no other changes, 512 MiB of physical headroom lasts 16 seconds. The runtime
must account for this exposure even when no new user Capacity applies.

### 6.3. Realization Feasibility

Reject a realization that cannot enforce a declared limit. A mandatory overlap proven to
exceed the limit can rule out a plan before execution. A particular input that may encounter
an enforceable Capacity Stop does not alone rule it out. Do not extend the proof to arbitrary user
memory outside Section 3.2 or weaken a declared guarantee to accommodate a backend.

Across Interfaces, the backend may combine compatible declared maxima with bounded shared
memory when that supplies a valid physical bound. Account for the possible number of
simultaneous applications. The calculation creates no global user Capacity. JVM headroom
outside Kontrakt's control remains an environmental requirement.

### 6.4. Runtime Enforcement

A failed implementation attempt alone establishes no Capacity Stop. Physical allocation
can fail even when the request fits, for example if fragmentation prevents a contiguous
allocation. Actual occupancy beyond a declared limit is a breach of enforcement integrity.
A retroactive Stop cannot make that excess lawful.

#### 6.4.1. Internal Commitments

For disjoint additive growth, an implementation can bound outstanding commitments `R` against
remaining room. With `0 <= O <= C` and `0 <= R <= C - O`, it can admit `g` against
`C - O - R`. This is one sufficient implementation check. A transfer or shared extent requires
the actual scope changes. The formula alone cannot establish a Capacity Stop.

With 60 MiB occupied under 100 MiB, an idle worker might hold 30 MiB of unused credit.
A second worker seeking 20 MiB cannot infer a Capacity Stop from the 10 MiB immediately available.
Reclaim or redistribute revocable credit where lawful, or revalidate the actual request.
A binding grant that can still be exercised must remain covered under Section 4.12.1.

#### 6.4.2. Progress and Recovery

Prevent circular waiting on partial acquisitions. A stopped worker must not strand tentative
rights indefinitely. Revoke stale authority at the point of use before reassigning room.
A timeout alone cannot prove that a delayed worker can no longer act.

Enforcement cannot rely on unbounded retries. At a full or zero limit the realization must
still be able to preserve the judgment basis and hand it to the required consumers.
Release and required cleanup must remain possible without first obtaining permission for
fresh normal work. Account for their real occupancy without silently shrinking the declared
maximum or moving costs to an unrelated subject. Reject a plan that cannot do this.

Discharge partial acquisitions under Section 4.4.2. A cleanup failure does not free the
holding. Retry and speculative work keep all costs actually incurred under Section 4.7,
even when the attempted result never becomes visible. Revalidation may discard a proposal
but cannot erase an established effect.

### 6.5. Deterministic Realization

Determinism is mandatory. The same canonical Capacity and governed observations under the same
ordered contract input must yield the same contract-visible judgment. Preserve Section 4.13
when changing the execution plan.

Discharge proven constraints statically where possible. An exclusive region can use local
accounting. For dynamic sharing, validate the dependencies that can change the conclusion.
The absence of a known conflict does not prove independence. A distributed statistical
counter alone cannot authorize an increase unless its observation meets Section 4.11.
No specific synchronization mechanism or global snapshot is required.

---

## 7. Verification

### 7.1. Declaration and Coverage

Verify one exact selection per Operation and World under Section 5.5. Exercise overloads
and independently selected Policies. Reject the superseded Interface placement and
cross-Interface uses. Verify that changes to host-only names cannot redirect a selection.

| Case                   | Required check                                                                                                                                           |
|------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Literals               | Reject missing units and negative or nonfinite limits. Compare equivalent units, exact fractions and magnitudes beyond host floating-point precision.    |
| Candidate completeness | Preserve repeated equal limits through resolution. Distinguish zero Entries from an unread or unresolved body.                                           |
| Target identity        | Resolve aliases and reject a repeated pair. Substitute the wrong kind or Version and ensure it cannot satisfy the required Basis.                        |
| Establishment          | Distinguish a missing prerequisite from an entered Refusal. Expose no partial Definition. Fail one use while preserving an independent valid use.        |
| Composition            | Exercise a constituent Invariant and a target unreachable in this selection. A path that ends at Input must not invalidate a valid selection.            |
| Reuse                  | Change each absence in Section 5.13 independently. Compare the affected observations with clean formation after adding a target or changing its Version. |

Prove that arbitrary user memory is never reported as governed. User code requires no embedded
Capacity machinery. Vary the physical layout while holding the governed observations fixed.

### 7.2. Occupancy and Lifetime

| Case                           | Required check                                                                                                                      |
|--------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| No Entry, zero and exact limit | Distinguish absence from zero. Permit equality and block the next positive increase. Test arithmetic near the representation limit. |
| Repeated application           | Split and fuse workers. Preserve the two distinct outcomes in Section 4.1. Repeat across independent Flows.                         |
| Slab placement                 | Reverse allocation order in Section 4.2.1. Vary spare space without changing the assigned extents.                                  |
| Escaping view                  | Compare an independent copy with a view that prolongs retention. Prevent an unsupported future handoff before granting access.      |
| Shared storage                 | Compare overlapping views with equal independent copies. Release one consumer while another still reads.                            |
| Peak                           | Exercise the old and new generations together. Deny a temporary excess even if final occupancy fits.                                |
| Transfer                       | Repeat Section 4.4.3 without allocating. Verify that a stopped transfer changes neither holder.                                     |
| Delayed release                | Fail a close, reuse an address and deliver a duplicate old report in separate tests. Check exact attribution after cancellation.    |
| Budget interaction             | Repeat Section 4.7 and the three requests in ADR-0051 Section 4.11. Preserve both independently established Stops.                  |

### 7.3. Concurrent Histories

Compare each affected boundary with an independent execution of the governing rules. Include
every required observation in the comparison. Vary reporting order separately from effect order.

| Interference           | Required check                                                                                                                                         |
|------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| Transfer during a read | Reject both mixed totals in Section 4.11.1. Race final release against acquisition of a new reader.                                                    |
| Stale conclusion       | Change occupancy in both directions. Recheck conclusions of shortage and room. Test an unreported holder.                                              |
| Joint excess           | Force two readers to see the same room before either increase. Also exercise the three-way conflict in Section 4.12.1.                                 |
| Partial preparation    | Pause between two limit checks. No tentative hold may produce a false Capacity Stop elsewhere.                                                         |
| Independent Stops      | Reverse discovery order in Section 4.12.2. Compare all attributed Stops in Section 4.13.2 and the resulting Failure sets under ADR-0057.               |
| Missing order          | Vary worker priority. Neither a winner nor a Stop can be inferred from the race.                                                                       |
| Recovery               | Stall a credit holder and interrupt a transfer. Exercise a late writer after reassignment. Verify cleanup progress and the cost of discarded attempts. |

Check memory visibility and backing lifetime separately from the sequential comparison.
A correct final counter cannot establish that every intermediate read was safe.

### 7.4. Judgment and Observation Integrity

| Case                 | Required check                                                                                                                                                          |
|----------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Repeated target      | Reproduce G1. Observe three judgments for two Entries and one prevented change. Verify each stored limit against D1.                                                    |
| Change identity      | Duplicate a report and retry a comparison. Then issue a fresh equal request after release. Only the latter introduces a new growth judgment for that subject and Entry. |
| Insufficient grounds | Exercise all three bounds in Section 4.11.2. An undecided comparison establishes neither result.                                                                        |
| Physical failure     | Fail acquisition after every limit fits. Keep the judgments separate from the actual effect. Never convert an actual overrun into a Stop.                               |
| Independent readers  | Restart one peak observation while another continues. Preserve the first interval's result and the uninterrupted peak.                                                  |
| Lifetime             | Change Worlds after a Stop. Deliver a prior report during cleanup and fail a later release. Check the original use and each actual boundary.                            |
| Exhausted space      | Exercise a full limit and zero. Verify required handoff and cleanup without a hidden deduction or circular permission.                                                  |

---

## 8. Deferred Decisions

Canonical identity bytes remain open. Align the older Capacity placement in ADR-0046,
ADR-0047 and ADR-0051 with Section 3.1 when those documents are revised.

Section 3.2 sets the control criterion. Which memory produced by transformed user realization
meets that criterion in V1 still requires a separate determination.

Consider a further quantity only if its resource meaning survives changes in realization.
Its contract owner must define the amount held at a given boundary and when responsibility
begins and ends. Growth must be controllable before excess. Storage Occupancy remains a
candidate if contract-owned retention can be defined independently of file or database
representations, including after interrupted cleanup.

An Interface total, a cooperating group or a Whole Machine limit would require an explicit
governing relation. It must identify which actual Flows participate together and for how
long. Sharing a World or process supplies no such relation. Consider a limit on simultaneous
Flows only after this scope exists. Any Governance involvement must respect ADR-0056's
Policy-World selection boundary.

A separate limit on Budget processing requires an independently attributable holding and
a noncircular check. Failure and Diagnostic targets likewise require their owning laws to
establish eligible boundaries and responsibility. V1 assumes none of these targets.

A separate ADR will define general multi-threaded execution and deterministic admission
ordering after the one-dimensional contract set is complete. Sections 4.11–4.13 specify the
Capacity obligations any such protocol must preserve.