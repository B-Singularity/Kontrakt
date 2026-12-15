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
responsible for preserving judgment–use correspondence under Section 9.5.

For the fulfillment example, the admitted use position, consuming authority and required validity boundary must be
determined by their owning laws. Section 8.6 defines the result when an admitted State Judgment finds the required
condition unsatisfied. Until the use is admitted by those laws, the example is not an executable V1 Contract.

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
correspondence in Section 9.5. External effects remain subject to ADR-0091 Section 11.3.

This access is part of the qualified Machine-use relation, not an additional Operation parameter or factual
result surface. Operation's information supply and result laws remain those of ADR-0088 Sections 6 and 7.
No direct State setter or user-owned State management authority is introduced.

The observation and State test laws are defined in Section 10. Their SDK interfaces remain realization decisions.
Transition owns request semantics, including the admissible call surface, the establishment boundary, repeated
requests and unsuccessful outcomes (ADR-0090). Machine and Interaction Composition determine the applicable
selection and coordination laws.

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

`Unestablished` is not an ordinary State Entry (ADR-0091 Section 5.4). Its observation meaning is defined in
Section 10.2; its exact SDK type and physical representation remain open.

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

### 8.6. Actual State Judgment

#### 8.6.1. Judgment Inventory and Subject

State owns one actual Judgment: it determines whether the Current Establishment Condition of an exact Machine
Application satisfies the condition required at an admitted boundary. The required condition may be `Unestablished`
or `Established(State)`. The former needs no State Definition. The same law applies to a Movement's required source
and to a separately admitted condition requirement without Movement (Section 5; ADR-0091 Section 4.4).

The Judgment concerns one exact semantic application of that requirement. Its subject identifies the Machine
Application, the required condition and the declared boundary of use. Independent applications retain their own
attribution even when they require the same condition of the same Machine Application. Physical re-execution alone
creates no new semantic application (ADR-0063; ADR-0069 Section 21.2).

State judges condition satisfaction. Transition independently judges Movement legality; Machine owns membership and
closure. Neither a separate target-establishment Judgment nor a preservation Judgment is required. Actual
Establishment follows Section 9.3 when the necessary owning results and establishment requirements are satisfied.
The target's Definition, membership and declared Movement remain subject to their respective judgments.

Read-only observation and the State test available to Operation Realization (Section 5.4) are not additional Contract
Judgments. A negative test may lawfully direct a business algorithm without establishing Contract Failure. Their
observation and result laws are completed under Section 10. Each other Contract retains its own judgment when it
consumes State meaning; this section introduces neither a new State Use declaration nor an Operation permission
matrix.

#### 8.6.2. Legal Entry and Required Basis

Legal entry requires the applicable Established Machine Definition, the exact Machine Application, an admitted
condition requirement and Complete Basis. A required declared State must identify its exact Established State
Definition within that Machine. Origin follows the Machine's Intrinsic Origin law. This actual entry requirement
for an Established Machine does not apply to State Definition Establishment (Section 8.1).

The State-owned Actual Judgment Law introduces the following Required Basis, in the form of ADR-0063 Section 8.1:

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

The requirement is instantiated for each exact State Judgment application. It is not a user-authored Definition
Determinant or a State-owned IDL Binding. The applicable Definition, Version Binding and admitted use are supplied
by their owning relations; a Movement Binding, where required, belongs to the Movement law (ADR-0090 Section 8).
Other contractual obligations retain their own Basis and entry laws. State does not duplicate them.

The required source must identify the actual condition, whether or not it satisfies the requirement being judged.
`Unestablished` satisfies the source-kind requirement when lawfully observed; it is not permitted absence. Where no
State Judgment applies, no such Required Basis is instantiated. Unavailable material or an unresolved source does
not fulfill an instantiated requirement.

The required coverage is one complete authoritative condition of the exact Application at the required boundary (Section
9). State need not enumerate the Machine's vocabulary, Movement relation, other Applications or History to
obtain that condition. A legal producer observation may supply the required meaning without a separate persistent
State Occurrence or Observation Material. Exact establishment correspondence and the remaining Occurrence decision
follow Section 10.3.

#### 8.6.3. Basis Binding, Applicability and Complete Basis

Basis Resolution and Binding follow ADR-0063 Section 8.2. The Binding relates the exact `currentCondition` requirement
to its authoritative source for that Machine Application. Material from another Application or an incompatible
applicable Definition, Version or World cannot substitute for that source, even if it names the required State. A
Binding preserves its exact correspondence; it cannot be mutated to refer to another observation. A subsequent
consumption must establish or lawfully reuse the appropriate relation under the owning laws.

Applicable Context contains only the meaning required by the owning Applicability Law (ADR-0063 Section 7.1). The
exact dependent application and its established relations determine the required Application, Definition, Version,
World and use boundary. No additional Context is required when these relations and the Basis Binding fully determine
applicability. If an applicable owning law requires additional context, it must be available before that judgment
enters. This does not introduce an ambient State Context or implementation revision coordinate.

Applicability judges whether the bound source can supply the authoritative condition for that exact dependent use,
with the guarantee and current validity required by the declared boundary (Sections 9.2, 9.5 and 10; ADR-0075).
An entered Applicability Judgment establishes `Applicable` or `Inapplicable` under ADR-0063 Sections 7.2–7.3. It does
not compare the actual condition with the required condition to decide satisfaction. For example, a lawful observation
of `Closed` for the required Application may be Applicable Basis for a Judgment requiring `Active`. An observation
of `Active` from an unrelated Application cannot fulfill the Required Basis.

