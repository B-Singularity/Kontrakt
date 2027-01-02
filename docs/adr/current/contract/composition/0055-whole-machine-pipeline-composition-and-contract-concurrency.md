# ADR-0055: Whole Machine, Pipeline Composition, and Contract Concurrency

## Status

Accepted

## Date

2026-08-12

## Related

- `../../../../the-most-important-thing/what-contract-is.md`
- `../../../../todo/verification/kontrakt-verifier-implementation-plan.md`
- ADR-0056: Governance Contract, Policy-World Control, Whole-Machine Coordination, and Selection Boundary
- ADR-0054: Policy Contract, Explicit Operating Policies, Self-Contained Contract Worlds, and Interface Binding Boundary
- ADR-0053: Version Contract, Sovereign Contract Revision History, and Realization Boundary
- ADR-0052: Capacity Contract, Explicit Safe Operating Memory Limits, and Realization Boundary
- ADR-0051: Budget Contract, Explicit Allowance, Contract-Scoped Resource Limits, and Backend Realization Boundary
- ADR-0050: State, State Transition, Explicit State Machine Manifest, and the State-Machine Axis
- ADR-0049: Flow Contract Processing — Fact, Invariant, Publication, and Output Presentation
- ADR-0048: Flow Contract Processing — Boundary Refinement and Core Entry
- ADR-0047: One-Dimensional Contract Presentations, Pipeline-Slot Selection, and Backend Realization Boundary
- ADR-0046: IDL-First Interface Contract Frontend, Generated Host Interface, and Operation Realization Boundary
- ADR-0045: Contract Pipeline Package Architecture, Explicit State-Machine Axis, and Compiler Realization Mirror

---

## 1. Context

One Definition can govern several Pipelines that never call each other. When the Definition changes,
the compiler needs to identify every affected position, including those that have never been used.
During execution, a consumer may need to find a Flow that still uses an earlier Definition.

Each Pipeline supplies its own judgments. Contract meaning remains explicit and independent of the
State Machine axis. Neither derives its authority from execution.

---

## 2. Problem

A list of observed calls omits unused positions. The current configuration alone can omit continuing
Flows. Even when both sources are complete, several paths can lead to the same use.

A consumer needs to account for the full scope of a question without giving one Pipeline authority
over another. The same boundary applies when independent Cores exchange material.

---

## 3. Contract Decision

### 3.1. One-Dimensional Contract Processing

The established Contract Pipeline remains immutable throughout a Flow. Each one-dimensional Contract
Authority owns its judgment. For a given Contract World and established State, the same contractual
input must yield the same contract-visible result under the same applicable Contract material and
required order (Section 3.5).

One Operation remains one explicit contractual interaction. A realization may divide its work into internal steps
or combine steps when that preserves Contract meaning. Neither choice creates an Operation or a Contract stage.
Internal calls and transport steps cannot by themselves start another Flow or establish Whole Machine meaning.

Physical contention alone creates no Contract obligation. A schedule cannot impose a Contract order
or merge Flows. Thread scheduling and synchronization belong to realization. This ADR introduces
no separate concurrency model for one-dimensional Contracts.

A Contract Pipeline is one-way and acyclic. External material enters only through the Input Airlock. Material
cannot return to an earlier stage and may leave the Core only through Publication / Output.

A Pipeline cannot inspect another Pipeline's internals or communicate directly with it at the
Contract level. Section 3.4 governs connections through explicit surfaces.

### 3.2. Core Engineering Guidance

A Core is the contract scope in which the Contracts that describe one machine are brought together.

The designer chooses the Core boundary according to the purpose of the machine. Neither Contract theory
nor implementation structure settles that choice. Three questions guide the decision.

- Do these Contracts still make sense as parts of the same machine?
- Are these Contracts still aligned with the purpose of that machine?
- As the machine changes, does the Core still describe one understandable machine?

A difficult answer calls for another look at the machine. The designer may have misunderstood it or placed a
Contract in the wrong Core. The purpose may need clarification, or a second machine may be emerging. None of
these possibilities requires a split. Revisit the questions as new Contracts become explicit.

### 3.3. Interface and Core

An Interface is a Contract for a relationship. It can serve as an authoring surface for a Core because it
gathers the Operations and Contracts that serve that relationship.

One Interface may expose most of a Core. Another may expose only a small part. A Core can participate through
several Interfaces, so neither their number nor their shape determines the identity or boundary of the Core.

### 3.4. Whole Machine

A Whole Machine exists when independent Cores participate in a larger machine purpose.

**Each lawful entry into an Interaction starts one Flow through one Contract Pipeline.**
An external request alone creates no Flow. The entry rule also applies when the Interaction
omits Input (ADR-0051 Sections 4.1 and 4.3).

If Input refuses the material, the Flow has already begun. Admission never enters. If Admission
instead refuses to continue after Input succeeds, the Flow still counts even though the Operation
never enters.

Only the Contracts applicable at a Flow's boundaries govern its progress. Attribute each refusal
to the judgment that made it. A judgment that never entered has no result. Interruption alone
establishes neither success nor refusal. Report a Failure only when its authority establishes it.

Published material re-entering the same Core or entering another Core passes through the
recipient's Input boundary as fresh external material. The receiving Flow must satisfy its own
entry conditions. Later material cannot extend or modify an admitted Flow.

At the Contract level, Pipelines neither wait for one another nor join their executions.
The backend handles transport and aggregation, including any waiting or buffering needed to
coordinate producers.

Where Input applies, the boundary judges the material it receives under that Contract. A single
producer or any combination of producers may supply it. Producer identity and count matter only
when explicitly declared as Contract material. The same rule applies to other provenance, including
upstream topology. Neither arrival order nor physical waiting carries Contract meaning unless
the Contract expressly gives it that meaning.

**Whole Machine composition is acyclic and connects only explicit Contract surfaces.** A cross-unit Basis Binding
under ADR-0063 Section 8.9 needs a law that establishes the connection. Observing a transfer cannot supply that
law. It grants no access to another Core's internals and cannot turn its private material into a source for
a Required Basis (ADR-0077 Section 14.8).

### 3.5. Contract Independence and Concurrency

**Independence concerns who decides.** Two uses interfere when one constrains what the other may
observe or establish. An explicit joint condition can therefore constrain several Flows while
each authority retains its own judgment (ADR-0091 Section 10).

A joint obligation must identify its participants and what each owes. The conditions must hold
together at the boundary where the proposed change takes effect. Two changes can each preserve
a shared limit when assessed alone and exceed it together. Separate permissions cannot justify
that combination.

Where order affects a required observation, the governing Contracts must specify which uses
precede others. A partial order suffices. Without the necessary rule, the affected composition
is inadmissible. A backend cannot fill the gap by choosing whichever request finishes first.

Reordering is lawful only when it preserves every required observation and its attribution.
For example, suppose only one of two requests can establish the same target State. Selecting
the other request would change who succeeded even though the final State would be identical.

---

## 4. Whole World Contract

### 4.1. Meaning and Authority

**Whole World is the Contract for combining observations across a machine's Pipelines.**
Whole Machine determines which Pipelines participate. Each source retains authority over the meaning
and permitted use of its information, whether Whole World refers to it or carries it directly.

