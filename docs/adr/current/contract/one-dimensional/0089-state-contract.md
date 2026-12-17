# ADR-0089: State Contract

## Status

Accepted

## Date

2026-12-15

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
- ADR-0075: Compiler-Produced Material and Knowledge, Protocol-Mediated Consumption, Validity, Reuse, and Incremental
  Boundaries
- ADR-0077: Contract Relation Infrastructure — Relation Information Preparation, Source Candidates, and Coverage
- ADR-0079: Type Interpretation and Semantic Binding
- ADR-0084: One-Dimensional Standard-Library Semantic Acquisition and Interpretation Boundary
- ADR-0085: Compiler Type Architecture and Information Lifecycle (Draft)
- ADR-0088: Operation Declaration, Resolved Semantic Surface, and Realization Boundary
- ADR-0090: State Transition Contract (Draft)
- ADR-0091: Explicit State Machine Manifest (Draft)

---

## 1. Context

Kontrakt derives control from three Contracts on the State-Machine Axis. State names a condition, State
Transition declares directed movement, and the Explicit State Machine Manifest closes the vocabulary and
relation. State defines neither the action that produces a condition nor the mechanism that maintains it. User
realizations need no second state machine.

## 2. Problem

A carrier Entry tells us which condition was declared. Which condition currently holds for a particular
Application is a separate question. Observing a host Enum value, a Fact or a judgment result cannot answer it by
itself.

A reference must identify the State within its Machine even when several Machines share a carrier. Users should
be able to do this concisely, without redeclaring conditions already known from other Contracts or Kontrakt's
realization.

## 3. Decision Drivers

Preserve independent contractual meaning for each State, explicit Machine-qualified authority and current
validity for each use of the exact subject. Give Java and Kotlin equal standing as authoring targets. Keep the
Contract independent of SDK representation and execution strategy.

## 4. State Meaning, Identity and Authority

### 4.1. State Meaning

State names an independently meaningful, declared condition of a Machine. It does not derive its meaning from the
existence of a Transition or a difference in movement legality.

A Contract may use State for movement, condition-dependent continuation or admitted observation. For example,
`Completed` and `Cancelled` can remain distinct conditions even when neither has an outgoing Transition.
Retrieving a label alone does not establish an independent contractual distinction. None of these uses establishes
an actual State by itself.

Necessity analysis may identify declarations that add no independent distinction. Kontrakt may diagnose them.
Duplication alone does not invalidate a State Definition. Independent structural and semantic requirements still apply.

Qualify each conclusion to the analyzed relation and its coverage. An unobserved use may still exist. Coverage
concerns the distinctions required within the declared Contract scope, which need not describe every real
situation. Vocabulary completeness and the sufficiency of a particular use or establishment relation are
separate questions. This law introduces neither arbitrary predicates nor a separate permission table.

### 4.2. Identity and Membership

**Authority and scope**

State is an independent 1D Contract within the State-Machine Axis. It owns the meaning of a declared condition
and the judgment concerning that condition. Transition owns directed movement and its legality. Machine owns the
membership and closure of their relation, without replacing either judgment.

A Machine is a reusable Contract. Its State vocabulary and Transition relation form one complete control surface
for declaration, selection, reuse and versioning. This keeps users from having to assemble independently
reusable members just to meet unrelated control requirements. Machines may share a carrier, but each has its own
State and Transition Definitions. Lawful reuse creates no additional Definition per use.

| Scope                                | Significance to State                                                  |
|--------------------------------------|------------------------------------------------------------------------|
| Machine                              | Nominal authority within which the State is defined.                   |
| Interface, Operation and Interaction | Contexts of selection or use, not owners of State Definition meaning.  |
| Application                          | Subject of actual condition establishment and observation (Section 9). |

Membership follows ADR-0091 Section 5. Nominal scope qualifies a declaration before Machine Definition
Establishment, avoiding a circular prerequisite. IDL Binding and actual Application remain separate from
Definition identity (ADR-0091 Sections 6 and 8).

**Definition Meaning**

Each State Definition has exactly two determinants.

- **Nominal Condition Meaning.** Identifies the condition through its resolved declaration correspondence. In the
  current authoring surface, this means the exact qualified Enum Entry, not just the Entry's name (Section 6).
- **Nominal Machine Scope.** Identifies the Machine authority to which the condition belongs. The Machine's full
  Definition Meaning lies outside this determinant.

For the declaration in Section 6.1, the condition named `Draft` has the following meaning in `OrderMachine`.

```text
State Definition Meaning
    Nominal Condition Meaning
        → example.order.contract.OrderState.Draft
    Nominal Machine Scope
        → OrderMachine
```

The qualified name denotes the resolved Enum declaration and the exact Entry declared within it. Its spelling
alone cannot establish that correspondence.

For example, the same `Lifecycle.Open` Entry selected by `OrderMachine` and `AccountMachine` gives two State
Definitions. Changing a Transition within `OrderMachine` need not change the meaning of its `Open` condition.

Completeness requires the resolved declaration and nominal membership, independent of actual establishment. The
Definition has no payload or nested coordinates, and declaration order has no semantic significance.

The following relations fall outside State Definition Meaning.

| Information                                                        | Owning boundary                                                         |
|--------------------------------------------------------------------|-------------------------------------------------------------------------|
| Complete vocabulary and incoming and outgoing Transition relations | Machine owns membership and closure. Transition owns directed movement. |
| Exact Machine Version                                              | Version qualifies identity under ADR-0053.                              |
| Initial or terminal status                                         | Origin follows Section 9.1. Sink classification follows Section 4.6.    |
| IDL Binding and selection context                                  | IDL and the applicable selection law                                    |
| Application and current condition                                  | Actual establishment and observation                                    |
| Required Basis and judgment result                                 | Applicable use or judgment                                              |
| Policy and Governance relations                                    | Their respective Contracts                                              |
| Classification and derived equivalence                             | Derived Knowledge (Section 4.6)                                         |
| Source provenance and physical carrier representation              | Source and representation laws (Section 6 and ADR-0071)                 |

**Identity and equality**

Within the Machine authority, the resolved qualified declaration supplies the authority-local State coordinate.
An unqualified name, host object identity or physical class name alone cannot supply it. Distinct carriers can
distinguish identically named Entries in one Machine. Equivalent Java and Kotlin declarations must preserve the
same semantic correspondence.

| Comparison                             | Law                                                           |
|----------------------------------------|---------------------------------------------------------------|
| Nominal Identity Equality              | Same nominal Machine authority and resolved State coordinate. |
| Definition Meaning Equality            | Both complete determinants of Definition Meaning are equal.   |
| Versioned Definition Identity Equality | Nominal identity and exact Machine Version coincide.          |

Identical movement or observation behavior across Machines establishes at most a narrower derived equivalence.
Reference and Projection equality depend on the observation boundary (Sections 7, 8 and 10). Current validity is
a separate question under ADR-0075.

**Reference qualification**

A State may be identified by an explicit Machine-qualified reference or by a shorter reference when the admitted
selection context determines a unique qualified declaration. An IDL binding can supply that context without a
repeated Machine name (ADR-0091 Section 6).

Resolution must not select a target by global name search, shared carrier identity, current condition or
arbitrary choice among candidates. Qualification identifies the subject. Consuming a foreign State still
requires an independently lawful cross-scope relation.

**Definition shape and integrity**

| Concern                      | Law                                                                                                            |
|------------------------------|----------------------------------------------------------------------------------------------------------------|
| Presence and absence         | Definition presence is distinct from actual establishment. Missing Definition material is not `Unestablished`. |
| Cardinality and multiplicity | Each Definition expresses exactly one nominal condition and may have multiple lawful references.               |
| Uniqueness                   | One qualified nominal coordinate cannot have conflicting Definition Meanings.                                  |
| Merge                        | Distinct nominal Definitions cannot be merged by semantic similarity.                                          |
| Immutability                 | Established Definition Meaning cannot be changed in place.                                                     |

Repeated references create no new Definition. Machine judges repeated membership declarations and collisions in
the complete relation (ADR-0091 Section 5.3). No global identifier scheme or particular reference representation
is required.

**Version**

Each Machine declares exactly one Version for its complete State vocabulary and Transition relation. State and
Transition retain their own Definitions and judgments. Neither declares, selects or maintains a separate Version
history. ADR-0053 Sections 3–4 govern resolution, agreement and immutable history for the Machine as a whole.

The following changes assume continuity of the Machine Authority.

| Change                                                                                                 | Version consequence                                                               |
|--------------------------------------------------------------------------------------------------------|-----------------------------------------------------------------------------------|
| Change to a State's nominal meaning                                                                    | A new Machine Version is required when continuing the same authority.             |
| Addition or removal of a State or Transition, or a change to a Transition name, source or target       | Requires a new Machine Version even when every surviving State keeps its meaning. |
| Change only to an Operation's use, derived classification or meaning-preserving carrier representation | Does not by itself require a new Machine Version.                                 |

Compare `OrderState.Draft` in `OrderMachine / Stable` with the cases below. Each row changes only the stated
relation and preserves all other determinants wherever possible.

| Comparison                                                                | Nominal identity | Definition Meaning | Versioned Definition identity |
|---------------------------------------------------------------------------|------------------|--------------------|-------------------------------|
| Another Operation or Application uses the same Definition                 | Same             | Same               | Same                          |
| An import or a change in Entry order preserves declaration correspondence | Same             | Same               | Same                          |
| `OrderMachine / Revised` adds a direct Movement from `Draft` to `Closed`  | Same             | Same               | Different                     |
| The selected Entry is `OrderState.Submitted`                              | Different        | Different          | Different                     |
| Another Machine admits the same Entry                                     | Different        | Different          | Different                     |

In the current nominal model the first two comparisons use the same declaration and scope. They answer distinct
questions about which condition is named and what the Definition means. The third also identifies the revision.
Even a change to the Version Identity alone distinguishes Versions. Equal labels under different authorities
establish no Version Agreement.

