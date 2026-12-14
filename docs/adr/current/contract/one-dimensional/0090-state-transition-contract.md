# ADR-0090: State Transition Contract

## Status

Draft

## Date

2026-12-15

## Revision Boundary

Extracted from the 2026-12-14 Draft of ADR-0050. That Draft revises ADR-0050, Accepted on 2026-07-26, but has not superseded it. This extraction is a Draft, not a transfer of Accepted authority. It does not by itself authorize moving the Accepted ADR to the historical directory.

The three successor Drafts separate the existing State, State Transition and Explicit State Machine Manifest authorities. The approved direction retains explicit Machine membership and IDL binding, equivalent Java and Kotlin authoring, Enum Entries as the basic State carrier, and Machine-qualified State identity. Other laws remain proposed unless already established by an Accepted ADR. OPEN marks decisions still requiring review. References to the other two Drafts describe the coordinated proposal, not independently Accepted authority.

KONTRAKT's existing pipeline situations need no duplicate user State declaration. The scope of additional user State semantics and authoring remains under discussion. The separate State Machine master worklist (2026-12-15) is an inventory for that discussion, not a specification adopted by this extraction.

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
- ADR-0063: Contract Establishment, Occurrence, Applicability, and Semantic Dependency
- ADR-0067: Lowering Contract
- ADR-0068: Fact Contract
- ADR-0069: Invariant Contract
- ADR-0071: Resolved Contract HIR Semantic Boundary, Deterministic Visibility, Lifecycle, and Reuse
- ADR-0073: JVM Platform-Native Contract Ratification and External Contract Infiltration Boundary
- ADR-0074: Compiler Result, Explicit Unsuccessful Result, Recovery, and Observation Boundary (Proposed)
- ADR-0075: Compiler-Produced Material and Knowledge, Protocol-Mediated Consumption, Validity, Reuse, and Incremental Boundaries
- ADR-0077: Contract Relation Infrastructure — Relation Information Preparation, Source Candidates, and Coverage
- ADR-0079: Type Interpretation and Semantic Binding
- ADR-0084: One-Dimensional Standard-Library Semantic Acquisition and Interpretation Boundary
- ADR-0085: Compiler Type Architecture and Information Lifecycle (Draft)
- ADR-0088: Operation Declaration, Resolved Semantic Surface, and Realization Boundary
- ADR-0089: State Contract (Draft)
- ADR-0091: Explicit State Machine Manifest (Draft)

---

## 1. Context

State Transition declares a directed movement within an explicit Machine. State owns the condition, and the
Machine closes the declared relation. Operation owns the action; movement supplies neither its implementation
nor the authority to invoke it. The Contract allows Kontrakt to judge movement without giving the user an
executable state-management body.

## 2. Problem

A declared edge does not establish that its source is applicable or that its target has been reached.
Permission may cease to be usable before establishment, and several independently permitted movements may
compete. A correct target label is not enough to establish the correct subject, basis or result. The Contract
must distinguish the directed relation, permission and actual establishment.

## 3. Decision Drivers

Preserve the independent movement judgment, exact endpoint correspondence and lawful current-condition use.
Declaration order, completion order and implementation behavior confer no priority. The compiler may derive
control without imposing a particular dispatcher, scheduling mechanism or runtime representation.

## 4. Movement Meaning and Authority

### 4.1. Movement Meaning

A Transition declares movement from one exact source establishment condition to one exact target State in the
same Machine. Its source is either `Unestablished` (ADR-0091 Section 5.4) or an established declared State;
its target is always a declared State.

Movement is declarative and independent of the Interaction's cause. A Transition has no executable body and
cannot perform an Operation, judge another Contract's predicate or change factual information itself.

### 4.2. Identity and Endpoint Relation

Each Transition has a nominal identity, exactly one source and exactly one target within its Machine. Approved
movements are declared in the Machine surface. A State use need not repeat a Transition handle if the
applicable movement can be uniquely determined under its admitted binding law.

The earlier ADR prohibits distinct handles for the same endpoints. Whether that restriction is necessary in
the revised model remains OPEN (ADR-0091 Section 20). A State-only use must not leave the required movement
ambiguous. Declaration order carries no priority.

Endpoint equality does not establish general Definition or reference equality. Candidate observations retain
distinct handles and their relations even when the declarations violate this rule.