For example, an Application identifies the Definition that governed it. Whole World can count the
distinct Applications of that Definition across several Pipelines. Access to the count does not extend
the consumer's authority. Whole World cannot select a Policy or direct execution.

Combining State observations cannot merge Machine Applications or extend a Flow's authority to
request a movement. An operating condition may outlast a Flow. A retained observation alone cannot
establish its current State or give Whole World control over later Transitions (ADR-0056 Section 9.3).

### 4.2. Configuration and Active Use

The inventory includes every Pipeline in the identified configuration. Existing IDL and assembly
information suffice wherever they establish membership. No separate Whole World declaration or
duplicate declaration of a relation is required. If the machine boundary is uncertain, only the
established scope can support a claim of completeness.

A configured settlement Pipeline belongs to the inventory even if it has no callers. Reachability and
membership in a Governance Scope cannot determine the inventory.

| Subject                   | Basis                                                                                               |
|---------------------------|-----------------------------------------------------------------------------------------------------|
| Configuration membership  | The Pipeline occupies a configured position, even if only one Policy uses it.                       |
| Eligibility for a new use | The conditions governing that use determine whether it may begin, where that judgment is available. |
| Current activity          | At least one Flow is in progress. An earlier use can continue after new uses have been barred.      |

Production and test can run the same configuration independently. A production count covers production
uses wherever they run. A shared build or deployment does not bring test uses into that count.

An interaction with a bank establishes only the exchange supported by evidence at the boundary.
The bank's internal Pipelines remain outside the payment machine. The bank may expose further information
under an explicit Contract while retaining authority over its own configuration.

### 4.3. Scope of Observation

Each finding retains its source and the subject it concerns, even when the combined answer is incomplete.
The following observations apply equally to information supplied by additional subsystems. They do
not require detailed tracing of every Flow.

| Area                    | Observable relation                                                                               |
|-------------------------|---------------------------------------------------------------------------------------------------|
| Composition             | Membership of Pipelines in Cores and the Interfaces exposing their Interactions.                  |
| Contract use            | Positions governed by a Definition and uses that require a particular result.                     |
| Realization             | Artifacts implementing an obligation and Pipelines covered by an analysis or verification result. |
| Governance              | Pipelines within a Scope and uses that acquired a particular Binding.                             |
| Execution               | Participating Flows and the calls or transfers between their uses.                                |
| State                   | Machine Applications associated with each use and the State observed for each Application.        |
| Resources               | Budget and Capacity limits applicable to a use and the measurements covering it.                  |
| Failure                 | Uses that incurred a Failure, with the supporting evidence and confirmed effects of each Failure. |
| Subsystem participation | Pipelines served by a subsystem and its role in each.                                             |

### 4.4. Obligation and Application

A configured position refers to its Definition through the existing binding. An actual use retains
its own attribution, including the applicable Version. The current selection cannot establish which
Binding governed an earlier use of the same Operation.

A complete comparison accounts for both sides. An obligation remains in scope when no corresponding
use has been confirmed. An observed use remains in scope when its governing obligation is unknown.
A missing match alone establishes neither compliance nor a violation.

If a Binding requires one Policy and execution evidence indicates another, both claims retain their
origins. Report order cannot settle the disagreement. Optional telemetry cannot replace required evidence.

### 4.5. Contract Relations and Execution Evidence

A relation keeps its meaning when viewed from either participant. A reverse lookup preserves the
original direction and each participant's role. The same participants may have several distinct
relations.

| Grounds                 | Limit of the claim                                                                                              |
|-------------------------|-----------------------------------------------------------------------------------------------------------------|
| Resolved declaration    | Identifies the declared relation. A candidate alone cannot show that the relation was established.              |
| Established material    | Supports the particular relation established by its owner. Membership alone adds no obligation between members. |
| Implementation analysis | Describes possible behavior under the assumptions of the analysis.                                              |
| Execution evidence      | Supports the particular uses and events observed within its coverage.                                           |

Where two independent grounds each establish a relation, withdrawing one leaves the other intact.
After the last ground ceases to apply, the earlier finding alone cannot establish continued validity.

A path from Order through Payment to Settlement establishes no direct call from Order to Settlement.
All conditions along the path must be compatible, even when different sources establish its links.
For example, two links cannot require mutually exclusive Policies for the same use and hold together.
Different uses may have different Contract Worlds unless the applicable Contracts require a shared one.

The path alone establishes neither causal order nor Failure propagation. A cycle in implementation
calls may be reported without admitting a cycle under Section 3.4.

Compatible Output and Input shapes alone cannot establish a transfer.
The Contract must support any claim about a declared connection. To report actual delivery, link the particular
publication to the receiving use through execution evidence. One result can have several recipients.
A recipient may use several results. Keep each supported connection without merging the Flows.

### 4.6. Joint Obligations

An obligation applies to its original group under the conditions established for that group.
Suppose an explicit joint obligation limits three participants to ten units in total.
Each uses four units. Every pair stays within the limit, yet the group uses twelve. Pairwise
findings suffice only if they establish the whole obligation under the same conditions.

The groups `{Order, Payment}` and `{Payment, Settlement}` share an Interface. Their overlap creates
no joint obligation between Order and Settlement. It establishes neither a common Binding nor
participation in the same purchase. A shared Definition alone cannot establish a common resource
limit or a shared Machine Application.

### 4.7. Occurrence Identity and Counting

The question determines what to count. Each source determines whether its reports concern the
same occurrence. Count it once, however many paths lead to it. Equal values from distinct
occurrences count separately.

**Count Flows by entry under Section 3.4.** A worker handoff or an internal retry continues the
same Flow. A retry that enters a new Interaction adds a Flow. For recovery, use the responsible
authority's determination of continuity. The name of the attempt cannot settle the count.

A producer and a recipient that each enter an Interaction contribute two Flows. Observing their
connection adds none. If the observation itself runs as a separate Interaction, its entry counts
in any scope that includes it.

For example, Metric reports 40 ms for each of two Flows and repeats the first report. The two
individual durations sum to 80 ms. Counting every report gives 120 ms. Counting distinct values
gives 40 ms. None of these totals establishes elapsed time across both Flows.

Whole World can count members that satisfy a condition. It may combine measurements only as Metric
permits for the relevant interval. A missing measurement cannot count as zero. A peak below a
Capacity limit cannot disprove a Failure that prevented an increase.

### 4.8. Coverage and Partial Evidence

One confirmed use establishes presence. Absence and exact totals require evidence covering every
eligible subject in scope. The records found so far cannot by themselves establish that coverage.

Partial results must account for relations across their boundaries. Two counts of distinct uses
cannot settle the combined count if the overlap is unknown. A report of uncertain origin cannot
be assumed to duplicate another or to identify a new use.

A valid summary can establish an exact total without identifying every member, even when one
source is unavailable. Where the summary falls short, further authorized evidence is needed to
extend the conclusion.

Incomplete evidence settles a question under two conditions.

1. At least one state satisfies the relevant evidence and the terms of the observation.
2. The conclusion holds in every such state.

Otherwise the affected conclusion remains open. A delay or conflict elsewhere leaves an
independently established finding intact. Section 4.15 defines what the answer can still guarantee.

### 4.9. Disclosure Boundary

