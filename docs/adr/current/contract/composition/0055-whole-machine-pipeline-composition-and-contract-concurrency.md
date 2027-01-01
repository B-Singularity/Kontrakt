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

The earlier ADRs already define the local Operation model. Contract meaning is explicit, State-Machine meaning is
separate, and realization has no authority over either.

A machine can use one Definition in several Pipelines. A local judgment can identify the Definition it used.
Finding every Pipeline that uses it requires a view across the machine, even when those Pipelines never call
one another.

---

## 2. Problem

When independent Cores work together, which Contract surfaces may relate without giving one Pipeline authority
over another? How can a consumer account for all relevant uses when several paths lead to the same use?

## 3. Contract Decision

### 3.1. One-Dimensional Contract Processing

The established Contract Pipeline remains immutable throughout a Flow. Its one-dimensional Contract Authorities
remain independent. For a given Contract World and established State, the same contractual input must yield
the same contract-visible result whenever the applicable Contract material is the same.

One Operation remains one explicit contractual interaction. A realization may divide its work into internal steps
or combine steps when that preserves Contract meaning. Neither choice creates an Operation or a Contract stage.
Internal calls and transport steps cannot by themselves start another Flow or establish Whole Machine meaning.

Physical execution creates no contractual contention. It imposes no Contract order and cannot merge Flows.
Thread scheduling and synchronization belong to realization. This ADR introduces no separate concurrency model
for one-dimensional Contracts.

A Contract Pipeline is one-way and acyclic. External material enters only through the Input Airlock. Material
cannot return to an earlier stage and may leave the Core only through Publication / Output.

Each Pipeline is independent of every other Pipeline. It cannot inspect another Pipeline's internals or
communicate directly with it at the Contract level.

### 3.2. Core Engineering Guidance

A Core is the contract scope in which the Contracts that describe one machine are brought together.

The purpose of the machine guides the choice of Core boundary. Contract theory leaves that choice to the designer.
Implementation structure cannot settle it either.

Three questions help assess the boundary in practice.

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

Each admitted Input starts one independent Flow through one Contract Pipeline. Other Flows cannot interfere
with its Contract judgments. Only the Contracts applicable at the Flow's own boundaries govern it.
Each applicable Contract either satisfies its obligation and allows the Flow to continue or establishes Failure.

When published material enters the same Core or another Core, a fresh admission starts a new Flow. Later material
cannot extend or modify an admitted Flow. At the Contract level, Pipelines neither wait for one another nor
join their executions. The backend handles any waiting or buffering needed to coordinate producers. It also
handles transport and aggregation of their outputs.

A boundary judges the material it receives under the applicable Input Contract. A single producer or any
combination of producers may supply it. Producer identity and count matter only when explicitly declared as
Contract material. The same rule applies to other provenance, including upstream topology. Neither arrival order
nor physical waiting carries Contract meaning unless the Contract expressly gives it that meaning.

**Whole Machine composition is acyclic and connects only explicit Contract surfaces.** A cross-unit Basis Binding
under ADR-0063 Section 8.9 needs a law that establishes the connection. Observing a transfer cannot supply that
law. It grants no access to another Core's internals and cannot turn its private material into a source for
a Required Basis (ADR-0077 Section 14.8).

### 3.5. Contract-First Scope

**Whole World** is the Contract for combining information about a machine's Pipelines. It governs the result
across the requested scope. Each source retains authority over the information it supplies.

For example, an Application identifies the Definition that governed it. Whole World can establish how many
distinct Applications of that Definition occurred across a group of Pipelines. Access to that result neither
expands the consumer's authority nor gives Whole World the power to select a Policy or direct execution.

The machine determines which Pipelines can be in scope. How their information is divided among sources
does not determine which questions can be asked across them.

#### 3.5.1. Which Pipelines does Whole World cover?

The inventory covers **every Pipeline in the identified machine configuration**. Use the existing IDL and assembly
information wherever they establish membership. This ADR requires neither a separate Whole World declaration
nor a second declaration of relations already specified by their owners.
If the available information leaves the boundary uncertain, report only the scope it establishes.