### 4.3. Movement Direction and Topology

The earlier V1 profile permits branching but prohibits self-transitions and cycles within one application.
This restriction is under review. The proposed origin law does not permit movement back to `Unestablished`.

State-preserving work is not represented as a self-transition. A new governed application, if admitted, is not
regression of the previous one. Repeated work and topology are therefore separate questions (ADR-0089 Section
5; ADR-0091 Section 7).

Admission of cyclic or self-directed movement in the revised profile remains OPEN. Reachability assumptions
must stay within the profile that justifies them and preserve its observation and occurrence laws.

### 4.4. Movement and Operation

Operation declares an action (ADR-0088); Transition declares movement. The Interaction Manifest relates them
without making either an enclosing authority.

Several Operations may use the same declared movement under the applicable selection and control laws. A
Transition must not execute an Operation, nor does completing an Operation establish its target. Even an
Operation with result `none` may carry a movement obligation.

### 4.5. Permission and Establishment

Definition legality establishes membership in the movement relation. Application judgment determines
permission from the applicable condition. Neither establishes the target.

Only the complete declared outcome can establish the target, including every independently required judgment
and the applicable Composition (Section 8; ADR-0091 Section 9).

## 5. Authoring and Source Qualification

The Transition carrier is declarative and has no executable body. Java and Kotlin must express equivalent
meaning; the exact SDK carriers and representation of the intrinsic origin remain OPEN. Resolution identifies
the nominal declaration and its qualified endpoint references through the admitted source and membership
relations, rather than through host identity or ordering. Common source qualification follows ADR-0091
Sections 12.1, 12.2, 12.3 and 12.4.

## 6. Resolved Transition HIR

### 6.1. Resolved Transition Definition Meaning

Identifies the nominal movement and declared scope. Its source denotes the intrinsic origin or one State
Candidate; its target denotes one State Candidate. Actual conditions and permission are not Definition
determinants.

### 6.2. Candidate Reference and Protocol

`StateTransitionDefinitionCandidateRef` identifies the exact resolved Transition Candidate and its Identity
and Version coordinates. The complete projection exposes its Transition Definition Meaning. The Transition
Candidate Endpoints observation preserves the source condition, target State Candidate and exact
correspondence. The two singular endpoint coordinates need no independent reference domain.

HIR retains distinct resolved handles with identical endpoints for owning judgment, even if the declarations
are unlawful. Equality preserves the nominal movement, scope and directed relation; it does not merge distinct
nominal Definitions. Shared Candidate and Seal laws follow ADR-0091 Sections 13.2, 13.4, 13.5, 13.6, 13.7 and
13.8.

## 7. Transition Definition Establishment

### 7.1. Transition Definition Basis

For each State endpoint of a Transition Definition:

```text
requirement coordinate
    sourceStateDefinition (when the source is a State)
    targetStateDefinition (for the target)

required meaning
    the exact Established State Definition corresponding to that endpoint

cardinality
    exactly one for each applicable endpoint requirement

permitted absence
    no
```

An origin source does not instantiate a State Definition requirement; this is not permitted absence. The
target always requires its State Definition. Endpoint and scope correspondence survive physical reuse.

### 7.2. Transition Definition Judgment

The Transition Definition judgment consumes the complete Candidate and its applicable Established State
endpoints. It judges nominal identity, scope and directed endpoint law, without judging an actual movement.
The Machine judges complete membership and topology; the Definition alone cannot authorize movement in an
application. The common Definition judgment, applicability and handoff laws are in ADR-0091 Sections 14.1,
14.4, 14.5, 14.6 and 14.7.

## 8. Movement Application, Judgment and Establishment

### 8.1. Actual Movement Application

A movement application concerns the exact Interaction, the applicable Machine application, the approved
movement determined under the binding law and the declared boundary. A new lawful application differs from
physical reevaluation; equal resulting conditions do not identify occurrences.

This draft proposes an independent logical Movement Occurrence when its owning judgment enters and produces an
established result. Sections 8.4 and 8.7 address its relation to State judgments. The determining basis and
outcome must remain attributable to the application, without requiring per-attempt records or history.

### 8.2. Required Basis Law

An actual movement requires the authoritative control relation and applicable condition of its Machine
application. Additional independent results are required only under an admitted relation. No implicit
alternative source is allowed.