A finding about Payment may depend on Settlement when both share a limit. The judgment must cover
the full obligation even if the consumer cannot inspect Settlement. A finding about the visible
members alone cannot stand for the group.

Disclosure is limited to what the consumer may learn, including what follows from an absence claim
or a combination of answers covered by the applicable rules. For example, suppose eight Pipelines
are active. Excluding Payment leaves seven at the same instant. Releasing both counts reveals
Payment's activity even if neither answer names an active Pipeline.

An earlier disclosure grants no permission for a later one. The applicable authority determines
whether further disclosure remains permitted, even when the original observation is still valid.
A withheld finding can be conclusive. Neither withheld information nor missing evidence establishes
absence. The reason for withholding a finding is subject to the same disclosure boundary.

### 4.10. Consistent Observation

**An exact current answer must hold at one common point between the request and the response.**
The reported values must hold together with the membership and relations on which they depend.

Suppose B starts before A ends. A reader sees B inactive before it starts and A inactive after it ends.
Both readings are accurate. Reporting that neither was active would describe a state that never occurred
during the observation if at least one was active throughout.

When one current observation spans several responses, all parts must agree at a common point
between the original request and the first response. Every page must agree with the count and
the original membership. If the original observation can no longer be continued, a fresh request
cannot supply its missing pages.

Independent requests may describe different points. **All answers must fit a single history**
consistent with the actual source changes. Each observation must fit its own request interval.
Overlapping requests need not take effect in the order they began.

Suppose an idle machine starts one Flow that remains active. Once a current answer confirms
activity, a request made after that response cannot report inactivity while the Flow stays in scope.

A coherent copy can still be too old to answer a current question. Distinguish a past observation from a
claim about an interval. When the question asks whether two uses physically overlapped, the evidence must
support that overlap. The order in which reports arrived cannot establish it.

The answer describes what was observed. The authority responsible for a later action determines whether
the conditions required at the point of effect still hold.

### 4.11. Continuity Across Changes

Use the start and end established for each subject by its source. A group's activity can continue
without a single use spanning the interval. If B starts before A ends, the group stays active
across both uses even when A and B are separate Flows. Equal counts before and after a change
cannot establish continuity between the two observations.

Removing a Pipeline from the current configuration does not end a Flow already in progress. A question
about active uses in the machine must still account for that Flow while it belongs to the requested scope.
A prepared replacement does not show which configuration took effect.

For example, a Flow that acquired one Binding can continue under it while a later Flow acquires its
successor (ADR-0056 Section 4.11). The resource itself needs separate evidence. A shared Operation
name cannot establish a common limit, and a change of Binding does not rule out continued use of the
same resource.

Returning to an earlier configuration does not establish uninterrupted use. A relation can also remain
relevant after a participant finishes. A recipient may still be processing a result after its producer
has completed. Preserve the attribution needed for the promised observation without requiring a complete
history of every Flow.

### 4.12. Observation Dependencies

**The judgment determines what the consumer needs.** Access to Whole World gives no general
permission to read every source. Where a qualified local observation suffices, the judgment
must not depend on establishing a view of the entire machine. The consumer may obtain that
observation directly from its source.

| Scope      | Question                                                                    |
|------------|-----------------------------------------------------------------------------|
| Judgment   | Which subjects does the conclusion concern?                                 |
| Evidence   | What information is sufficient to establish it?                             |
| Disclosure | What may this consumer learn from the answer?                               |
| Dependency | Which changes could affect the conclusion or the validity of its grounds?   |
| Use        | For what purpose and for how long may the consumer rely on the information? |

For example, a valid summary of a shared limit may settle the question about Payment in Section 4.9.
The judgment depends on the summary covering the whole group. It need not depend on access to each
member's records. A change that invalidates the coverage matters even if the reported value is unchanged.

A broader physical read cannot enlarge the consumer's rights or the judgment's dependencies.
Sharing a delivery path creates no duty to observe unrelated material at the same point or to
retain it. A change or delay confined to that material cannot invalidate the finding.

### 4.13. Observation Lifetime

An established observation can remain true of its original point after it ceases to be current.
Whether it is still available and whether it may still be disclosed are separate questions.
Preserve sufficient evidence for as long as the promised observation requires it. When the promise
ends, the earlier finding stands. Any later use must qualify on its own terms.

**Protection follows actual use.** A reader must be able to finish each authorized access safely.
Its last use of a source can precede completion of the calculation or delivery of the answer.
Keeping a self-contained result creates no duty to retain all its sources. If a later page still
needs source material, that access must remain authorized and the material protected while in use.

Each new reader must qualify independently. Suppose readers continually overlap, but only the
first needs an older source. Once its last use ends, later readers inherit neither its access
rights nor its need for protection. If no other obligation requires that source, it must become
eligible for release even while those readers continue. The backend chooses how to reclaim storage.

### 4.14. Required and Additional Observations

Under supported conditions, a realization must complete each required observation for an
authorized consumer with the stated guarantee. Repeatedly returning an inconclusive answer
or retrying indefinitely fails this obligation.

| Required observation | Guarantee                                                                                               |
|----------------------|---------------------------------------------------------------------------------------------------------|
| Configuration        | Identify every Pipeline in the specified machine configuration, including unused positions.             |
| Contract application | Identify the exact governing relations at those positions under their applicable conditions.            |
| Actual use           | Preserve the exact attribution of each use and its results under Section 4.4.                           |
| Current activity     | While the identified machine is operating, determine whether it has any active Flow under Section 4.10. |

One continuing Flow suffices to establish activity, even after removal of its Pipeline. A negative
answer must cover every location where a Flow of that machine could still be active. Silence from
one location cannot establish inactivity, though a valid summary covering it may suffice. An idle
machine can still have cleanup in progress or resources awaiting release.

The following observations are optional unless an applicable Contract requires them. In that
case, its guarantee applies within the scope it specifies.

- An exact current count or complete list of active Flows.
- Live aggregates for arbitrary subsets or an exact machine-wide total for a resource.
- Detailed call histories or reconstruction of State at an arbitrary earlier point.

Exact attribution of a use requires no permanent history of all uses. Section 4.13 governs how
long each promised observation must remain available.

### 4.15. Result Guarantees

State what the evidence establishes for each conclusion. One answer can settle a question about
presence while leaving the exact count open.

| Result                | Meaning                                                                                    |
|-----------------------|--------------------------------------------------------------------------------------------|
| Exact conclusion      | The evidence settles the question at the stated scope, including absence when established. |
| Confirmed part        | The reported members or relations are established. Others may exist.                       |
| Guaranteed bound      | Every possibility consistent with Section 4.8 respects the stated lower or upper limit.    |
| Estimate              | The value is approximate and carries no implied guarantee of a bound.                      |
| Unresolved conclusion | The available evidence does not settle the requested claim.                                |

Suppose a group has three Pipelines. Each pair contains at least one active member at the same
point. Two inactive members would contradict one of those findings. At least two Pipelines are
therefore active, and all three could be. The evidence identifies no particular active member.

A weaker answer cannot fulfill a stronger promise. If an observation fails, report that outcome
separately. It establishes neither a Failure of the observed use nor its absence. Section 4.9
governs disclosure of each finding.

---