Actual Movement and Application creation do not revise the Machine. A new Version grants no automatic migration
and leaves earlier judgments attributable to their original meaning (Sections 9.7 and 9.9).

### 4.3. State and Information

Fact expresses immutable information. State carries no factual payload. The Contract that explains a condition
or movement retains that information.

For example, `Open` and `Frozen` may distinguish lawful movements. The reason for freezing belongs to factual
or policy meaning, not to the State itself.

Host behavior establishes no State by itself. An Established Fact alone grants no movement authority.

### 4.4. State and Contract Results

A Contract result keeps its own meaning even when it determines continuation. Kontrakt can represent the
resulting pipeline situation without a user-declared State. A pipeline position or a derived observation of
established material cannot by itself establish State.

A condition with independent State meaning requires explicit declaration and lawful establishment. Its
establishment or an admitted use may require another Contract's result as a basis. Consume that result through
the producer's protocol without reinterpreting its judgment. Section 4.6 classifies these dependencies. Section
5 and ADR-0091 Section 7 govern use and basis.

### 4.5. State and Realization Conditions

Implementation lifecycle and pipeline progress may change while the contractual State remains established.
Readiness or suspension, for example, establishes no movement unless the declared obligations require and
authorize one. This distinction also applies to state machines used internally by the realization.

### 4.6. State Classification and Derived Knowledge

Users declare the required meaning through the owning 1D surfaces. Kontrakt may derive the following
distinctions for analysis, verification and realization. State has no user-authored classification Tag, Metadata
API or subtype. The distinctions need not all be available for every State, Application or observation.

| Distinction       | Meaning and derivation basis                                                                                                                                           |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Sink              | Absence of outgoing movement in the relevant, sufficiently covered Transition relation. It implies neither Application termination nor prohibition of every Operation. |
| Observation-only  | A condition with independent admitted observational use and no other use within the analyzed, sufficiently covered scope.                                              |
| State-preserving  | A use or continuation relation that requires or preserves a condition without replacing it.                                                                            |
| Intermediate      | A condition established within a relevant progression boundary, rather than an implementation progress marker.                                                         |
| Result-dependent  | Dependence on another Contract's result under an admitted establishment basis.                                                                                         |
| Failure-dependent | Dependence on a lawfully established failure-related basis. Failure retains its own authority.                                                                         |
| Historical        | Observation of a condition established at a past boundary, not a distinct State Definition or a claim of currentness.                                                  |
| Stable            | A condition's persistence across relevant Interaction boundaries under the applicable continuity relation.                                                             |
| Transient         | Establishment within a limited relevant progression or observation scope. Short duration alone determines no observation obligation.                                   |
| Temporal          | Dependence on an admitted time-related basis or use relation.                                                                                                          |
| External          | Dependence on lawfully acquired external material under the applicable basis and trust law.                                                                            |

Classifications may overlap. Each must preserve its subject and scope, whether it concerns a Definition, a
relation, an Application, an establishment boundary or a historical observation. For example, Definition meaning
alone may be insufficient to determine Stable or Transient. A time observation or external report alone cannot
establish State.

Under ADR-0075 and ADR-0091 Section 16.7, the producer of Derived Knowledge must establish sufficient grounds
for each classification and its current validity for the requested use. Reconsider validity when determinants or
relevant domain coverage change. An undetermined classification establishes no absence. Classification creates
no Contract meaning and grants no authority to change State or disclose material.

No independent Metadata system, mandatory per-State tag set, material schema, physical representation or
calculation strategy is required. Kontrakt may omit production or retention of unneeded classifications if it
preserves all required Contract guarantees.

### 4.7. Compound Conditions and Scope of Composition

A relation expressible through existing Contracts must not be redeclared as State-owned meaning. Kontrakt may
derive a group or observation internally. A conjunction of observed conditions alone establishes no new nominal
State.

Section 9.1 governs a single Application. Conditions of distinct Applications may coexist without creating a
composite State or granting cross-Application authority. Containment and ancestry confer neither State nor
Transition authority.

Composite, hierarchical and parallel State structures and user-declared State Groups remain deferred. Whole
World discussion must first determine whether existing Contracts suffice for Pipeline dependencies and
coordination under Policy and Governance. Each Contract retains its authority, and future forms of composition
remain possible.

The State vocabulary is declared and closed within its applicable Definition. Execution cannot invent an additional
State Definition. This does not decide the legality of a subsequent Definition or World change under its owning laws.

## 5. State Use and Contractual Control

### 5.1. Established State as Required Basis

A Contract may explicitly require an established condition as a semantic source. The requirement must identify
the Application and condition. The observation must be applicable to the consumer's judgment and valid for its
use (Sections 8.6.3 and 10.7). A Definition reference alone supplies no actual establishment.

Each consumer owns its requirements and judgments. State introduces no separate State Use classification or
requirement API. Fact-local Invariant cannot acquire an external State dependency (ADR-0069). Admission retains
its Input-owned observation law unless its ADR expressly admits another relation. Operation Realization has only
the access in Section 5.4, with no general State-query capability. Section 10.9 governs disclosure.

### 5.2. State-Preserving Control

Repeated partial fulfillment could require `Active` without requesting Movement or establishing a new State each
time. Fact and Invariant still own the information and its integrity. An observation alone creates no
requirement, and this example implies no Operation permission matrix.

The owning laws must admit the use position and determine the consumer and validity boundary before this example
can serve as an executable V1 Contract. Section 8.6 governs an unsatisfied requirement. Section 9.4 covers
preservation and concurrent Interactions. State introduces no separate user-authored preservation or temporal
obligation.

### 5.3. Control Relation and Applicability

Only an explicitly admitted requirement can make continuation depend on a condition. Distinguish the required
condition from the actual one and consumer observation from producer establishment. An inferred implementation
marker cannot meet the requirement. An established condition alone cannot make independent Contracts applicable.

Applicability qualifies a bound source under ADR-0063. A valid observation of the wrong State can therefore
support refusal. Sections 8.6.3–8.6.5 distinguish this case from non-entry. Section 9.8 and ADR-0091 Section 8
govern unavailable observations. Movement legality belongs to Transition.

State supplies the nominal reference in Section 4.2. The consumer or Composition determines whether combinations
of conditions are admissible and what they mean. State provides no additional language for them. Interaction and
Machine govern use positions, including entry and result boundaries. Kontrakt may classify those uses under
Section 4.6.

### 5.4. State-Machine Access from Operation Realization

Users write ordinary business algorithms in Operation Realization. They may branch on local calculations or
business results without declaring either as State. For example, payment processing can select a declared
approval, review or rejection Transition based on its result (Section 4.4 and ADR-0088).

Through the Machine selected by IDL and the applicable Interaction, Realization may perform three actions.

- Read the current establishment condition of the applicable Application.
- Test whether a particular declared State is currently established.
- Request an explicitly declared Transition, including from a branch of the business algorithm.

The first two actions are read-only observations under Section 10.2. A branch requesting Movement selects a
declared Transition. It cannot assign the target State, decide the judgment or guarantee success.

Kontrakt manages the actual condition and resolves interference under ADR-0091 Section 10. Realization can
consume the lawful observation or Movement outcome without implementing synchronization or conflict resolution.
Section 9.5 requires judgment–use correspondence and rules out an arbitrary winner. External effects follow
ADR-0091 Section 11.3.

Access belongs to the qualified Machine-use relation. It adds no Operation parameter, factual result surface,
direct State setter or user-owned management authority. ADR-0088 Sections 6 and 7 govern information supply and
results.

SDK interfaces remain realization decisions. Transition owns request semantics, including the admissible call
surface, establishment boundary, repeated requests and unsuccessful outcomes (ADR-0090). Machine and Interaction
Composition determine selection and coordination.

## 6. Authoring and Source Qualification

### 6.1. Declarative Carrier

Java and Kotlin express State through Enum Entries. Both authoring surfaces must be natural to their language
and converge on the same Contract meaning. An Entry requires no separate State class, Marker Interface,
Annotation or registration function. Future surfaces may be considered if they preserve the same meaning.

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

Both declarations supply the same kind of nominal vocabulary. Explicit membership qualifies each Entry within
its Machine (Section 4.2), and IDL Binding selects the Machine. Neither step establishes an actual condition.
Host Enum identity, ordinal and declaration order confer no movement authority.

### 6.2. Pure Declarative Carrier Law

A State carrier declares conditions, not behavior or information. Its admissible user-authored content is limited
to the Enum Entries and source elements permitted by the common qualification laws.

| Host element                                                     | Admissibility                                   |
|------------------------------------------------------------------|-------------------------------------------------|
| Enum Entry declarations                                          | Permitted.                                      |
| Members generated by the host language                           | Permitted. They do not determine State meaning. |
| User-defined payload, properties or fields                       | Prohibited.                                     |
| User-defined constructors or initializers                        | Prohibited.                                     |
| User-defined methods or Entry-specific class bodies              | Prohibited.                                     |
| User-declared interface implementation or behavioral inheritance | Prohibited.                                     |
| Annotations without Contract meaning                             | Subject to the common Source Qualification law. |

No user code may be executed to acquire the carrier's Contract meaning. Language-generated members do not authorize
runtime selection of a State declaration.

### 6.3. Nominal Source References

A Contract declaration must refer directly to an admitted Entry under Section 4.2. This restriction applies to
source selection. Runtime observation follows Section 5.4.

| Source expression                  | Admissibility                                           |
|------------------------------------|---------------------------------------------------------|
| `OrderState.Draft`                 | Permitted.                                              |
| Direct reference through an import | Permitted when it resolves to the same Entry.           |
| `OrderState.values()[0]`           | Prohibited.                                             |
| `OrderState.valueOf(name)`         | Prohibited.                                             |
| A function returning an Entry      | Prohibited as a means of selecting a State declaration. |
| Ordinal-based selection            | Prohibited.                                             |

