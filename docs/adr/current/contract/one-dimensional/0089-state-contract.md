# ADR-0089: State Contract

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
- ADR-0053: Version Contract
- ADR-0055: Whole Machine, Pipeline Composition, and Contract Concurrency
- ADR-0057: Failure Contract, Explicit Machine Failure, Attribution, and Realization Boundary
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
- ADR-0075: Compiler-Produced Material and Knowledge, Protocol-Mediated Consumption, Validity, Reuse, and Incremental Boundaries
- ADR-0077: Contract Relation Infrastructure — Relation Information Preparation, Source Candidates, and Coverage
- ADR-0079: Type Interpretation and Semantic Binding
- ADR-0084: One-Dimensional Standard-Library Semantic Acquisition and Interpretation Boundary
- ADR-0085: Compiler Type Architecture and Information Lifecycle (Draft)
- ADR-0088: Operation Declaration, Resolved Semantic Surface, and Realization Boundary
- ADR-0090: State Transition Contract (Draft)
- ADR-0091: Explicit State Machine Manifest (Draft)

---

## 1. Context

State expresses a named condition of an explicit machine. It gives the machine a contractual distinction that
may be required for movement, condition-dependent continuation or admitted observation. It does not define the
action that produces that condition or the mechanism that maintains it.

State Transition declares movement; Explicit State Machine Manifest closes the applicable vocabulary and
relation. The three authorities remain independent within the State-Machine Axis. Kontrakt derives control
from their declared relations rather than asking user realizations to implement a second state machine.

## 2. Problem

A carrier Entry names a declaration, not the condition of an actual application. Treating a host Enum value,
Fact or judgment result as authoritative State would confuse declaration, establishment and observation. The
same carrier may also be reused in distinct Machines, so a correct label alone cannot establish the correct
subject.

The Contract must preserve these distinctions and express only the additional machine meaning that the user
intends. Kontrakt already knows the meanings established by other Contracts and the progress of its
implementation; these require no duplicate user State declaration. How independently useful observation and
control justify a State remains a design question.

## 3. Decision Drivers

Preserve explicit, Machine-qualified authority while allowing concise State references. The authored condition
must have independent meaning, and its lawful use must preserve the exact subject and current validity. Java
and Kotlin are equal authoring targets. Neither an SDK representation nor an execution strategy determines the
Contract.

## 4. State Meaning, Identity and Authority

### 4.1. State Meaning

State names a machine condition whose establishment has independent significance for lawful continuation or
admitted observation. A declared movement may distinguish conditions, but the necessity test is not restricted
to outgoing movements. Whether a particular observation independently justifies a State remains open (Section
5; ADR-0091 Section 7).

Removing a necessary State would lose a declared distinction on which lawful movement or an admitted
condition-dependent obligation relies. Merely renaming a Fact, judgment result or implementation phase does
not justify a State.

This extension would authorize neither arbitrary predicates nor a separate permission table. The precise
necessity test remains OPEN, including whether lawful observation alone can justify distinct sinks (ADR-0091
Section 20).

### 4.2. Identity and Membership

State identity is Machine-qualified. A State identifies one nominal condition within its Machine authority.
Its carrier declaration identifies the authored member, not a global contractual condition.

Distinct Machines may reuse the same Enum carrier or Entry. Each establishes its own State meaning. Sharing a
carrier, an Entry, a name or an identical movement relation does not identify their State Definitions.
Conversely, several lawful references to the same State Definition do not create new Definitions merely
because different Operations use them.

Membership follows the complete declared relation in ADR-0091 Section 5. The nominal Machine scope qualifies
State candidates before Machine Definition Establishment; no cyclic establishment prerequisite is introduced.
Definition identity, the IDL Binding through which it is used and the identity of an actual Machine
application remain distinct (ADR-0091 Sections 6 and 8; Section 9).

This law does not require a new global identifier scheme. The exact identity determinants and reference
representation follow Section 7, ADR-0090 Section 6 and ADR-0091 Sections 13 and 15. Version qualification
follows ADR-0091 Section 17.

### 4.3. State and Information

Fact expresses immutable information; State expresses a condition with independent control significance. State
carries no factual payload. Information explaining a movement remains with the Contract that owns it.

For example, `Open` and `Frozen` may distinguish lawful movements. The reason for freezing belongs to factual
or policy meaning, not to the State itself.

Host behavior establishes no State by itself. An Established Fact alone grants no movement authority.

