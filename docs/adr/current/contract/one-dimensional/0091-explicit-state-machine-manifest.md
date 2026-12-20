# ADR-0091: Explicit State Machine Manifest

## Status

Draft

## Date

2026-12-15

## Revision Boundary

This Draft derives from the 2026-12-14 revision of ADR-0050. ADR-0050, accepted on 2026-07-26,
remains in force pending coordinated replacement. ADR-0089 and ADR-0090 are Accepted and govern
State and State Transition respectively.

Section 14 proposes a coordinated change to ADR-0089 Section 8 and ADR-0090 Sections 6–7 and 11.1.
Those texts still allow independent member establishment and require Established State Definitions
for Transition Definition judgment. Acceptance requires alignment on the joint boundary, Endpoint
dependencies and the treatment of conflicting declarations in Section 13.

This Manifest retains explicit Machine membership and IDL binding, equivalent Java and Kotlin authoring,
Enum Entries as the basic State carrier and Machine-qualified State identity. Existing pipeline conditions
need no duplicate user State declaration. Section 20 identifies the remaining decisions.

## Related

- `docs/the-most-important-thing/what-contract-is.md`
- ADR-0045: Contract Pipeline Package Architecture, Explicit State-Machine Axis, and Compiler Realization Mirror
- ADR-0046: IDL-First Interface Contract Frontend, Generated Host Interface, and Operation Realization Boundary
- ADR-0047: One-Dimensional Contract Presentations, Pipeline-Slot Selection, and Backend Realization Boundary
- ADR-0051: Budget Contract
- ADR-0052: Capacity Contract
- ADR-0053: Version Contract
- ADR-0054: Policy Contract
- ADR-0055: Whole Machine, Pipeline Composition, and Contract Concurrency
- ADR-0056: Governance Contract (Proposed)
- ADR-0057: Failure Contract, Explicit Machine Failure, Attribution, and Realization Boundary
- ADR-0058: Publication Contract
- ADR-0059: Output Presentation Contract
- ADR-0063: Contract Establishment, Occurrence, Applicability, and Semantic Dependency
- ADR-0064: Input Contract
- ADR-0065: Admission Contract
- ADR-0066: Canonicalization Contract
- ADR-0067: Lowering Contract
- ADR-0068: Fact Contract
- ADR-0069: Invariant Contract
- ADR-0071: Resolved Contract HIR Semantic Boundary, Deterministic Visibility, Lifecycle, and Reuse
- ADR-0073: JVM Platform-Native Contract Ratification and External Contract Infiltration Boundary
- ADR-0074: Compiler Result, Explicit Unsuccessful Result, Recovery, and Observation Boundary (Proposed)
- ADR-0075: Compiler-Produced Material and Knowledge, Protocol-Mediated Consumption, Validity, Reuse, and Incremental
  Boundaries
- ADR-0077: Contract Relation Infrastructure — Relation Information Preparation, Source Candidates, and Coverage
- ADR-0079: Type Interpretation and Semantic Binding
- ADR-0084: One-Dimensional Standard-Library Semantic Acquisition and Interpretation Boundary
- ADR-0085: Compiler Type Architecture and Information Lifecycle (Draft)
- ADR-0088: Operation Declaration, Resolved Semantic Surface, and Realization Boundary
- ADR-0089: State Contract
- ADR-0090: State Transition Contract

---

The Draft17, Communication, Fullstack, Extreme, Production and Security architecture textbooks are non-normative
research background. Their implementation alternatives are not adopted by this extraction.

## 1. Context

One Flow spans all three axes from Input to Output or earlier termination. The Contract Pipeline
defines the applicable judgments and their results. The State-Machine Axis constrains progress through
declared conditions and movements. The Implementation Pipeline realizes both sets of obligations.

An Interface exposes the public reliance surface. Its Operations declare actions; the Interaction Manifest
selects the independent Contracts governing each action (ADR-0046 and ADR-0088). State, State Transition and
Explicit State Machine Manifest are independent one-dimensional Contract expressions, not user realization
interfaces.

An established State may constrain subsequent work even when that work leaves the State unchanged.
For example, a partial fulfillment may require an active order without closing it (ADR-0089 Section 5).

## 2. Problem

Recording a condition is not establishing it. Another Contract's successful judgment may be required for
movement, but does not grant movement authority by itself. Treating either a mutable value or that judgment as
State authority gives implementation a second source of contractual meaning.

A State can distinguish outcomes even when neither permits further movement. Conversely, repeating
an Admission result as `Admitted` may add no useful distinction (ADR-0089 Section 4.1).

Concurrency exposes the difference between judgment and establishment: a permitted movement may lose its
applicable source before its target can establish. Separately successful judgments may also propose
incompatible changes. Physical completion order settles neither question.

A further risk arises when cooperating Operations use equally named States. Even an identical carrier may
represent different Machine authorities. An authorized movement for one application must not permit a change
to another.

The Contract must identify the applicable subject, the required basis and the authority judging movement.
Observation and use of a condition remain distinct from its establishment.

## 3. Decision Drivers

Three principles govern this revision:

- **Explicit authority.** The closed condition and movement relation comes from declarations, not implementation
  behavior. Other Contracts retain their independent judgments.
- **Determinism.** Equal applicable semantic determinants must yield the same required contractual observation.
  Concurrency introduces no undeclared arbitration or ordering law.
- **Realization freedom.** The compiler may derive an implementation from established meaning. V1 and subsequent
  realizations must preserve that meaning without prescribing storage, observation or coordination mechanisms.

## 4. Manifest Ownership and State-Machine Axis

### 4.1. Ownership and Integration Boundary

The Manifest owns the complete membership and directed relation of one Machine. It retains the
cross-authority constraints of ADR-0050. IDL, Operation, Composition, CRI, Failure, Diagnostic Evidence,
Version, Governance and realization retain their respective responsibilities.

Kontrakt's internal State Machine subsystem has its own contracts and implementation. Those contracts
govern how the subsystem fulfills the obligations established by the participating 1D Contracts.

The extraction introduces only the three 1D Contracts for State, State Transition and Machine. Existing
authorities govern management, external observation and control, realization, verification and optimization
where their laws apply. An uncovered responsibility may justify a separate ADR without introducing a new
1D role. The 332-item State Machine worklist of 2026-12-15 remains a discussion inventory.

### 4.2. Axis Meaning

The State-Machine Axis determines which conditions a consumer may observe or require, which
movements are legal and when a target becomes current. Each use must preserve its required basis
through the boundary set by the consuming Contract (ADR-0089 Sections 9.5 and 10.7).

Control applies only at admitted uses. Each Contract in the pipeline retains its own continuation law.
An unauthorized movement must never establish, whether Kontrakt detects it at compile time or at runtime.

### 4.3. Authority and Selection Scope

State, State Transition and Explicit State Machine Manifest retain their distinct places in the 1D catalog.
Membership follows the declared Machine surface, not every Interface or Operation referencing a member.

Declaration, membership, selection and actual application are different relations. Selecting a Machine neither
establishes an actual application nor asserts its condition. Observing a condition grants no movement
authority.

Cross-scope use requires a lawful relation to the selected meaning. The IDL and the admitted carrier determine
the resolution scope under ADR-0047; an identical name or host type does not extend it. Section 6 governs
qualification of State uses.

Composition judges the legality of combining Contract surfaces; this axis creates no implicit relation between
independent Cores (ADR-0055).

### 4.4. Independent Judgment Authority

For an explicit movement request, the three authorities contribute different information.

