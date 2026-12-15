# ADR-0089: State Contract

## Status

Draft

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

State names a condition with independent contractual meaning. Its possible uses are described in Section 4.1.
State defines neither the action that produces the condition nor the mechanism that maintains it.

Within the State-Machine Axis, State Transition declares movement and Explicit State Machine Manifest closes the
vocabulary and relation. Kontrakt derives control from these Contracts rather than asking user realizations to
implement a second state machine.

## 2. Problem

A carrier Entry names a declaration, not the condition of an actual Application. Treating a host Enum value,
Fact or judgment result as authoritative State would confuse declaration with establishment. Observation of such
material cannot establish the actual condition either.

Machine is the declaration and reuse unit, combining its State vocabulary and Transition relation. A State
reference must identify its subject within that Machine rather than just its label, including when a carrier is shared.
At the same time, the user should not have to redeclare conditions
whose meaning Kontrakt already knows from other Contracts or its own realization.

## 3. Decision Drivers

Keep State authority explicit and Machine-qualified without requiring verbose references. Each condition must have
independent contractual meaning, and lawful use must preserve its subject and current validity. Java and Kotlin
have equal standing as authoring targets; neither SDK representation nor execution strategy determines the Contract.

## 4. State Meaning, Identity and Authority

### 4.1. State Meaning

State names an independently meaningful, declared condition of a Machine. It does not derive its meaning from the
existence of a Transition or a difference in movement legality.

A Contract may use State for movement, condition-dependent continuation or admitted observation. For example,
`Completed` and `Cancelled` can remain distinct conditions even when neither has an outgoing Transition.
Retrieving a label alone does not establish an independent contractual distinction. None of these uses establishes
an actual State by itself.

Necessity analysis may identify declarations that add no independent distinction to the applicable Contract meaning.
Such a conclusion must be qualified to the analyzed relation and its coverage: failure to observe a use is not proof
that none exists. Kontrakt may diagnose unnecessary declarations, but duplication alone is not a Definition
Establishment refusal criterion. Independent structural and semantic legality requirements still apply.

Coverage concerns the distinctions required within the declared Contract scope, not every possible situation of the
real machine. The completeness of the declared vocabulary and the sufficiency of particular use or establishment
relations are distinct questions. This law introduces neither arbitrary predicates nor a separate permission table.

### 4.2. Identity and Membership

**Authority and scope**

State is an independent 1D Contract within the State-Machine Axis. It owns the meaning of a declared condition
and the judgment concerning that condition. Transition owns directed movement and its legality. Machine owns the
membership and closure of their relation, without replacing either judgment.

A Machine is a reusable Contract in its own right. The State and Transition declarations form its complete
control surface, which is declared, selected, reused and versioned as a unit. Individual members retain their
own meaning and judgment authority. Reuse at the Machine boundary avoids assembling independently reusable
members merely to serve unrelated control requirements. A carrier may be shared across Machines, but each
Machine has its own State and Transition Definitions. Lawful reuse of a Machine does not create another
Definition for each use.

| Scope                                | Significance to State                                                  |
|--------------------------------------|------------------------------------------------------------------------|
| Machine                              | Nominal authority within which the State is defined.                   |
| Interface, Operation and Interaction | Contexts of selection or use, not owners of State Definition meaning.  |
| Application                          | Subject of actual condition establishment and observation (Section 9). |

Membership follows ADR-0091 Section 5. A nominal Machine scope can qualify a declaration before Machine Definition
Establishment. This creates no cyclic establishment prerequisite. IDL Binding and actual Application remain
separate from Definition identity (ADR-0091 Sections 6 and 8).

**Definition Meaning**

A State Definition expresses exactly one nominal condition. Its complete meaning has two determinants:

- **Nominal Condition Meaning.** Identifies the condition through its resolved declaration correspondence. In the
  current authoring surface, this means the exact qualified Enum Entry, not just the Entry's name (Section 6).
- **Nominal Machine Scope.** Identifies the Machine authority to which that condition belongs. Only the nominal
  scope participates here; Machine's full Definition Meaning is not a determinant of State.

For example, the same `Lifecycle.Open` Entry selected by `OrderMachine` and `AccountMachine` gives two State
Definitions. Changing a Transition within `OrderMachine` need not change the meaning of its `Open` condition.

Neither determinant may be missing. Completeness requires a resolved declaration and nominal membership, not an
already Established Machine Definition or an actual condition. A State Definition has no payload or nested
coordinates. Declaration order has no semantic significance.

The following information belongs to other semantic relations rather than State Definition Meaning:

| Information                                           | Owning boundary                                      |
|-------------------------------------------------------|------------------------------------------------------|
| Full State vocabulary and Transition relation         | Machine and Transition                               |
| IDL Binding and selection context                     | IDL and the applicable selection law                 |
| Application and current condition                     | Actual establishment and observation                 |
| Required Basis and judgment result                    | Applicable use or judgment                           |
| Policy and Governance relations                       | Their respective Contracts                           |
| Classification and derived equivalence                | Derived Knowledge (Section 4.6)                      |
| Source provenance and physical carrier representation | Source and representation laws (Section 6; ADR-0071) |