Source Qualification must establish the exact carrier and Entry declarations, their membership and the
correspondence required by Definition identity. It also needs sufficient evidence to determine compliance with
Section 6.2. The common Source Qualification and HIR laws govern declaration provenance separately from
Definition Meaning (ADR-0079 and ADR-0071).

Apply ADR-0079 to unsupported expressions, unresolved or ambiguous references, and unsuccessful source qualification.
A prohibited carrier element or reference expression is a source-legality problem, not an actual State judgment.
If qualification fails, the affected Definition Judgment cannot enter (Section 8.1).

Resolving `OrderState.Draft` identifies the Entry in Section 6.1. The declared membership relation supplies
`OrderMachine` as its nominal scope. Resolving that Machine's Version Claim supplies `OrderMachine / Stable`.
These observations suffice to identify the Candidate without deciding whether the entire membership is lawful.
The example assumes the declared relations in ADR-0091 Section 12.2 and specifies no Machine or Transition syntax.

Section 9.1 defines `Unestablished` and its exclusion from the State vocabulary. Section 10.2 covers its
observation and SDK representation.

## 7. Resolved State HIR

### 7.1. Resolved State Definition Meaning

A State Definition Candidate preserves both determinants in Section 4.2. The exact resolved Machine Version
candidate coordinate qualifies them under ADR-0071 Section 4.6 and ADR-0053. It supplies neither a third
determinant nor an authoritative Version Binding.

The nominal scope and Version coordinate can be resolved without establishing the Machine or completing its
entire Candidate first. Machine retains the full membership and Transition relation. The individual State
Candidate excludes both.

Section 6, ADR-0079 and ADR-0071 govern Source Qualification and information preservation. State permits no
additional information loss. Provenance and any necessity analysis derived from resolved relations (Section 4.1)
remain outside Definition Meaning. The analysis confers no authority.

### 7.2. Candidate Reference and Shape

State has one Typed Candidate Reference domain. `StateDefinitionCandidateRef` identifies one exact current State
Definition Candidate under ADR-0071 Section 4.5.

```text
StateDefinitionCandidateRef
    Resolved Version Candidate Coordinate
        → exact Machine Authority / Version Identity
    Authority-Local State Coordinate
        → resolved qualified declaration correspondence
```

The Version coordinate's authority must match the Nominal Machine Scope, and the local coordinate must match the
resolved nominal condition. Exact correspondence to the current Candidate is a Reference guarantee. It adds no
identity determinant. No duplicate fields, separate Machine Scope subject or observation of the complete Machine
Candidate are required. Machine and HIR protocols govern scope and Version resolution.

State defines no separate Candidate Reference domain for the condition, carrier Entry, Version or subordinate
coordinate. Interpretation law governs carrier declaration references. Encoding, indexing and shared Machine
qualification are implementation choices.

| Concern                     | Law                                                                                                                                                                                       |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Reference Equality          | Both references identify the same exact current Candidate in the State Definition Candidate domain.                                                                                       |
| Candidate Semantic Equality | Both complete resolved determinants of Section 4.2 are equal. Version qualification is compared separately under the identity law.                                                        |
| Presence and absence        | A State Candidate must express its entire condition and scope. State has no Explicit Absence Candidate. Missing or unresolved material cannot mean `Unestablished`.                       |
| Cardinality and order       | One Candidate expresses one nominal condition. Declaration order has no semantic significance.                                                                                            |
| Collision and merge         | Preserve completed conflicting declarations and their attribution for the owning judgment. Do not invent an exact target for an ambiguous reference or merge distinct nominal identities. |
| Coverage                    | A complete Candidate covers its own meaning and qualification, not the complete Machine vocabulary.                                                                                       |

Repeated references may share a Candidate. Machine must still expose each membership occurrence, including
completed unlawful repetitions, for its own legality judgment. Neither equality nor individual coverage decides
that judgment. Shared carriers or backing cannot merge Machine-qualified identities or change these laws.

If `OrderState.Draft` and `ReviewState.Draft` are both declared in one Machine, their exact declarations can
identify distinct Candidates. Where `Draft` alone is ambiguous, that use cannot resolve to either Candidate by
preference. The independently resolved declarations remain distinguishable.

Across HIR generations, each reference must resolve to its exact current target. Neither a previous reference
nor an unchanged local handle proves that correspondence (ADR-0071 Section 4.5).

### 7.3. Binding and Use Placement

Machine owns the IDL Binding that selects the complete Machine Contract. State adds no IDL Binding Candidate,
Binding Candidate Reference or Binding Candidate Projection.

Machine membership, Transition endpoints and other admitted uses retain their State references under their
respective owners. Each reference preserves State identity without transferring authority. The consumer keeps
its own resolved requirements and references outside the State Definition Candidate (Section 5).

Actual Required Basis instances, Basis Binding, Applicability and judgment results arise during Establishment
under their owning laws (ADR-0071 Sections 4.6–4.7). Section 8.1 addresses Definition-time requirements.

**One State used by two Transitions.** In `OrderMachine / Stable`, all members use the Machine's resolved
Version candidate coordinate. The following symbols denote logical observations in this example only. They
introduce no stored identifiers, record layout or declaration order.

```text
Resolved Version Candidate Coordinate
    → OrderMachine / Stable

Machine Candidate State Membership
    S1 → OrderState.Draft
    S2 → OrderState.Submitted
    S3 → OrderState.Closed

Machine Candidate Transition Membership
    T1 → Create
    T2 → Submit
    T3 → Close
```

| Transition Candidate | Source                             | Target |
|----------------------|------------------------------------|--------|
| `T1`                 | Intrinsic Origin (`Unestablished`) | `S1`   |
| `T2`                 | `S1`                               | `S2`   |
| `T3`                 | `S2`                               | `S3`   |

`S1` through `S3` denote State Definition Candidates. `T1` through `T3` denote Transition Definition Candidates.
Each member reference uses the shared Machine qualification and its own authority-local coordinate. Transition
owns the directed endpoint observations (ADR-0090 Section 6). Origin supplies no State Candidate.

`S2` occurs once in State membership, once as the target of `Submit` and once as the source of `Close`.
One Candidate can serve all three relations without retaining inverse endpoint lists. By contrast, a declared
membership of `S1, S1, S2, S3` has four occurrences. Reducing it to three would conceal a duplicate from Machine
judgment even if both occurrences resolve to the same `S1`.

### 7.4. Resolved State HIR Candidate Protocol

The State HIR Protocol pairs one typed reference domain, `StateDefinitionCandidateRef`, with one complete
State Definition Candidate Projection. Under ADR-0071 Section 8.9, Establishment can obtain the entire Candidate
through the following observations. The local coordinate identifies the member within its Machine and creates
no subordinate Candidate.

| Observation                           | Meaning                                                                      |
|---------------------------------------|------------------------------------------------------------------------------|
| Candidate Reference                   | The exact State Definition Candidate.                                        |
| Nominal Condition Meaning             | The complete resolved declaration correspondence.                            |
| Nominal Machine Scope                 | The exact nominal authority under which the condition is defined.            |
| Resolved Version Candidate Coordinate | The exact Machine Authority and Version Identity resolved under Version law. |

For example, a legal observation of `OrderState.Draft` may expose this information.

```text
State Definition Candidate Projection
    StateDefinitionCandidateRef S1
    Nominal Condition Meaning
        → example.order.contract.OrderState.Draft
    Nominal Machine Scope
        → OrderMachine
    Resolved Version Candidate Coordinate
        → OrderMachine / Stable
```

Every observation must correspond to `S1`. Overlapping information need not be stored twice, and the authored
spelling need not be retained as semantic meaning. The Projection excludes Machine-wide membership, actual
State, Established Definitions and judgment results.

**Completeness, availability and equality**

A complete Projection preserves every required observation and its exact direct correspondence. Only a coherent
Visible HIR subject can supply it under ADR-0071. Neither semantic absence nor a partial Candidate can replace
an unavailable observation.

Projection Equality compares the entire exposed meaning, including Version qualification and exact subject and
reference correspondence. Candidate Semantic Equality alone is insufficient. Comparison across generations
requires exact correspondence and current reference validity. Consumption eligibility remains a separate
question under ADR-0075.

The complete Projection already supplies Candidate identity and scope. No separate State Candidate Identity and
Scope Projection is required. A distinct legal consumption need could justify a future fine-grained Projection.
None is adopted here. ADR-0071 permits direct or specialized observation of existing meaning without a separate
record, Query node or copy. Machine-owned membership and selected member observations retain their respective
ownership and coverage.

For `OrderMachine / Revised` in Section 4.2, `Draft` retains Candidate Semantic Equality with the earlier
condition. Its Candidate Reference and complete Projection differ because both identify the exact Version.
A compiler may reuse valid Version-independent interpretation or verification work. It must establish the new
qualification and cannot substitute an earlier authoritative reference or Binding (ADR-0075).

### 7.5. State HIR Seal and Establishment Handoff

State Candidate visibility requires all of the following.

- Completed Source Qualification under Section 6 and exact resolution of the nominal condition and Machine
  scope.
- The resolved Machine Version candidate coordinate required by Version law.
- Preservation of the complete Definition Meaning, with exact and valid direct references.
- A complete, coherent Definition Candidate Projection under Section 7.4.

An unresolved, unsupported or missing required element prevents completion. Erasing information cannot cure a
source-legality violation. Otherwise complete but unlawful resolved meaning must remain available to the owning
judgment. In particular, changing an individual Candidate can neither repair nor reject completed unlawful
Machine membership. Seal establishes resolution and integrity. Contract authority and membership legality
require their own judgments.

Independent sealed Candidates may be visible under ADR-0071 despite unrelated completion failure, provided their own
observations remain coherent and the compiler domain remains trustworthy. This does not establish complete Machine
coverage. Recovery, visibility, reference lifetime, Protocol evolution and unsuccessful replacement follow ADR-0071.

The handoff must preserve both determinants and every required qualification and correspondence. Establishment
must be able to consume the complete Projection without reconstructing meaning from source, host representation
or unrelated compiler material. A Candidate Reference cannot satisfy an Established Definition or
actual-condition requirement.