## 5. Contract and Implementation Boundary

### 5.1. Compiler and Runtime Attribution

One obligation can apply at several sites, and a shared validator can serve several obligations.
Preserve each obligation's connection to the work that implements it and the evidence that
verifies it. Sharing code cannot extend a proof beyond the uses its assumptions cover.

When a static proof makes a runtime check unnecessary, retain the obligation and identify the
proof that justifies the omission. Generating an artifact does not establish that it ran.
Identify the artifact used for a particular Application or result only when execution evidence
supports that attribution.

Relating compiler products to execution does not bring runtime history into the Canonical Contract World (ADR-0063
Section 10). A build or Query dependency cannot establish a Contract relation (ADR-0063 Section 8.10).

Physical execution cannot supply missing Contract meaning, even when timing or communication
patterns make a relation appear inevitable.

### 5.2. Representation Freedom

A Whole World answer is a logical result. It requires neither a separate IR nor a second record of each Application.
Use existing source protocols where they apply (ADR-0071 Section 8.9 and ADR-0063 Section 11). A backend may
share source material or copy selected information for efficient access. Rebuilding or discarding a copy
cannot alter the underlying relation.

How sources divide information cannot restrict which questions may be asked across them.
Neither loading the entire machine nor collecting optional details continuously is required.
A derived copy acquires no independent authority.

Whole World is responsible for the conclusions drawn from combined observations. Each source
remains responsible for its own judgments. The implementation chooses how to obtain and maintain
the answer within the limits of Sections 4.12–4.15.

### 5.3. Preservation Under Change

For the same question and valid evidence, any change in the physical distribution of information
must preserve the result of a complete evaluation. Transferring responsibility for a continuing use
cannot duplicate it or make it disappear. Sources may have independent lifetimes as long as
each required observation remains possible.

This rule applies to every answer exposed during selective, incremental or parallel evaluation.
Account for the combined effect of concurrent changes. If a Pipeline joins a group as its first
Flow starts, comparing each change only with the old state can miss the new active member.

Apply each change to the use and scope it concerns. A delayed withdrawal of an earlier Binding
cannot withdraw its successor. After a handoff, a former owner's report may establish an earlier
event. Its arrival time gives it no authority over the current answer.

Cancellation alone neither erases an established effect nor establishes a pending result.
A late completion from an earlier attempt cannot supersede a valid current answer merely
because it finished last.

### 5.4. Reuse

Equal results need not have the same grounds. Reuse requires the producer's assumptions to remain
valid for the requested observation. A change to a shared artifact can affect one proof while
leaving another valid. Assess each use against its own dependencies under Section 4.12.

A local compiler request cannot silently widen the scope of an analysis (ADR-0075 Sections 11–15).
Internal compiler dependencies remain with their producers.

### 5.5. Distributed Realization

Appendix A records implementation threats. No entry creates a Contract obligation. The design for each
distributed backend must identify the threats that apply to its architecture and document concrete responses.
The backend may choose any mechanism that preserves the Contract. Even a necessary safeguard confers no
Contract authority.

This ADR defines no independent Lifecycle Contract. The backend manages the execution lifecycle from startup
to shutdown. It chooses how to checkpoint or recover locally and when to restart or resume work within the
applicable Contracts.

---

## 6. Deferred Decisions

Sections 3 and 4 govern composition and observation wherever the participating machine is identified.
The following decisions remain open.

| Area                    | Remaining decision                                                                                                    |
|-------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Machine identity        | What additional criteria fix the machine boundary when the configuration is ambiguous?                                |
| Cross-Core composition  | Which connections, if any, require declarations beyond the existing Interfaces?                                       |
| Authority               | What additional material may cross Core boundaries, and who may authorize its use?                                    |
| Continuity              | Which collaborations require a common Contract World or continuity across a change of World?                          |
| Additional observations | Which uses require historical access or stronger coverage than Section 4.14, and for how long?                        |
| Physical separation     | What does separation require when the Contract itself demands it?                                                     |
| Governance              | Can retry or isolation trigger Governance or alter Contract World selection? Does circuit breaking or failover do so? |
| State across Flows      | Which authority, if required, governs a continuing subject and its movements across Flows (ADR-0056 Section 9.3)?     |
| Distributed realization | Which backend design will address the applicable threats in Appendix A?                                               |

Settle each Contract obligation before choosing its realization.

---

## Appendix A. Distributed Whole Machine Realization Threat Inventory

### Prohibited Contract Compositions

Section 3.4 excludes a collaboration that returns to an earlier stage or depends on its own
result. A cycle in implementation calls alone cannot establish either violation.

- Repeated collaboration cycle
- Dependency cycle

### Delay and Omission in Execution and Observation

Acyclic composition cannot guarantee timely delivery. Each applicable case requires backend review
under Section 5.5.

| Situation                      | Threat to the observation or execution                                                   |
|--------------------------------|------------------------------------------------------------------------------------------|
| Causal dependency arrives late | A decision appears complete before evidence of a required predecessor arrives.           |
| Late event after transition    | A report about an earlier condition is applied to the current State.                     |
| Late material                  | Delayed material is treated as absent or attributed to a later use.                      |
| Missing fan-in participant     | A result is presented as complete while a required contribution remains unaccounted for. |
| Join waits on absent stream    | The backend waits indefinitely for a contribution that will never arrive.                |
| Idle input stalls progress     | Silence on one input blocks a required answer or is mistaken for evidence of completion. |

### Deferred to Governance Review

The following situations are not decided by ADR-0055. ADR-0056 may consider only whether they expose an explicit
Governance trigger or Contract World selection. Their resilience mechanisms are not defined here.

- Retry storm
- Multi-layer retry amplification
- Synchronized retry
- Recovery from degraded mode
- Nested retry policies

### Deferred to Backend Lifecycle Work

- Crash-recovery failure
- Long process pause
- Runtime stall
- Pause across a deadline
- Deadlock
- Livelock
- Starvation
- Restart with lost volatile state
- In-flight state loss
- Incomplete graceful shutdown
- Startup dependency failure
- Overlapping maintenance
- Instance replacement
- Recovery replay
- Crash-stop failure
- Local durable-storage failure
- Durable-storage latency
- Persisted-state corruption
- Snapshot restore
- Log replay duplication
- Log truncation after failover
- Rollback after migration
- Checkpoint failure
- Checkpoint timeout
- Restore replay

### Communication and Reachability