Complete Basis requires exactly one Applicable Basis for `currentCondition` under ADR-0063 Section 8.4. The source
is singular because the Application has one complete authoritative condition at the relevant boundary (Section 9.1).
Multiple observations or physical references to the same exact source do not increase its semantic cardinality.
Historical observations require current qualification for a current use. Conflicting authoritative claims cannot
establish Complete Basis by arbitrary selection. State introduces no separate Basis arbitration; arbitration between
competing Movements belongs to the owning coordination laws (ADR-0091 Section 10).

Absent required input prevents Applicability entry; an `Inapplicable` result or otherwise incomplete Basis prevents
State Judgment entry. Neither establishes a State refusal. Unavailability and loss of trust follow Sections 8.6.5
and 9.8.

#### 8.6.4. Relation Preparation and CRI Boundary

Where compiler-time relation preparation is necessary, the exact relation-use demand follows ADR-0077. Its source
domain consists of the legally available Definitions, Bindings and declared use relations needed by the owning
judgment or formation. Relevant relations include the selected Machine, the required State's membership, exact
Transition endpoints and the condition requirement of the admitted use. Preparation must preserve the exact
correspondence and provide the requested sufficiency, including adequate coverage where existence, absence,
singularity or complete enumeration is required. An incomplete lookup does not establish any of those stronger
claims (ADR-0077 Sections 5–8, 14.7).

CRI prepares those relations; it does not decide their owning judgments or confer State authority. In particular,
CRI does not interpret the actual runtime Current Establishment Condition. Runtime acquisition of that condition
uses the owning observation and applicability laws, not a new State-specific CRI service. Relations already established
and valid for the use need not be reinterpreted at runtime merely because the condition can change.

#### 8.6.5. Judgment and Result

Once legal entry and Complete Basis are established, State compares the authoritative condition with the required
condition under Section 9.2. The requirement is satisfied only when the actual condition is the required origin or
exact required State within the applicable Machine Application. A condition of a different kind or a different State
fails this judgment even when the observation is authoritative. State introduces no arbitrary condition predicate or
additional requirement language (Section 5.3).

| Result      | Meaning                                                                             |
|-------------|-------------------------------------------------------------------------------------|
| `Satisfied` | The applicable Current Establishment Condition satisfies the required condition.    |
| `Refused`   | An entered State Judgment establishes that the required condition is not satisfied. |

For a Judgment requiring `Established(Active)`, an Applicable Basis of `Established(Active)` gives `Satisfied`;
`Established(Closed)` or `Unestablished` gives `Refused`. A Judgment requiring `Unestablished` gives `Satisfied`
only for that origin condition. Neither result establishes a target condition or grants Transition Permission.

**Entry failure and attribution**

State owns refusal for an established condition mismatch, including mismatch of a Movement's required source.
Transition must not generate a duplicate refusal for that State-owned violation. An independently reachable
Transition Judgment retains its own result under its owning law. Other authorities do not acquire State's result
through Composition, and a diagnostic does not establish a result.

No admitted requirement means no State Judgment. Failure to resolve or bind a lawful source, unavailable required
context, `Inapplicable` Basis or incomplete Basis prevents lawful entry. An unavailable or untrusted condition
cannot justify either `Satisfied` or `Refused`. Realization failure after a lawful judgment, including failure to
complete a permitted Movement under interference, is not in itself a condition mismatch. Compiler-owned unsuccessful
results follow ADR-0074 (Proposed); an indeterminate result must not be represented as success or refusal.

Active-boundary completion follows ADR-0057 Section 4.3.3 and ADR-0069 Sections 16–17, 21. Failure does not suppress
another independently reachable judgment; a judgment whose prerequisite is not satisfied cannot enter. No synthetic
State result is created for non-entry. Each actual judgment retains its exact application, Basis and result attribution
without establishing independent State Judgment Occurrence material (Section 10.3).

#### 8.6.6. Completion and Composition Boundary

`Satisfied` completes the State Judgment's own obligation, not Actual Establishment. A separately admitted condition
requirement may consume this result without any Movement. For Movement, the necessary State and Transition results
and any other independently required results participate in the Complete Movement Outcome under ADR-0090 Section 8.6
and the applicable Composition law. State owns no additional joint judgment.

When the applicable Operation Contract causes Kontrakt to form an internal Change Proposal, the State Judgment must
remain attributable to its exact requirement, Basis and proposed Movement. A Change Proposal identifies the changes
to be judged and their applicable establishment boundary; it introduces no new Contract or user-facing Material.
Composition alone determines indivisible establishment from the required owning results (ADR-0069 Sections 16–17).
State neither selects the joint boundary nor reinterprets the other judgments.

Judgment–use correspondence under Section 9.5 must survive through the required use and Actual Establishment boundary.
An earlier `Satisfied` result cannot authorize a later use for which its Basis is no longer valid. Such loss of
validity does not rewrite the earlier judgment into `Refused`. Any renewed observation, judgment or application must
follow the owning laws; physical retries alone establish no new authority or result.

An unsuccessful joint proposal cannot confer partial establishment, but independent results retain their own meaning
(Section 9.6). These laws permit shared computations, static discharge, fusion, reordering and specialization where
the exact meaning, entry, result attribution, required correspondence and indivisibility are preserved (ADR-0069
Section 16). They prescribe no physical judgment object, pass, query or coordination mechanism.