### 4.4. State and Contract Results

A Contract result retains its own meaning even if it determines continuation. Kontrakt can represent the
corresponding pipeline situation without requiring a user-declared State. A pipeline position therefore
introduces no automatic State Contract.

An independently declared condition may require another Contract's result as movement basis. Consumption
follows that producer's protocol without reinterpreting its judgment. The two directions of this relation are governed by Section 5 and ADR-0091 Section 7.

### 4.5. State and Realization Conditions

Implementation lifecycle and pipeline progress may change while the contractual State remains established.
Readiness or suspension, for example, establishes no movement unless the declared obligations require and
authorize one. This distinction also applies to state machines used internally by the realization.

## 5. State Use and Contractual Control

### 5.1. Established State as Required Basis

This proposal admits an established condition as a semantic source for a Contract that explicitly requires it.
Observation grants no Transition or authority to replace the current condition.

The consumer must identify the application and required condition, then obtain an observation applicable to
its judgment and valid for its use. A State Definition asserts no actual establishment.

Each consumer retains its judgment law. Fact-local Invariant cannot acquire an external State dependency
(ADR-0069); Admission retains its Input-owned observation law unless its ADR expressly admits another
relation. This proposal creates no general State-query capability.

### 5.2. State-Preserving Control

A State-preserving action could require an independent condition. Repeated partial fulfillment, for example,
could require `Active` without establishing another State each time. Fact and Invariant still own the
information and integrity.

This illustrates condition-dependent control without a movement, not an implicit Operation permission matrix
or self-transition. Observation alone must not be mistaken for such a control requirement. Its use position,
consuming authority, validity boundary and outcome when the condition is unsatisfied remain OPEN. Until
admitted by an owning law, the example is not an executable V1 Contract.

### 5.3. Control Relation and Applicability

Only an explicitly admitted requirement can make continuation depend on a condition. It must distinguish the
required condition from the actual one and the consumer's observation from producer establishment.

Applicability under ADR-0063 qualifies a bound source for use; it does not decide movement. A valid
observation of the wrong State may support refusal rather than non-entry. Unavailable observations follow Section 9 and ADR-0091 Section 8.

An inferred implementation marker cannot satisfy the requirement. An established condition alone does not make
independent Contracts applicable.

## 6. Authoring and Source Qualification

Both Java and Kotlin must have a natural authoring API with equivalent Contract meaning. Enum Entries are the
basic carrier for State. Separate host classes are not required for individual conditions.

For example, the following declarations express the same kind of closed vocabulary:

```kotlin
package example.order.contract

enum class OrderState {
    Draft,
    Submitted,
    Closed,
}
```

```java
package example.order.contract;

public enum OrderState {
    Draft,
    Submitted,
    Closed
}
```

Neither declaration establishes a State. The Machine's explicit membership and IDL role grant qualify each
Entry under Section 4.2. The same carrier may be selected by distinct Machines; their State identities remain
separate. Host Enum identity, ordinal and declaration order supply no movement authority.

State remains payload-free. A State carrier must not introduce user-defined behavior or hidden initialization
as part of the Contract. The exact restrictions on host members and source expressions, and the SDK
representation of `Unestablished`, require review with both authoring APIs. The origin is not an ordinary
State Entry (ADR-0091 Section 5.4).

## 7. Resolved State HIR

### 7.1. Resolved State Definition Meaning

Identifies a nominal, payload-free condition qualified by its declared Machine scope, not an actual current
condition. Two Machines using the same carrier Entry yield distinct State Candidates. At resolution time the
scope is a nominal relation and requires no Established Machine Definition. Necessity is judged over the
complete applicable movement and admitted observation relations (ADR-0091 Section 14.1).

### 7.2. Candidate Reference and Protocol

`StateDefinitionCandidateRef` identifies the exact resolved State Candidate, including its Machine-qualified
nominal Identity and Version coordinates. The complete Candidate projection exposes its State Definition
Meaning. A fine-grained State Candidate Identity and Scope observation identifies the exact Candidate and its
nominal Machine authority relation.

State equality preserves the qualified declaration correspondence, not merely the carrier Entry. Resolution,
information retention, Seal and Candidate Protocol requirements shared by the three authorities follow
ADR-0091 Sections 13.2, 13.4, 13.5, 13.6, 13.7 and 13.8. A Candidate cannot satisfy an Established Definition
or actual-condition requirement.