| Situation                              | Threat to preserve Contract meaning against                                                                                         |
|----------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| One Core becomes unreachable           | A realization endpoint needed to carry external material to a declared Contract surface cannot be reached.                          |
| Full network partition                 | The selected distributed realization cannot transfer required external material across separated locations.                         |
| Partial partition                      | Some realization paths for required external material remain available while others are unavailable.                                |
| Asymmetric partition                   | A transfer path works in one direction while its acknowledgement or return path is unavailable.                                     |
| Intermittent connectivity              | A realization path repeatedly disappears and returns while material transfer or related work remains in progress.                   |
| Message loss                           | External material produced for a declared Input boundary is not delivered to that boundary.                                         |
| Unbounded or extreme delay             | External material reaches an Input boundary much later than the realization expected.                                               |
| Large latency variation                | Transfer and processing time varies enough to violate assumptions made by the distributed realization.                              |
| Duplicate delivery                     | The same external material is presented to an Input boundary more than once.                                                        |
| Message reordering                     | External material is presented in a different physical order from the order in which the realization emitted it.                    |
| Corrupted or truncated transfer        | Material presented at an Input boundary is incomplete or no longer represents the material produced for that boundary.              |
| Connection reset during an exchange    | The transport ends while the realization is still carrying material or a result across a Contract boundary.                         |
| Half-open connection                   | One realization endpoint treats a transport path as usable after the opposite endpoint is no longer usable.                         |
| Network black hole                     | A transport path accepts traffic but neither delivers the material nor returns a useful failure signal.                             |
| Congestion or bandwidth collapse       | A transport path remains present but cannot carry external material at the rate assumed by the realization.                         |
| Stale routing                          | External material is sent through a route that no longer leads to the realization currently bound to the intended Contract surface. |
| Stale service discovery                | The realization continues targeting an endpoint that is no longer bound to the intended Contract surface.                           |
| Misrouting                             | External material is presented to a live realization that is not bound to the intended Contract surface.                            |
| Reconnection to a replacement instance | A transport path reconnects to a replacement realization whose local execution context may differ from the previous endpoint.       |

### Participant Failure

| Situation               | Threat to preserve Contract meaning against                                                                |
|-------------------------|------------------------------------------------------------------------------------------------------------|
| Duplicate live instance | Two realizations concurrently believe they represent the same participant.                                 |
| Zombie participant      | An old instance resumes after another instance has already taken over its role.                            |
| Orphaned held state     | A participant disappears while another Core still treats its reservation, ownership, or session as active. |

### Time and Temporal Observation

| Situation                               | Threat to preserve Contract meaning against                                                               |
|-----------------------------------------|-----------------------------------------------------------------------------------------------------------|
| Clock skew                              | Different participants assign different wall-clock times to the same period of real execution.            |
| Clock drift                             | The difference between participant clocks grows while the Whole Machine runs.                             |
| Clock jump                              | A local clock moves forward or backward because its time source is corrected.                             |
| Time-source failure                     | A participant loses the source on which a time-sensitive guarantee depends.                               |
| Timeout ambiguity                       | A caller stops waiting even though the remote work may still be running or may already have completed.    |
| Deadline propagation error              | Different participants interpret the remaining time of one logical interaction differently.               |
| Lease-expiry ambiguity                  | An old holder may still act while another participant believes the lease has expired.                     |
| Event time differs from processing time | Material represents an earlier real event but is processed after newer events.                            |
| No natural global instant               | Facts observed from several Cores do not automatically describe one simultaneous Whole Machine condition. |
| Inconsistent snapshot time              | Different parts of one decision are observed at different logical moments.                                |
| Timestamp reuse or collision            | Two distinct events cannot be safely distinguished by time alone.                                         |
| Lost scheduled action                   | A time-triggered action disappears during failure, restart, or ownership movement.                        |
| Duplicate scheduled action              | Recovery or ownership movement causes the same logical timer action to fire more than once.               |
| Stale scheduled action                  | A timer fires after the condition that originally authorized it has already changed.                      |

### Interaction Identity, Retry, and Delivery Semantics

| Situation                             | Threat to preserve Contract meaning against                                                                              |
|---------------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| Retried interaction                   | One logical request produces several physical attempts.                                                                  |
| Duplicate request                     | The same logical interaction reaches a participant more than once.                                                       |
| Ambiguous interaction identity        | Participants cannot tell whether two attempts represent the same contractual interaction.                                |
| Reused interaction identity           | An identifier is recycled and an old attempt is confused with a new interaction.                                         |
| Delayed duplicate                     | An old duplicate arrives after a newer interaction has already changed the machine.                                      |
| Response loss after success           | The remote side completes successfully but the caller never receives the success result.                                 |
| Failure response after remote success | The caller observes failure even though the callee has already established an effect.                                    |
| Client abandonment                    | The caller stops caring about the result while the remote work continues.                                                |
| Cancellation race                     | Cancellation and successful completion cross so that each side can observe a different terminal story.                   |
| Hedged execution                      | Several concurrent attempts race to complete one logical interaction.                                                    |
| Duplicate side effect                 | Repetition creates an effect that cannot safely occur more than once.                                                    |
| At-most-once loss                     | Suppressing duplicates causes uncertain work to be discarded even when the original attempt may never have taken effect. |
| At-least-once duplication             | Retrying until acknowledgement allows the same effect to occur more than once.                                           |
| Exactly-once scope mismatch           | A subsystem provides exactly-once handling inside its own boundary while an external effect remains duplicable.          |
| Idempotency mismatch                  | One layer treats an interaction as repeatable while another layer does not.                                              |
| Deduplication-window expiry           | A very late retry arrives after the receiver has forgotten prior interaction identity.                                   |
| Deduplication-state loss              | Recovery removes the material needed to recognize a repeated attempt.                                                    |

### Ordering and Causality

| Situation                             | Threat to preserve Contract meaning against                                                      |
|---------------------------------------|--------------------------------------------------------------------------------------------------|
| Retry changes order                   | A later attempt overtakes earlier work after a communication failure.                            |
| Failover changes order                | A replacement participant observes or applies pending work in a different order.                 |
| Send order differs from receive order | A receiver observes interactions in another order than the sender issued them.                   |
| No global total order                 | Different participants can validly observe concurrent events in different orders.                |
| Cross-channel reordering              | Two communication paths preserve local order but not their order relative to each other.         |
| Concurrent valid interleavings        | Several orders are physically possible even though only some may preserve Whole Machine meaning. |
| Equal or incomparable timestamps      | Time metadata cannot establish the required order between two events.                            |
| Fan-out completion skew               | Several branches of one larger activity finish at different times.                               |

### Observation, Replication, and Consistency

| Situation                     | Threat to preserve Contract meaning against                                                                |
|-------------------------------|------------------------------------------------------------------------------------------------------------|
| Stale read                    | A participant observes an older value while a newer authoritative value already exists.                    |
| Replica lag                   | Different replicas of one participant expose different points in its history.                              |
| Read-your-writes violation    | A participant cannot immediately observe a write it previously completed.                                  |
| Monotonic-read violation      | A later read returns an older view than an earlier read.                                                   |
| Non-repeatable read           | The same observation changes while one larger decision is still being formed.                              |
| Fractured read                | Related values are observed from different committed versions and never existed together.                  |
| Cross-Core snapshot skew      | Facts from several Cores are individually valid but do not belong to one coherent Whole Machine condition. |
| Eventual-convergence delay    | Replicas are expected to converge but remain different long enough to affect Whole Machine behavior.       |
| Lost acknowledged state       | A participant reports success for material that later disappears after failover or recovery.               |
| Visibility before durability  | Another Core acts on state that has become visible but is not yet safely recoverable.                      |
| Durable state not yet visible | Recovery material exists while current readers still observe an older condition.                           |
| Stale cache                   | A cache preserves a value after the source authority has changed.                                          |
| Cache invalidation delay      | Different participants invalidate old material at different times.                                         |
| Different-replica observation | Two callers reach different replicas and receive mutually inconsistent views.                              |
| Incomplete global observation | No participant has enough current information to know the Whole Machine condition directly.                |
| Uncommitted observation       | One participant reacts to intermediate material that the producing side later abandons.                    |