| Situation                                                                                | HIR and handoff consequence                                                                                               |
|------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| Required Entry, scope or Version coordinate unresolved                                   | The affected Candidate cannot become visible.                                                                             |
| Repeated membership fully resolved                                                       | Preserve every occurrence for Machine judgment. The State Candidate may be complete.                                      |
| An unrelated Transition cannot resolve                                                   | An independent State Candidate may remain visible under the conditions above. Complete Machine coverage remains unproved. |
| `S1` is visible but the authoritative Binding for `OrderMachine / Stable` is unavailable | The Candidate can remain complete. Its Definition Judgment cannot enter.                                                  |
| No actual Application exists                                                             | This alone prevents neither HIR completion nor Definition Establishment.                                                  |

## 8. State Definition Establishment

### 8.1. Definition Judgment Entry and Basis

State judges one exact State Definition Candidate. Legal entry requires lawful observation of the complete
Visible Candidate through its complete Projection (Section 7) and the exact Authority and Version prerequisite (ADR-0063
Sections 6.2–6.4 and ADR-0053). Version law establishes or supplies the Version Binding for the
resolved Version candidate coordinate. Its Authority must match the Candidate's nominal Machine scope. State
cannot reselect Version.

Entry requires no Established Machine Definition, complete Machine membership, Established IDL Binding, actual
condition or Movement Occurrence. This independence grants no authority to acquire unselected source, use State
in an unrelated Machine or establish an actual condition.

State owns no Definition-time Required Basis Law. Definition-time Required Basis instances, Basis Resolution,
Basis Binding, Complete Basis and a separate Definition Applicability or arbitration judgment are
`NOT-APPLICABLE`. Compiler interpretation dependencies do not constitute Contract Required Basis (ADR-0063).
Section 8.6 defines the separate Basis and Applicability laws for actual judgments.

### 8.2. Definition Judgment and Result

State owns the judgment that establishes one nominal condition under the exact Machine Authority and Version.
It preserves the two determinants in Section 4.2 and establishes their authoritative identity and direct
relations. This boundary is required even when the compiler can discharge every check from existing results.

```text
complete visible State Definition Candidate
+ exact Owning Authority
+ corresponding authoritative Machine Version Binding
    → Established State Definition
```

Under the current declarative carrier law, `Established State Definition` is the sole State-owned Definition
result. Source Qualification already excludes payload and behavior. The complete Projection supplies exactly
one resolved condition and its scope. No further independent State violation remains for a lawfully entered
Definition Judgment to establish. Consequently this law defines no `State Definition Refusal`.

If a future State law admits a complete Candidate that can violate an independent Definition obligation, that
law must specify the violation, its required observations and the resulting attribution before adding a negative
result. Actual condition mismatch already has its own result under Section 8.6.5.

**Entry failure and attribution**

| Case                                                              | Responsibility and consequence                                                                                                                                                                     |
|-------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Prohibited carrier or ambiguous reference                         | Source Qualification or resolution retains the failure. The affected judgment cannot enter.                                                                                                        |
| Incomplete or invalid HIR handoff                                 | The responsible compiler boundary retains the failure. State cannot reconstruct the missing meaning.                                                                                               |
| Missing or conflicting Version prerequisite                       | Version law governs the conflict. Entry requires the exact Binding.                                                                                                                                |
| Duplicate membership, incomplete closure or unlawful movement     | Machine and Transition judge their respective relations. An independent State Definition can still be lawful.                                                                                      |
| Conflicting meanings attributed to one exact Versioned Definition | Preserve the uniqueness rule in Section 4.2. Apply the violated reference, identity or Version law under ADR-0063 Section 6 and ADR-0053. No competing meaning gains authority by selection order. |

No prerequisite failure creates a second result. Partial evaluation grants no authority. Successful Definition
Establishment establishes no actual condition. An unsuccessful attempt supplies no substitute and revokes no
independent Established Definition or Version Binding.

Compiler-side unsuccessful results follow ADR-0074 (Proposed). A machinery failure or loss of trust that leaves
the outcome indeterminate permits no fabricated result. Independent work may continue only under the entry,
trust and continuation laws of ADR-0063 Section 4.7.2, ADR-0057 and ADR-0074.

### 8.3. Established State Definition Material and Reference

Each successful judgment establishes one complete State Definition. It remains independently referenceable even
when it shares physical representation with the Machine.

**Identity.** `EstablishedStateDefinitionRef` identifies the exact authoritative Definition under its Owning Authority
Binding, Version Binding and authority-local State coordinate (ADR-0063 Sections 6.2–6.4). The local coordinate
distinguishes Definitions under the same Machine Authority and Version.

```text
EstablishedStateDefinitionRef
    Version Binding
        → exact Machine Authority / Version Identity
    Authority-Local State Coordinate
        → established declaration correspondence
```

The Owning Authority Binding must be directly recoverable. The Version Binding's exact authority relation may
supply it without duplication. It must not be inferred from physical containment, Machine membership, a host
declaration or another compiler product. Version retains independent authority. State introduces no Version or
subordinate coordinate reference domain of its own.

**Meaning.** Establishment preserves both complete Candidate determinants (Section 4.2), including exact
declaration and nominal Machine authority correspondence. It adds no factual information, actual condition,
movement law or other determinant. Identity qualification remains distinct from Definition Meaning even where
the observations share information.

**Complete material.** Suppose the Version law supplies the Binding for `OrderMachine / Stable`. The Machine
and its members use that same semantic Binding. Establishing `S1` in Section 7.4 yields the following material.

```text
Established State Definition
    EstablishedStateDefinitionRef D1
    Owning Authority Binding
        → OrderMachine
    Version Binding
        → OrderMachine / Stable
    Nominal Condition Meaning
        → example.order.contract.OrderState.Draft
    Nominal Machine Scope
        → OrderMachine
    Direct established relations
        → the bound Authority and Version above
        → the established correspondence to OrderState.Draft
```

The same law yields `D2` for `Submitted` and `D3` for `Closed` from `S2` and `S3` respectively. These symbols
identify the results in this example. The establishing relation explains how `S1` corresponds to `D1` without
making `S1` part of the established identity.

A `EstablishedStateDefinitionRef` becomes legally observable only when the complete Definition and its identity
relations
are coherently established. Retyping a `StateDefinitionCandidateRef` cannot confer authority, even with shared
immutable backing.

Distinct Candidates with exactly matching identity and meaning may correspond to one authoritative Definition
after lawful Establishment or currently qualified reuse. No enduring one-to-one correspondence is required.
Established meaning must remain interpretable without HIR or compiler-owned correspondence to the original
Candidate. ADR-0063 and ADR-0071 govern provenance separately.

State preserves direct Authority, Version and declaration relations. The relations in Section 7.3 retain their
respective owners. The Definition need not retain inverse relations to every consumer or an Established Machine
Reference to express nominal scope.

### 8.4. Established Definition Equality and Integrity

Established Semantic Equality compares both complete determinants under Section 4.2. That section also governs
Versioned Definition Identity Equality, immutability and the prohibition on merging distinct nominal conditions
by similarity. Established Reference Equality requires the same exact authoritative Definition under Section
8.3. Observations that include Version qualification must compare it (Section 10.4). Neither physical
representation nor behavioral equivalence can replace these comparisons. Current consumption validity follows
ADR-0075 independently.

ADR-0053 governs Version conflicts and history. Equal meaning for one State cannot establish agreement on the
complete Machine Version or discharge Machine-wide history obligations.

### 8.5. World Placement, Visibility and History

Established State Definitions are independent members of the Canonical Contract World under ADR-0063. Their
direct relations must remain observable with exact attribution (Section 8.3). The owners of membership and
Binding supply those relations. State adds no independent Binding Establishment, Established State Binding
Material, Binding Reference or Binding placement in the World.

An independently established State Definition may become visible once the closure required by a legal consumer
is complete and coherent (ADR-0063 Section 10.7). Failure of another State, Transition or Machine judgment does
not revoke that Definition. Individual Definitions cannot satisfy a consumer that requires the complete
Established Machine. Partial World coverage may be legal, but each visible State Definition must be complete.
The World must never present incompatible authoritative relations as a coherent observation.

Semantic Establishment, coherent World visibility and durable Version-history publication have separate
boundaries. Later compiler or World failure cannot rewrite an established State Definition in the current
compilation. An intermediate success creates no durable Version record if compilation fails to reach successful
history publication. A later invocation may rely on retained material as authoritative only with current
qualification and lawful authority (ADR-0053 and ADR-0063 Sections 6.9 and 10.7–10.8).

These laws prescribe neither a physical publication order nor a transaction, cache, scheduling or memory layout.
Equivalent computations may share backing or execute in batches while retaining independent judgment results and
exact, coherent observations. A physical winner cannot resolve a semantic identity or Version conflict.

### 8.6. Actual State Judgment

#### 8.6.1. Judgment Inventory and Subject

State owns one actual Judgment. At an admitted boundary it determines whether the Current Establishment
Condition of an exact Machine Application satisfies the required condition. The requirement may specify
`Unestablished` or `Established(State)` (Section 9.1). The same judgment law applies to a Movement's required
source and to a separately admitted requirement without Movement (Section 5 and ADR-0091 Section 4.4).

Each semantic application of the requirement has its own subject and attribution. The subject identifies the
Machine Application, required condition and declared use boundary. Section 10.3 governs repeated judgments and
physical re-execution (ADR-0063 and ADR-0069 Section 21.2).

The target's Definition, membership and declared Movement retain their respective judgments. State requires no
separate target-establishment or preservation Judgment. Section 9.3 governs Actual Establishment.

Other consumers retain their judgments. The read-only observations in Section 5.4 add no Contract Judgment. A
negative test may direct a business algorithm under Section 10.2.

#### 8.6.2. Legal Entry and Required Basis