## 8. State Definition Establishment

### 8.1. State Definition Basis

The proposed basis arrangement distinguishes nominal Machine scope from an Established Machine Definition.
State Establishment consumes its complete visible Candidate under Authority and Version law. It requires no
actual condition, movement Occurrence or Established Machine Definition merely to establish the declaration.

### 8.2. State Definition and Actual Judgment

State Definition Establishment judges the admitted nominal condition, scope and payload-free meaning of its
own complete Candidate. Success establishes that Definition, not an actual condition. Refusal belongs to
State; missing prerequisites prevent entry. The higher-scope necessity judgment over the complete applicable
relation remains OPEN (see ADR-0091 Section 14.1).

At an actual movement boundary, the proposed State judgment concerns the required establishment condition of
the exact application. State and Transition judgments remain independent under ADR-0069 Section 17.
Negative-result allocation, condition-preserving and observation-only judgment laws, and the need for separate
State Occurrence material remain OPEN. The shared movement judgment and outcome law is in ADR-0090 Sections
8.4 and 8.7.

## 9. Current Establishment Condition

### 9.1. Current Establishment Condition

At an applicable boundary, one exact application has one of two mutually exclusive establishment conditions:

```text
Unestablished

Established(State)
```

The State belongs to the applicable Machine Definition; origin follows ADR-0091 Section 5.4. A lawful
observation identifies exactly one condition. Unavailability creates no third State.

Successful movement replaces the current condition without altering its Definition or invalidating earlier
truthful historical observations. Current authority and historical attribution are distinct.

### 9.2. Observation and Use

Current observation identifies the exact application under its applicable Definition and World. It supplies
the condition with the guarantee required by its consumer. An identically named historical condition does not
establish currentness.

Judgment must concern that same application. Any dependent use must preserve judgment–use correspondence
through its required boundary (ADR-0090 Section 8.5), without prescribing a physical representation.

### 9.3. Availability and Trust

The consuming law must preserve the following distinctions where relevant:

| Case | Meaning |
| ---------------------------------- | ----------------------------------------------------------------- |
| `Unestablished` | Positive origin condition of an exact application. |
| `Established(State)` | A lawfully established condition of that application. |
| No applicable relation | The selected role introduces no condition requirement. |
| Unavailable observation | The required condition cannot lawfully be obtained. |
| Invalid or untrusted observation | The material cannot justify the required authority or validity. |

Unavailable and untrusted observations prevent lawful consumption. Neither means origin, a default State or
source-mismatch refusal. Treatment follows the owning Failure and Result laws.

## 10. Established Material and Legal Consumption

### 10.1. Established State Definition and Protocol

`StateDefinitionRef` identifies the exact Established State Definition. Its complete projection exposes the
established nominal condition, Machine qualification, declaration correspondence, Authority and Version. The
Established State Condition projection is a Definition observation, not evidence of actual establishment.
Equality preserves the exact reference and condition meaning.

The Definition remains independently referenceable even if its physical representation is shared with the
Machine. Current-condition authority is distinct from historical movement attribution; a separate State
Occurrence is not required merely because a State is current. The common material, World and protocol laws are
in ADR-0091 Sections 15.1, 15.2, 15.3, 15.4, 16.1, 16.2 and 16.3.

### 10.2. Current Establishment Condition Observation

Exposes one authoritative condition for the application, qualified to the required use. It distinguishes
positive origin from an established State. Equality preserves application, authority and condition
correspondence, not merely a label. It does not prove validity for a new judgment.

## 11. Open Decisions

Before acceptance, resolve the State necessity test (including observation-only distinctions), the admitted
State use meanings and required bases, and the exact State judgment and negative-result attribution. Determine
the scope of compound, hierarchical, coexisting and mutually exclusive condition representations without
presupposing separate State types. The basic Enum Entry carrier and Machine-qualified identity are agreed;
detailed source restrictions and determinants remain open.

The broader worklist is not approved law. Intermediate, result-dependent and failure-dependent situations are
candidates for classification by establishment position or basis, not newly required State kinds.
Cross-authority selection, subject, composition, Version and outward disclosure questions are retained in
ADR-0091 Section 20.

## 12. Consequences

A State declaration can be reused through several lawful references without acquiring a second identity or
requiring repeated state-management code. State meaning remains independent of Fact, Operation results and
realization progress. The unresolved use and judgment laws must be settled before 1D closure.