**Identity and equality**

State identity consists of the nominal Machine authority and an authority-local State coordinate. That coordinate
is the resolved qualified declaration, not an unqualified name, host object identity or physical class name in
isolation. Distinct carrier declarations may therefore distinguish two Entries with the same spelling within a
Machine. Equivalent Java and Kotlin authoring must preserve the same semantic declaration correspondence.

| Comparison                             | Law                                                           |
|----------------------------------------|---------------------------------------------------------------|
| Nominal Identity Equality              | Same nominal Machine authority and resolved State coordinate. |
| Definition Meaning Equality            | Both complete determinants of Definition Meaning are equal.   |
| Versioned Definition Identity Equality | Nominal identity and exact Machine Version coincide.          |

Identical movement or observation behavior cannot establish Definition equality across Machines. Behavioral and
observational equivalence are narrower derived relations; they do not replace the comparisons above. Reference and
Projection equality follow their respective observation boundaries (Sections 7, 8 and 10),
independently of current validity under ADR-0075.

**Reference qualification**

A State may be identified by an explicit Machine-qualified reference or by a shorter reference when the admitted
selection context determines a unique qualified declaration. An IDL binding can supply that context without a
repeated Machine name (ADR-0091 Section 6).

Resolution must not select a target through global name search, shared carrier identity, the current condition or
an arbitrary choice among candidates. Correct qualification identifies the subject; it does not confer permission
to consume a foreign State. Cross-scope use requires an independently lawful relation.

**Definition shape and integrity**

| Concern                      | Law                                                                                                            |
|------------------------------|----------------------------------------------------------------------------------------------------------------|
| Presence and absence         | Definition presence is distinct from actual establishment. Missing Definition material is not `Unestablished`. |
| Cardinality and multiplicity | One Definition expresses one nominal condition; it may have multiple lawful references.                        |
| Uniqueness                   | One qualified nominal coordinate cannot have conflicting Definition Meanings.                                  |
| Merge                        | Distinct nominal Definitions cannot be merged by semantic similarity.                                          |
| Immutability                 | Established Definition Meaning cannot be changed in place.                                                     |

Repeated references create no new Definition. Repeated membership declarations and collisions in the complete
Machine relation remain subject to Machine's owning judgment (ADR-0091 Section 5.3). No global identifier scheme
or particular reference representation is required.

**Version**

State owns no independent Version declaration. ADR-0053 Section 3.2 places its meaning within the Version of
the complete Machine Contract. Version retains its independent Contract responsibility: exact Version qualification
is required for State identity and remains separate from nominal Machine scope in Definition Meaning. HIR preserves
the resolved Version candidate coordinate (Section 7); Establishment uses the authoritative Version Binding (Section 8).

| Change                                                                                                 | Version consequence                                                                   |
|--------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| Change to a State's nominal meaning                                                                    | A new Machine Version is required when continuing the same authority.                 |
| Addition or removal of a State, or a change to the declared Transition relation                        | Requires a new Machine Version, even if other State Definition Meanings remain equal. |
| Change only to an Operation's use, derived classification or meaning-preserving carrier representation | Does not by itself require a new Machine Version.                                     |

A new Machine Version distinguishes Versioned State Definitions even where their meaning is unchanged. Application
continuity and replacement remain subject to the owning laws; versioning does not authorize automatic migration.
The independent Member Version question in ADR-0091 Section 17 must be aligned with ADR-0053 when that Draft is revised.

### 4.3. State and Information

Fact expresses immutable information; State expresses an independently meaningful machine condition. State carries
no factual payload. Information explaining a condition or movement remains with the Contract that owns it.

For example, `Open` and `Frozen` may distinguish lawful movements. The reason for freezing belongs to factual
or policy meaning, not to the State itself.

Host behavior establishes no State by itself. An Established Fact alone grants no movement authority.

### 4.4. State and Contract Results

A Contract result retains its own meaning even if it determines continuation. Kontrakt can represent the
corresponding pipeline situation without requiring a user-declared State. A pipeline position therefore
introduces no automatic State Contract.

An independently declared condition may require another Contract's result as a basis for lawful establishment or an
admitted use. Consumption follows the producer's protocol without reinterpreting its judgment. A derived observation
of established material does not establish a State; a condition with independent State meaning must be explicitly
declared and lawfully established under its applicable Contract relations. Result-dependent and failure-dependent
conditions follow the classification law of Section 4.6. The precise use and basis laws remain subject to Section 5
and ADR-0091 Section 7.

### 4.5. State and Realization Conditions

Implementation lifecycle and pipeline progress may change while the contractual State remains established.
Readiness or suspension, for example, establishes no movement unless the declared obligations require and
authorize one. This distinction also applies to state machines used internally by the realization.

### 4.6. State Classification and Derived Knowledge