Legal entry requires the applicable Established Machine Definition, the exact Machine Application, an admitted
condition requirement and Complete Basis. A declared State requirement must identify the exact Established State
Definition within that Machine. Intrinsic Origin requires no State Definition. Section 8.1 specifies the
different entry requirements for Definition Establishment.

The State-owned Actual Judgment Law specifies one Required Basis in the form defined by ADR-0063 Section 8.1.

```text
requirement coordinate
    currentCondition

required meaning
    the authoritative Current Establishment Condition
    of the exact Machine Application required by the admitted State use

cardinality
    exactly one

permitted absence
    no
```

Instantiate `currentCondition` once for each exact State Judgment application and only when that Judgment
applies. It is neither a user-authored Definition Determinant nor a State-owned IDL Binding. The owning
relations supply the applicable Definition, Version Binding and admitted use. Movement law supplies any required
Movement Binding (ADR-0090 Section 8). Other obligations retain their own Basis and entry laws.

The source must supply the actual condition even when it fails the requirement under judgment. A lawfully
observed `Unestablished` satisfies the source-kind requirement. It is a condition, never permitted absence.
Unavailable material and unresolved sources cannot fulfill the requirement.

Coverage extends to one complete authoritative condition at the required boundary (Section 10.2). Obtaining it
requires no enumeration of the Machine vocabulary, Movement relation, other Applications or History. A lawful
producer observation can suffice without a separate persistent State Occurrence or Observation Material, subject
to the exact correspondence and open decision in Section 10.3.

#### 8.6.3. Basis Binding, Applicability and Complete Basis

**Legal Source Domain.** Resolve `currentCondition` only against the authoritative condition of the exact
Machine Application under its applicable Definition, Version and lawful World correspondence. Another
Application is outside the domain even when it shares the Machine and the current State. Another Pipeline
requires an admitted relation to this same Application (Section 10.3). The requested State never filters the
source. Such a filter would hide precisely the mismatches State must judge.

**Basis Binding.** Under ADR-0063 Section 8.2, the Binding connects this requirement to the exact established
source observed for the required boundary. An Application identifier alone would leave the source free to
change after judgment. A Binding is immutable. A later use must establish or lawfully reuse its own exact
relation. Historical material alone cannot supply a current source without current qualification.

For example, assume an admitted submission requires `Draft` for Application `A1` in World `W1`. At boundary
`b1` the authorized producer supplies its condition. The symbols below identify relations for this example
without introducing reference domains.

```text
State Judgment Application J1
    Machine Application
        → A1 under OrderMachine / Stable in W1
    required condition
        → Established(D1)
    use boundary
        → submission source judgment at b1

Required Basis R1
    → currentCondition of J1

Established source C1
    → authoritative condition of A1 at b1
    → Established(D1)

Basis Binding B1
    requirement
        → R1
    source
        → C1
```

A second judgment `J2` may consume `C1` at the same boundary when its own law permits that use. Its Binding
relates `J2.currentCondition` to `C1`. Sharing a read neither merges the requirements nor transfers an
Applicability result between uses (ADR-0063 Section 8.11).

**Applicability.** Entry requires the exact Binding, dependent application, owning law and complete Applicable
Context (ADR-0063 Sections 7.1–7.4 and 7.8). The application and its established relations identify the
subject, Definition, Version, World and use boundary. Include only independently determining information
still needed by the law. No ambient State Context or implementation revision is required.

An entered judgment determines whether this source provides the observation guarantee and Current Validity
required by this use, including any required establishment correspondence or continuity (Sections 9.2, 9.5
and 10.7). A proven shortfall yields `Inapplicable`. Missing required input prevents entry. If a failure
interrupts evaluation before the outcome is known, neither result may be inferred. The source connection can
remain exact even when a change in context invalidates its previous Applicability result.

**Complete Basis.** Exactly one Applicable Basis must exist in the legal domain (ADR-0063 Section 8.4).
Finding one match suffices only when the applicable relation also proves uniqueness. The authoritative
single-condition guarantee of Section 9.1 can supply that proof without scanning every observation or History.
Repeated reads, copies and handles for the same exact source count once. Equal State values alone cannot
justify collapsing distinct sources or establishments.

If conflicting claims prevent proof of uniqueness, Complete Basis is unavailable. An integrity or trust
violation retains its own attribution. State provides no arbitration by arrival, revision, Worker or match
with the requested State. ADR-0091 Section 10 governs competition between Movements.

#### 8.6.4. Relation Preparation and CRI Boundary

Where a judgment or formation needs compiler-time relation preparation, ADR-0077 governs the exact relation-use
demand. CRI draws on legally available Definitions, Bindings and declared use relations. Relevant relations
include the selected Machine, required State membership, exact Transition endpoints and the condition
requirement of the admitted use.

Preparation must preserve exact correspondence and meet the requested level of sufficiency. Claims of existence,
absence, singularity or complete enumeration require adequate coverage. An incomplete lookup establishes none of
them (ADR-0077 Sections 5–8 and 14.7).

CRI cannot decide the owning judgments, confer State authority or interpret the runtime Current Establishment
Condition. Runtime acquisition follows the owning observation and applicability laws without a new
State-specific CRI service. Relations already established and valid for use need no runtime reinterpretation
merely because the condition can change.

#### 8.6.5. Judgment and Result

After legal entry, State compares the authoritative condition with the requirement under Section 9.2. Both the
condition kind and, where applicable, the exact State must match within the required Machine Application. No
arbitrary predicate or additional requirement language applies (Section 5.3).

| Result      | Meaning                                                                             |
|-------------|-------------------------------------------------------------------------------------|
| `Satisfied` | The applicable Current Establishment Condition satisfies the required condition.    |
| `Refused`   | An entered State Judgment establishes that the required condition is not satisfied. |

For `J1` in Section 8.6.3, `B1` is Applicable if it provides the required guarantee. With uniqueness
established, `C1` supplies Complete Basis and the comparison yields `Satisfied`. The alternatives below
hold the requirement of `Draft` fixed and assume all unrelated prerequisites are met.

| Evidence offered for `A1`                                                        | Basis Binding                    | Applicability                | State Judgment |
|----------------------------------------------------------------------------------|----------------------------------|------------------------------|----------------|
| Current `Draft` at `b1`, including repeated reads of `C1`                        | One exact relation               | `Applicable`                 | `Satisfied`    |
| Current `Submitted` or `Closed`                                                  | Bound                            | `Applicable`                 | `Refused`      |
| Lawfully observed `Unestablished`                                                | Bound                            | `Applicable`                 | `Refused`      |
| Only `A2` supplies `Draft`                                                       | Unresolved                       | No entry                     | No entry       |
| Only an incompatible Definition, Version or unrelated World supplies a condition | Unresolved                       | No entry                     | No entry       |
| No lawful current source, including history alone without current qualification  | Unresolved                       | No entry                     | No entry       |
| Exact source connected but required context missing                              | Bound                            | No entry                     | No entry       |
| Established connection, with a proven shortfall in the required guarantee        | Bound                            | `Inapplicable`               | No entry       |
| Conflicting claims leave uniqueness unproved                                     | Preserve lawful connections only | Assess each eligible Binding | No entry       |

A requirement of `Unestablished` succeeds only at origin. Neither judgment result establishes a target or
grants Transition Permission. Section 9.5 covers loss of validity after a result has been established.

**Entry failure and attribution**

State owns refusal for a condition mismatch, including a Movement source mismatch. Transition must not duplicate
this refusal. Composition transfers no State result to another authority, and a diagnostic cannot establish a
result.

Without an admitted requirement there is no State Judgment. Failure to resolve or bind a lawful source, missing
required context or incomplete Basis prevents entry (Section 8.6.3). Unavailable or untrusted conditions justify
neither result (Section 9.8). Realization failure after judgment, including interference that prevents
completion of a permitted Movement, does not by itself establish a mismatch.

Active-boundary completion follows ADR-0057 Section 4.3.3 and ADR-0069 Sections 16–17 and 21. Failure cannot
suppress independently reachable judgments, including Transition's own judgment. A judgment with an unmet
prerequisite cannot enter. Non-entry creates no synthetic State result. Compiler-owned unsuccessful results
follow ADR-0074 (Proposed). An indeterminate result cannot be reported as success or refusal.

#### 8.6.6. Completion and Composition Boundary

`Satisfied` completes the State obligation alone. A separately admitted requirement may consume it without
Movement. For Movement, the independently required State, Transition and other Contract results contribute to
the Complete Movement Outcome under ADR-0090 Section 8.6 and the applicable Composition law. State adds no joint
judgment.

When the Operation Contract causes Kontrakt to form an internal Change Proposal, the proposal identifies the
changes to judge and the applicable establishment boundary. The State Judgment must remain attributable to its
exact requirement, Basis and proposed Movement. This adds no Contract or user-facing Material. Composition alone
determines indivisible establishment (Section 9.6). State cannot select the joint boundary or reinterpret
another judgment.

Section 9.5 governs judgment–use correspondence through Actual Establishment. Under ADR-0069 Section 16,
computations may be shared, statically discharged, fused, reordered or specialized if they preserve exact
meaning, entry, result attribution, required correspondence and indivisibility. No physical judgment object,
pass, query or coordination mechanism is prescribed.

## 9. Current Establishment Condition

### 9.1. Subject and Condition Meaning

Machine determines the formation and continuity of each Application under its applicable Definition and World (ADR-0091
Sections 8 and 17). Reusing a Definition does not share the actual condition across Applications. An
Interaction, Fact, Operation parameter or host object alone cannot determine Application identity.

At an applicable boundary, one exact Machine Application has exactly one of two mutually exclusive conditions.

```text
Unestablished

Established(State)
```

`Unestablished` is the positive Intrinsic Origin of an Application before its first State has been established.
It is neither a declared State nor a possible Movement target (ADR-0091 Section 5.4). In `Established(State)`,
one exact State Definition of the applicable Machine has lawfully become current. Neither a Definition nor a
host Enum value alone can establish it.