| Authority        | Responsibility                                                                                                               |
|------------------|------------------------------------------------------------------------------------------------------------------------------|
| State            | Judges the required source against the actual condition, including Intrinsic Origin.                                         |
| State Transition | Applies the requested directed edge once the source judgment supplies `Satisfied` and the remaining entry requirements hold. |
| Machine          | Establishes the membership and endpoint relations that identify the requested edge.                                          |

A source mismatch belongs to State. The dependent Transition Judgment cannot enter. Once entered,
it returns `Permitted`, which leaves actual target establishment subject to Section 9. These independent
judgments may share computation and storage (ADR-0069 Section 17 and ADR-0090 Section 8).

## 5. Machine Meaning and Closure

### 5.1. Machine Meaning

The Explicit State Machine Manifest defines one named, closed movement surface through its State and
Transition membership. Members retain their own meaning. Neither an enclosing implementation object nor the
number of participating Operations determines this authority.

The declared relation may support a derived realization; it specifies no workflow, call sequence or Operation
permission matrix.

### 5.2. Vocabulary and Relation Closure

A Machine declares a finite, flat State vocabulary and Transition relation. Each direct declaration may
participate only once in its role. Every selected Transition endpoint belongs to the vocabulary except the
intrinsic origin source.

Lexical containment alone grants no membership. A reusable carrier acquires membership in each Machine through
its own declared relation. A foreign State Definition cannot substitute for a member merely because both refer
to the same carrier Entry.

The carrier admits empty membership sections. Section 14.2 determines whether the resolved
relation is lawful. No inferred State or movement can repair it.

### 5.3. Nominal Coordinates and Multiplicity

The proposed flat carrier retains two membership roles, `states` and `transitions` (ADR-0089 Section 6;
Section 12). Coordinates designate declarations; their spelling and order introduce no additional member
identity.

Legal membership is set-like, but Candidate meaning preserves every declared occurrence before judgment.
Repeated selection, ambiguity and collision cannot be silently merged into a lawful relation. Independently
identified Definitions remain distinct even when their representations can be shared (ADR-0089 Section 7;
ADR-0090 Section 6; Section 13).

### 5.4. Origin Condition

`Unestablished` is Kontrakt's intrinsic condition before the first State establishment of an application. It
is a positively established origin, not a user-defined State or absence of a value.

First establishment requires an approved movement from `Unestablished`. There is no default initial State. If
several first movements are declared, the applicable State use and governing law must determine the movement
without ambiguity. An ordinary Transition cannot establish the first State.

The origin cannot be a target or be re-entered by movement. The distinction from unavailable or damaged observations
follows ADR-0089 Section 9 and Section 8.

### 5.5. Sink and Closure

A sink has no outgoing Transition in the complete declared relation; it requires no separate terminal-State
declaration. This topology does not establish Operation success or completion. Nor does it settle other
obligations or imply that resources or prior observations are no longer in use (ADR-0090 Section 9).

### 5.6. Independent Machine Surfaces

Each Machine surface has an independent identity and closed relation. Common names or backing do not imply a
shared current condition.

An Interaction may select several Machines within one Flow. Each retains its own State and movement
relation, including when Machines reuse a carrier (ADR-0089 Section 4.2). Coordination follows Sections 9
and 10.6. Selection alone creates no product State or joint obligation.

## 6. Interface, Operation and Interaction Composition

### 6.1. Definition and Selection

Under ADR-0046, ADR-0047 and ADR-0088, an Interface exposes Operations and the Interaction Manifest selects
their governing Contracts. These selections do not determine Operation Definition meaning unless its owning
law expressly provides otherwise.

Machine registration is an explicit IDL binding. State-Machine requirements apply alongside the independent 1D
selections. A State use within that bound scope may identify the required condition without repeating the
Machine or Transition reference when its meaning is unambiguous.

A short State reference must resolve through the admitted declaration and binding relations. It is not a
global search by name, type or availability. If multiple distinct qualified meanings remain, the reference
must be made unambiguous before lawful use. An unbound or unauthorized carrier supplies no State authority.

An Interface-level registration alone grants no Interaction access. The precise IDL syntax, scope
inheritance and qualification of multiple selections remain OPEN.

### 6.2. Movement, Observation and Absence

A State reference is a name for declared meaning; it does not itself say whether a condition is required,
observed or to be established. The admitted use position and its Contract law must determine that obligation.
Requiring the user to repeat information already fixed by the IDL and Machine is unnecessary.

The following distinctions guide the revised use model. They are not new 1D roles or a chosen API grammar.

| Use                   | Meaning under consideration                                                                            |
|-----------------------|--------------------------------------------------------------------------------------------------------|
| Condition requirement | A declared boundary requires an established condition, with no implied movement.                       |
| Movement              | A declared boundary requires a lawful change to a specified State under the approved Machine relation. |
| Observation           | An admitted consumer obtains State meaning without acquiring movement authority.                       |
| Explicit absence      | No State-Machine relation of the specified role applies.                                               |

An explicit call identifies the requested Transition through the selected Machine. IDL need not repeat
the list of callable members. Where the owning law permits omission of a reference at another use
position, the complete relation and context must determine it unambiguously (ADR-0090 Section 4.2).
Source restrictions and their expression at such positions remain OPEN.

### 6.3. Selection Cardinality and Correspondence

Reference resolution preserves the scope of each declared use. Complete coverage of the relevant binding
domain is required before claiming a unique qualified meaning. Distinct bindings cannot be collapsed merely
because they select the same Machine Definition or reuse its carrier. Resolution may converge only where the
owning laws establish the same reference and applicable meaning.

Each use must resolve to the applicable Machine in the current Flow (Section 8). An Operation name,
carrier or State label alone cannot identify that Application. The same Definition may serve distinct
Bindings. The exact cardinalities of individual roles and qualification of multiple conditions remain OPEN.

### 6.4. Composition Boundary

Composition judges the relation among established Definitions and their selections. It may require independent
results at an indivisible boundary but cannot create movement or alter endpoints.

The Interaction Manifest identifies obligations and their semantic dependencies. State use and movement
placement follow declared contractual positions and admitted relations rather than host call order. No new
pipeline or total execution order is implied.

An Operation-bound use requires the exact Operation Definition. Composition checks each use against
the selected Machine, its declared subject and its boundary. It judges acyclicity over logical positions
under ADR-0090 Section 4.3. A State can recur at a later position. Where a use requires observations,
the offered guarantees must cover every admitted case. One satisfying example is insufficient.

## 7. Relationship to the Contract Pipeline

### 7.1. Inbound Boundary

The inbound order is Input, selected Canonicalization, Admission and Lowering. Input owns presentation,
Canonicalization its representative, Admission its continuation judgment, and Lowering the complete candidate
set for the Operation (ADR-0067). Their successful results establish no State by themselves.

Before lawful Core entry, the complete candidate set and applicable Fact, standing Invariant and movement
obligations must satisfy their respective laws (ADR-0067 Section 17). Movement is not an Input or Lowering
conversion and cannot reverse the one-way pipeline or reopen presentation as Core information.

### 7.2. Core and Result-Side Boundary

Fact owns information and Invariant its standing integrity. When movement concerns the same Change Proposal,
the independent judgments and indivisibility of ADR-0069 Sections 16–17 apply.

The Operation receives ordinary parameter values through lawful supply relations, not State-Machine
realization authority. Its declared result is the sole Operation-owned contractual result surface (ADR-0088
Section 7).

Successful Operation Completion requires applicable result-side movement obligations. Entry-side and
result-side obligations must be distinguished by their declared boundary; neither permits the compiler to
apply one selection twice. Boundary selection, including whether one Interaction may declare both, remains
OPEN.

### 7.3. Outward Boundary