A scheduled settlement Pipeline still belongs to the machine when it has no callers and has never run. Neither
reachability nor membership in a Governance Scope defines the inventory. Conversely, separate machines can share
a build or deployment without becoming one machine.

Keep three questions separate when describing a Pipeline.

| Question                   | What settles it                                                                                         |
|----------------------------|---------------------------------------------------------------------------------------------------------|
| Is it part of the machine? | Its place in the machine configuration, even if only one Policy uses it.                                |
| Can a new use begin?       | The applicable conditions for that new use, where a determination is available.                         |
| Is it active?              | The existence of a Flow still in progress. An earlier use may continue after new uses have been barred. |

For an external system, report the boundary interaction that the available evidence supports. Calling a bank
does not bring its internal Pipelines into the payment machine. A separate machine may expose further information
through an explicit Contract without surrendering control of its internal configuration.

#### 3.5.2. What can be learned across Pipelines?

Each source determines how its information may be used. Whole World combines the available answers to the
questions below. New subsystems can contribute on the same terms without making detailed tracing a prerequisite
for describing the machine.

| Area                    | Question for Whole World                                                                                 |
|-------------------------|----------------------------------------------------------------------------------------------------------|
| Composition             | Which Pipelines belong to each Core, and through which Interfaces are their Interactions exposed?        |
| Contract use            | At which positions does a Definition apply? Which uses require a particular result?                      |
| Realization             | Which artifacts implement each obligation? Which Pipelines does a verification or analysis result cover? |
| Governance              | Which Pipelines fall within a Scope, and which uses actually acquired a particular Binding?              |
| Execution               | Which Flows participated, and what calls or transfers connect those uses?                                |
| State                   | Which Machine Applications belong to those uses, and what State was observed for each?                   |
| Resources               | Which Budget and Capacity limits govern each use? Which measurements cover it?                           |
| Failure                 | Which uses incurred a Failure? What evidence and confirmed effects belong to each?                       |
| Subsystem participation | Which Pipelines does a subsystem serve, and in what role?                                                |

For a configured position, follow its existing binding to the Definition. For an actual use, preserve the
attribution recorded for that use, including any applicable Version. Two uses of the same Operation can have
different Bindings. The current selection alone cannot establish which Binding governed an earlier use.

Whole World may relate compiler products to execution without importing runtime history into the Canonical
Contract World (ADR-0063 Section 10). A shared validator may serve several obligations. A static proof
may make a runtime check unnecessary. Preserve which obligation applied even when the corresponding
physical work was combined or removed. Identify the artifact actually used only when execution evidence supports it.
A build or Query dependency cannot establish a Contract relation (ADR-0063 Section 8.10).

#### 3.5.3. What does a connection establish?

A relation retains its kind and grounds. Preserve the roles of its participants, including direction where relevant,
and the conditions under which it holds. Several relations may connect the same participants. A reverse lookup
must preserve the original direction.

| Grounds                 | Limit of the claim                                                                                              |
|-------------------------|-----------------------------------------------------------------------------------------------------------------|
| Resolved declaration    | Identifies the declared relation. A candidate alone cannot show that the relation was established.              |
| Established material    | Supports the particular relation established by its owner. Membership alone adds no obligation between members. |
| Implementation analysis | Describes possible behavior under the assumptions of the analysis.                                              |
| Execution evidence      | Supports the particular uses and events observed within its coverage.                                           |

**Preserve the original group.** A single obligation over several Interfaces remains one obligation with its full
scope. For example, `{Order, Payment}` and `{Payment, Settlement}` share an Interface. The overlap alone establishes
neither a common Binding nor participation in the same purchase. It creates no joint obligation between Order
and Settlement. A shared Definition alone establishes neither a shared resource limit nor a shared Machine
Application.

**Distinguish direct and indirect relations.** A path through Payment does not establish a direct call from
Order to Settlement. If the two links require mutually exclusive Policies for the same use, the path cannot
establish that both calls could occur together. A path alone proves neither causal order nor Failure propagation.