### Concurrent Change and Cross-Core Invariants

| Situation                                | Threat to preserve Contract meaning against                                                              |
|------------------------------------------|----------------------------------------------------------------------------------------------------------|
| Optimistic conflict retry                | A conflict forces re-execution after the world has changed.                                              |
| Lost update                              | Two writers base changes on the same prior value and one change silently overwrites the other.           |
| Check-then-act race                      | A condition is true when checked but changes before the dependent action occurs.                         |
| Time-of-check to time-of-use gap         | A remote fact becomes invalid between observation and use.                                               |
| Write skew                               | Several changes are individually valid but jointly violate a rule.                                       |
| Conflicting state transitions            | Different interactions concurrently establish transitions that cannot both be part of one valid history. |
| Duplicate transition                     | Replay or retry applies the same logical movement more than once.                                        |
| Conflicting Fact establishment           | Several participants establish material that cannot all be authoritative together.                       |
| Cross-Core invariant violation           | Every Core satisfies its local law while their combined condition violates a Whole Machine law.          |
| Concurrent cancellation and completion   | One path terminates work while another establishes a successful result.                                  |
| Concurrent workflows on the same subject | Several Whole Machine activities contend over the same factual or state material.                        |
| Non-commutative changes                  | The final meaning depends on which valid concurrent change is applied first.                             |
| Conflict-resolution semantic drift       | A resolver picks a winner in a way that changes contract-visible meaning.                                |
| Stale lock holder                        | A participant continues acting after another participant considers its ownership expired.                |
| Ownership-transfer race                  | Old and new owners overlap or leave a gap while authority moves.                                         |

### Atomicity, Commit, and Recovery

| Situation                              | Threat to preserve Contract meaning against                                                                         |
|----------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Replay after uncertain commit          | Recovery repeats work because the previous final outcome is unknown.                                                |
| Partial commit                         | One Core establishes its part of a larger change while another does not.                                            |
| Uncertain commit result                | A participant cannot determine whether a distributed change committed or aborted.                                   |
| Coordinator failure                    | The participant coordinating a larger change disappears during the decision.                                        |
| Participant failure before decision    | One participant stops after receiving work but before the Whole Machine knows its outcome.                          |
| Participant failure after local commit | One participant has committed locally before the remaining participants finish.                                     |
| Commit acknowledgement loss            | Commit succeeds but the initiating participant does not receive confirmation.                                       |
| Recovery disagreement                  | Participants recover with different beliefs about the final decision.                                               |
| Blocking commit                        | Remaining participants cannot safely finish because a required decision-maker is unavailable.                       |
| Rollback failure                       | One participant cannot restore its prior condition after the larger activity fails.                                 |
| Partial rollback                       | Some effects are reversed while others remain established.                                                          |
| Compensation failure                   | A later compensating action fails after earlier effects have become visible.                                        |
| Compensation race                      | New work begins before compensation for earlier work has finished.                                                  |
| Non-invertible side effect             | An effect cannot be exactly undone even if the larger activity fails.                                               |
| External non-transactional effect      | A remote payment, notification, device command, or other side effect cannot join the same atomic boundary.          |
| State-and-message gap                  | Durable state changes without the related outbound material, or outbound material appears without the state change. |
| Cross-shard atomicity                  | One logical change spans independently owned partitions.                                                            |
| Transaction timeout during commit      | A caller reaches its time boundary while participants are still deciding the commit result.                         |

### Replication, Leadership, and Membership

| Situation                    | Threat to preserve Contract meaning against                                                                    |
|------------------------------|----------------------------------------------------------------------------------------------------------------|
| Failover data gap            | Work visible before failure is absent from the replacement leader.                                             |
| Split brain                  | Two groups independently behave as if each were the authoritative continuation of one participant.             |
| Multiple active leaders      | More than one realization accepts work under the same leadership role.                                         |
| No leader                    | A replicated participant remains available at the process level but cannot accept authority-bearing work.      |
| Stale leader                 | A former leader continues acting after leadership has moved elsewhere.                                         |
| Leader-election delay        | No participant can make progress while leadership is being re-established.                                     |
| Minority-side activity       | A participant separated from quorum continues serving work that the majority will not accept.                  |
| Quorum loss                  | Too few replicas remain mutually reachable to preserve the selected consistency or progress guarantee.         |
| Replica divergence           | Replicated histories cease to describe one state machine.                                                      |
| Follower lag                 | A replica remains alive but is too far behind to safely answer some observations.                              |
| Membership change            | The set of replicas or voters changes while the machine is running.                                            |
| Inconsistent membership view | Participants disagree about who currently belongs to the replication group.                                    |
| Reconfiguration overlap      | Old and new membership configurations are active during the same period.                                       |
| Replica join                 | A new replica becomes visible before it has caught up enough to preserve required meaning.                     |
| Replica removal              | A removed replica continues serving or accepting work.                                                         |
| Leader lease uncertainty     | A leader relies on time-based authority while another participant may already consider that authority expired. |
| Consensus liveness limit     | Required agreement may preserve safety while progress becomes impossible under the current failures.           |

### Partitioning, Sharding, and Ownership

| Situation                    | Threat to preserve Contract meaning against                                                  |
|------------------------------|----------------------------------------------------------------------------------------------|
| Hot shard                    | One ownership partition receives disproportionate load and becomes the limiting participant. |
| Uneven distribution          | Work or state is spread unevenly across partitions.                                          |
| Stale shard routing          | A request goes to the former owner after ownership has moved.                                |
| Duplicate ownership          | Two participants concurrently believe they own the same partition.                           |
| Ownership gap                | No participant currently accepts authority for a partition.                                  |
| Rebalance in progress        | Work arrives while ownership is being redistributed.                                         |
| Shard split                  | One ownership unit becomes several while interactions remain active.                         |
| Shard merge                  | Several ownership units become one while their histories differ.                             |
| Cross-shard ordering         | Related interactions span partitions that do not share one natural order.                    |
| Cross-shard invariant        | A rule depends on state held by independently updated partitions.                            |
| Cross-shard transaction      | One atomic requirement spans separate partition owners.                                      |
| Resharding with version skew | Ownership changes while old and new participants understand the material differently.        |

### Discovery, Topology, and Failure Domains

| Situation                                     | Threat to preserve Contract meaning against                                                       |
|-----------------------------------------------|---------------------------------------------------------------------------------------------------|
| Load balancer sends work to draining instance | New work reaches a participant that is intentionally leaving service.                             |
| Failover-target overload                      | Surviving locations cannot absorb the work redirected from a failed location.                     |
| Stale membership                              | A participant acts on an old view of which machines currently exist.                              |
| Inconsistent membership                       | Different Cores have different current membership views.                                          |
| Rapid membership churn                        | Participants repeatedly enter and leave before the system stabilizes.                             |
| Address reuse                                 | A network address now identifies a different realization from the one cached by a caller.         |
| DNS staleness                                 | Name resolution continues returning an old endpoint after placement changes.                      |
| Health-check false positive                   | A participant is declared healthy even though it cannot preserve the required machine meaning.    |
| Health-check false negative                   | A participant that could safely serve work is removed from participation.                         |
| Readiness mismatch                            | Operational readiness differs from the contractual condition required by another Core.            |
| Control-plane failure                         | Placement or membership control is unavailable while existing data-plane work may still continue. |
| Data-plane failure                            | Control infrastructure remains healthy while required machine interactions cannot proceed.        |
| Zone failure                                  | Many supposedly independent realizations disappear under one infrastructure failure.              |
| Region failure                                | A broad geographic failure removes several participants and communication paths together.         |
| Correlated failure                            | A common cause defeats several redundant participants at once.                                    |
| Shared dependency failure                     | Independent Cores fail together because they rely on the same hidden service or resource.         |