Publication owns outward authority and Output the Outward Result. Neither is authorized merely by observing a
State or establishing movement. A public State claim requires express authority under both laws.
Publication refusal leaves an independently established movement or Core result intact. External
delivery follows the handoff and cannot revise it (ADR-0058 Section 4.12 and ADR-0059 Section 4.10).

### 7.4. Budget, Capacity, Policy and Governance

Movement permission grants neither Budget availability nor Capacity admission. Neither resource
judgment grants movement authority. Section 9 governs any joint obligation. Policy supplies no
Operation-level permission judgment (ADR-0054 Section 3.7).

Version and Governance govern World qualification and application continuity (Section 17). Policy defines the
operating World and Governance determines its application. They provide a separate route for adapting the
applicable contractual control without adding an implicit exception to the bound Machine. State observation
selects neither an operating mode nor a World by itself. Any admitted dependency preserves both authorities.

### 7.5. Independent Continuation

Continuation requires satisfaction of every obligation at the declared boundary. One successful result cannot
substitute for another. Under ADR-0057 Section 4.3.3, an initial refusal must not suppress another
independently reachable judgment at the active boundary.

This defines required results, not execution sequence. A generic continuation Boolean cannot replace owning
judgments.

### 7.6. Contract Results as Movement Basis

Movement may consume another Contract's established result when the owning laws admit the relation. The
requirement identifies its meaning, application correspondence and boundary. A generic success assertion is
insufficient if it loses the required subject, result meaning or attribution.

Consumption follows ADR-0063 and ADR-0075 rather than repeating or reinterpreting the producer's judgment.
Dependency must be declared, not inferred from execution order.

### 7.7. Dependencies and No Hidden Workflow Authority

Semantic prerequisites must be explicit and distinguished from implementation dependencies. Observation or
movement permits no Contract to invoke another Contract, select a new Interaction or repeat a pipeline
position.

Judgment requires Complete Basis. ADR-0063 Section 8.7 prohibits satisfying cyclic establishment prerequisites
through provisional authority, independently of whether the Machine topology admits cycles.

## 8. Machine Application Within a Flow

### 8.1. Application Identity and Lifetime

A Machine Application is the use of a selected Machine in one actual Flow. Its lifetime follows that
Flow. Kontrakt creates, identifies and manages each Application internally. The user supplies no
Application identifier, storage key or lifecycle code.

For each observation and movement request, Kontrakt resolves the applicable Machine through the
Flow and the qualified Binding. The applicable Definition, Version and World determine how to interpret
the condition (Section 17). Each Application has exactly one current condition at a time.
It begins at Intrinsic Origin (Section 5.4). After the first successful movement, exactly one member
State is current, even when the vocabulary draws Entries from several Enums.

Consider two Flows with the same order number and the same Machine selected by their Interaction.
Each has its own Application. They cannot share current State through equal arguments, Fact material,
carrier identity or shared backing. If previously published information enters again, it follows the
ordinary Input laws of the new Flow (ADR-0055 Section 3.4).

### 8.2. Continuity and Completion

Delegating a call within the same qualified use preserves the Application and request attribution.
A fresh request has its own Movement Application. Revalidation or repeated internal work on an existing
request creates no new request (ADR-0090 Section 8.1).

If Kontrakt reconstructs a condition during the Flow, it must establish continuity of the exact
Application, applicable meaning and authoritative condition. Equal payload or retained history alone
cannot supply that evidence. Incomplete or untrusted material cannot establish a condition.

When the Flow ends, the Application can no longer serve as a source for movement. Retained results
remain attributable to that Flow for as long as their consumers require them. Section 9.3 governs
failure at an earlier boundary. This lifetime rule introduces no durability, restart or recovery protocol.

## 9. Joint Establishment and Independent Obligations

### 9.1. Scope of Joint Establishment

Composition determines which changes must establish together under the participating Contracts.
Movement and Fact change may occur independently. When both must establish together, Kontrakt
forms one internal Change Proposal for the independent judgments in Section 7.2. Users neither
declare nor inspect it. Other changes may participate only under their owning laws and an
admitted Composition.

The Transaction ADR will define transaction scope, atomicity, isolation and rollback. In particular,
whether a transaction covers a Stage, a whole Flow or another boundary remains undecided. The lifetime
in Section 8 does not settle that choice.

### 9.2. Indivisibility and Observation

One indivisible establishment may include movements from several Machine Applications in the Flow (Section 10.6). Each
Application can contribute at most one successful movement. A second movement
would either reuse the displaced source or require the first target to have established already (ADR-0090 Section 8.6).

Even across Applications, a movement that requires another movement's established target must
follow it in a separate establishment (Section 7.7).

Across all participants, every required judgment must apply to the same complete proposal at
establishment (ADR-0090 Section 8.6). The rules for indivisibility and coherent observation in ADR-0089
Sections 9.6 and 10.7 apply to the entire proposal.

### 9.3. Earlier Results and Later Obligations

At the point of failure, Kontrakt preserves the actual condition, the requests made and the results
available for each, with their judgment and establishment attribution. A later failure leaves earlier
independent establishments intact. A pending request or an uncertain outcome supplies no evidence
that its target established (ADR-0090 Section 9).

Suppose `Submit` establishes `Submitted` independently and later work in the Operation fails. The
condition at the failure boundary remains `Submitted` if no later movement has replaced it. If `Submit` instead
requires a result Fact to establish with it and the Fact is refused, the proposal never establishes
`Submitted`. In both cases the Operation can fail. Its outcome alone cannot identify the State.

Failure governs the unsuccessful result and its attribution (ADR-0057). Kontrakt manages that result
internally. Recording it neither inserts a `Failure` State nor requests a Transition. Diagnostic Evidence
governs explanation and retention. Any stronger obligation joining outward formation or delivery to a
movement requires explicit authority under the participating Contracts.

## 10. Contract Concurrency and Interference

### 10.1. Contractual Concurrency

Concurrent executions interfere contractually when their obligations constrain one another's lawful
observation or establishment. Physical contention alone does not create that relation (ADR-0055).

Interference follows semantic subjects and required relations, not State labels or Machine identities. Shared
Fact or resource obligations may constrain otherwise independent surfaces when the owning laws admit the
relation.

### 10.2. Competing Movements

Two movement applications may observe the same source and independently obtain permission. This does not
authorize both target changes. Each successful establishment requires the condition and joint obligations
applicable at its own boundary.

If `Fill` and `Cancel` lead from `Active` to different targets, establishment of one prevents permission based
solely on the prior `Active` condition from justifying the other on the same Machine application. Neither
movement gains priority from this restriction.

### 10.3. Ordering of Accesses

When the order of accesses affects a required observation, the governing Contracts must determine
the necessary order and its scope. This applies to reads and movement requests on the same
Machine Application as well as coordinated uses under Section 10.6. A partial order suffices.
Composition checks the declared dependencies. The canonical machine plan must preserve their
semantic order (ADR-0057 Section 4.3.3).

For example, reading the current condition before a successful `Fill` can yield `Active`, while
reading it afterwards yields `Filled`. The final State is the same in both cases. Even two requests
for the same movement can differ in which request established the target (ADR-0090 Section 8.6).

If the required order is missing, the use is inadmissible. Kontrakt cannot supply it by choosing
the first request to finish, imposing a fixed tie-breaker or declaring every request a business failure.
Section 10.5 governs accesses that preserve the same observations in either order.

### 10.4. Coherent Observation Under Interference

Several individually valid observations may be incompatible. A consumer must obtain a combination lawful for
its exact application, preserving the applicable source and complete required results under the declared joint
establishment relations.