State has no user-authored classification Tag, Metadata API or subtype for the distinctions below. The user declares
the required Contract meaning through its owning 1D surfaces. Kontrakt may derive classification and relation
knowledge from the applicable semantic material without asking the user to declare the same meaning again.

The following table identifies the supported analytical distinctions. It does not prescribe a material schema or require
all distinctions to be available for every State, Application or observation.

| Distinction       | Meaning and derivation basis                                                                                                                                           |
|-------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Sink              | Absence of outgoing movement in the relevant, sufficiently covered Transition relation. It implies neither Application termination nor prohibition of every Operation. |
| Observation-only  | A condition with independent admitted observational use and no other use within the analyzed, sufficiently covered scope.                                              |
| State-preserving  | A use or continuation relation that requires or preserves a condition without replacing it.                                                                            |
| Intermediate      | A condition established within a relevant progression boundary, rather than an implementation progress marker.                                                         |
| Result-dependent  | Dependence on another Contract's result under an admitted establishment basis.                                                                                         |
| Failure-dependent | Dependence on a lawfully established failure-related basis; Failure retains its own authority.                                                                         |
| Historical        | Observation of a condition established at a past boundary, not a distinct State Definition or a claim of currentness.                                                  |
| Stable            | A condition's persistence across relevant Interaction boundaries under the applicable continuity relation.                                                             |
| Transient         | Establishment within a limited relevant progression or observation scope. Short duration alone determines no observation obligation.                                   |
| Temporal          | Dependence on an admitted time-related basis or use relation.                                                                                                          |
| External          | Dependence on lawfully acquired external material under the applicable basis and trust law.                                                                            |

These distinctions may overlap. Some characterize a Definition or its relations; others concern a particular
Application,
establishment boundary or historical observation. The classification must preserve its exact subject and scope. Stable
and Transient, for example, cannot always be determined from Definition meaning alone. A time observation or external
report does not automatically establish a State.

Derived Knowledge follows ADR-0075 and ADR-0091 Section 16.7. Its producer must establish sufficient grounds for
any asserted classification and current validity for the requested use. An undetermined classification is not an
assertion
of absence. Changes to its determinants or relevant domain coverage require validity to be reconsidered. Classification
does not introduce a new Contract meaning, grant authority to change State, or authorize disclosure.

Kontrakt may derive these distinctions for analysis, verification and realization. No independent Metadata system,
mandatory per-State tag set, physical representation or calculation strategy is required. Unneeded classification
material
need not be produced or retained, provided the required Contract guarantees are preserved.

### 4.7. Compound Conditions and Scope of Composition

A relation expressible through existing Contracts must not be introduced again as State-owned meaning. A conjunction
of observed conditions, for example, does not by itself establish another nominal State. A derived group or observation
can be internal knowledge without an additional user declaration.

Within one Application the current establishment condition follows Section 9.1. Conditions belonging to distinct
Applications may coexist; their coexistence does not create a composite State or grant cross-Application authority.

Separate composite, hierarchical or parallel State structures and user-declared State Groups remain deferred. Whole
World discussion must determine whether existing Contracts suffice for Pipeline dependencies and coordination under
Policy and Governance. This does not prohibit future forms of composition. Existing Contracts retain their independent
authority; containment or ancestry grants neither State nor Transition authority.

The State vocabulary is declared and closed within its applicable Definition. Execution cannot invent an additional
State Definition. This does not decide the legality of a subsequent Definition or World change under its owning laws.

## 5. State Use and Contractual Control

### 5.1. Established State as Required Basis

An established condition can serve as a semantic source for a Contract that explicitly requires it. Its use follows
the law of that Contract, not a separate State Use classification or a new State-owned requirement API.

A requirement must identify the Application and the condition it concerns. The actual observation must be applicable
to the consumer's judgment and valid for its use (Section 9). Referencing a State Definition asserts no actual
establishment, and observation grants no authority to replace the current condition.

Each consumer retains its judgment law. Fact-local Invariant cannot acquire an external State dependency (ADR-0069);
Admission retains its Input-owned observation law unless its ADR expressly admits another relation.
Other 1D Contracts likewise retain their own authority. Outward disclosure remains subject to Publication and Output.
Operation Realization has the limited access described in Section 5.4, not a general State-query capability.

### 5.2. State-Preserving Control

An action may proceed without requesting movement. Repeated partial fulfillment, for example, could require
`Active` without establishing another State each time. Fact and Invariant still own the information and integrity.

This illustrates condition-dependent control, not an implicit Operation permission matrix or self-transition. An
observation alone creates no such requirement. Nor does the absence of a movement request prove that other
Interactions left the condition unchanged (ADR-0090 Section 9.3).

State introduces no separate user-authored preservation or temporal obligation. Any independent requirement to
maintain a condition, including a time-dependent one, belongs to the Contract that requires it. Kontrakt remains
responsible for preserving judgment–use correspondence under Section 9.2.

For the fulfillment example, the admitted use position and consuming authority must be determined by their owning
laws. The required validity boundary and outcome when the condition is unsatisfied remain OPEN. Until admitted
by those laws, the example is not an executable V1 Contract.