These proposed requirements express logical meaning, not IDL grammar or a physical schema. Definition-time
selection must already be established (ADR-0089 Section 8; Section 7; ADR-0091 Section 14).

```text
requirement coordinate
    movementBinding

required meaning
    the Established Binding identifying the qualified Machine, the
    declared State use and the applicable Interaction boundary

cardinality
    exactly one for the particular movement obligation

permitted absence
    no
```

```text
requirement coordinate
    currentCondition

required meaning
    one authoritative current establishment condition of the exact
    Machine application required by movementBinding

cardinality
    exactly one

permitted absence
    no
```

`Unestablished` may satisfy `currentCondition` positively; it is not permitted absence. If admitted, a
non-movement condition or observation requirement has its own basis law. It is not a missing
`movementBinding`.

Each admitted predecessor requirement must specify its semantic kind, required result, source correspondence,
cardinality and permitted absence. Results needed only for completion belong at that boundary, not in a
circular prerequisite of a judgment on which their establishment depends.

The precise State-use law, approved movement determination, overall cardinality and additional requirement
catalog remain OPEN. There is no generic `result` wrapper.

### 8.3. Resolution, Binding and Applicability

Resolution obtains a source through its producer's protocol. Binding relates it to the dependent application;
Applicability qualifies that binding (ADR-0063 Section 7). Finding a source does not establish Binding;
reference possession alone does not establish Applicability.

Definition, selection, application and World determine the source domain. Another application, a similar
Definition or an earlier observation without current qualification cannot substitute. No fallback Transition
or Machine is selected.

Complete Basis requires applicable bindings for every instantiated requirement at its specified cardinality.
Missing, unavailable or inapplicable sources prevent entry; an applicable observation of a different State may
support a negative judgment. Applicable Context includes only the material determining consumption, not
ambient implementation state.

### 8.4. Independent Judgment

Under ADR-0091 Section 4.4, State judges the establishment condition required at the boundary; Transition
judges movement from that condition against its declared relation. Membership and endpoint legality must
already be established. Runtime judgment cannot repair an unlawful Definition or selection.

An ordinary movement requires its exact source State; first establishment requires the intrinsic origin.
Mismatch belongs to the State-Machine refusal law, not Admission or Invariant. Allocation of negative results
and their independently observable vocabulary remain OPEN, subject to the independent judgments required by
ADR-0069 Section 17.

Permission identifies the declared target as eligible for establishment. It establishes neither a new
condition nor authority over another Contract's material.

### 8.5. Judgment–Use Correspondence

Movement basis must remain applicable at establishment. Permission based on a prior source cannot justify
establishment against a different current condition without a lawful new application or valid reevaluation
under the governing law.

A physical conflict may invalidate attempted use without establishing refusal. Refusal requires lawful entry
into the owning judgment. A later failed attempt cannot rewrite an earlier successful judgment.

Realization must preserve the exact subject and required observations through the joint boundary; the
mechanism is replaceable.

### 8.6. Complete Movement Outcome and Target Establishment

Movement establishes only when the complete outcome required at its boundary is satisfied, including
independent Composition results and lawful correspondence to the source condition.

Only the target of the approved movement determined under the binding law may establish. An Operation result,
callback or observed value cannot independently authorize a different target. An origin movement establishes
the first State; other movements replace the established source condition.

Where Composition requires joint establishment, target visibility must preserve the indivisibility of ADR-0091
Section 9.

### 8.7. Occurrence Meaning and Attribution

The proposed Established Movement Occurrence identifies the application, Versioned Definition, determining
basis and outcome. Its basis retains the relevant source and independent result relations. Success identifies
the established target; refusal records its owning negative meaning without establishing a target.

Non-entry creates no synthetic Occurrence. Inconclusive execution or loss of trust cannot manufacture success
or refusal. An earlier judgment may retain its own result even when the movement outcome is indeterminate.

Whole movement outcome differs from intermediate permission. Independent State or Transition Occurrences,
their result vocabulary and identity remain OPEN (ADR-0091 Section 15). No retention duration or physical
event log is required.

## 9. Movement Results, Failure and Closure

### 9.1. Outcome Boundary

Success establishes the declared target (Section 8.6). Source-mismatch refusal means that a lawful observation
does not satisfy the source requirement; it establishes no replacement condition.