Historical truth does not ensure current applicability. A later observation cannot retroactively authorize an
earlier unlawful use. Coherence covers the requested meaning, not unrelated material globally.

### 10.5. Independent Work and Semantic Equivalence

Equal governing Definitions, World, complete basis and admitted ordering determinants must yield the same
required contract-visible outcome. Independent work may be rearranged if its observations and attribution are
preserved.

The compiler may prove independence from established relations and qualified realization knowledge. Failure to
prove conflict is not proof of independence; topology alone cannot determine the effects of State-preserving
actions or outstanding work.

### 10.6. Cross-Machine and Whole-Machine Composition

ADR-0055 governs explicit Whole-Machine Composition and external interaction boundaries; this ADR creates no
direct relation between independent Contract Pipelines.

Within a Flow, coordination must identify the participating Applications and their independent
obligations before requiring joint establishment or order. Each Machine retains its movement authority.

## 11. Relationship to the Implementation Pipeline

### 11.1. Realization Boundary

**Operation author.** The author owns the business algorithm, its branches and the correspondence
between the business result and the requested movements. The author chooses whether, where and how
often to request a declared Transition, directly or through a helper. A branch may make no request.
Kontrakt cannot infer a missing call from the return value or run another Operation to reach a State (ADR-0090 Sections
5.3–5.5).

**Kontrakt.** Kontrakt supplies the access defined in Section 12.5, maintains the current condition
and enforces the judgments and establishment boundaries. The caller cannot assign a State or turn
a failed request into successful Operation Completion by returning a value.

The compiler derives the execution structure from the applicable obligations. It may reject a proven
illegal use before execution. When legality depends on actual conditions, Kontrakt performs the required
checks at runtime. Inconclusive static analysis supplies no refusal. The compiler and runtime handle
scheduling, synchronization and memory management without requiring user coordination code for the
Machine.

### 11.2. Preservation Across Execution and Communication

Logical dependencies need not become separate execution stages or communication events. Realization may fuse
or separate work if required observations, judgments and correspondence remain valid at contractual use.

Physical availability is not established applicability. Notifications do not establish State, nor does a
missing notification establish absence of movement. The required observation, not its transmission, is
contractual.

### 11.3. Effect and Completion Boundary

Movement and Composition govern the authority and information the machine may establish. They imply no general
external-effect atomicity. Realization must not claim an indivisible result it cannot support.

Physical retry must preserve the exact application and every required observable effect. Failed State
establishment does not authorize repeating a non-repeatable external effect; the owning Contract and
realization law govern such effects.

## 12. Authoring and Source Qualification

### 12.1. Source Boundary

Admitted declarative source supplies State, Transition and Machine meaning. Role grant follows ADR-0046,
ADR-0047, ADR-0071 and platform law through explicit selection and membership, not host shape.

Acquisition preserves the complete declared meaning in a coherent interpretation. Provenance identifies its
evidence without granting movement authority. Incomplete recovery, ambiguity and unsupported constructs cannot
supply missing meaning.

### 12.2. Machine Authoring Surface

Java and Kotlin authors use the same declaration-only Machine DSL. The `states` section selects
Enum Entries. Each named row in `transitions` declares a directed movement and makes it a member
of the Machine. The following example uses the illustrative syntax of ADR-0090 Section 5.1.

```text
import example.order.contract.OrderState

machine OrderMachine {
    version Stable

    states {
        OrderState.Draft
        OrderState.Submitted
        OrderState.Closed
    }

    transitions {
        Create : Unestablished -> Draft
        Submit : Draft         -> Submitted
        Close  : Submitted     -> Closed
    }
}
```

An import shortens a reference without selecting a member. A short endpoint name must resolve
uniquely within the declared membership. The Interaction selects `OrderMachine` once under
Section 6.1. No separate host declaration or executable registration is required for a Transition.

The frontend interprets selected declarations under ADR-0079 and the owning 1D law without
instantiating Enums or executing user code. ADR-0085's internal type architecture remains Draft.

### 12.3. Resolved Meaning and Provenance

Resolution identifies nominal declarations, membership occurrences and endpoints under their applicable
Authority and Version candidate coordinates. Resolving an Enum Entry identifies its source declaration; the
Machine-qualified State Candidate also requires the admitted membership relation. An unqualified host
reference cannot substitute for that Candidate. An unresolved target is not explicit absence. Collisions that
prevent unique resolution remain governed by the common HIR law.

Acquisition order, non-determining declaration spelling and incidental implementation details such as host
ordinals or allocation history must not determine movement meaning. File layout carries no movement meaning.
Admitted presentations may converge only under the identity, qualification and equality laws in ADR-0089 Section 7,
ADR-0090 Section 6 and Section 13.

### 12.4. No Authored Realization

This declarative surface admits no user movement body, guard, dispatcher, callback or independent executable
predicate. It introduces no expression-evaluation sublanguage. An evaluated result supplied by another
Contract retains that Contract's expression, totality, determinism and termination law.

### 12.5. Generated Machine Access

Kontrakt generates access from the selected Machine and supplies it for the applicable Interaction,
Binding and Machine Application. The Operation's factual signature stays unchanged. The author may
pass this access to a helper or service within the same qualified use (Section 8.2). Access cannot
carry authority into another Flow or replace another Interaction's Binding.

**Observation.** The caller may read the current condition or test for an exact member State (ADR-0089 Section 10.2). A
read preserves the condition at the observation boundary. A later
movement cannot change that observation. The test yields `false` at Intrinsic Origin. If the Entry is
outside the Machine or the observation is unavailable, the test yields no valid Boolean answer.
The author may branch on these observations using ordinary host-language control flow.

**Movement.** Each generated movement method requests its exact declared Transition and returns
no result value. For example, the following calls request `Submit` from Section 12.2.

```kotlin
orderMachine.submit()
```

```java
orderMachine.submit();
```

A return from the call alone establishes neither success nor failure. For example, a request
may still depend on a result Fact that the Operation has yet to supply. Kontrakt tracks each
request internally and applies the completion and failure rules of ADR-0090 Sections 9.1 and 10.3.
A later State observation cannot identify which request established that State.

**Host representation.** The frontend and SDK determine host names and observation types, including
the representation of Entries from different Enums. Generation must preserve exact member
correspondence through name collisions and delegation. Retained declarations must remain usable
without the Kontrakt runtime (ADR-0090 Sections 5.3 and 11.1). Realization determines how to supply
access. This Contract requires no particular injection mechanism or runtime object.

## 13. Resolved State Machine HIR

### 13.1. Resolved State Machine Definition Candidate

The Candidate identifies the exact Machine Authority and resolved Version candidate coordinate.
Two determinants define the Machine's meaning.

**Declared State Vocabulary** covers every State membership occurrence and its resolved condition.

**Declared Transition Relation** covers every Transition membership occurrence and its resolved
movement, including the directed Source and Target under ADR-0090 Section 6. A pair of endpoints
alone cannot identify a Transition.

```text
Resolved State Machine Definition Candidate
    Machine Authority
    Resolved Version Candidate Coordinate
    Declared State Vocabulary
        StateDefinitionCandidateRef for each unambiguous occurrence
    Declared Transition Relation
        StateTransitionDefinitionCandidateRef for each unambiguous occurrence
```

Authority and Version qualify Definition identity separately from these determinants (ADR-0053 and
Section 17). The resolved coordinate supplies no authoritative Version Binding. Physical Generation
does not determine Version.

The following example uses the member labels from ADR-0089 Section 7.3. They identify exact
references within the example. Their order and spelling impose no storage or identity requirements.