### 5.3. Control Relation and Applicability

Only an explicitly admitted requirement can make continuation depend on a condition. It must distinguish the
required condition from the actual one and the consumer's observation from producer establishment.

Applicability under ADR-0063 qualifies a bound source for use; it does not decide movement. A valid
observation of the wrong State may support refusal rather than non-entry. Unavailable observations follow Section 9 and
ADR-0091 Section 8.

An inferred implementation marker cannot satisfy the requirement. An established condition alone does not make
independent Contracts applicable.

State provides the exact nominal reference defined in Section 4.2. It introduces no separate requirement language
for combinations of conditions. Where such a relation is needed, its admissibility and meaning belong to the
consuming Contract or Composition. Use positions, including entry and result boundaries, follow the owning
Interaction and Machine laws. Kontrakt can derive their classification under Section 4.6.

### 5.4. State-Machine Access from Operation Realization

Users write ordinary business algorithms in Operation Realization. A branch may depend on a local calculation
or a business result without either becoming a State. For example, a payment action can choose the declared
approval, review or rejection Transition from its processing result. The result retains its own authority under
Section 4.4 and ADR-0088.

Through the Machine selected by IDL and the applicable Interaction, Realization may:

- Read the current establishment condition of the applicable Application.
- Test whether a particular declared State is currently established.
- Request an explicitly declared Transition, including from a branch of the business algorithm.

Both forms of observation are read-only. Their meaning follows Sections 9 and 10. An unavailable observation
must not be treated as a negative State test. A movement request designates a Transition rather than directly
assigning its target State; the user's branch selects a request, not its judgment or outcome.

Kontrakt owns actual condition management and resolves interference between competing uses and movements under
ADR-0091 Section 10. Realization consumes the lawfully obtained observation or movement outcome without having
to implement its own synchronization or conflict-resolution protocol for the Machine. This does not authorize
an arbitrary winner or promise that a request succeeds. Observations and dependent uses must preserve the
correspondence in Section 9.2. External effects remain subject to ADR-0091 Section 11.3.

This access is part of the qualified Machine-use relation, not an additional Operation parameter or factual
result surface. Operation's information supply and result laws remain those of ADR-0088 Sections 6 and 7.
No direct State setter or user-owned State management authority is introduced.

**Deferred details.** State observation and condition-test interfaces, their result meanings and required validity
are completed under Section 10. Transition owns request semantics, including the admissible call surface, the
establishment boundary, repeated requests and unsuccessful outcomes (ADR-0090). Machine and Interaction
Composition determine the applicable selection and coordination laws. None of these deferred details is fixed
by the access forms above.

## 6. Authoring and Source Qualification

### 6.1. Declarative Carrier

Java and Kotlin express State through Enum Entries. Both authoring surfaces must be natural to their language and
converge on the same Contract meaning. No separate State class, Marker Interface, Annotation or registration function
is required for an Entry. This is the admitted carrier for the current authoring surface; additional surfaces can
be considered later if they preserve the same meaning.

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

These declarations provide the same kind of nominal vocabulary. Explicit Machine membership qualifies each Entry
under Section 4.2; IDL Binding selects the applicable Machine. Neither the declaration nor selection establishes
an actual condition. A host Enum's identity, ordinal or declaration order confers no movement authority.

### 6.2. Pure Declarative Carrier Law

A State carrier declares conditions, not behavior or information. Its admissible user-authored content is limited
to the Enum Entries and source elements permitted by the common qualification laws.

| Host element                                                     | Admissibility                                   |
|------------------------------------------------------------------|-------------------------------------------------|
| Enum Entry declarations                                          | Permitted.                                      |
| Members generated by the host language                           | Permitted; they do not determine State meaning. |
| User-defined payload, properties or fields                       | Prohibited.                                     |
| User-defined constructors or initializers                        | Prohibited.                                     |
| User-defined methods or Entry-specific class bodies              | Prohibited.                                     |
| User-declared interface implementation or behavioral inheritance | Prohibited.                                     |
| Annotations without Contract meaning                             | Subject to the common Source Qualification law. |

No user code may be executed to acquire the carrier's Contract meaning. Language-generated members do not authorize
runtime selection of a State declaration.

### 6.3. Nominal Source References

A State reference in a Contract declaration must resolve directly to an admitted Entry under the qualification
law of Section 4.2. Import syntax and other direct nominal references may designate that same declaration.
This source restriction is distinct from the admitted runtime observation in Section 5.4.

| Source expression                  | Admissibility                                           |
|------------------------------------|---------------------------------------------------------|
| `OrderState.Draft`                 | Permitted.                                              |
| Direct reference through an import | Permitted when it resolves to the same Entry.           |
| `OrderState.values()[0]`           | Prohibited.                                             |
| `OrderState.valueOf(name)`         | Prohibited.                                             |
| A function returning an Entry      | Prohibited as a means of selecting a State declaration. |
| Ordinal-based selection            | Prohibited.                                             |