## 9. Current Establishment Condition

### 9.1. Subject and Condition Meaning

The subject of a Current Establishment Condition is one exact Machine Application under its applicable Definition
and World (ADR-0091 Sections 8 and 17). Lawful reuse of a Machine Definition creates no shared actual condition
between distinct Applications. An Interaction, Fact, Operation parameter or host object does not by itself determine
Application identity. Application formation and continuity belong to Machine.

At an applicable boundary, that Application has exactly one of two mutually exclusive establishment conditions:

```text
Unestablished

Established(State)
```

`Unestablished` is the positive Intrinsic Origin of an exact Application in which no first State has established.
It is neither a declared State nor a possible Movement target (ADR-0091 Section 5.4). `Established(State)` means that
one exact State Definition of the applicable Machine has lawfully established as the current condition. Neither
Definition presence nor a host Enum value establishes that condition by itself.

A lawful observation supplies one complete condition. Distinct observations at different lawful boundaries may report
different conditions; exclusivity does not require simultaneous readers to have identical historical observations.
Unavailability, uncertainty and realization lifecycle do not introduce further condition alternatives. Compound
conditions remain subject to Section 4.7.

### 9.2. Condition Determinants and Semantic Equality

The complete meaning of the Current Establishment Condition is determined by:

- The exact Machine Application, including its applicable Machine Definition, Owning Authority, Version Binding
  and World correspondence under their owning laws.
- The condition alternative. For `Established(State)`, this includes the exact `StateDefinitionRef` of the
  established condition within that Machine.

The applicable Definition and World are determined by the Application's lawful relations; this is not a new ambient
Applicable Context. Authority and Version may be observed through the applicable Definition and its exact Version
Binding rather than independently copied. Both condition alternatives require the Application's qualification;
`Unestablished` has no State Definition from which to obtain it. Where the condition includes a State Definition,
its membership, Authority and Version must correspond to the Application's applicable Machine. The Version Contract
retains its independent responsibility (Section 4.2; ADR-0053).

Semantic Equality requires equality of all these meaning-determining relations and the condition. Equality of State
names, State Definition Meaning alone or Machine Definition alone is insufficient. Two Applications in the same
State have distinct attributed conditions; different Machine Versions remain distinct even if the nominal condition
is unchanged. An observation preserves the exact Application and applicable meaning as well as the condition.

Condition equality does not identify the same establishment event or establish Current Validity for another use.
Earlier truthful observations retain their historical meaning even when the condition changes (Section 9.9).
Exact establishment correspondence is distinct from condition equality and judgment attribution (Section 10.3).
No timestamp, revision or physical handle is introduced as a condition determinant. Equality and consumption
validity follow ADR-0075.

### 9.3. Actual Establishment and Replacement

State Definition Establishment (Section 8) and actual condition establishment are distinct. The first State of an
Application establishes through successful Movement from its Intrinsic Origin. A subsequent successful Movement
replaces its current established condition with the declared target. The State belongs to the applicable Machine;
no actual movement changes a State Definition, the Machine Version or Application identity merely by changing
its condition (ADR-0090 Sections 8.4–8.6).

```text
Unestablished
    -> Established(Target)

Established(Source)
    -> Established(Target)
```

Both relations require the applicable Complete Movement Outcome and Actual Establishment under the owning laws.
The State Judgment of Section 8.6 and Transition Judgment remain independent. Permission identifies the target as
eligible for establishment; it is not establishment. Observation and a Movement request grant no such authority
by themselves. Other required owning results participate where the applicable Composition law requires them.

Actual Establishment occurs only within the required establishment boundary. It neither rewrites the applicable
Definition nor invalidates earlier truthful historical observations of the Application. Version change, migration
and restoration are not ordinary Replacement and follow their own laws (Section 9.7).

### 9.4. No Movement and Preservation

An admitted use can require a condition without Movement (Section 5.2). No Movement introduces no Movement Judgment,
new State establishment or self-transition. A separately admitted State Judgment or observation may still apply.
This is not a decision on the admissibility of declared self-directed Movement under ADR-0090.

The absence of Movement in one Interaction does not prove that other Interactions have left the same Application's
condition unchanged. Any independent requirement to preserve a condition through a specified boundary belongs to
its owning law. Kontrakt must preserve that requirement and judgment–use correspondence without introducing a
separate preservation Contract (ADR-0090 Section 9.3).

### 9.5. Judgment–Use Correspondence

A legal current observation supplies the condition with the guarantee required by its consumer. It does not by
itself authorize a dependent judgment or change. The exact Application, applicable Definition and World, condition
and necessary Basis must remain in lawful correspondence with their use through the required boundary (ADR-0069 Section
16; ADR-0090 Section 8.5; ADR-0075).

For example, two competing Movements may lawfully observe `Active` in the same Application before either establishes.
If one establishes a different current condition, the other's earlier condition judgment or Permission alone cannot
justify its target's establishment. The owning laws determine whether the necessary correspondence can still be
established. Equality of a State value alone does not prove that a prior observation is valid, that the same
Application persists or that its other required Basis remains applicable. A realization conflict does not by itself
establish State refusal (Section 8.6.5).