```text
Resolved State Machine Definition Candidate
    Machine Authority
        → OrderMachine
    Resolved Version Candidate Coordinate
        → OrderMachine / Stable
    Declared State Vocabulary
        StateDefinitionCandidateRef S1 → OrderState.Draft
        StateDefinitionCandidateRef S2 → OrderState.Submitted
        StateDefinitionCandidateRef S3 → OrderState.Closed
    Declared Transition Relation
        StateTransitionDefinitionCandidateRef T1 → Create
        StateTransitionDefinitionCandidateRef T2 → Submit
        StateTransitionDefinitionCandidateRef T3 → Close
```

The State Transition Candidate Endpoints Projection (ADR-0090 Section 6.4) supplies the following
relations through the three Transition references.

| Transition  | Source                             | Target |
|-------------|------------------------------------|--------|
| T1 · Create | Intrinsic Origin (`Unestablished`) | S1     |
| T2 · Submit | S1                                 | S2     |
| T3 · Close  | S2                                 | S3     |

`S2` belongs to the vocabulary once. Its two endpoint roles add no State membership occurrences.
Intrinsic Origin has no State Definition Candidate.

### 13.2. Candidate Reference and Shape

`StateMachineDefinitionCandidateRef` identifies one exact current State Machine Definition Candidate
under ADR-0071 Section 4.5. One Machine Authority owns one Machine Definition per Version.

```text
StateMachineDefinitionCandidateRef
    Resolved Version Candidate Coordinate
        → exact Machine Authority / Version Identity
```

Only members require an authority-local coordinate. ADR-0089 Section 7.2 and ADR-0090 Section 6.2
define their reference domains. Each member shares the Machine qualification and retains its own
declaration correspondence. Direct observations preserve the owning Candidate and role.

Members can resolve their Nominal Machine Scope and Version before the complete Machine Candidate
exists. The scope must agree with the completed Candidate's nominal identity. A scope reference
alone cannot identify the complete Candidate or establish membership.

Reference kinds remain distinct even with shared encoding. Candidate references cannot satisfy
Established Definition or actual Application requirements.

### 13.3. Membership and Use Placement

The Interaction Manifest selects the Machine as a whole (Section 6.1). The Machine declaration
determines State and Transition membership. Neither member requires a separate IDL Binding.

The selecting IDL/HIR subject owns the selection relation under ADR-0046 and ADR-0071. It preserves
each occurrence with its scope, subject, role, exact Machine reference and applicable qualifiers.
The subject that declares a State or movement use retains the corresponding qualified member reference.
Changing which Interactions select a Machine leaves its Definition meaning unchanged.

Section 6 governs unique resolution across the complete applicable selection domain. Explicit absence
records non-selection at a role. Failed resolution cannot supply that observation. Role qualifiers,
cardinalities and source restrictions remain OPEN under their owning laws.

### 13.4. Information Retention and Cardinality

The Candidate retains all resolved membership occurrences, including duplicates and declaration
collisions. For example, `S1, S1, S2, S3` has four occurrences. Removing the second `S1` would conceal
a violation before judgment. Two distinct Transitions with equal endpoints also remain distinguishable.

A coordinate collision can leave every declaration fully interpreted while preventing selection by
that coordinate. The owning membership role preserves each declaration's complete resolved meaning,
multiplicity and attribution. It exposes no ambiguous Member Reference. Section 13.6 illustrates this
case. Source locations can distinguish evidence without becoming identity coordinates.

Complete coverage includes an explicitly empty domain. Incomplete acquisition cannot establish
emptiness. If a declaration itself lacks required meaning, such as a uniquely resolved Target,
ADR-0071 governs the affected observation.

Each Transition has one Source and one Target. Acquisition order and host parameter order may remain
as provenance but carry no movement meaning in the flat profile.

### 13.5. Semantic Equality and Convergence

ADR-0063 and ADR-0071 govern identity and equality. State and Transition meaning follow ADR-0089
Section 7 and ADR-0090 Section 6 respectively.

| Comparison          | Required agreement                                                                                                                                            |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Candidate Reference | The same exact current State Machine Definition Candidate.                                                                                                    |
| Candidate meaning   | Both determinants in Section 13.1, including member identities, meanings, multiplicity and completed conflicts. Version qualification is compared separately. |
| Complete Projection | The exact subject, Authority, Version qualification, complete meaning and direct reference correspondence.                                                    |

Equivalent content cannot merge nominal or Versioned Definitions. A shared carrier Entry cannot merge
States across Machines. Different admitted source carriers converge only when their determinants,
role grants and authoritative identity agree. Non-determining evidence may remain with its producer.
Carrier erasure and content equality alone establish no current validity.

### 13.6. Resolved State Machine HIR Candidate Protocol

The **State Machine Definition Candidate Projection** exposes the exact Candidate Reference and
the complete meaning in Section 13.1 under ADR-0071's read-only protocol. In the following example,
`M1` identifies the Candidate above. Each member label denotes its full typed reference.

```text
State Machine Definition Candidate Projection
    StateMachineDefinitionCandidateRef M1
    Machine Authority
        → OrderMachine
    Resolved Version Candidate Coordinate
        → OrderMachine / Stable
    Declared State Vocabulary
        → S1, S2, S3
    Declared Transition Relation
        → T1, T2, T3
```

**Fine-Grained Semantic Projections**

The two membership projections cover their entire respective roles under Section 13.4.

```text
Machine Candidate State Membership Projection
    StateMachineDefinitionCandidateRef M1
    StateDefinitionCandidateRef S1
    StateDefinitionCandidateRef S2
    StateDefinitionCandidateRef S3

Machine Candidate Transition Membership Projection
    StateMachineDefinitionCandidateRef M1
    StateTransitionDefinitionCandidateRef T1
    StateTransitionDefinitionCandidateRef T2
    StateTransitionDefinitionCandidateRef T3
```

For a separate Candidate `M2`, two rows name `Submit` under the same Machine qualification.
Both endpoint pairs resolve. The complete role can expose the conflict directly.

```text
Machine Candidate Transition Membership Projection
    StateMachineDefinitionCandidateRef M2
    Nominal Machine Scope                → OrderMachine
    Resolved Version Candidate Coordinate → OrderMachine / Stable
    StateTransitionDefinitionCandidateRef T1 → Create
    Conflicting declarations
        Nominal Movement    Source    Target
        Submit              S1        S2
        Submit              S1        S3
```

Neither row can supply a unique selection of `Submit`. The two declarations remain attributable
even if their endpoints coincide.

The **Machine Selected Member Meaning Projection** exposes one unambiguously resolved member in
its declared role. The exact reference provides the member's complete meaning through ADR-0089
Section 7.4 or ADR-0090 Section 6.3. The example expands the movement and endpoints of `T2` under
the shared `OrderMachine / Stable` qualification.

```text
Machine Selected Member Meaning Projection
    StateMachineDefinitionCandidateRef M1
    Membership Role
        → Transition
    Selected Member
        → StateTransitionDefinitionCandidateRef T2
    Selected Member Meaning
        Nominal Movement → Submit
        Nominal Machine Scope → OrderMachine
        Resolved Version Candidate Coordinate → OrderMachine / Stable
        Source → StateDefinitionCandidateRef S1
        Target → StateDefinitionCandidateRef S2
```

Equality preserves each projection's exact subject, role, exposed correspondence, meaning and coverage.
One member cannot establish complete membership. Endpoint observations alone cannot establish lawful
membership. No Candidate observation grants movement permission or establishes an actual condition.

Derived analysis remains outside Candidate meaning (Section 16.7). CRI may prepare compiler-time
relations under ADR-0077 Section 14.7. Selection legality and current State interpretation remain
with their respective authorities.