A cycle found in implementation calls can be reported without admitting a cycle in the Contract composition
governed by Section 3.4.

**Identify actual transfers.** Compatible Output and Input shapes alone cannot establish a transfer.
The Contract must support any claim about a declared connection. To report actual delivery, link the particular
publication to the receiving use through execution evidence. One result can have several recipients.
A recipient may use several results. Keep each supported connection without merging the Flows.

#### 3.5.4. What counts as one?

The question determines what to count. Each source determines whether its observations concern the same subject.
One occurrence counts once, however many paths lead to it. Distinct occurrences count separately even if their
values agree. A worker handoff or an internal retry within a Flow leaves the Flow count unchanged.

Suppose Metric reports a duration of 40 ms for each of two Flows and repeats the first report. There are
two readings. Adding the three reports gives 120 ms. Discarding equal values gives 40 ms. The individual
durations sum to 80 ms, which does not establish the elapsed time of the two Flows together.

Whole World may identify the members that satisfy a condition and report their number.
Metric determines which measurements can be combined and over what interval. Other specialist judgments remain
with their producers. A measured peak below a Capacity limit cannot disprove a Failure that prevented an increase.

A single confirmed use can establish presence. A claim of absence or an exact total requires evidence covering
every eligible subject in the stated scope. If a report cannot be attributed reliably, do not guess whether it
duplicates another. A missing measurement cannot count as zero. Keep estimates distinguishable from exact results.

When a Binding requires one Policy and execution evidence indicates another, preserve both claims with their
origins. Do not let report order decide which one applied. Where the conflict prevents a reliable answer, leave
that conclusion unresolved. Optional telemetry cannot replace required evidence.

#### 3.5.5. How far must an observation reach?

The question identifies the subjects of the answer. Establishing that answer may require information about
other subjects. The consumer may receive only what it is entitled to learn, including what a count or a
claim of absence would reveal.

Suppose a consumer asks whether Payment meets a limit it shares with Settlement.
The answer can concern Payment alone. Evaluating the obligation still requires its full scope, even if the
consumer cannot inspect Settlement. Filtering the answer cannot change the obligation. If only authorized
members were examined, a finding about them cannot be presented as a finding about the entire group.

**Combine partial answers only to the extent their evidence permits.** Account for overlaps and for relations
that cross the boundaries of the parts. Two local counts alone cannot establish a combined count of distinct
uses when the same use may appear in both. A sufficient summary can settle the question without exposing
individual uses. If the summaries are insufficient, obtain further authorized evidence or limit the conclusion.

A relation followed across several parts must hold under conditions compatible along the entire path.
Different uses can have different Contract Worlds. Any requirement that they share one must come from
the applicable Contracts.

#### 3.5.6. When do observations describe one current state?

An exact answer about the current machine must hold at some common point between the request and the
return of the answer. Membership and the relations used to answer the question must hold together with
the reported values. Separate answers obtained at different times carry no such joint guarantee.

Suppose B starts before A ends. A reader sees B inactive before it starts and A inactive after it ends.
Both readings are accurate. Reporting that neither was active would describe a state that never occurred
during the observation if at least one was active throughout.

A coherent copy can still be too old to answer a current question. Distinguish a past observation from a
claim about an interval. When the question asks whether two uses physically overlapped, the evidence must
support that overlap. The order in which reports arrived cannot establish it.

Incomplete observations can settle a conclusion if it holds in every state compatible with the available
evidence and the requested observation. Otherwise leave that conclusion open. Missing information about
an unrelated subject does not weaken a conclusion already established.

The answer describes what was observed. The authority responsible for a later action determines whether
the conditions required at the point of effect still hold.

#### 3.5.7. What survives a change?

Removing a Pipeline from the current configuration does not end a Flow already in progress. A question
about active uses in the machine must still account for that Flow while it belongs to the requested scope.
A prepared replacement does not show which configuration took effect.