Exclusivity holds at the applicable boundary. Even simultaneous readers may have different historical
observations from different lawful boundaries. Unavailability, uncertainty and realization lifecycle add no
alternatives. Section 4.7 covers compound conditions.

### 9.2. Condition Determinants and Semantic Equality

Two determinants supply the complete meaning of the Current Establishment Condition.

- The exact Machine Application, including its applicable Machine Definition, Owning Authority, Version Binding
  and World correspondence under their owning laws.
- The condition alternative. For `Established(State)`, this includes the exact `EstablishedStateDefinitionRef` of the
  established condition within that Machine.

The Application's lawful relations qualify both alternatives, including `Unestablished`, which has no State
Definition. These relations determine the applicable Definition and World without an ambient Applicable Context.
The applicable Definition and its Version Binding may supply Authority and Version without duplication (Section
4.2 and ADR-0053). For an established State, membership, Authority and Version must correspond to the
Application's Machine.

Semantic Equality requires agreement on both determinants and all their qualifying relations. Two Applications
in the same State have distinct attributed conditions. Different Machine Versions remain distinct even if the
nominal condition is unchanged. Matching State names, State Definition Meaning alone or Machine Definition alone
cannot establish equality.

Equality identifies neither a particular establishment nor an independent judgment (Section 10.3). It cannot
establish Current Validity for another use (Section 10.7 and ADR-0075). Timestamps, revisions and physical
handles are outside the determinants.

**Two Applications.** Suppose `A1` and `A2` both use `OrderMachine / Stable` in `W1`. Both may identify
`D1` as their current State. The Definition is shared, while the attributed conditions differ. If `A1` later
moves to `D2`, that Movement alone says nothing about `A2`.

If a topology permits a return from `Submitted` to `Draft`, observations of `A1` before departure and after
return can have equal condition meaning. They cannot prove uninterrupted residence in `Draft` or identify
one establishment. This example leaves cycle admissibility to ADR-0090 and ADR-0091.

### 9.3. Actual Establishment and Replacement

A successful Movement from Intrinsic Origin establishes the Application's first State. Each subsequent
successful Movement replaces the current condition with its declared target in the applicable Machine (ADR-0090
Sections 8.4–8.6).

```text
Unestablished
    -> Established(Target)

Established(Source)
    -> Established(Target)
```

Both changes require a Complete Movement Outcome and Actual Establishment within the required boundary (Sections
8.6.6 and 9.6). Permission makes a target eligible for establishment. A request or observation alone cannot
grant that Permission, and even Permission does not establish the target.

Changing the condition alone leaves the State Definition, Machine Version and Application identity intact.
Version change, migration and restoration follow their own laws (Section 9.7).

### 9.4. No Movement and Preservation

Without Movement there is no Movement Judgment, new State establishment or implicit self-transition. A
separately admitted State Judgment or observation may still apply (Section 5.2). ADR-0090 retains the question
of declared self-directed Movement.

Even if one Interaction neither requests nor performs a Movement, another Interaction may change the same
Application's condition. The Contract requiring preservation determines its boundary, including any temporal
obligation. Kontrakt must preserve that requirement and judgment–use correspondence without a separate
preservation Contract (ADR-0090 Section 9.3).

### 9.5. Judgment–Use Correspondence

A current observation must supply the guarantee its consumer requires. It cannot by itself authorize a dependent
judgment or change. The exact Application, applicable Definition and World, condition and necessary Basis must
remain in lawful correspondence with the use through its required boundary, including Actual Establishment where
applicable (ADR-0069 Section 16, ADR-0090 Section 8.5 and ADR-0075).

**Competing Movements.** Use the `Revised` Machine from Section 4.2, with its own Version-qualified
Definitions. Suppose both requests lawfully obtain `Satisfied` and Permission from the same `Draft` condition.

| Boundary                                       | Submit                  | Close                                                                  |
|------------------------------------------------|-------------------------|------------------------------------------------------------------------|
| Source judgment                                | Observes `Draft`        | Observes `Draft`                                                       |
| First successful establishment in this example | Establishes `Submitted` | Retains the earlier judgment and Permission                            |
| Dependent use after the change                 | `Submitted` is current  | The earlier `Draft` observation can no longer justify `Draft → Closed` |

The order illustrates one outcome and grants no priority. The earlier observation remains true at its boundary.
Its `Satisfied` result does not become `Refused`. If the owning law admits a new judgment for the same
`Draft` requirement and `Submitted` supplies Complete Basis, that new judgment yields `Refused`. A separate
`Submitted → Closed` declaration cannot silently replace the requested Movement.

**Revalidation and rejudgment.** Revalidation establishes whether prior observations and results still meet the
use guarantee. Only affected dependencies need renewed justification. Even a return to the same value cannot
by itself prove Application continuity, exact establishment correspondence or validity of other required Basis.
Conversely, an unrelated change need not trigger recomputation.

If the guarantee is lost, the dependent use cannot proceed on that result. Rejudgment requires lawful entry
under the applicable owning laws. A physical retry of internal work alone creates no new authority, application
or judgment result. State grants no permission to rerun user Operation Realization automatically.

For a Change Proposal combining a Movement with a Fact change, an unchanged State does not validate a changed
Fact basis. The affected Fact and Invariant obligations and the coherence of all required results must still
hold at the joint boundary (Section 9.6).

ADR-0091 Section 10 and Composition govern interference, ordering and arbitration. Declaration order, worker
scheduling and a physical race winner confer no implicit priority. State prescribes neither universal retries
nor a synchronization mechanism.

### 9.6. Indivisible Establishment and Prior Results

Composition determines which independently attributed results must establish together, regardless of pipeline
order (ADR-0069 Sections 16–17). Movement and Fact establishment do not inherently require one another (ADR-0091
Section 9.1).

An incomplete or unsuccessful joint proposal establishes neither the proposed target nor any partial result of
that joint establishment. Physical intermediate work has no current-condition authority. An indeterminate
outcome cannot be reported as an established target or a known failure.

Consumers requiring joint meaning must be able to observe it coherently. Individually atomic changes or
separately valid observations cannot justify a combination that never jointly established (Section 10.7 and
ADR-0091 Section 9.2).

Failure of one proposal does not restore its source by default. Another lawful Movement may have replaced it.
Independently established meanings and results survive later failures. For example, a later Publication refusal
does not reverse an independently established State merely because Publication follows it in the Pipeline (ADR-0091
Section 9.3). State imposes no general rollback, transaction or persistence law.

### 9.7. Continuity and Restoration

Continuity preserves the exact Application, applicable meaning and authoritative condition under ADR-0091
Sections 8.1–8.2. A new Interaction, Operation completion or change of realization, backing or compiler
generation alone neither establishes a new condition nor resets the Application to origin. Machine Version and
World changes confer no implicit replacement or migration authority.

Restoration can make prior meaning available without Movement only when the owning continuity and restoration
laws establish that the Application, its meaning and its condition have been preserved. External reports,
retained history or restored material cannot justify current authority through matching names, business
identifiers or factual values alone. Host mutation, including changes to an external store or carrier, cannot
itself establish a condition.

Machine and the other applicable authorities govern Application creation, continuity, restoration, retry and
migration. No particular retention duration or durable recovery mechanism is required (ADR-0063 and ADR-0091
Section 8.2). Section 10.3 covers loss of retained observations.

### 9.8. Availability and Trust

The consuming law must preserve these distinctions wherever relevant.

| Case                             | Meaning                                                         |
|----------------------------------|-----------------------------------------------------------------|
| `Unestablished`                  | Positive origin condition of an exact Application.              |
| `Established(State)`             | A lawfully established condition of that Application.           |
| No applicable relation           | The selected role introduces no condition requirement.          |
| Unavailable observation          | The required condition cannot lawfully be obtained.             |
| Invalid or untrusted observation | The material cannot justify the required authority or validity. |

Unavailable and untrusted observations prevent lawful consumption. Neither supplies an origin, a default State,
a source-mismatch refusal or a negative State test. Sections 8.6.5 and 10.8 govern failure and result
attribution.

### 9.9. Historical Condition and Establishment Relations

An establishment retains the exact Application, Definition, Version Binding and World that applied at its
boundary. A later observation describes the condition at its own boundary. Replacement, a change in applicable
meaning or loss of current validity cannot rewrite either an earlier establishment or a truthful observation (ADR-0063
Sections 7.6–7.7 and 9).

Historical attribution requires the exact establishment, judgment or observation relation appropriate to the
claim (Section 10.3). The current condition cannot substitute for an earlier one. A timestamp or a matching
State name, condition or Version alone cannot identify a historical boundary.

A successful Movement identifies its source and the condition it actually established. Comparing observations at
two boundaries identifies only the observed conditions. Inferring an intervening Movement, its endpoints, a
count of Movements or the absence of change requires sufficient established relations or currently valid Derived
Knowledge with the necessary coverage and continuity.

**Fault-time observations.** When a judgment, Failure or Diagnostic Evidence requires a condition at a
particular boundary, observe or recover it through a lawful relation to that boundary. A matching later
observation cannot supply the earlier attribution. The requesting authority determines the evidence needed.
State does not require every Failure to retain a condition observation. Missing historical meaning must never be
inferred or fabricated when the required relation is unavailable.

**Intermediate conditions.** Only an actual establishment has historical State meaning. A proposed target,
partial Change Proposal or private realization condition does not qualify (Section 9.6). Historical meaning
alone requires neither continued observation nor disclosure of every intermediate condition.

### 9.10. Historical Observation and Derived Knowledge

**Duration.** A consumer may derive how long a condition held continuously in one Application from its exact
entry and exit boundaries and lawful, comparable time information. Measurement up to an observation boundary
also requires evidence of continuity throughout the interval. Repeated equal observations alone cannot establish
continuity or justify treating multiple visits as one uninterrupted establishment.

Duration is neither a State Definition determinant nor independent State-owned material. The Contract imposing a
minimum duration, a Movement deadline or another temporal requirement retains its law and authority.