### 13.7. HIR Seal and Legal Establishment Entry

Seal requires complete resolved meaning and referenceable direct relations for the observation unit. It
preserves source interpretation and judgment correspondence. An unlawful endpoint membership or prohibited
cycle may be fully resolved and therefore is not inherently a Seal failure.

Complete Machine membership visibility requires coherent coverage of the declared domain. Recovery or
incomplete relations cannot be published as complete; a partial projection is lawful only within its defined
scope.

Seal establishes neither Definition legality nor Binding. Seal failure belongs to the compiler under ADR-0071,
with no synthetic owning refusal for a judgment that could not enter.

### 13.8. Handoff and Protocol Evolution

Section 14 consumes visible HIR through the observations above. Each determinant must remain
traceable to its outcome. Establishment cannot reconstruct omitted meaning from source, host
objects or compiler-private knowledge.

ADR-0071 and ADR-0075 govern retention, lifetime, visibility and subsequent consumption. Candidates cannot
replace authoritative observations. Compatible protocol extensions may add qualified observations without
changing Definition meaning; unknown required meaning cannot be ignored or treated as absence.

## 14. State Machine Definition Establishment

### 14.1. Judgment Subject and Entry

Each authority judges its own complete, visible Candidate under the exact Owning Authority and the
Machine Version Binding corresponding to the resolved coordinate. Section 13.6 supplies the Machine
observation. Member judgments use ADR-0089 Section 7.4 and ADR-0090 Section 6.3. A combination of
legal Projections suffices when it covers everything the judgment requires (ADR-0063 Section 4.7.1).

| Authority        | Subject                              | What the judgment determines                                                              |
|------------------|--------------------------------------|-------------------------------------------------------------------------------------------|
| State            | One nominal condition                | Whether the exact declaration and Machine scope satisfy State law.                        |
| State Transition | One named movement                   | Whether its directed Source and Target correspond to the declared movement in that scope. |
| Machine          | One complete vocabulary and relation | Whether the declarations can participate together under Section 14.2.                     |

The selecting Interaction and its Operation contribute no Definition prerequisite. Actual conditions
and requests arise only on application.

### 14.2. Membership Legality and Closure

Machine applies Sections 5.2–5.3 to both complete roles. Each member coordinate must designate a
single declaration. Every ordinary Source and every Target must correspond to the exact State
included in this vocabulary. A directed Source–Target pair admits at most one Transition, including
pairs starting at Intrinsic Origin (ADR-0090 Section 4.2).

**At least one Transition must lead from Intrinsic Origin to a member State.** This also excludes
an empty vocabulary or relation. Several first movements are lawful under Section 5.4.

A Machine may contain unreachable States, unreachable Transitions or disconnected parts. Reachability
analysis can identify them under Section 16.7. A sink may still support observation or continuation.
A cycle in the State graph alone cannot decide the legality of a composed progression (Section 6.4).

### 14.3. Independent Judgments and Semantic Dependencies

Resolving a short Endpoint name requires enough of the State declaration scope to prove a unique
target. It need not wait for the complete Transition relation. For example, interpreting `Submit`
requires exact references to `Draft` and `Submitted`. Its judgment can use those resolved meanings
without waiting for every State judgment to finish.

Machine uses the direct Endpoint observations of ADR-0090 Section 6.4 to judge their correspondence
across the vocabulary. Each authority relies on guarantees already supplied by the others. Only an
actual dependency delays a judgment. In particular, a completed collision in Section 13.4 can be
judged even when the conflicting coordinate cannot supply an individual Member Reference.

### 14.4. Joint Definition Establishment

One Machine Definition and all its declared State and State Transition Definitions acquire authority
together. Each owner retains its judgment and establishes its own Definition. The indivisible boundary
is reached when all three conditions hold.

1. Every required member judgment and the Machine judgment have succeeded for the same complete
   declaration under the qualification in Section 14.1.
2. The participating Definitions correspond exactly to the judged membership. Every direct relation
   resolves coherently within that result, including each Transition's correspondence to the State
   Definitions that establish with it.
3. The judgments and their prerequisites remain valid at establishment. Coverage still supports
   every claim of completeness, uniqueness and absence, including the exclusion of additional
   conflicting members.

Before that boundary, independent work may use lawful Candidate observations and judgment evidence.
No participant gains a new Established Definition Reference early. At the boundary each Definition
has its own identity and exact direct relations (Section 15). A consumer may then observe a narrower
Projection under Section 16 without reconstructing the full Machine.

A change between judgment and establishment requires current evidence for every affected guarantee.
For example, an added Transition can invalidate pair uniqueness while preserving each previously
observed Endpoint. Unaffected evidence may remain usable under Section 18. Neither an earlier
attempt nor a shared Generation number proves that the observations belong together.

### 14.5. Definition-Time Required Basis and Applicability

The present declaration law requires no independently Established member as a prerequisite to any
of these three Definition judgments. An Endpoint identifies a State Candidate. The successful
judgments required by Section 14.4 are conditions of the same establishment. Treating its outputs
as prior Basis would create a cycle under ADR-0063 Section 8.7.

Definition-time Required Basis instances, Basis Resolution, Basis Binding and Complete Basis are
therefore `NOT-APPLICABLE`, as are separate Definition Applicability and arbitration judgments.
The Authority and Version prerequisites remain mandatory. Binding and Composition retain their own
requirements under Section 6. Actual Movement follows ADR-0090 Section 8.

### 14.6. Definition Judgment Results and Attribution

Under the current carrier law, lawful entry leaves no further independent State or Transition
Definition violation. A successful member judgment satisfies only its share of Section 14.4.
Machine owns the following distinctions.

| Case                                                               | Result and attribution                                                                                                                   |
|--------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| All joint conditions hold                                          | The complete group establishes as shown in Section 14.7.                                                                                 |
| An entered Machine judgment establishes a membership violation     | One State Machine Definition Refusal preserves the exact Candidate, qualification, violated obligations and all implicated declarations. |
| A required input is unresolved, unavailable or inapplicable        | The dependent judgment cannot enter. The prerequisite retains its own attribution.                                                       |
| Loss of trust or compiler failure leaves the outcome indeterminate | Preserve the uncertainty under ADR-0063 Section 4.7.2. Neither success nor refusal may be inferred.                                      |

If joint establishment fails, the attempt establishes no new participant Definition. Earlier
independent results remain intact. A later failure elsewhere cannot undo a completed joint
establishment. World visibility and durable history publication follow ADR-0063 Sections 6.9 and
10.7–10.8 and ADR-0053 Section 4.3.

**Conflict attribution.** Suppose `Closed` occurs twice, `Submit` and `Resubmit` both designate
`Draft → Submitted`, and no movement starts at Origin. The duplicate leaves both endpoints
unambiguous, so all three violations belong to the same Machine refusal. The two conflicting rows
of `M2` in Section 13.6 claim the same name `Submit` for different pairs.

Continue every independently reachable judgment while its inputs remain trustworthy. Preserve each
established violation with its own declaration evidence through the end of compilation so the final
diagnostics report all conflicts. A late result must still match the Candidate it judged. Grouping
diagnostics must preserve independent causes and must never invent a failure for an unentered judgment.

### 14.7. Establishment Example and Handoff

For `M1` in Section 13.6, the three State judgments cover `S1–S3` and the three Transition judgments
cover `T1–T3`. Machine judges their complete relation. The labels below identify the seven results
of this one successful establishment.