For example, a Flow that acquired one Binding can continue under it while a later Flow acquires its
successor (ADR-0056 Section 4.11). A shared Operation name cannot establish a shared resource limit.
Conversely, a change of Binding does not disprove continued use of the same resource. Follow the evidence
for the particular resource.

Returning to an earlier configuration does not establish uninterrupted use. A relation can also remain
relevant after a participant finishes. A recipient may still be processing a result after its producer
has completed. Preserve the attribution needed for the promised observation without requiring a complete
history of every Flow.

#### 3.5.8. What must an implementation preserve?

A Whole World answer is a logical result. It requires neither a separate IR nor a second record of each Application.
Use existing source protocols where they apply (ADR-0071 Section 8.9 and ADR-0063 Section 11). A backend may
share source material or copy selected information for efficient access. A derived copy gains no independent
authority. Rebuilding or discarding it cannot alter the underlying relation.

**Changing the partition must preserve the answer.** Given the same question and valid evidence, splitting,
combining or moving information must preserve the result of a complete evaluation. Information may have
independent lifetimes as long as each required observation remains possible. A change of physical ownership
cannot create a second use or make a continuing use disappear.

The same rule applies to every answer exposed during selective, incremental or parallel evaluation.
If a Pipeline joins a group as its first Flow starts, a count of active group members must reflect both
changes whenever both hold at the observation point. Applying each change only to the old state can miss
the new member entirely. A late completion from an earlier attempt cannot supersede a valid current answer
merely because it finished last.

Equal results need not have the same grounds. Reuse requires the producer's assumptions to remain valid
for the requested observation. A local compiler request cannot silently widen the scope of an analysis (ADR-0075
Sections 11–15). Internal compiler dependencies remain with their producers.

No consumer is required to route an independent local observation through Whole World. Neither loading
the entire machine nor collecting optional details continuously is required.

Physical execution cannot supply missing Contract meaning, even when timing or communication patterns make a
relation appear inevitable.

### 3.6. Distributed Whole Machine Realization Threat Inventory

The inventory records implementation threats. No entry creates a Contract obligation. The design for each
distributed backend must identify the threats that apply to its architecture and document concrete responses.
The backend may choose any mechanism that preserves the Contract. Even a necessary safeguard confers no
Contract authority.

This ADR defines no independent Lifecycle Contract. The backend manages the execution lifecycle from startup
to shutdown. It chooses how to checkpoint or recover locally and when to restart or resume work within the
applicable Contracts.

#### Excluded by Established Contract Laws

- Repeated collaboration cycle
- Dependency cycle
- Causal dependency arrives late
- Late event after transition
- Late material
- Missing fan-in participant
- Join waits on absent stream
- Idle input stalls progress

#### Deferred to Governance Review

The following situations are not decided by ADR-0055. ADR-0056 may consider only whether they expose an explicit
Governance trigger or Contract World selection. Their resilience mechanisms are not defined here.

- Retry storm
- Multi-layer retry amplification
- Synchronized retry
- Recovery from degraded mode
- Nested retry policies

#### Deferred to Backend Lifecycle Work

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

#### Communication and Reachability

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

#### Participant Failure

| Situation               | Threat to preserve Contract meaning against                                                                |
|-------------------------|------------------------------------------------------------------------------------------------------------|
| Duplicate live instance | Two realizations concurrently believe they represent the same participant.                                 |
| Zombie participant      | An old instance resumes after another instance has already taken over its role.                            |
| Orphaned held state     | A participant disappears while another Core still treats its reservation, ownership, or session as active. |

#### Time and Temporal Observation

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

#### Interaction Identity, Retry, and Delivery Semantics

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

#### Ordering and Causality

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

#### Observation, Replication, and Consistency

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

#### Concurrent Change and Cross-Core Invariants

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

#### Atomicity, Commit, and Recovery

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

#### Replication, Leadership, and Membership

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

#### Partitioning, Sharding, and Ownership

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

#### Discovery, Topology, and Failure Domains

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

#### Load, Capacity, and Failure Amplification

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