**Difference.** A comparison establishes equality or inequality of the exact observed conditions. A direct
source–target relation requires the corresponding successful Movement (Section 9.9). State names and declaration
ordinals determine no distance, progress or ordering. Graph distance, reachability and stability remain Derived
Knowledge under Section 4.6.

Section 10.6 governs historical observation and Section 10.3 governs retention.

## 10. Established Material and Legal Consumption

Under ADR-0063 Section 11 and ADR-0075, State defines the meaning, completeness and equality of its
observations. Consumers select the observations they need. Selection creates no State meaning and transfers no
State authority. Definition and actual condition observations need not share a physical API.

### 10.1. Established State Definition and Protocol

State owns the typed Established Definition reference `EstablishedStateDefinitionRef` (Section 8.3). It consumes Machine
and Application references under Machine law. State introduces no independent coordinate, Binding, Current
Condition or Judgment Result reference domain. Section 10.3 governs Occurrence references.

**Established State Definition Projection.** Exposes the exact `EstablishedStateDefinitionRef`, both local determinants
in
Section 4.2, Owning Authority Binding, Version Binding and the required direct established relations.
Declaration correspondence belongs to both meaning and identity. Completeness covers one Definition without
recursively embedding the Machine, its vocabulary, its Movement relation or any actual condition. Observation
establishes neither a new Definition nor a current State.

The complete Projection requires no separate Definition-level Established State Condition, identity, scope,
Version or provenance Projection. Provenance remains subject to its owning law.

**Direct Established Relation Projection.** Exposes established Authority and Version relations and exact
established declaration correspondence where their owners permit observation. It adds no reference domain or
inverse ownership. The relations in Section 7.3 keep their owners. A reverse index may re-express an established
relation set. Neither observation nor re-indexing creates State-owned relations, proves complete coverage
without evidence or implies transitive closure or generic navigation (ADR-0063 Sections 11.4–11.5).

For `D1` in Section 8.3, the two Projections answer different requests.

| Requested observation                     | Meaning supplied                                                                           |
|-------------------------------------------|--------------------------------------------------------------------------------------------|
| Complete Definition of `D1`               | All material shown in Section 8.3, including both determinants and exact direct relations. |
| Direct Authority relation of `D1`         | `D1` is owned under `OrderMachine`.                                                        |
| Direct Version relation of `D1`           | `D1` uses the Binding for `OrderMachine / Stable`.                                         |
| Direct declaration correspondence of `D1` | `D1` identifies the declared `example.order.contract.OrderState.Draft` within that scope.  |

A direct relation answers only the selected question. A consumer checking the whole vocabulary must obtain
Machine membership from its owner.

### 10.2. Current Establishment Condition Observation

**Current Establishment Condition Projection.** This authority-specific Established Projection under ADR-0063
Section 11.3 exposes one complete authoritative condition of the exact Machine Application at the requested
boundary. For either alternative in Section 9.1, it preserves both determinants and all qualifications in
Section 9.2.

The applicable relations may supply the exact meaning without copying it. No separate `CurrentConditionRef` is
required. This observation covers only that condition. It cannot guarantee that the condition remains current
for later use.

**Exact State Test.** This narrow read-only observation asks whether one exact declared State is current in that
Application. The State must belong to the applicable Machine. Both the use and condition observation must be
lawful.

For `J1` at `b1` in Section 8.6.3, a complete read and a narrower test can use the same observation.

```text
Current Establishment Condition Projection
    Machine Application
        → A1
    applicable Machine Definition
        → OrderMachine / Stable
    World
        → W1
    observation boundary
        → b1
    condition
        → Established(D1)

Exact State Test
    requested State
        → D2 for A1 under the same qualification at b1
    result
        → false
```

The full observation identifies `Draft`. The test alone tells the caller only whether `Submitted` holds.
The boundary qualifies the observation and adds no timestamp to condition equality.

| Current condition                   | Test result for the requested State |
|-------------------------------------|-------------------------------------|
| `Established(requested State)`      | `true`                              |
| `Established(other admitted State)` | `false`                             |
| `Unestablished`                     | `false`                             |

The test performs neither a Machine membership observation nor a State Judgment. A lawful `false` establishes
neither `Refused` nor Contract Failure. A wrong-Machine reference or unavailable condition yields no successful
Boolean result. A complete condition observation or a narrower physical observation with the same guarantee may
supply the test. It creates no Established material or independent reference.

The SDK must distinguish both successful alternatives from access failure. It must not encode origin as a user
State Entry or conflate origin and failure in a single absence sentinel. SDK design determines the type,
encoding and failure-handling interface.

### 10.3. Actual State Material and Occurrence Boundary

The Current Establishment Condition and Actual State Judgment results are authoritative actual material outside
Definition Membership in the Canonical Contract World. Their placement must preserve the exact Application,
applicable Definition, Version Binding, World and result attribution (ADR-0063 Sections 4.4 and 10.5). Sharing
physical backing cannot change these relations or transfer authority.

**Exact actual attribution.** Preserve each distinction required by the owning law (ADR-0063 Sections 4.4.1, 4.5
and 6.5).

| Subject       | Required distinction                                                                                                                                         |
|---------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Condition     | Identify the State Definition where applicable and the Machine Application to which the condition belongs.                                                   |
| Establishment | Distinguish first establishment and each replacement, even when the resulting conditions are equal.                                                          |
| Judgment      | Preserve each application and its result even when the results agree. Several judgments may concern one establishment, including judgments without Movement. |

Physical retries, repeated observations and repeated deliveries alone create no new occurrence. Restoration
under Section 9.7 preserves the original establishment when continuity holds. Physical Pipeline, Worker and
arrival identity add no State meaning determinant.

Each consumer must obtain the attribution its law requires. A Composition requiring distinct results cannot
satisfy that requirement by consuming one result repeatedly. Where provenance or distinctness is unnecessary,
State adds no producer counting, joining or waiting semantics. Cross-Pipeline consumption requires lawful
Contract surfaces under ADR-0055 and the Machine and Composition laws. Sharing a Machine Definition alone cannot
authorize sharing an Application or its authority. Exact attribution alone guarantees neither current validity,
coherent joint observation nor idempotent application of an effect.

**State Judgment Occurrence.** The relations in Section 8.6 preserve the exact judgment application, Required
Basis, applicability and result. Consumers requiring that result must be able to observe it lawfully. These uses
require no independent Established State Judgment Occurrence Material or reference. No independent State
Judgment Occurrence Projection is introduced.

A later design must establish the necessity of any independent occurrence-owned judgment result under ADR-0063.
Repeated result values and new physical consumers cannot supply that justification alone.

**State establishment correspondence.** Wherever the owning relation or later consumption requires a particular
establishment, the exact successful result must be identifiable. A request, Permission, attempted Movement or
unsuccessful joint outcome cannot supply it. Existing authoritative material and exact established Movement and
target-establishment relations suffice when they expose the required meaning without loss. They must preserve
all of the following.

- Exact attribution to the actual successful establishment.
- Immutable historical meaning and continuity through lawful restoration.
- Lawful availability of the required observation through its consumption boundary.

Whether State needs independent State Establishment Occurrence Material remains **OPEN** pending the material
and reference laws of ADR-0090 Section 8.7 and ADR-0091 Sections 8–10 and 15. If a later Contract requires an
occurrence-specific State result that those relations cannot supply, State must define independent Occurrence
Material under ADR-0063 Sections 4.4.1 and 6.5. Its subject, complete meaning, determining Basis, result,
identity, reference, attribution, equality and Projection must be settled together with those laws.

This Draft adopts no independent `StateOccurrenceRef`. The attribution requirements above stand regardless of
that decision. Self-directed Movement, cyclic Movement and governed migration cannot be assumed settled by the
Companion Drafts.

**Retention.** Establishment and availability are independent (ADR-0063 Section 9.4). Current and historical
meanings, including exact result attribution, must remain legally observable for as long as the applicable
consumption law requires. Losing, retiring or reclaiming earlier observations cannot prove that a State never
established or that the Application is `Unestablished`.

State imposes no universal history, retention period, subscription or persistence service. Shared relations,
local representation, qualified reuse and equivalent means may provide the required attribution and observation
without a record per occurrence, global counter or materialization of every observation.

### 10.4. Projection Meaning, Completeness and Equality

Completeness is relative to the declared observation. Omitted meaning does not imply semantic absence. Each
comparison below applies to its Projection and leaves the underlying equality laws in Sections 8.4 and 9.2
intact.

| Observation                       | Semantic Equality                                                                                                        |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| Established State Definition      | Exact Definition reference, complete local meaning, Authority and Version bindings, and required direct relations agree. |
| Current Establishment Condition   | The exact Application, applicable meaning and condition agree under Section 9.2.                                         |
| Exact State Test                  | The exact Application and applicable meaning, requested State and observed Boolean meaning agree.                        |
| Direct Established Relation       | The exact source, relation and target agree under the owning relation law.                                               |
| Historical State Observation      | The exact historical attribution and requested observed meaning agree.                                                   |
| Established Occurrence Projection | Applicable only under Section 10.3. Equality follows the adopted Occurrence law.                                         |

For example, `Closed` and `Cancelled` can both give `false` for `Active` in the same qualified Application.
Equal test results imply neither equal complete conditions nor identical historical attribution. Section 10.7
governs later use.

Every observation must match the requested subject and reference kind. A name, host identity, ordinal, address,
fingerprint, cache key or local handle alone is insufficient. Local representations require established
correspondence to the exact semantic reference. An unresolved Candidate or incompatible Version, Application or
World cannot substitute for authoritative meaning.

### 10.5. Observation Sufficiency and Coverage

An Exact State Test covers only the requested State's current establishment and lawful applicability to the
Application. At that boundary, `true` excludes other current States by Section 9.1 without enumerating the
vocabulary. A `false` result excludes only the requested current State. It need not reveal which other condition
holds.