Contractual interference and any required ordering or arbitration follow ADR-0091 Section 10 and the applicable
Composition law. Declaration order, worker scheduling and the winner of a physical race supply no implicit
contractual priority. State imposes neither a universal retry law nor a specific synchronization mechanism.

### 9.6. Indivisible Establishment and Prior Results

Where the applicable Composition requires joint establishment, it consumes the independently attributed results
of the relevant State, Transition and other Contract judgments. An internal Change Proposal preserves the exact
changes subject to those judgments (ADR-0069 Sections 16–17). Movement does not inherently require a Fact change,
and Fact establishment does not inherently require Movement (ADR-0091 Section 9.1).

The required boundary is indivisible: an incomplete or unsuccessful proposal does not establish its proposed target
condition or any other partial result of that joint establishment. Consumers requiring the joint meaning must be
able to observe it coherently; individually atomic changes or separately valid observations are insufficient if they
expose a combination that has not jointly established (ADR-0091 Section 9.2; ADR-0075). Physical intermediate work
has no current-condition authority. An indeterminate outcome must not be reported as an established target or as a
known failure.

Failure of one proposal does not restore its source by default, since another lawful Movement may independently
have replaced the condition. Independently established meanings and results are preserved when a later obligation
fails. For example, a later Publication refusal does not reverse an earlier independently established State merely
because Publication occurs later in the Pipeline (ADR-0091 Section 9.3). The applicable Composition law determines
the actual joint boundary, not the order of pipeline stages. No general rollback, transaction or persistence law is
introduced here.

### 9.7. Continuity and Restoration

Continuity preserves the exact Application, its applicable meaning and authoritative condition under ADR-0091
Sections 8.1–8.2. A new Interaction, Operation completion or a change of realization, backing or compiler generation
does not by itself establish a new condition or reset the Application to its origin. Neither Machine Version change
nor World change implicitly establishes a replacement condition or grants migration authority.

External reports, retained history and restored material establish no current authority merely through matching
State names, business identifiers or factual values. Where the owning continuity and restoration laws establish
the preservation of the exact Application, applicable meaning and authoritative condition, restoration can make that
prior meaning available without a new Movement. Otherwise the material cannot justify current condition authority.
Loss, retirement or reclamation of a previous observation is not proof of a new origin. These laws require no
particular retention duration or durable recovery mechanism (ADR-0063; ADR-0091 Section 8.2).

Actual condition management remains with Kontrakt under Section 5.4. Host mutation, including mutation of an external
store or carrier, cannot by itself establish a condition. Application creation, continuity, restoration, retry and
migration remain subject to Machine and the other applicable owning laws.

### 9.8. Availability and Trust

The consuming law must preserve the following distinctions where relevant:

| Case                             | Meaning                                                         |
|----------------------------------|-----------------------------------------------------------------|
| `Unestablished`                  | Positive origin condition of an exact application.              |
| `Established(State)`             | A lawfully established condition of that application.           |
| No applicable relation           | The selected role introduces no condition requirement.          |
| Unavailable observation          | The required condition cannot lawfully be obtained.             |
| Invalid or untrusted observation | The material cannot justify the required authority or validity. |

Unavailable and untrusted observations prevent lawful consumption. Neither means origin, a default State,
source-mismatch refusal or a negative State test. They create no third condition. Treatment follows the owning
Failure and Result laws (Section 8.6.5). Section 10 defines the corresponding observation, test and consumption laws.

### 9.9. Historical Condition and Establishment Relations

An actual establishment has historical meaning under the exact Application, Definition, Version Binding and World
that applied at its establishment boundary. An observation of a condition at another boundary preserves the exact
condition of that Application at that boundary. These relations must distinguish the original establishment from
later observations of it. Replacement, a change of applicable meaning or the loss of current consumption validity
does not rewrite earlier established meaning or truthful observations (ADR-0063 Sections 7.6–7.7 and 9).

Historical attribution requires an exact establishment, judgment or observation relation, as appropriate to the
meaning observed. The current condition cannot substitute for an earlier condition. A timestamp or a matching
State name, condition or Version does not by itself identify the historical boundary. Section 10.3 governs the
necessity of independent Occurrence material and the preservation of exact establishment correspondence.

A successful Movement identifies the source and the condition actually established by that Movement. Two observations
of an Application at different boundaries establish only the conditions observed; their comparison does not identify
one intervening Movement, its source and target, the number of movements or the absence of intervening change.
Equal conditions need not belong to the same establishment. Such conclusions require sufficient established relations
or currently valid Derived Knowledge, including any necessary coverage and continuity.

**Fault-time and intermediate observations.** Where a judgment, Failure or Diagnostic Evidence requires the condition
at a particular boundary, the condition must be observed or recovered through a lawful relation to that boundary.
A later observation cannot be attributed to the earlier failure merely because its condition agrees with an earlier
value. State does not require every Failure to retain a condition observation; the requesting authority determines
its evidence requirements. If the necessary historical relation is unavailable, the missing meaning must not be
inferred or fabricated.

An intermediate condition has historical meaning only if it actually established. A proposed target, partial Change
Proposal or private realization condition is not an established intermediate State. Indivisible Establishment and
prior-result preservation follow Section 9.6. Historical meaning does not require every intermediate condition to
remain observable or to be disclosed.

### 9.10. Historical Observation and Derived Knowledge