#### Version, Schema, Configuration, and Contract World Skew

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

#### Availability and Degraded Operation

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

#### Streaming, Event, and Queue-Based Realizations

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

#### Security, Trust, and Arbitrary Faults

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

#### Diagnostics, Attribution, and Audit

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

#### External Dependencies and Irreversible Effects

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

#### Determinism and Realization Leakage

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

#### Fundamental Guarantee Boundaries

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

---

## 4. Verification

Verification must reject Whole Machine definitions that depend on undeclared realization structure.

For each admitted Flow, verify the boundary rules in Sections 3.1 and 3.4. Vary the physical execution while
holding the Contract inputs fixed. Verify that changing an undeclared property of the producer cannot change
the Input judgment.

Check the combined result against its sources under the following changes.

| Verification case                                                    | Required result                                                                           |
|----------------------------------------------------------------------|-------------------------------------------------------------------------------------------|
| Add a configured Pipeline with no callers and no active Flow.        | The inventory grows by one. The active set is unchanged.                                  |
| Report the same Payment use through two overlapping Scopes.          | Both memberships remain visible. Count the use once across the two Scopes.                |
| Admit a second Flow with equal input and the same result.            | The Flow count increases by one, even if both use one generated artifact.                 |
| Lose the only record of one recipient of a publication.              | The confirmed recipients remain reportable. Their list cannot be presented as exhaustive. |
| Add an eligible member without changing any previously known member. | An answer claiming complete membership must account for the addition.                     |

For a fixed observation, compare each exposed answer with an independent evaluation from the sources.
Under concurrent change, check that the source history admits the reported answer under Section 3.5.6.
Agreement after all changes have finished cannot establish that earlier answers were valid.

| Verification case                                                                    | Required result                                                                                               |
|--------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Split a group across two stores, move one member and merge the stores again.         | The split and merge leave the obligation and its participants unchanged.                                      |
| Transfer responsibility for an active Flow while both owners report it.              | Count the Flow once. A gap in reporting cannot establish inactivity.                                          |
| Start B before A completes and read their activity on opposite sides of the overlap. | Reject an idle result if at least one was active throughout the request.                                      |
| Change membership and activity together.                                             | The count and member list for one observation agree with the same source state.                               |
| Remove a Pipeline while a Flow with a Binding continues.                             | The current inventory excludes the Pipeline. The active-use answer retains the Flow and its original Binding. |
| Complete a superseded calculation after its replacement.                             | The late result cannot displace the current answer without establishing current validity.                     |
| Change a supporting relation without changing the count.                             | A later reuse must account for the new grounds.                                                               |

The exact checks for further Whole Machine relations depend on the decisions in Section 5.

## 5. Deferred Decisions

Section 3.5 takes the identified machine configuration as its starting point. The following questions remain open.

| Area                    | Remaining decision                                                                                                                                       |
|-------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------|
| Machine identity        | What identifies a Whole Machine and fixes its exact boundary when the available configuration is ambiguous?                                              |
| Cross-Core composition  | Which Contract forms can connect Core surfaces? Do existing Interfaces suffice for every permitted connection?                                           |
| Authority               | Which additional material, if any, may cross Core boundaries, and who may establish its use?                                                             |
| Concurrency             | When do coexistence and order carry observable meaning?                                                                                                  |
| Continuity              | When must collaborating Cores preserve the same Contract World?                                                                                          |
| Determinism             | Which further guarantees apply to valid Whole Machine compositions?                                                                                      |
| Observation coverage    | Which current and historical observations must each realization support, and for how long?                                                               |
| Whole World results     | Which results require distinct forms, and what guarantees apply to each scope of observation?                                                            |
| Physical separation     | What does separation require when the Contract itself demands it?                                                                                        |
| Governance              | Can retry or isolation expose a Governance trigger or affect Contract World selection? The same question remains open for circuit breaking and failover. |
| Distributed realization | Which backend design will address the applicable threats in Section 3.6?                                                                                 |

Settle each Contract obligation before choosing its realization.

---