```text
State Machine Definition Candidate Projection     M1
Owning Authority Binding                          OrderMachine
Version Binding                                   OrderMachine / Stable
Successful State judgments                        S1, S2, S3
Successful State Transition judgments             T1, T2, T3
Successful Machine membership judgment            M1
Current correspondence and coverage               Section 14.4
    → Joint Definition Establishment

Established State Machine Definition
    EstablishedStateMachineDefinitionRef           M
    Owning Authority Binding                       OrderMachine
    Version Binding                                OrderMachine / Stable
    Established State Vocabulary
        EstablishedStateDefinitionRef              D1 → OrderState.Draft
        EstablishedStateDefinitionRef              D2 → OrderState.Submitted
        EstablishedStateDefinitionRef              D3 → OrderState.Closed
    Established Transition Relation
        EstablishedStateTransitionDefinitionRef    E1 → Create
        EstablishedStateTransitionDefinitionRef    E2 → Submit
        EstablishedStateTransitionDefinitionRef    E3 → Close
```

| Transition  | Source           | Target |
|-------------|------------------|--------|
| E1 · Create | Intrinsic Origin | D1     |
| E2 · Submit | D1               | D2     |
| E3 · Close  | D2               | D3     |

The Transition Definitions supply these endpoints directly. The single membership of `D2` supports
both uses. If the Target of `Close` cannot resolve, the complete relation is unavailable even when
`Submit` can be judged. No smaller Machine takes the place of `M1`.

## 15. Established Material, Identity and World Placement

### 15.1. Material Classification

The proposed classification distinguishes separately referenceable Definitions from actual
application material without requiring separate physical records:

| Material                                  | Proposed semantic role                                                                                              |
|-------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Established State Definition              | The exact nominal condition and its Authority and Version relation.                                                 |
| Established State Transition Definition   | The exact directed movement with established endpoint correspondence.                                               |
| Established Machine Definition            | The complete lawful vocabulary and movement relation.                                                               |
| Established IDL Binding                   | The exact authoritative selection and its admitted qualifiers.                                                      |
| Machine Application and current condition | The exact Flow and applicable Machine, with Intrinsic Origin or the currently established State.                    |
| Established Movement Occurrence           | One reliably completed request, its determining basis, judgments and whole outcome (ADR-0090 Sections 8.7 and 9.1). |

State and Transition Definitions remain separately referenceable even when membership shares their
backing. A successful Movement Occurrence and its target relation identify the particular State
establishment (ADR-0089 Section 10.3). A completed unsuccessful request retains its causes and
requested target without a target establishment. Neither source judgment nor Permission requires
a separate Occurrence. Historical success alone cannot establish the current condition.

### 15.2. Established Definition Meaning and Identity

Established Definitions preserve the establishing Authority and the determinants in ADR-0089 Section 7.1, ADR-0090
Section 6.1 and Section 13.1. Owning Authority Binding and Version Binding follow ADR-0063 Section 6 and
ADR-0053.

State retains its Machine-qualified nominal scope and established declaration correspondence; Transition
retains its endpoints through Established State Definition references or intrinsic origin. Machine retains
complete authoritative membership through Established member references. Binding preserves the selected
Definition identities and selection correspondence.

Runtime values cannot reconstruct established meaning. Content equality, exact Definition reference equality
and application identity remain distinct, including across Versions.

### 15.3. Reference Domains

The proposed Established Definition reference domains are:

```text
EstablishedStateDefinitionRef
EstablishedStateTransitionDefinitionRef
EstablishedStateMachineDefinitionRef
```

IDL selection uses the common Established Binding reference. Kontrakt preserves exact Application
correspondence under Section 8 and ADR-0063 Section 6.5. An `EstablishedMovementOccurrenceRef`
identifies the completed request under ADR-0090 Section 8.7.

Current-condition observation needs no separate reference domain if the application and its established
relation provide the required identity, currentness and correspondence. A member or endpoint can be observed
through its Definition without another independent Definition.

No reference encoding is prescribed. Candidate and Established references remain distinct semantic kinds
regardless of encoding.

### 15.4. Canonical Contract World

Under ADR-0063 Section 10, the Canonical Contract World contains established Definitions and authoritative IDL
Bindings. Their protocols preserve lawful membership, movement and selection; the World does not absorb their
authority. Actual conditions are not Definition determinants.

Actual applications and movement results are outside Definition membership, retaining the World and Version
relations that determine meaning or applicability. Backing may be shared without erasing this distinction.

A complete World observation cannot mix incompatible Definitions or Bindings. Actual conditions require their
own applicable observation. World visibility does not prove application availability, and condition
unavailability alone does not erase a Definition.

## 16. Established Semantic Protocol and Legal Consumption

### 16.1. Protocol Boundary

The Established Semantic Protocol exposes owner-established meaning under ADR-0063 Section 11 and ADR-0075.
Each observation identifies its exact subject and provides the required completeness and validity guarantee.
Implementation internals and source evidence confer no authority.

Kontrakt-controlled mediation obtains and qualifies the observation. The producer owns its meaning; consumers
gain no right to manage or reconstruct private material. Logical mediation requires no separate transport
mechanism.

### 16.2. Established Definition Projections and Binding Use

Complete Definition projections expose the exact reference, Authority and Version with Section 15.2's
determinants. Equality preserves the complete observation, including member or endpoint correspondence.

Consumers obtain the Established Binding from its owning protocol. The complete selection covers the
selecting scope and subject, role, target Definitions and admitted qualifiers. Equality covers that
relation. A State or Transition use retains its exact Machine-qualified member correspondence even
when a carrier is shared. Explicit absence remains distinct from unavailability. Binding alone
establishes neither actual Application nor movement permission.

### 16.3. Direct and Fine-Grained Definition Observations

The proposed definition observations are:

| Projection                              | Complete observation                                                                      | Scope of equality                                             |
|-----------------------------------------|-------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| Established State Condition             | Exact State Definition and its declared nominal scope.                                    | The exact reference and condition meaning.                    |
| Established Transition Endpoints        | Exact Transition Definition, source condition and target Definition.                      | The exact directed relation and its reference correspondence. |
| Established Machine State Vocabulary    | The complete authoritative State membership.                                              | The exact Machine and entire membership relation.             |
| Established Machine Transition Relation | The complete authoritative Transition membership and available direct endpoint relations. | The exact Machine and complete exposed relation.              |
| Established Selected Member             | One exact member and required meaning under its authoritative membership.                 | The member correspondence and complete exposed meaning.       |

One selected member establishes no coverage of the others. A complete relation includes the entire declared
domain without exposing storage order when it is non-semantic. Consumers rely on established endpoint legality
rather than judging it again. ADR-0089 Sections 5 and 7 govern which State observations a use may request.

### 16.4. Machine Application Observation

An Application observation identifies the Flow and applicable Machine Definition through the qualified
use in Section 8. A consumer requesting the current condition, an exact State test or historical
information receives only the observation authorized by ADR-0089 Section 10.

### 16.5. Coherence, Coverage and Availability

For a complete vocabulary or relation, the producer must establish coverage of the requested domain, including
the absence of additional members. A selected-member observation supplies only its qualified meaning.
Consumers cannot amplify either guarantee.

Multiple observations must be compatible under the applicable law; a shared numeric Generation or State
spelling does not establish coherence. Joint actual observations follow Sections 9–10.

Availability follows ADR-0063 Section 11.6. Non-retention or non-materialization does not by itself establish
semantic absence. Unavailable required meaning prevents dependent consumption; untrusted material cannot serve
as an origin or successful negative query.

### 16.6. Consumer Authority and Disclosure

Consumers may rely on the complete meaning they are entitled to observe. Observation transfers no
establishment authority and permits neither reconstruction of undeclared movements nor permission inferred
from implementation.