State duration is not a State Definition determinant or an independent State-owned material. A consumer may derive
continuous duration from the exact entry and exit boundaries of one Application's condition and lawful comparable
time information. A duration up to an observation boundary likewise requires evidence that the condition has remained
established throughout the measured interval. Repeated equal condition observations alone do not establish this
continuity. Multiple visits to the same State must not be treated as one uninterrupted establishment without
sufficient evidence.

State difference concerns the equality or inequality of the exact conditions observed. A direct source–target
relation requires the corresponding successful Movement. State names and declaration ordinals establish no distance,
progress or ordering. Graph distance, reachability, stability and other derived relations remain Derived Knowledge
under Section 4.6. A temporal requirement, including a minimum duration or a required Movement by a given boundary,
retains the law and authority of the Contract that imposes it.

Historical observations follow Section 10.6. Retention and physical realization are distinct from historical
establishment (Section 10.3).

## 10. Established Material and Legal Consumption

The Established Semantic Protocol follows ADR-0063 Section 11 and ADR-0075. State defines the meaning, completeness
and equality of its observations. A consumer selects the observations it requires; it does not create a new State
meaning or acquire State authority by observing it. The common observation law does not require a common physical
API for Definition-side and actual condition observations.

### 10.1. Established State Definition and Protocol

The State-owned typed Established Definition reference is `StateDefinitionRef` (Section 8.3). The Candidate reference
belongs to the Resolved HIR Protocol (Section 7) and is not an Established reference. State consumes Machine and
Application references under the Machine's owning law. It introduces no independent coordinate, Binding, Current
Condition or Judgment Result reference domain. Occurrence references are governed by Section 10.3.

**Established State Definition Projection.** Exposes the exact `StateDefinitionRef`, its complete local Definition
Meaning (Nominal Condition Meaning and Nominal Machine Scope), Owning Authority Binding, Version Binding and the
direct established relations required by Section 8.3. Declaration correspondence is preserved as part of that meaning
and identity. The projection is complete for one State Definition without recursively embedding the Machine, its
vocabulary, its Movement relation or any actual condition. It establishes neither a current State nor a new State
Definition.

**Direct Established Relation Projection.** Exposes the already-established Authority and Version relations and the
exact established declaration correspondence where observable under their owning laws. It introduces no new reference
domain or inverse ownership relation. Machine membership, Transition endpoints, selection and admitted use relations
retain the authority of their owning Contracts. A reverse index may re-express an existing established relation set
under ADR-0063 Section 11.4; it must not invent new State-owned relations or imply complete coverage without evidence.

The complete Definition projection suffices for the declared nominal condition and scope. No independent Definition-
level Established State Condition, State identity, scope, Version or provenance projection is required. The owning
provenance law remains applicable. The actual condition and the narrow State test are distinct observations (Section
10.2); historical observation follows Section 10.6. A separate Established Occurrence Projection is applicable only
if an independent Occurrence meaning is adopted under Section 10.3.

### 10.2. Current Establishment Condition Observation

**Current Establishment Condition Projection.** Exposes one complete authoritative condition of the exact Machine
Application at the required observation boundary. The observation preserves its applicable Definition, Authority,
Version Binding and World correspondence under Section 9.2. A successful observation has one of the following
condition meanings:

```text
Unestablished
Established(State)
```

`Established(State)` identifies the exact `StateDefinitionRef` within the applicable Machine. `Unestablished` is the
positive intrinsic origin, not an ordinary State Entry or the absence of an observation. Applicable relations may
supply their exact meaning without copying it into the observation. The projection is an authority-specific Established
Projection under ADR-0063 Section 11.3; it needs no separate `CurrentConditionRef`. Its completeness covers the one
condition, not the Machine's complete vocabulary, history or other Applications. It neither establishes permission
for Movement nor guarantees that the condition remains current for a later use.

**Exact State Test.** A narrow read-only observation of whether an exact declared State is currently established in
the exact Application. The requested State must belong to the applicable Machine, and the use and condition observation
must be lawful. The test returns the following meaning when successful:

| Current condition                   | Test result for the requested State |
|-------------------------------------|-------------------------------------|
| `Established(requested State)`      | `true`                              |
| `Established(other admitted State)` | `false`                             |
| `Unestablished`                     | `false`                             |

This test is not Machine membership observation or a State Judgment. A successful negative test is not `Refused`;
it does not establish Contract Failure. A wrong-Machine reference or unavailable condition cannot supply a successful
Boolean result. A complete condition observation may supply the test, or a narrower physical observation may do so
when it preserves the same guarantee. The test creates no new Established material or independent reference.

The successful condition alternatives must remain distinguishable from access failure in the SDK. An origin value
must not be introduced as a user State Entry, and a single absence sentinel must not erase the distinction between
origin and unsuccessful observation. The precise SDK type, encoding and failure-handling interface belong to their
owning design. State observation and test remain read-only under Section 5.4.

### 10.3. Actual State Material and Occurrence Boundary

Current Establishment Condition and the results of Actual State Judgment (Section 8.6) have authoritative actual
meaning. They are not Definition Membership in the Canonical Contract World. Their placement preserves exact
Application, applicable Definition, Version Binding, World and result attribution under ADR-0063 Sections 4.4 and 10.5.
Physical backing may be shared with other material without transferring authority or changing these relations.

**Exact actual attribution.** A distinct semantic application must remain distinguishable from another application
where the owning law preserves the distinction (ADR-0063 Sections 4.4.1, 4.5 and 6.5). State must distinguish:

- The State Definition and the Machine Application to which the condition belongs.
- The actual establishment that produced the condition, including first establishment or replacement.
- Each actual State Judgment application and the result that belongs to it.

One establishment may be the subject of several independent judgments, including judgments without Movement. Equal
conditions do not collapse distinct establishments; equal judgment results do not collapse distinct applications.
A physical retry, repeated observation or repeated delivery does not by itself establish a new occurrence. A
restoration that preserves continuity under Section 9.7 preserves the original establishment rather than inventing
a new one. Physical Pipeline, Worker or arrival identity is not an additional State meaning determinant.

A consumer must obtain the exact attribution its law requires. Where a Composition requires distinct results, repeated
consumption of one result cannot satisfy that distinction. Where provenance or distinctness is not required, State
introduces no producer counting, joining or waiting semantics. Cross-Pipeline consumption uses the lawful Contract
surfaces under ADR-0055 and the Machine and Composition laws; sharing a Machine Definition does not itself permit
sharing an Application or its authority. Exact attribution does not establish current validity, joint observation or
idempotent application of an effect.

**State Judgment Occurrence.** No independent Established State Judgment Occurrence Material or reference is required
for the judgment and use relations established in Section 8.6. The exact application, Required Basis, applicability
and result remain attributable through their owning relations. The result must remain legally observable for consumers
that require it. No independent State Judgment Occurrence Projection is introduced. A later design that gives the
judgment an independent occurrence-owned result meaning must establish its necessity under ADR-0063 rather than infer
it from a repeated result value or a new physical consumer.

**State establishment correspondence.** The exact actual establishment must be distinguishable wherever the owning
relation or later consumption requires that distinction. An observation of the same Application and State is not by
itself evidence of the same establishment. Where applicable, exact established Movement and target-establishment
relations may identify the State establishment without an independent State Occurrence domain. They must identify the
actual successful result rather than a request, Permission, attempted Movement or unsuccessful joint outcome. They
must preserve exact attribution, immutable historical meaning and continuity through lawful restoration, and make the
required observation available through its lawful consumption boundary.

The independent State Establishment Occurrence decision remains OPEN, dependent on the Movement and Machine material
and reference laws (ADR-0090 Section 8.7 and ADR-0091 Sections 8–10 and 15). An existing authoritative material and
exact
established relation suffice when they expose the required establishment meaning without loss. If a later Contract
requires an occurrence-specific State result that those relations cannot supply, the State-owned independent
Occurrence Material must be defined under ADR-0063 Sections 4.4.1 and 6.5. Its subject, complete meaning, determining
Basis, result, identity, reference, attribution, equality and projection must be settled together with those owning
laws. This Draft neither adopts an independent `StateOccurrenceRef` nor declares that exact establishment identity is
unnecessary. It does not assume that Self-directed Movement, cyclic Movement or governed migration has already been
settled by the Companion Drafts.

**Retention.** Establishment and availability are independent (ADR-0063 Section 9.4). Current and historical meanings,
including exact result attribution, must remain legally observable for as long as the applicable consumption law
requires them. Loss of retained material does not prove that a State never established or that an Application is
`Unestablished`. State imposes no universal history, retention period, subscription or persistence service. Exact
attribution and lawful observation may be realized through shared relations, local representation, qualified reuse
or other equivalent means; no record per occurrence, global counter or materialization of every observation is required.

### 10.4. Projection Meaning, Completeness and Equality

Each projection is complete for its declared observation, not for every relation reachable from its subject. Omitted
meaning is not semantic absence. The following comparisons specialize the common projection laws without redefining
the underlying Definition and condition equality of Sections 8.4 and 9.2.

| Observation                       | Semantic Equality                                                                                                        |
|-----------------------------------|--------------------------------------------------------------------------------------------------------------------------|
| Established State Definition      | Exact Definition reference, complete local meaning, Authority and Version bindings, and required direct relations agree. |
| Current Establishment Condition   | The exact Application, applicable meaning and condition agree under Section 9.2.                                         |
| Exact State Test                  | The exact Application and applicable meaning, requested State and observed Boolean meaning agree.                        |
| Direct Established Relation       | The exact source, relation and target agree under the owning relation law.                                               |
| Historical State Observation      | The exact historical attribution and requested observed meaning agree.                                                   |
| Established Occurrence Projection | Applicable only under Section 10.3; equality follows the adopted Occurrence law.                                         |

The State test can have equal projected meaning for different complete conditions. For example, `Closed` and `Cancelled`
can both give a negative test for `Active` in the same qualified Application. This equality does not make their complete
conditions equal, establish the same historical attribution or prove that an earlier result is currently usable.

Every observation must correspond to its requested subject and reference kind. A State name, host identity, ordinal,
physical address, fingerprint, cache key or local handle is insufficient by itself. A local representation is lawful
only when its correspondence to the exact semantic reference is established. Neither an unresolved Candidate nor an
incompatible Version, Application or World may substitute for the requested authoritative meaning.

### 10.5. Observation Sufficiency and Coverage

An exact Current Establishment Condition observation covers the one authoritative condition of the requested
Application. A State test covers only the requested State's current establishment and its lawful applicability to
that Application. A positive test excludes other current State conditions at that boundary under Section 9.1; it does
not enumerate the Machine vocabulary. A negative test excludes the requested current condition but need not expose
which other condition is established. It does not establish absence of the State declaration or of an applicable use.