Whole movement outcome differs from permission. Separate State and Transition result vocabulary and
attribution remain OPEN. Another Contract's unsuccessful application is not movement refusal.

### 9.2. Failure Attribution and Non-entry

ADR-0057, ADR-0063 and ADR-0071 distinguish the following cases:

| Case | Semantic consequence |
| ------------------------------------------------------ | ------------------------------------------------------------------------------- |
| Unresolved declaration or incomplete HIR | No visible complete Candidate for the dependent judgment. |
| Complete but unlawful Definition | Refusal by the responsible Definition or Composition judgment. |
| Unlawful movement selection | Definition-time selection or Binding failure, not an actual movement refusal. |
| Required condition unavailable or inapplicable basis | No lawful entry into the dependent judgment. |
| Applicable condition with incompatible source | State-Machine-owned negative judgment under its law. |
| Another applicable authority refuses | That authority's own result; no partial joint establishment. |
| Realization cannot complete a permitted movement | Realization failure; it is not evidence of a source mismatch. |
| Outcome cannot be established reliably | Indeterminate outcome; no manufactured success or refusal. |

Compiler-owned unsuccessful results and recovery follow the common Result law, including unresolved ADR-0074
decisions. Authorized diagnostic evidence may describe the outcome but cannot establish it.

Active-boundary completion follows ADR-0057. Later failure preserves earlier independent results. An
unsuccessful joint proposal creates no condition of its own; other lawful movements may independently have
changed the application.

### 9.3. No Movement and Preservation

Explicit movement absence introduces neither movement judgment nor target establishment. A separately admitted
condition requirement or observation may still apply. Neither case creates a self-transition.

No successful movement in one Interaction does not prove that other Interactions left the condition unchanged.
Such a claim requires observation of that broader scope.

### 9.4. Semantic Closure and Completion

Semantic closure means that a declared movement or class of movements is no longer legal under the established
relation and condition. In the fixed acyclic profile, a movement that cannot be reached again cannot succeed
later in that same application.

Closure is distinct from Operation Completion under ADR-0088 and from the external meaning established by
Publication and Output. It also implies neither completion of outstanding execution nor the end of consumption
or safe reclamation. Realization may retire unnecessary work or coordination only when independently
justified.

## 10. Established Material and Legal Consumption

### 10.1. Established Transition Definition and Protocol

`StateTransitionDefinitionRef` identifies the Established Transition Definition. Its complete observation
exposes Authority, Version and the exact source and target relation. Established Transition Endpoints exposes
the directed relation and reference correspondence, including the intrinsic origin when applicable. Equality
preserves this entire exposed relation. Consumers rely on established endpoint legality instead of judging it
again.

The Definition is separately referenceable even when storage is shared. Neither its observation nor an actual
permission establishes a target. Common material, World and protocol laws follow ADR-0091 Sections 15.1, 15.2,
15.3, 15.4, 16.1, 16.2 and 16.3.

### 10.2. Movement Occurrence Observation

These proposed projections depend on the application and occurrence decisions in ADR-0089 Section 9; ADR-0091
Sections 8 and 15; Section 8.

Exposes the exact occurrence reference, Versioned Definitions, determining basis and established outcome.
Success preserves source-to-target correspondence; refusal preserves the owning negative judgment. Equality
covers the complete occurrence and attribution. A physical attempt is not an occurrence.

Historical movement cannot substitute for current condition without valid producer-owned correspondence.
Separate State or Transition judgment projections are required only when the owning outcome law establishes
independently observable material. Their catalog and reference domains remain OPEN.

## 11. Open Decisions

Determine endpoint uniqueness, the exact movement use and source restriction law, the distinction between
permission and a required establishment obligation, the result vocabulary and independent State/Transition
Occurrence material. The exact Java and Kotlin carrier and the movement judgment, attribution and Basis laws
require review.

The design direction favors forward-only pipeline movement. The previous acyclic/no-self-transition
restriction remains a candidate for retention; the precise scope across continuing applications and repeated
Interactions, and the topology profile, are not silently decided by this split. Arbitration and cross-Machine
composition remain open under ADR-0091 Section 20.

## 12. Consequences

An approved movement has precise endpoints without containing business computation. Actual movement still
requires the applicable condition, independent judgments and complete establishment. A physical attempt, a
permission and an established movement are not interchangeable. The unresolved topology and occurrence laws
prevent acceptance.