### Load, Capacity, and Failure Amplification

| Situation                      | Threat to preserve Contract meaning against                                                                 |
|--------------------------------|-------------------------------------------------------------------------------------------------------------|
| Participant overload           | A Core remains reachable but cannot process work within useful bounds.                                      |
| Queue buildup                  | Work accumulates faster than a participant can complete it.                                                 |
| Missing backpressure           | A faster producer overwhelms a slower consumer.                                                             |
| Backpressure propagation       | Pressure in one Core travels upstream and changes the behavior of otherwise healthy Cores.                  |
| Head-of-line blocking          | Slow work prevents unrelated work behind it from progressing.                                               |
| Thundering herd                | Many participants wake or reconnect together after one shared event.                                        |
| Connection storm               | Recovery creates a sudden surge of new connections before useful work begins.                               |
| Resource exhaustion            | CPU, memory, queues, sockets, file descriptors, or other finite resources are consumed by distributed work. |
| Load imbalance                 | Some realizations are overloaded while equivalent capacity remains idle elsewhere.                          |
| Slow consumer                  | One receiver cannot drain material at the rate it is produced.                                              |
| Unbounded buffering            | The system preserves incoming work by consuming memory or storage without a stable limit.                   |
| Bounded-buffer loss            | Work is dropped or rejected after a queue reaches its configured limit.                                     |
| Noisy neighbor                 | Unrelated work on shared infrastructure removes capacity needed by a participating Core.                    |
| Autoscaling lag                | New capacity arrives after overload has already changed Whole Machine behavior.                             |
| Scale-out warm-up              | Newly added instances exist but are not yet capable of carrying normal work.                                |
| Scale-in interruption          | Capacity removal terminates or relocates work that was still in progress.                                   |
| Cascading failure              | Failure or overload in one participant increases pressure until other participants fail.                    |
| Metastable overload            | The Whole Machine remains overloaded even after the original traffic spike has ended.                       |
| Capacity mismatch across Cores | One stage can admit work faster than the next required Core can safely accept it.                           |
| Fan-out amplification          | One admitted interaction creates enough downstream work to overload otherwise healthy participants.         |
| Straggler amplification        | Completion of a larger relation is dominated by its slowest required participant.                           |

### Version, Schema, Configuration, and Contract World Skew

| Situation                      | Threat to preserve Contract meaning against                                                        |
|--------------------------------|----------------------------------------------------------------------------------------------------|
| Rolling version skew           | Old and new realizations participate in the Whole Machine at the same time.                        |
| Contract version skew          | Collaborating Cores resolve different revisions of a Contract that must relate.                    |
| Operation-surface mismatch     | One participant expects an interaction that another version no longer provides or has changed.     |
| Fact-shape mismatch            | The same named material is represented under incompatible definitions.                             |
| Serialization mismatch         | Material can no longer be decoded or interpreted consistently across versions.                     |
| Data-schema skew               | Stored state has not migrated to the schema expected by every active participant.                  |
| Protocol negotiation mismatch  | Participants select incompatible versions or disagree about the selected version.                  |
| Configuration drift            | Equivalent participants run with different effective settings.                                     |
| Feature-selection skew         | A feature is active in only part of the Whole Machine.                                             |
| Policy World skew              | Participating Cores operate under incompatible Contract Worlds.                                    |
| Governance-selection skew      | Different parts of one intended Whole Machine believe different governing arrangements are active. |
| Stale Contract World cache     | A participant continues using a previously valid world after governance has changed it.            |
| Partial policy rollout         | Rules that should change together become active at different times.                                |
| Upgrade before state migration | New code interprets state that still has old meaning.                                              |
| Mixed replica versions         | Replicas of what should be one machine do not execute equivalent semantics.                        |
| Downgrade incompatibility      | A failed upgrade cannot safely return to the previous version.                                     |

### Availability and Degraded Operation

| Situation                 | Threat to preserve Contract meaning against                                                       |
|---------------------------|---------------------------------------------------------------------------------------------------|
| Partial availability      | Some Whole Machine functions remain possible while other required Cores are unavailable.          |
| Read-only degradation     | Observation remains possible while mutation can no longer be safely accepted.                     |
| Reduced-function mode     | The machine continues with a deliberately smaller set of guarantees or operations.                |
| Fail-open behavior        | The system continues despite being unable to establish a normally required condition.             |
| Fail-closed behavior      | The system rejects work whenever a required condition cannot be established.                      |
| Fallback semantic change  | A fallback path returns a different quality or meaning from the normal relation.                  |
| Stale fallback            | Cached or replicated material is used because the authoritative participant is unavailable.       |
| Alternate-region behavior | Failover reaches a location with different latency, capacity, version, or available dependencies. |
| Load shedding             | Some admitted or incoming work is deliberately rejected to preserve the rest of the machine.      |
| Brownout                  | Optional work is disabled so that required work can continue.                                     |
| Partial result            | A caller receives only the part of the larger result that could be established.                   |
| Best-effort completion    | The Whole Machine continues even though some participating obligations remain unresolved.         |

### Streaming, Event, and Queue-Based Realizations

| Situation                                   | Threat to preserve Contract meaning against                                                                    |
|---------------------------------------------|----------------------------------------------------------------------------------------------------------------|
| Out-of-order event                          | Event material arrives in a different order from its event-time order.                                         |
| Late event                                  | An event arrives after a window, decision, or state progression has already closed around its absence.         |
| Duplicate event                             | A broker, producer, consumer, or recovery path causes one event to be processed repeatedly.                    |
| Missing event                               | A consumer never observes material that another part of the system considers published.                        |
| Incorrect progress marker                   | A watermark, offset, or equivalent progress claim advances beyond material that may still arrive.              |
| Event-time and processing-time disagreement | Results differ depending on whether the machine reasons about when an event occurred or when it was processed. |
| External sink outside checkpoint boundary   | Internal exactly-once recovery does not prevent duplicate effects in an external system.                       |
| Consumer rebalance                          | Ownership of event partitions moves while records are being processed.                                         |
| Offset committed before effect              | Recovery skips work whose external effect never completed.                                                     |
| Effect completed before offset commit       | Recovery repeats work whose effect already occurred.                                                           |
| Partition-local ordering only               | Each partition has order while no equivalent global order exists across partitions.                            |
| Repartitioning                              | A change in partition ownership or keying changes where order and local state are maintained.                  |
| Backlog growth                              | Event processing falls behind real-world event production.                                                     |
| Poison material                             | One item repeatedly fails and blocks or destabilizes normal progress.                                          |
| Dead-letter divergence                      | Failed material leaves the normal flow and no longer participates in the same completion semantics.            |