Absence of a declared State requires sufficient Machine membership coverage. Absence of an applicable State use
requires sufficient coverage of the owning selection relation. Historical non-establishment requires sufficient
historical coverage, and unreachability requires qualified Derived Knowledge of the relevant Movement relation.
Neither a failed lookup nor incomplete observation proves any of these claims. The producer must establish the
negative-space closure required by the exact observation; State does not acquire Machine's membership or closure
authority (ADR-0075 and ADR-0077).

Partial and selective observation is lawful when complete for the declared projection. It may not be represented as
a complete collection or complete history. A Complete Definition observation requires all of that Definition's own
meaning, not the complete Machine. The relevant Machine and Transition relations are consumed under their owning
protocols when a consumer requires their coverage.

### 10.6. Historical State Observation

A historical observation exposes the requested condition, establishment or judgment meaning through its exact
established relations (Sections 9.9–9.10 and 10.3). It preserves the Application, applicable Definition and World,
including Version qualification, and the historical boundary and attribution required by that observation. It may
use a lawful Movement, Judgment or other established relation; no independent Historical State Reference or universal
history service is introduced.

The projection is complete for the requested historical meaning only. A current condition lookup cannot supply a
specific earlier establishment without the necessary historical relation. If a required historical observation is
not available, its absence must not be presented as evidence that the historical establishment did not occur.
If an independent State Establishment Occurrence is adopted, its projection must expose the complete occurrence-owned
meaning under ADR-0063 Section 11.3. The conditional catalog entry confers no authority before that law is established.

### 10.7. Legal Use Validity and Coherence

Legal observation and legal dependent use follow ADR-0075. The observation must preserve the exact subject and meaning
at its observation boundary. A subsequent consumer must establish Current Validity for the meaning it requires at
its use boundary. Where required, this includes exact establishment correspondence, judgment attribution, coverage,
Applicable Definition, Version Binding and World under the owning relations. It is not a new ambient State Context.
Historical accuracy remains distinct from eligibility for current use.

The obligation to preserve a condition or a particular establishment extends to the boundary required by the owning
use law. Recording an observation requires accuracy at its observed boundary; an actual dependent Movement requires
Judgment–Use Correspondence (Section 9.5). A requirement of uninterrupted continuity needs the corresponding
establishment or continuity evidence. Neither a successful State test nor the mere retention of an earlier result
guarantees the correctness of subsequent use. No general obligation to freeze State throughout every Operation is
introduced.

**Coherent Observation.** Where a consumer requires several related meanings, their observations must form a coherent
logical view under ADR-0075 Section 15. Individually authoritative conditions or occurrence identities cannot justify
a combination that no required joint establishment ever exposed. Kontrakt-controlled mediation must supply the
necessary coherence; the consumer is not responsible for reconciling incompatible observations. The requirement is
limited to the relations and coverage needed by the consuming law, not a global snapshot of every Machine or a
matching numeric generation. The joint establishment boundary follows Section 9.6 and the owning Composition law.

**Validity and change.** Replacement or re-establishment can invalidate a prior observation's dependent use even if
its projected value agrees. A change of Application, Definition, Version, World, required membership, coverage or
other determining relation requires qualification of the affected consumption. A newly introduced member or Movement
may invalidate a previously sufficient closure observation even if its old members have not changed. Changes outside
the exact meaning and dependencies required by a consumer need not invalidate that consumer's result. Physical
backing relocation or compiler-generation change alone does not decide semantic validity, and lifetime remains a
separate realization obligation.

Projection equality and Current Validity are independent. Narrow observations, shared backing, qualified reuse,
static discharge and fused observations may be used when their complete meaning, exact attribution, sufficient
coverage and required use validity are preserved. A rejected reuse attempt may be replaced by the clean lawful
formation path; an optimization or matching cache key cannot establish missing authority. No State-specific cache,
consistency-level selection or synchronization protocol is introduced.

### 10.8. Observation Outcome, Availability and Failure

The successful meanings in Section 10.2 and lawful absence of an applicable relation in its owning law are distinct
from the availability of their representation. The distinctions in Section 9.8 also apply to historical and Definition
observations. Non-retention, non-materialization, unsupported realization, unavailable backing, stale or corrupt
material and untrusted provenance do not establish a new State condition or a negative State test. A past observation
may still be historically accurate even when it cannot qualify for current use.

An observation that cannot supply its required authority, completeness or validity must not be delivered as successful.
It must not be converted to `Unestablished`, `false` or a State-owned `Refused` result. Where the compiler cannot
fulfill a required legal Protocol observation, the owning unsuccessful-result law applies (ADR-0074, Proposed;
ADR-0063 Section 11.6). A judgment unable to obtain its Complete Basis does not enter (Section 8.6). Observation
failure does not revoke a State or rewrite a previously established result. A cache miss or non-materialization is
not itself such a failure when the required observation can still be supplied lawfully.

### 10.9. Consumption Authority and Trust

A consumer selects existing legal observations appropriate to its work. Machine Establishment and Transition consume
exact Definition meaning and admitted relations. State Judgment consumes its Required Basis under Section 8.6;
Composition consumes exact owning results and required establishment relations. Operation Realization consumes the
read-only observations of Section 5.4. Verifier, PBT, Execution Formation and other compiler products use the applicable
protocol observations without establishing consumer-specific State Definitions. Diagnostic, Publication and Output
consume only the meaning that their owning laws require and admit.