Source Qualification must establish the exact carrier and Entry declarations, their membership and the correspondence
required by Definition identity. It must also have sufficient evidence to determine compliance with Section 6.2.
Declaration provenance follows the common Source Qualification and HIR laws (ADR-0079 and ADR-0071); it is not a
Definition determinant.

Apply ADR-0079 to unsupported expressions, unresolved or ambiguous references, and unsuccessful source qualification.
A prohibited carrier element or reference expression is a source-legality problem, not an actual State judgment.
Definition refusal remains distinct from an unsuccessful source interpretation (Section 8).

`Unestablished` is not an ordinary State Entry (ADR-0091 Section 5.4). Its SDK representation remains open.

## 7. Resolved State HIR

### 7.1. Resolved State Definition Meaning

A State Definition Candidate expresses one nominal condition within its Machine. It preserves both determinants of
Section 4.2: the resolved Nominal Condition Meaning and Nominal Machine Scope. The exact resolved Machine Version
candidate coordinate qualifies that meaning under ADR-0071 Section 4.6 and ADR-0053. It is not a third determinant
or an authoritative Version Binding.

Machine is the declaration and reuse unit. Its complete membership and Transition relation are not part of an
individual State Candidate. The nominal scope and Version coordinate can be resolved without establishing the
Machine Definition or requiring its complete Candidate meaning as a determinant. This distinction avoids a cyclic
completion requirement while preserving Machine's ownership of the complete relation.

Source Qualification and information preservation follow Section 6, ADR-0079 and ADR-0071. State introduces no
additional permitted information loss. Provenance remains separate from Definition Meaning. Resolved relations may
support necessity analysis under Section 4.1, but the resulting knowledge neither determines State meaning nor
confers authority.

### 7.2. Candidate Reference and Shape

`StateDefinitionCandidateRef` identifies one exact current State Definition Candidate. Under ADR-0071 Section 4.5,
its semantic coordinates are:

```text
StateDefinitionCandidateRef
    Resolved Version Candidate Coordinate
        → exact Machine Authority / Version Identity
    Authority-Local State Coordinate
        → resolved qualified declaration correspondence
```

The authority within the Version coordinate must agree with the nominal Machine scope. The local coordinate must
correspond to the resolved nominal condition. These relations preserve the identity law of Section 4.2 without
introducing redundant semantic fields. Exact correspondence to the current Candidate is a guarantee of the Reference,
not another identity determinant. The Reference need not require a separate Machine Scope subject or an observation of
the complete Machine Candidate. The applicable Machine and HIR protocols own the resolution of its scope and Version.

State owns no separate Candidate Reference domain for its condition, carrier entry, Version or subordinate
coordinate. Carrier declaration references remain with the relevant interpretation law. Physical reference encoding,
local indexing and sharing of Machine qualification are implementation choices.

| Concern                     | Law                                                                                                                                                                                       |
|-----------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Reference Equality          | Both references identify the same exact current Candidate in the State Definition Candidate domain.                                                                                       |
| Candidate Semantic Equality | Both complete resolved determinants of Section 4.2 are equal. Version qualification is compared separately under the identity law.                                                        |
| Presence and absence        | A State Candidate must express its entire condition and scope. There is no State-owned Explicit Absence Candidate; missing or unresolved material is not `Unestablished`.                 |
| Cardinality and order       | One Candidate expresses one nominal condition. Declaration order has no semantic significance.                                                                                            |
| Collision and merge         | Preserve completed conflicting declarations and their attribution for the owning judgment. Do not invent an exact target for an ambiguous reference or merge distinct nominal identities. |
| Coverage                    | A complete Candidate covers its own meaning and qualification, not the complete Machine vocabulary.                                                                                       |

Repeated references to one declaration need not create another Candidate. Repeated membership occurrences must remain
observable in the Machine-owned relation, including completed unlawful repetitions. Neither State Candidate equality
nor individual coverage decides that relation's legality. Shared carrier declarations, where admitted under Section
4.2, do not merge distinct Machine-qualified identities. Identical backing does not change any of these laws.

### 7.3. Binding and Use Placement

Machine owns the IDL Binding that selects the complete Machine Contract. State introduces no independent IDL Binding
Candidate, Binding Candidate Reference or Binding Candidate Projection. References to a State within Machine membership,
Transition endpoints or another admitted use belong to the corresponding relation owner. These references preserve
State's identity without transferring ownership of its meaning.

Section 5 governs the admitted use boundary. A consumer-owned declaration retains its own resolved requirements and
references; State does not copy them into its Definition Candidate. Actual Required Basis instances, Basis Binding,
Applicability and judgment results arise under the owning Establishment law, not from HIR references (ADR-0071 Sections
4.6–4.7). Definition-time requirements follow Section 8.1.

### 7.4. Resolved State HIR Candidate Protocol

State owns one Typed Candidate Reference domain, `StateDefinitionCandidateRef`, and one complete State Definition
Candidate Projection. Under ADR-0071 Section 8.9, that Projection supplies the entire meaning required for State
Definition Establishment:

| Observation                           | Meaning                                                                      |
|---------------------------------------|------------------------------------------------------------------------------|
| Candidate Reference                   | The exact State Definition Candidate.                                        |
| Nominal Condition Meaning             | The complete resolved declaration correspondence.                            |
| Nominal Machine Scope                 | The exact nominal authority under which the condition is defined.            |
| Resolved Version Candidate Coordinate | The exact Machine Authority and Version Identity resolved under Version law. |

For example, a legal observation may expose the following logical information:

```text
State Definition Candidate Projection
    StateDefinitionCandidateRef S
    Nominal Condition Meaning
        → example.order.contract.OrderState.Draft
    Nominal Machine Scope
        → OrderMachine
    Resolved Version Candidate Coordinate
        → OrderMachine / Stable
```

All observations must correspond to `S`. The example requires neither independent storage for overlapping information
nor retention of the authored spelling as semantic meaning. The Projection does not expose Machine-wide membership,
actual State, an Established Definition or a judgment result.

**Completeness, availability and equality**

A complete Projection preserves every required observation and its exact direct correspondence. It is legally available
only from a coherent Visible HIR subject under ADR-0071. An unavailable observation cannot be replaced with semantic
absence or a partial Candidate. Projection Equality compares the entire exposed meaning, including Version qualification
and exact subject and reference correspondence. Candidate Semantic Equality alone does not establish it. Across
generations, comparison requires exact correspondence and current reference validity; equality is not current
consumption eligibility (ADR-0075).

No additional State Candidate Identity and Scope Projection is required: its proposed observation is already supplied
by the complete Projection. A separate fine-grained Projection may be considered when a distinct legal consumption
requirement is established; none is adopted here. This does not prohibit a direct or specialized observation of existing
meaning under ADR-0071, or require a separate record, Query node or material copy. Machine-owned membership and selected
member observations retain their respective ownership and coverage.

### 7.5. State HIR Seal and Establishment Handoff

State Candidate visibility requires:

- completed Source Qualification under Section 6 and exact resolution of the nominal condition and Machine scope;
- the resolved Machine Version candidate coordinate required by Version law;
- preservation of the complete Definition Meaning, with exact and valid direct references; and
- a complete, coherent Definition Candidate Projection under Section 7.4.

An unresolved, unsupported or missing required element prevents completion. A source-legality violation cannot be
repaired by erasing information. Otherwise complete but unlawful resolved meaning remains available for its owning
legality judgment. In particular, a completed unlawful Machine membership relation is not repaired or rejected by
changing the individual State Candidate. Seal establishes resolution and integrity, not Contract authority or
membership legality.

Independent sealed Candidates may be visible under ADR-0071 despite unrelated completion failure, provided their own
observations remain coherent and the compiler domain remains trustworthy. This does not establish complete Machine
coverage. Recovery, visibility, reference lifetime, Protocol evolution and unsuccessful replacement follow ADR-0071.

The handoff must preserve both determinants and all required qualification and correspondence, so Establishment can
consume the complete Projection without returning to source, host representation or unrelated compiler material to
reconstruct meaning. A Candidate Reference cannot satisfy an Established Definition or actual-condition requirement.
Section 8 defines legal entry and the authoritative result.

## 8. State Definition Establishment

### 8.1. Definition Judgment Entry and Basis

State owns a Definition Judgment over one exact State Definition Candidate. Legal entry requires the complete Visible
Candidate under Section 7, legal observation through its complete Projection and the exact Authority and Version
prerequisite under ADR-0063 Sections 6.2–6.4 and ADR-0053. The applicable Version law establishes or supplies the exact
Version Binding corresponding to the resolved Version candidate coordinate; State does not reselect Version. The
Authority of that binding must correspond to the Candidate's nominal Machine scope.

An Established Machine Definition is not a prerequisite. State does not require complete Machine membership,
an Established IDL Binding, an actual condition or a movement Occurrence to establish its Definition. This independence
does not authorize acquisition of unselected source, use in an unrelated Machine or actual State establishment.

State owns no Definition-time Required Basis Law. Definition-time Required Basis instances, Basis Resolution, Basis
Binding, Complete Basis and a separate Definition Applicability or arbitration judgment are `NOT-APPLICABLE`. The
Version prerequisite and legal consumption of the HIR observation remain required. Compiler interpretation dependencies
are not Contract Required Basis (ADR-0063). Actual State judgments and their Basis and Applicability laws remain
separate (Section 8.6).

### 8.2. Definition Judgment and Result

State Definition Judgment applies Section 4.2's meaning and integrity laws to the complete Candidate. It determines
whether the Candidate expresses the admitted nominal condition within its exact Machine scope, without payload or
additional Definition meaning. Completed interpretation and Source Qualification results are consumed, not judged
again. The judgment owns neither Machine membership legality nor Transition legality, and necessity analysis is not
a refusal criterion (Section 4.1).