### Security, Trust, and Arbitrary Faults

| Situation                          | Threat to preserve Contract meaning against                                                   |
|------------------------------------|-----------------------------------------------------------------------------------------------|
| Sender spoofing                    | Material appears to come from an authoritative participant when it does not.                  |
| Authentication disagreement        | Different Cores disagree about the identity behind one interaction.                           |
| Authorization skew                 | One participant accepts an action that another active policy would reject.                    |
| Credential expiry under clock skew | Participants disagree about whether a time-limited credential remains valid.                  |
| Replay attack                      | Previously valid material is presented again outside its intended interaction.                |
| Message tampering                  | Material is modified between authoritative production and consumption.                        |
| Compromised participant            | A participant deliberately or arbitrarily violates its expected behavior.                     |
| Equivocation                       | One participant sends incompatible claims to different peers.                                 |
| Arbitrary corrupted output         | A participant continues responding but produces invalid material rather than simply crashing. |
| Certificate rotation skew          | Some participants trust a new identity while others still require the old one.                |
| Secret rotation skew               | Authentication material changes at different times across the Whole Machine.                  |
| Revoked credential acceptance      | A participant keeps accepting authority after revocation should have taken effect.            |
| Cross-tenant identity mix-up       | Material from one tenant or authority domain is attributed to another.                        |
| Protocol downgrade                 | Participants are induced to use weaker semantics than the intended Whole Machine relation.    |

### Diagnostics, Attribution, and Audit

| Situation                                     | Threat to preserve Contract meaning against                                                                       |
|-----------------------------------------------|-------------------------------------------------------------------------------------------------------------------|
| Client reports failure while server succeeded | The two sides record different terminal outcomes for one interaction.                                             |
| Logs are temporally reordered                 | Unsynchronized clocks make diagnostic records appear in a misleading sequence.                                    |
| Missing telemetry                             | The observation system loses evidence from one participant or network segment.                                    |
| Duplicate telemetry                           | Retry or replay produces repeated diagnostic evidence for one underlying event.                                   |
| Broken trace continuity                       | Retry, failover, or asynchronous work loses the relation between parts of one interaction.                        |
| Inconsistent interaction identifiers          | Different participants attribute the same activity to different identities.                                       |
| Failure attribution ambiguity                 | Several plausible failure points exist and no participant has a complete causal view.                             |
| Stale health signal                           | Monitoring reports a condition that is no longer true.                                                            |
| Conflicting health signals                    | Different observers report incompatible views of one participant.                                                 |
| Monitoring-plane partition                    | The machine may continue while its diagnostic system cannot observe it.                                           |
| Partial audit trail                           | Some authority-bearing actions are durable while their required evidence is missing.                              |
| Duplicate audit record                        | Replay records one authoritative action more than once.                                                           |
| Unknown terminal outcome                      | Recovery and evidence cannot establish whether the logical interaction succeeded, failed, or remained incomplete. |

### External Dependencies and Irreversible Effects

| Situation                           | Threat to preserve Contract meaning against                                                        |
|-------------------------------------|----------------------------------------------------------------------------------------------------|
| Third-party timeout                 | An external dependency may complete after the Whole Machine has stopped waiting.                   |
| Third-party duplicate processing    | Retry causes an external dependency to apply the same request more than once.                      |
| External system without idempotency | Kontrakt-controlled retry cannot prevent repeated external effects.                                |
| External rate limiting              | A dependency remains healthy but rejects work because its own capacity boundary is reached.        |
| External version change             | A dependency changes behavior or schema outside the Whole Machine deployment cycle.                |
| External stale data                 | A remote source returns material that is valid but no longer current.                              |
| Webhook replay                      | An external caller resends an earlier notification after the local machine has advanced.           |
| Delayed callback                    | A valid response arrives after the state in which it was requested has ended.                      |
| Human approval delay                | A person completes a required decision after the machine context has changed.                      |
| Human duplicate action              | The same approval or command is submitted more than once.                                          |
| Irreversible external effect        | A payment, physical actuation, notification, or legal action cannot be exactly rolled back.        |
| External acknowledgement loss       | The effect occurs but the Whole Machine receives no reliable confirmation.                         |
| Unknown dependency failure model    | The Whole Machine relies on another distributed system whose guarantees are weaker or unspecified. |

### Determinism and Realization Leakage

| Situation                              | Threat to preserve Contract meaning against                                                                  |
|----------------------------------------|--------------------------------------------------------------------------------------------------------------|
| Scheduler-dependent result             | Different thread or process scheduling changes a contract-visible result.                                    |
| Network-race winner                    | The first arriving response determines meaning even though arrival order is only physical.                   |
| Replica-choice result                  | Reading from a different valid replica changes the contract-visible answer.                                  |
| Leader-location result                 | Leadership placement changes the meaning of an otherwise identical interaction.                              |
| Retry-count result                     | A different number of physical attempts changes contractual output or State.                                 |
| Recovery-path result                   | Normal execution and recovery produce different contract-visible meaning from the same established material. |
| Topology-dependent result              | Placement in one host, zone, or region changes Contract meaning without an explicit obligation requiring it. |
| Nondeterministic conflict winner       | Several valid contenders exist and the realization chooses one without Contract law.                         |
| Unspecified tie breaking               | Equal candidates produce different results across conforming realizations.                                   |
| Message-order-dependent meaning        | Two physically valid delivery orders produce different contractual outcomes without declared ordering law.   |
| Partial-failure-dependent meaning      | The realization invents a new semantic result only because a particular node or network path failed.         |
| Local randomness or wall-clock leakage | A backend-local source changes meaning that the Contract did not authorize it to choose.                     |

### Fundamental Guarantee Boundaries

| Situation                                                                  | Threat to preserve Contract meaning against                                                                                          |
|----------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------|
| Failure cannot be distinguished from delay                                 | A fully asynchronous environment does not provide a perfect general test for whether a silent participant is dead or merely slow.    |
| Consensus cannot always terminate under full asynchrony with crash failure | Agreement may preserve safety while no algorithm can guarantee progress under the strongest asynchronous assumptions.                |
| Partition forces a consistency or availability choice                      | A Whole Machine cannot assume both unrestricted availability and one strongly consistent shared view during arbitrary partition.     |
| Global state is not obtained by ordinary local reads                       | A coherent distributed snapshot requires additional semantics or realization support.                                                |
| Hard deadline over unbounded delay                                         | No backend can guarantee remote completion within a fixed time if communication delay has no bound.                                  |
| Progress without required participants                                     | A contract cannot require completion if the participants whose agreement or effects are necessary are permanently unavailable.       |
| Exactly-once end-to-end over arbitrary effects                             | Local deduplication or transactional processing does not automatically make every external effect occur exactly once.                |
| Atomicity across non-transactional participants                            | A strong all-or-nothing guarantee may be unrealizable when a required participant cannot take part in an equivalent commit boundary. |
| Perfect global clock assumption                                            | Distributed participants cannot treat unsynchronized local clocks as one exact source of global event order.                         |
| Byzantine tolerance assumption                                             | Arbitrary or malicious faults require a stronger failure model than ordinary crash and omission failures.                            |