State observations do not grant unrestricted access to other Applications. Access in Operation Realization remains
within the lawful Machine-use relation. A positive State test cannot grant Movement Permission, select an undeclared
Transition, authorize direct mutation or transfer a judgment or Application's authority. Requesting a Transition
remains distinct from observing State. Observation also grants no authority to disclose the observed material or
its historical relations; disclosure follows the owning Diagnostic, Publication and Output laws.

Host, retained, restored or external representations require lawful qualification before supplying authoritative
meaning. An Enum value, database field, serialized record, revision, storage key or successfully decoded representation
cannot by itself establish the exact Application, condition or its validity. The qualification must preserve the
reference kind, Machine and Application correspondence, applicable Version and World, and any required establishment
and judgment attribution. Integrity, authenticity or provenance trust, representation compatibility and semantic
currentness remain distinct under ADR-0075 Section 19. One physical check may serve several obligations only if it
preserves their separate meanings. Restoration follows Section 9.7; an invalid or untrusted observation follows
Section 10.8.

Derived Knowledge, including classification, reachability, conflict analysis and predicate stability, belongs to
its analysis producer (Section 4.6). It is not an Established State projection merely because it uses State meaning.
Its consumer must establish sufficient determining relations, coverage and Current Validity. It may support lawful
specialization or discharge without assuming State authority or establishing an actual condition. Direct relation
observation and re-indexing do not imply transitive closure or generic navigation (ADR-0063 Sections 11.4–11.5).

The logical protocol does not prescribe objects, query nodes, cache entries, physical read counts, storage locations
or execution order. Fused reads, local State codes and selective materialization are permitted only when they preserve
the same legal observations and consumption guarantees. Physical representation, verification and optimization remain
separate responsibilities under ADR-0075.

## 11. Open Decisions

The remaining State-owned semantic decision is the necessity of independent State Establishment Occurrence material
and its corresponding reference and projection laws (Section 10.3). Exact actual establishment correspondence and
independent judgment attribution are required regardless of that decision. Independent State Judgment Occurrence
material is not required by the agreed judgment and use laws. The independent State Establishment Occurrence decision
is blocked on the Movement and Machine material, identity and exact target-establishment relations in ADR-0090 and
ADR-0091. If adopted, its complete Occurrence specification and Projection must be settled before State closure.
The precise SDK representation of intrinsic origin and observation failure remains with the SDK design (Section 10.2).

Composite, hierarchical and parallel State structures remain deferred under Section 4.7. Whole World coordination
must first establish whether existing Contracts suffice. Selection of admitted use positions, the exact validity
boundary for each use, Application formation and continuity, Movement request semantics, composition, contractual
ordering and arbitration, remaining Version questions and outward disclosure belong to their respective authorities
and ADR-0091 Section 20. The State Version ownership and qualification laws follow Sections 4.2, 7 and 8.

State meaning, classification, Definition determinants, carrier restrictions, State use, Resolved State HIR,
Definition Establishment, Actual State Judgment, Current Establishment Condition and change, historical meaning,
actual material placement and the Established Semantic Protocol have been agreed in this Draft, subject to the
conditional Occurrence decision in Section 10.3. Applicability must be established before introducing another semantic
unit. Agreement on the current laws is not a completed 1D closure or a decision about the remaining owning laws.

Companion Drafts and What Contract Is Section 12.10 still require alignment with the State necessity decision.
ADR-0091 also requires the Version alignment identified in Section 4.2. ADR-0088, ADR-0090 and ADR-0091 must
be aligned with the Operation Realization access boundary in Section 5.4 when their relevant laws are revised.
ADR-0091 Sections 13–16 also require alignment with the State-owned HIR and Definition Establishment laws in
Sections 7 and 8, including the Candidate Projection catalog. ADR-0090 Sections 8–9 and ADR-0091 Sections 4, 8–10,
15–16 require alignment with Sections 8.6 and 9, particularly State-owned source-mismatch refusal, the separate
State Judgment result, the required current condition and the distinction between judgment and joint outcome.

ADR-0090 Section 8.7 and ADR-0091 Sections 8–10 and 15 must establish the exact actual material and reference relations
needed by Section 10.3 before the independent State Establishment Occurrence decision can be closed. ADR-0091 Sections
15–18 require alignment with the State Protocol catalog, including the complete Definition projection in place of a
separate Definition-level Established State Condition projection, the actual condition observation, exact State test,
historical observation and conditional Occurrence projection. Machine membership and Application authority remain
Machine-owned. The remaining Transition and Machine-owned decisions, including Movement Required Basis, topology and
arbitration, are not settled by this Draft. This Draft neither supersedes Accepted ADR-0050 nor changes the other
documents.

## 12. Consequences

A State declaration can be reused through several lawful references without acquiring a second identity or
requiring repeated state-management code. State meaning remains independent of Fact, Operation results and
realization progress. Operation Realization can use the selected Machine as described in Section 5.4 without
reimplementing its management. Actual State Judgment and condition establishment preserve independent authority and
judgment–use correspondence without prescribing coordination machinery. Exact historical establishment and judgment
attribution are preserved without conflating them with current condition equality. The Established Semantic Protocol
exposes these meanings under their own observation and validity laws without requiring redundant reference domains
or physical records. The remaining State Establishment Occurrence decision and its dependent owning relations must
be settled before 1D closure.