Possessing a reference does not authorize public disclosure. Publication, Output and Diagnostic Evidence
govern their respective outward presentations; internal State, selection and failure material require the
owning disclosure law.

### 16.7. Derived Knowledge Boundary

The declared relation supports derived knowledge about future movement. It is not another State or Machine
Definition and remains qualified to its determinants.

Topology, for instance, supports reachability but does not establish future Operation effects or concurrent
independence. Those analyses also require applicable realization and other Contract knowledge.

Derived products follow their own producer protocols. They may discharge an obligation only when its guarantee
is proven under Section 19, without replacing owning authority. No specific analysis or index is required in
Machine Definition material.

## 17. Version and Governed Application Boundary

### 17.1. Definition Identity and Version

Version is an explicit authority coordinate (ADR-0053), not a physical revision or automatic conversion. The
applicable Versioned Definition and Binding determine application meaning; equal names or endpoints in another
Version cannot authorize substitution.

One Machine Version qualifies both State and Transition Definitions. A changed Interaction selection
need not change the Machine Version unless it changes a Definition determinant.

### 17.2. World Qualification

The applicable World qualifies Definitions and Bindings explicitly wherever required. Actual condition
currentness differs from the current validity of compiler-produced World observations.

Publishing a World neither requests a movement nor ends an active Flow.

### 17.3. Existing Applications and World Change

If concurrent Worlds are admitted, each active Application retains its qualified meaning. Shared
resource obligations may still constrain concurrent work across Worlds. Version and Governance (ADR-0056, Proposed)
govern admission, continued consumption and any authorized change of World
during a Flow. Retaining backing alone cannot authorize migration. This ADR selects no replacement
policy.

## 18. Current Validity, Reuse and Semantic Preservation

### 18.1. Equality and Validity

Reference equality, complete Definition equality and narrow observation equality provide different guarantees.
Reuse requires current validity for the requested observation under ADR-0075, including relevant determinants
and lawful reference correspondence.

Historical results need no new judgment merely for lawful observation. A new movement requires its own
applicable authority; equal data or earlier permission cannot authorize a different application or condition.

### 18.2. Membership and Coverage Changes

Reuse of a complete relation requires current domain coverage. Adding an outgoing Transition may leave a
member observation valid while invalidating a claim to complete coverage, even if every previous member is
unchanged.

A changed selection may likewise affect application without altering the selected Definition. Adding another
eligible binding can invalidate a previously unique State resolution even if the selected carrier and its
Entries are unchanged. Consumers must preserve the direct relation and any negative or complete-coverage
guarantee they require.

### 18.3. Reuse of Derived Knowledge

A producer must establish current validity of derived knowledge for the requested meaning. Unchanged topology
does not justify reusing a proof that also depends on a changed Operation effect.

Dependency and projection scope determine the required observation. Physical grouping introduces no semantic
dependency; optimization cannot conceal a required determinant.

### 18.4. Protocol and Representation Freedom

Representation and evaluation changes do not constitute movement or new Definition. Protocol evolution permits
different realizations of the same observation, but unsupported required meaning cannot be omitted for
apparent compatibility.

V2 may retain or derive only needed material when meaning, coverage and current validity are established. Full
recomputation and incremental realization of the same application and determinants must preserve the same
required observation. No caching or dependency algorithm is prescribed.

## 19. Contract–Implementation Separation and Conformance

### 19.1. Replaceable Realization

Kontrakt may derive any realization from established State-Machine and other applicable Contract meaning,
eliminating unnecessary work and intermediate representations when observations are preserved. Logical
authority separation requires neither physical indirection nor materialization of every relation. No
particular interpreter, concurrency model, storage or communication mechanism is contractual.

### 19.2. Preservation of Judgment and Establishment

Proof or reuse may discharge computation only by establishing the same guarantee for the exact application.
Lack of proof is not evidence of violation; proof for one application does not authorize another. Discharge
preserves judgment meaning and attribution without removing required occurrences or inventing results.

Optimization may remove a physical read or combine physical work only if it preserves all required
intermediate judgments, observations, establishment boundaries and attribution. Equal final values
alone cannot establish this equivalence.

### 19.3. Concurrency, Communication and Security

Concurrent realization preserves Section 10's observation and establishment laws. Physical reordering cannot
determine a different winner without admitted ordering authority. Stale, corrupted or unauthorized material
cannot become authoritative through optimization.

Authority isolation applies across source resolution, Binding, actual application and observation. A State
from a different Machine or application cannot discharge a requirement merely because its value or
representation agrees. Reuse must also preserve the resolution domain (Section 18.2). Public or
implementation-provided Enum values are not evidence of actual State establishment.

Consumption needs no separate transfer, but its required subject, guarantee and coherence remain. Physical
ownership, publication and lifetime must support them; implementation choices are outside this ADR.

Resource exhaustion, unavailable observation and indeterminate realization remain distinct from Contract
refusal. Security and resource obligations follow their common laws; no new durability or external-effect
atomicity is implied.

### 19.4. Independent Conformance

Conformance must be judged independently of the chosen realization. Generated code, optimized execution and
retained analysis cannot certify themselves. Verification compares the established Definitions and Bindings,
application and basis, owning results and required observations.

It must distinguish unlawful declaration from non-entry, refusal from physical failure, and partial result
from complete establishment. It must preserve authority under stale observations, competition, repeated
attempts and incompatible Worlds. Conformance must include same-name States, shared carriers with distinct
Machine authority, multiple bindings and wrong-application substitution. A correct final State label is
insufficient if the required subject or judgment attribution is wrong. Test generation, proof mechanisms and
scheduling belong to separate designs.

## 20. Open Decisions

The following decisions affect the legality or observability of a Machine use. The scope of each
question is limited to what remains unresolved after ADR-0089 and ADR-0090.

| Question                         | Scope requiring decision                                                                                                                               |
|----------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| Multiple selections              | Compatibility requirements for Machines selected together (Sections 6 and 10.6).                                                                       |
| Identity and scope qualification | Binding roles, disambiguation and correspondence of qualified uses within a Flow (Sections 6, 8 and 13–15).                                            |
| State use and selection          | Which positions admit a requirement, observation or movement, how IDL qualifies the source and how long each use requires preservation (Sections 6–7). |
| Required Basis                   | Additional predecessor results, their suppliers and the boundaries where consumers may rely on them (Section 7.6 and ADR-0090 Section 8.2).            |
| Coordination                     | Which declared obligations supply joint boundaries or the order required by Section 10.3 across qualified uses (Sections 9–10).                        |
| Authoring and Binding            | Remaining import and declaration syntax, role grants, Binding decomposition and prerequisites of qualified uses (Sections 6 and 12–13).                |
| Eligibility queries              | Whether to expose a separate query about a possible movement and what a caller could rely on before making a request (Section 12.5).                   |
| Version and Governance           | Compatibility of Worlds and any permitted change affecting an active Flow (Section 17).                                                                |
| Outward meaning                  | Authorized consumers of actual State and public presentation of failures under the owning laws (Sections 7 and 16).                                    |

These questions keep the 1D closure gate open. Transaction scope belongs to the Transaction ADR (Section 9.1). Retry and
recovery policy remain deferred. Choosing a physical implementation
does not resolve a missing Contract rule.

## 21. Consequences

A Machine can be reused across Interactions without carrying a current State from one Flow to the
next. Within a Flow, Kontrakt can specialize access to the selected members and combine physical
work while preserving each request's meaning. A verifier can therefore distinguish two executions
that end in the same State but differ in which request established it or where a failure occurred.