State owns the following results:

```text
complete resolved State Definition Candidate
+ satisfaction of State Definition law
    -> Established State Definition

complete resolved State Definition Candidate
+ established violation of State Definition law
    -> State Definition Refusal
```

The entire Definition is the minimum successful establishment unit. Partial evaluation cannot confer authority on an
incomplete Definition. Success establishes no actual condition. Refusal establishes no substitute or partial
Definition and does not revoke independent Established Definitions or Version Bindings.

**Entry failure and attribution**

A failed or unavailable prerequisite prevents entry without creating a second State refusal. Source Qualification,
resolution, HIR Seal and Version conflicts retain their respective attribution. Machine membership and closure
violations belong to Machine; Transition legality belongs to Transition. State-owned refusal requires an entered
judgment that establishes a violation of State Definition law. The higher-scope necessity criterion proposed in
ADR-0091 Section 14.1 must be aligned with Section 4.1 when that Draft is revised.

Compiler-side unsuccessful results follow ADR-0074 (Proposed). If machinery failure leaves the exact authority-owned
result indeterminate, neither success nor refusal may be fabricated. Independent work may continue only under the
entry, trust and continuation laws of ADR-0063 Section 4.7.2, ADR-0057 and ADR-0074.

### 8.3. Established State Definition Material and Reference

Success establishes one complete Established State Definition, independently referenceable even when its physical
representation is shared with the Machine.

**Identity.** `StateDefinitionRef` identifies the exact authoritative Definition under its Owning Authority Binding,
Version Binding and authority-local State coordinate (ADR-0063 Sections 6.2–6.4). State requires the local coordinate
because the Machine Authority and Version own several independently addressable Definitions. The semantic shape is:

```text
StateDefinitionRef
    Version Binding
        → exact Machine Authority / Version Identity
    Authority-Local State Coordinate
        → established declaration correspondence
```

The Owning Authority Binding must be directly recoverable. It may be observed through the exact authority relation
already represented by the Version Binding without duplicating information; it must not be inferred from physical
containment, Machine membership, a host declaration or another compiler product. The Version Binding retains its
independent Version authority. No State-owned Version or subordinate coordinate reference domain is introduced.

**Meaning.** Preserves the two complete determinants in Section 4.2, with their exact established declaration and
nominal Machine authority correspondence. Establishment does not add factual information, actual condition, movement
law or a new determinant. Identity qualification and Definition Meaning remain distinct even when the same semantic
information supplies both observations.

`StateDefinitionRef` is distinct from `StateDefinitionCandidateRef`. An authoritative Reference becomes legally
observable only when the complete Definition and its required identity relations are coherently established. Shared
immutable backing cannot transfer authority or permit promotion by retyping a Candidate Reference.

Distinct Candidates may correspond to the same authoritative State Definition after lawful Establishment or currently
qualified reuse, when their exact identity and meaning agree. A successful judgment establishes one Definition;
there is no enduring one-to-one Candidate-to-Definition requirement. Established meaning must remain interpretable
without retaining HIR or the compiler-owned correspondence to its original Candidate. Provenance remains separately
owned under ADR-0063 and ADR-0071.

State preserves its direct Authority, Version and declaration relations. Machine membership, Transition endpoints,
IDL selection and consumer uses retain their respective owners; the State Definition need not retain inverse relations
to every consumer or require an Established Machine Reference merely to express its nominal scope.

### 8.4. Established Definition Equality and Integrity

Established Reference Equality identifies the same exact authoritative State Definition under the identity law of
Section 4.2. Established Semantic Equality compares both complete determinants of Definition Meaning. Versioned
Definition Identity Equality additionally requires the exact Machine Version to agree. An observation that includes
Version qualification must preserve it in its own equality law (Section 10). Neither physical representation nor
behavioral equivalence replaces any of these comparisons.

Successful Establishment preserves the Candidate's complete Definition Meaning. For example, a Transition change in
a new Machine Version may leave a State's nominal meaning equal while distinguishing its Versioned Definition identity.
Established meaning is immutable, and a distinct nominal condition cannot be merged with another merely because their
uses are equivalent. Current consumption validity remains governed by ADR-0075, independently of equality.

Version conflicts and history follow ADR-0053. In particular, equality of one State's meaning does not establish
agreement of the complete Machine Version. State's independent judgment does not replace the Machine-wide Version
meaning or its history obligations.

### 8.5. World Placement, Visibility and History

Established State Definitions are independent members of the Canonical Contract World under ADR-0063. Their direct
relations must remain observable with exact attribution under Section 8.3. Membership and Binding relations are supplied
by their owners. State introduces no independent Binding Establishment, Established State Binding Material, Binding
Reference or Binding placement in the World (Section 7.3).

Independent complete State Definitions may become visible when the closure required by a legal consumer is complete
and coherent (ADR-0063 Section 10.7). Failure of another State, Transition or Machine judgment does not revoke an
independently established Definition. A consumer requiring the complete Established Machine cannot enter on the
strength of individual State Definitions alone. Partial World coverage may be legal; partial State Definition
meaning is not. The World must not expose incompatible authoritative relations as a coherent observation.