Stronger negative claims require the producer to establish the corresponding negative-space closure (ADR-0075
and ADR-0077).

| Claim                                               | Required evidence                                              |
|-----------------------------------------------------|----------------------------------------------------------------|
| No such State is declared                           | Sufficient Machine membership coverage.                        |
| No such State use applies                           | Sufficient coverage of the owning selection relation.          |
| The State never established in the relevant history | Sufficient historical coverage.                                |
| The State is unreachable                            | Qualified Derived Knowledge of the relevant Movement relation. |

A failed lookup or incomplete observation proves none of these claims. Partial or selective observation is
lawful when complete for its Projection. It must not be presented as a complete collection or history. Machine
retains membership and closure authority. Consumers needing Machine or Transition coverage use the respective
owning protocols.

### 10.6. Historical State Observation

A historical observation exposes only the requested condition, establishment or judgment meaning. It must
preserve the Application, applicable Definition, Version, World, boundary and attribution under Sections
9.9–9.10. A lawful Movement, Judgment or other exact established relation may supply the observation. State
introduces no independent Historical State Reference. Section 10.3 governs retention. Section 10.5 specifies the
coverage needed to establish historical absence.

Suppose `A1` subsequently moves to `Submitted` at `b2`. A diagnostic authorized to inspect the source
judgment at `b1` may obtain the following observation through the preserved judgment and Binding relations.

```text
Historical State Observation
    subject
        → A1 under OrderMachine / Stable in W1
    observed boundary
        → b1
    condition
        → Established(D1) through B1
    judgment attribution
        → J1 required Established(D1) and returned Satisfied
```

Reading `D2` at `b2` cannot reconstruct that judgment. A request identifying the Movement that first
established `D1` also needs the corresponding establishment relation. The later observation of `D1` by `J1`
does not supply that provenance on its own.

Only adoption of an independent State Establishment Occurrence under Section 10.3 would activate the Established
Occurrence Projection. It would have to expose the complete occurrence-owned meaning under ADR-0063 Section
11.3. The conditional catalog entry confers no authority in advance.

### 10.7. Legal Use Validity and Coherence

Under ADR-0075, the observation must accurately preserve its subject and meaning at the observed boundary. A
subsequent consumer must establish Current Validity at the use boundary. Projection equality, historical
accuracy and retention alone cannot establish that validity. Qualification includes any required establishment
correspondence, judgment attribution, coverage, applicable Definition, Version Binding and World. It creates no
ambient State Context.

The owning use law determines how long a condition or particular establishment must be preserved. Recording an
observation requires accuracy at the observed boundary. A dependent Movement requires judgment–use
correspondence through the boundary defined in Section 9.5. Uninterrupted continuity requires establishment or
continuity evidence. No general obligation freezes State throughout every Operation.

**Coherent observation.** Kontrakt-controlled mediation must supply a coherent logical view of the related
meanings a consumer needs (ADR-0075 Section 15). The consumer has no obligation to reconcile incompatible
observations. Even authoritative conditions or occurrence identities cannot bypass the joint establishment rule
in Section 9.6. The consuming law determines the relations and coverage needed for coherence. No global snapshot
of all Machines or matching numeric generation is required. Matching generation numbers alone cannot establish
coherence.

**Validity and change.** Replacement or re-establishment may invalidate subsequent use of an earlier observation
even when the projected value agrees. Changes to the Application, Definition, Version, World, required
membership, coverage or another determinant require qualification of affected consumption. For example, adding a
member or Movement may invalidate a closure observation even when every previously observed member remains
unchanged.

Changes outside the consumer's required meaning and dependencies need not invalidate its result. Physical
relocation or a compiler-generation change alone cannot determine semantic validity. Lifetime remains a separate
realization obligation.

**Reuse.** A rejected reuse attempt may fall back to clean lawful formation. Neither optimization nor a matching
cache key can supply missing authority. Section 10.9 specifies the guarantees that all such implementations must
preserve.

### 10.8. Observation Outcome, Availability and Failure

Section 9.8 also applies to Definition and historical observations. Representation availability is independent
of successful condition meaning and lawful absence of a relation. Non-retention, non-materialization,
unsupported realization, unavailable backing, stale or corrupt material and untrusted provenance establish no
new condition or negative test.

An observation lacking required authority, completeness or validity cannot be delivered as successful. A cache
miss or non-materialization alone does not constitute observation failure if the observation can still be
supplied lawfully. When the compiler cannot fulfill a required Protocol observation, the owning
unsuccessful-result law applies (ADR-0074, Proposed, and ADR-0063 Section 11.6). Without Complete Basis a
judgment cannot enter (Section 8.6.3). Observation failure neither revokes State nor rewrites earlier results.

### 10.9. Consumption Authority and Trust

| Consumer                                                       | Admitted observation or use                                                     |
|----------------------------------------------------------------|---------------------------------------------------------------------------------|
| Machine Establishment and Transition                           | Exact Definition meaning and admitted relations.                                |
| State Judgment                                                 | Required Basis under Section 8.6.                                               |
| Composition                                                    | Exact owning results and required establishment relations.                      |
| Operation Realization                                          | Read-only observations within the qualified Machine-use relation (Section 5.4). |
| Verifier, PBT, Execution Formation and other compiler products | Applicable Protocol observations without consumer-specific State Definitions.   |
| Diagnostic, Publication and Output                             | Only the meaning their laws require and admit.                                  |

Observation grants no unrestricted access to other Applications. Even a positive test cannot grant Movement
Permission, select an undeclared Transition, authorize direct mutation or transfer judgment or Application
authority. A Transition request remains a separate action. Disclosure of observed material or historical
relations requires authority under the applicable Diagnostic, Publication and Output laws.

**Trust.** Host, retained, restored and external representations require lawful qualification. An Enum value,
database field, serialized record, revision, storage key or successful decoding alone cannot establish the exact
Application, condition or validity. Qualification must preserve reference kind, Machine and Application
correspondence, applicable Version and World, and any required establishment and judgment attribution.

Integrity, authenticity or provenance trust, representation compatibility and semantic currentness remain
distinct under ADR-0075 Section 19. One physical check may serve several obligations only if it preserves their
separate meanings. Sections 9.7 and 10.8 govern restoration and invalid or untrusted observations respectively.

**Derived Knowledge.** The analysis producer owns classification, reachability, conflict analysis and predicate
stability (Section 4.6). Using State meaning does not make Derived Knowledge an Established State Projection.
Its consumer must establish sufficient determining relations, coverage and Current Validity. Such knowledge may
support specialization or discharge without assuming State authority or establishing an actual condition.

**Realization.** Narrow observations, fused reads, shared backing, qualified reuse, static discharge, local
State codes and selective materialization are permitted only if they preserve complete observation meaning,
exact attribution, sufficient coverage, required use validity and all other consumption guarantees.

The Protocol prescribes no objects, query nodes, cache entries, physical read counts, storage locations or
execution order. It adds no State-specific cache, consistency-level selection or synchronization protocol.
Physical representation, verification and optimization remain separate responsibilities under ADR-0075.

## 11. Open Decisions

**State closure.** Sections 4–10 record the agreed State laws, subject to one open State-owned decision. Before
1D closure, ADR-0090 Section 8.7 and ADR-0091 Sections 8–10 and 15 must settle the material, identity, reference
and target-establishment relations needed to apply Section 10.3. If independent State Establishment Occurrence
Material is necessary, its full specification and Projection must also be settled. Establish applicability
before introducing another semantic unit.

**Other decisions.** Section 4.7 defers additional State structures pending Whole World coordination. SDK design
retains the representation of Intrinsic Origin and observation failure (Section 10.2). Machine retains
membership and Application authority. The remaining questions belong to their respective authorities under
ADR-0091 Section 20.

- Admitted use positions, their exact validity boundaries and outward disclosure.
- Application formation and continuity.
- Movement requests, Movement Required Basis, topology, composition, contractual ordering and arbitration.
- Governed continuity, migration and compatibility across Versions and Worlds.

**Required alignment.** The following work remains with the indicated documents.

| Document or section                                           | Alignment required                                                                                                                                                                                                                              |
|---------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| What Contract Is Section 12.10 and ADR-0091 Section 14.1      | Align State necessity with Section 4.1.                                                                                                                                                                                                         |
| ADR-0091 Sections 14.1 and 14.7                               | Preserve the State Definition Judgment and distinguish its sole result from actual condition refusal (Sections 8.2 and 8.6.5).                                                                                                                  |
| ADR-0090 Sections 6–7 and ADR-0091 Sections 13, 15, 17 and 20 | Apply the single Machine Version to both member kinds and remove the open Member Version question (ADR-0053 and Section 4.2).                                                                                                                   |
| ADR-0088, ADR-0090 and ADR-0091                               | Operation Realization access (Section 5.4).                                                                                                                                                                                                     |
| ADR-0091 Sections 13–16                                       | State HIR, Candidate Projection catalog and Definition Establishment (Sections 7–8).                                                                                                                                                            |
| ADR-0090 Sections 8–9 and ADR-0091 Sections 4, 8–10 and 15–16 | Required current condition, State-owned source-mismatch refusal, separate State Judgment result and joint outcome (Sections 8.6 and 9).                                                                                                         |
| ADR-0091 Sections 15–18                                       | Use the complete Definition Projection in place of a separate Definition-level Established State Condition Projection. Align current condition, Exact State Test, historical observation and conditional Occurrence Projection with Section 10. |

Agreement on State leaves 1D closure and the other authorities' decisions open. This Draft leaves Accepted
ADR-0050 in force and changes no other document.

## 12. Consequences

Several lawful references can use one State declaration without multiplying identities or state-management code.
Operation Realization can use the selected Machine while Fact, business results and realization progress retain
their own meaning.

Independent judgments and actual establishment remain attributable through concurrent use. The Protocol lets
consumers distinguish equal current conditions from distinct historical establishments without prescribing
coordination machinery, redundant reference domains or physical records. Section 11 identifies the remaining
dependency for 1D closure.