Semantic Establishment, coherent World visibility and durable Version-history publication are separate boundaries.
Later compiler or World failure does not rewrite an already-established State Definition in the current compilation.
A compilation that fails to reach the successful history-publication boundary creates no new durable Version record
merely because an intermediate Definition succeeded. Retained material from such work cannot transfer authority into a
later invocation without current qualification and lawful authority (ADR-0063 Sections 6.9, 10.7–10.8; ADR-0053).

These laws prescribe neither a physical publication order nor a transaction, cache, scheduling or memory layout.
Equivalent computations may share backing or execute in batches while retaining independent judgment results and
exact, coherent observations. A physical winner cannot resolve a semantic identity or Version conflict.

### 8.6. Actual State Judgment Boundary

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

| Case                             | Meaning                                                         |
|----------------------------------|-----------------------------------------------------------------|
| `Unestablished`                  | Positive origin condition of an exact application.              |
| `Established(State)`             | A lawfully established condition of that application.           |
| No applicable relation           | The selected role introduces no condition requirement.          |
| Unavailable observation          | The required condition cannot lawfully be obtained.             |
| Invalid or untrusted observation | The material cannot justify the required authority or validity. |

Unavailable and untrusted observations prevent lawful consumption. Neither means origin, a default State or
source-mismatch refusal. Treatment follows the owning Failure and Result laws.

## 10. Established Material and Legal Consumption

### 10.1. Established State Definition and Protocol

Section 8 defines the independently referenceable Established State Definition, its exact `StateDefinitionRef`,
meaning, equality and World placement. The complete Definition projection must expose that meaning and its
Authority and Version qualification. The proposed Established State Condition projection concerns Definition
meaning, not evidence of actual establishment. Its independent necessity and the detailed Established Protocol
laws, including Projection completeness, equality and availability, remain OPEN.

Current-condition authority is distinct from historical movement attribution; a separate State Occurrence is not
required merely because a State is current. The common material, World and protocol laws are in ADR-0091 Sections
15.1–15.4 and 16.1–16.3, subject to alignment with Sections 7 and 8 of this Draft.

### 10.2. Current Establishment Condition Observation

Exposes one authoritative condition for the application, qualified to the required use. It distinguishes
positive origin from an established State. Equality preserves application, authority and condition
correspondence, not merely a label. It does not prove validity for a new judgment.

## 11. Open Decisions

The remaining State-owned decisions concern:

- State-specific Required Basis and Applicability for admitted uses and actual judgments (Sections 5 and 8.6).
  Selection of use positions belongs to the owning Contracts; Section 5.4 settles the access forms available to
  Operation Realization, not their detailed protocol.
- Current establishment condition and change (Section 9), and actual State judgments, including entry conditions
  and negative-result attribution (Section 8.6).
- Historical meaning and the need for separate State Occurrence material (Sections 8.6–10).
- Established State Protocol, including the necessary Projection catalog, meaning, completeness, equality and
  availability (Section 10). Equality must remain distinct from current consumption validity. Complete the
  read-only condition observation and exact State test, including their result and availability meaning for
  Operation Realization (Section 5.4).
- SDK representation of the intrinsic origin (Section 6.3).

Composite, hierarchical and parallel State structures remain deferred under Section 4.7. Whole World coordination
must first establish whether existing Contracts suffice. Cross-authority selection, Application subject and continuity,
composition, remaining Version questions and outward disclosure belong to their respective authorities and ADR-0091
Section 20. The State Version ownership and qualification laws follow Sections 4.2, 7 and 8.

Applicability must be established before introducing a separate semantic unit; the remaining worklist does not adopt
all proposed materials, protocols, judgments or features. State meaning, classification, Definition determinants,
carrier restrictions, the use boundary in Section 5, Resolved State HIR (Section 7) and Definition Establishment
(Sections 8.1–8.5) have been agreed in this Draft. This agreement does not settle actual State judgments, current
condition and change, Occurrence material or the detailed Established State Protocol.

Companion Drafts and What Contract Is Section 12.10 still require alignment with the State necessity decision.
ADR-0091 also requires the Version alignment identified in Section 4.2. ADR-0088, ADR-0090 and ADR-0091 must
be aligned with the Operation Realization access boundary in Section 5.4 when their relevant laws are revised.
ADR-0091 Sections 13–16 also require alignment with the State-owned HIR and Definition Establishment laws in
Sections 7 and 8, including the Candidate Projection catalog. This Draft neither supersedes Accepted ADR-0050
nor changes the other documents.

## 12. Consequences

A State declaration can be reused through several lawful references without acquiring a second identity or
requiring repeated state-management code. State meaning remains independent of Fact, Operation results and
realization progress. Operation Realization can use the selected Machine as described in Section 5.4 without
reimplementing its management. The remaining actual-condition, judgment, Occurrence and Established Protocol laws must
be settled before 1D closure.