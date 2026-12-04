# ADR-0059: Output Presentation Contract, Explicit Outward Result Shape, and Machine Exit Boundary

## Status

Accepted

## Date

2026-08-21

## Related

- `../../../../the-most-important-thing/what-contract-is.md`
- `../../../../todo/verification/kontrakt-verifier-implementation-plan.md`
- ADR-0058: Publication Contract, Explicit Outward Exposure Authority, and Core Exit Boundary
- ADR-0057: Failure Contract, Explicit Machine Failure, Attribution, and Realization Boundary
- ADR-0056: Governance Contract, Policy-World Control, and Selection Boundary
- ADR-0055: Whole Machine, Pipeline Composition, and Contract Concurrency
- ADR-0054: Policy Contract, Explicit Operating Modes, Self-Contained Contract Worlds, and Interface Binding Boundary
- ADR-0053: Version Contract, Sovereign Contract Revision History, and Realization Boundary
- ADR-0050: State, State Transition, Explicit State Machine Manifest, and the State-Machine Axis
- ADR-0049: Flow Contract Processing — Fact, Invariant, Publication, and Output Presentation
- ADR-0048: Flow Contract Processing — Boundary Refinement and Core Entry
- ADR-0047: One-Dimensional Contract Presentations, Pipeline-Slot Selection, and Backend Realization Boundary
- ADR-0046: IDL-First Interface Contract Frontend, Generated Host Interface, and Operation Realization Boundary
- ADR-0045: Contract Pipeline Package Architecture, Explicit State-Machine Axis, and Compiler Realization Mirror

---

## 1. Context

A Contract Machine needs an explicit outward boundary. An established Operation Result belongs to the Core. ADR-0058
owns the formation of outward-authorized information from that result, but the formed information remains internal
material until it satisfies the Output Presentation obligation.

Output establishes the declared result of the applicable outward path as external material. Like Input (ADR-0064), it
defines a presentation boundary without assuming the authority of the surrounding
Contracts.

---

## 2. Problem

Neither an established Operation Result nor successful Publication determines by itself that the declared outward
presentation has been established. Without an independent Output Contract, the final external result would depend on
implementation behavior or require Publication to assume presentation authority.

The machine needs a closed outward presentation that preserves the complete information formed for it. Its meaning
must be independent of the internal Result structure and must distinguish external material from internal authority.

---

## 3. Decision Drivers

Output must own a distinct presentation obligation without repeating Publication's formation judgment. Its declaration
must fully determine the permitted presentation, including all observable value distinctions.

The boundary must prevent internal authority from passing to the outside with the result. Satisfaction of the
obligation must remain independent of the representation used to realize it and of later external activity.

---

## 4. Contract Decision

### 4.1. Output Presentation Is the Final Outward Contract Boundary

Output is the Contract that declares the complete outward presentation through which lawfully supplied
outward-authorized information must appear at an Interaction's exit boundary. It owns the obligation to establish
that presentation as the outward result.

```text
Established Operation Result
    -> Publication
    -> Published Target Information
    -> Output Presentation
    -> Established Outward Result
```

The Established Outward Result is external material from the point at which the Output obligation is satisfied.
This is the final outward presentation boundary of the applicable Interaction, not a declaration that the entire
machine terminates. Overall Interaction completion remains governed by its applicable composition law.

### 4.2. Core Result Is Not Outward Result

An established Operation Result retains its Core authority under ADR-0088 Section 7. The information formed by
Publication has outward authority but remains internal material. Only the result established through Output under
Section 4.1 is external material.

Passing this boundary changes the status of the material, not its value meaning. The external result does not
inherit internal authority (Section 4.18).

### 4.3. Output Selection Is Explicit

The Operation's Output position identifies one Output Definition under the IDL slot law of ADR-0046 and ADR-0047.
It may select an independent declaration or designate a Kontrakt-owned Whole-value Presentation (Section 5.2).
Explicit absence follows Section 4.10.

The selection is independent of the Operation Result structure. A selected Output requires lawful Publication
formation for that Definition under ADR-0058 and ADR-0088 Section 7.4, even when the source and target meanings agree.
The presence of a Result alone does not require outward presentation. Neither Result absence nor Output absence
introduces a synthetic completion value. Composition owns the legality of the complete outward path.

Failure outward presentation is outside the presently established supply law (Section 4.12).

### 4.4. Input and Output Are Boundary Contracts

Input and Output govern opposite directions of the machine boundary. Input judges external material under ADR-0064;
Output establishes external material under Section 4.1. Their common presentation discipline does not make their
surrounding authority relations symmetric or require reverse transformations.

### 4.5. Output Consumes the Complete Published Target Information

Output consumes the Published Target Information Projection defined by ADR-0058 Section 5.11.2. The information
must come from the Publication lawfully supplied for the applicable Interaction and correspond to the selected Output
Definition. An equal value from another application or another Output Definition cannot substitute for that supply.

The entire formed surface is required. Output neither selects a subset nor supplements it from another source. The
source-to-target relation and its outward authorization remain with ADR-0058 Sections 4.1–4.8. In particular, Output
has no access to sealed Core material or independent access to Diagnostic Evidence for outward formation. Output
cannot revise an established Operation or Publication outcome or change Core state. Other Contract authority remains
with its owning Contract.

The Output obligation concerns the external presentation of the formed information, as defined in Section 4.19.
It owns neither selection among competing Publication results nor their combination. The applicable Composition
supplies the required relation.

### 4.6. The Outward Structural Space Is Closed

An Output Definition determines the complete permitted structural space of its presentation. It declares one of two
forms:

**Whole-value Presentation**

Defines one complete resolved value meaning as the outward surface. No synthetic coordinate is introduced to name
that value.

**Named-coordinate Presentation**

Defines a finite, nonempty set of direct nominal coordinates. Each has a complete resolved value meaning. Even a
single named coordinate remains distinct from a Whole-value Presentation.

Both forms admit structured values under Sections 4.15–4.17. Flatness applies to the direct presentation surface,
not to the internal structure of its values. A constituent belongs to its containing presentation; it does not
introduce another Output Contract or an independent direct coordinate.

The permitted structural space includes all declared presence and choice alternatives (Section 4.8). Actual values
may vary within that space, but they cannot extend or select a different presentation at runtime. Undeclared
coordinates and alternatives are not part of a conforming outward result.

### 4.7. Direct Coordinate Meaning and Target Designation

Each direct coordinate has a unique nominal identity within its Output Definition. A coordinate with the same name and
value meaning in another Definition is not the same coordinate. Duplicate nominal declarations are unlawful, even
when their value meanings agree. Declaration order does not participate in direct coordinate meaning.

Publication may designate the whole Output value or an eligible direct coordinate. A Named-coordinate Presentation
may be designated as a whole only when its complete whole-value meaning is explicitly defined and eligible for that
formation. The presence of a coordinate surface alone does not imply a whole-value mapping. Formation completeness
and the exclusion of mixed whole-value and coordinate formation belong to ADR-0058 Section 4.6.1.

Internal constituents are not independently addressable Publication targets in V1. A target denotes its complete
declared value, not an arbitrary path into that value.

For example, a Publication relation may designate the following targets:

```text
Output
    id: Long
    amount: Long

Publication relation
    accountId -> id
    amountMinor -> amount
```

The Output coordinates belong to Output independently of the source coordinates. Publication owns the correspondence;
Output does not rename or transform the information already formed for those targets.

### 4.8. Presence, Absence, and Finite Choice

The presentation may declare presence, absence or finite choice as explicit presentation distinctions. Whole-Output
absence (Section 4.10) is independent of absence within a selected presentation. A present empty or null-like value
remains a
present value when its resolved meaning admits it.

Presence and null-like meaning follow the distinction in ADR-0081 Section 3.6. A source representation is eligible
only if it preserves every declared case unambiguously. In particular, one host null observation cannot stand for both
an absent coordinate and a present null-like value.

Publication's complete formation requirement applies even to an absence-capable target (ADR-0058 Section 4.6.1).
Output cannot interpret missing formation as declared absence or supply a default. Unavailability of established
material is not declared absence (ADR-0063 Section 11.6).

A finite choice is a closed value meaning within a Whole-value Presentation or a direct coordinate. Its selected
alternative and the complete payload required by that alternative must be distinguishable. A payloadless alternative
is a value, not whole-Output absence. Unselected alternatives supply no outward information. Choice does not change
the direct target surface or select another Output Definition at runtime.

### 4.9. Exit Shapes Are Bound, Not Discovered

Output consumes the presentation selected for the applicable outward path under Section 4.3. It has no authority to
choose the exit or replace that selection according to actual values. Sharing a presentation does not merge the
identities of the applications that use it.

### 4.10. Output Absence Uses the Existing IDL Law

Whole-Output absence follows the IDL slot law (Section 4.3). Output introduces no separate absence taxonomy. An
empty carrier or present empty value cannot represent that absence by implication. A selected presentation is required
when its outward path applies; failure to satisfy
that obligation is not absence.

### 4.11. Output Does Not Own Delivery or Later Use

Establishment of the outward result does not guarantee its delivery or subsequent use. Those activities belong to the
outside system unless governed by their own explicit Contract boundary. Their outcomes do not revise the established
Output result.

### 4.12. Failure Does Not Become the Successful Output

A Failure that prevents successful completion cannot be presented as the selected successful Output. Partial successful
material cannot establish an outward result. Output does not combine or reclassify Failures to obtain an outward
shape. The successful Result supply law follows ADR-0088 Section 7 and
ADR-0058 Section 5.10.

This ADR does not establish a Failure-to-Output formation relation. Such a relation requires its own lawful outward
supply under the applicable Failure and Publication authorities. Failure and Crash attribution remain governed by
ADR-0057.

### 4.13. Re-entry Creates No Shortcut

An outward result supplied to this or another machine is external material for the receiving Interaction. The
receiving machine must establish its own inbound authority under ADR-0064 and the applicable inbound Contracts.
Prior Output establishment supplies no shortcut to that authority.

### 4.14. Output Presentation Is Deterministic

The same applied Output meaning and determining material must yield the same judgment under Section 4.19.1.
For the same lawful supply, every conforming realization must establish the same outward presentation meaning.
Implementation choices cannot determine its distinctions. An established Output result remains unchanged by later
judgments or Contract revisions.

### 4.15. Resolved Value Meaning and Output Use Law

Output consumes completed interpretation under ADR-0079 and the applicable value laws. It determines whether that
meaning can serve as an outward presentation; it does not maintain a separate inventory of value forms. Additional
interpretation support does not by itself change an established Output Definition. Platform support remains governed
by ADR-0073.

Each declared value must have a complete resolved meaning before Visible HIR. Every distinction required for exact
and deterministic observation must be preserved. Where a meaning depends on versioned or external semantic data, the
applicable law and basis must be fixed under its owning law; ambient state cannot complete the meaning later.

The value domain and its limits remain with the owning value law. Output neither introduces an independent size or
range restriction nor relaxes an existing one. Budget and Capacity remain separate obligations under ADR-0051 and
ADR-0052. Unsupported meaning cannot be approximated by a supported presentation.

### 4.16. Constituent Closure and Immutability

Every value in a V1 Output presentation has a finite, closed and acyclic resolved schema. The actual outward value
must be complete and finite. This is a restriction on the presented value, not on the cardinality of its possible
domain. A finite descriptive value may describe an infinite domain or cyclic relation without containing recursive
value meaning.

Semantic recursive types and mutually recursive presentations are outside V1 Output. Neither lazy constituent
material nor a pending computation can complete the presentation after establishment. Nested constituents remain
part of their containing value under Section 4.6.

The complete external result must be immutable when established. Its meaning cannot depend on mutable backing
state or an alias through which that meaning can change. Physical sharing is permissible only when this obligation
and the authority isolation of Section 4.18 are preserved.

### 4.17. Presentation Sameness and Observable Relations

Each exact Output presentation meaning defines **Presentation Sameness** over its legal complete values. Two values
are the same when they preserve the same outward presentation meaning. The relation is intrinsic to that meaning
and composes the resolved constituent distinctions under their declared relations. It must be deterministic,
reflexive, symmetric and transitive. Illegal or incomplete material is outside its domain rather than merely unequal.

Presentation Sameness is not Host equality or Definition or Occurrence identity. It also does not replace Fact
sameness or Canonicalization equivalence. Output provides no independently selectable equality or normalization law.

#### 4.17.1. Discrimination and Uniqueness

Where a value distinguishes members or keys, discrimination must coincide with Presentation Sameness of the
corresponding constituent meaning. Uniqueness follows that relation wherever the owning value form requires it.
Multiplicity and correspondence remain observable as defined by the resolved value law (ADR-0081 Sections 3.7–3.8).
Output does not select representatives or repair duplicate information. A representation that has already erased a
required distinction cannot realize the declared presentation.

#### 4.17.2. Order Observation

Output preserves the order intrinsic to the resolved value meaning. Where that law admits an additional order
observation, the presentation must declare which of the following applies:

- **No Observable Order:** Order is not part of the presented value meaning.
- **Encounter Order:** The value preserves its observable linear encounter sequence.
- **Ordered By an Exact Total Ordering Law:** A completely resolved deterministic total ordering determines the
  observable order over its closed domain.

For `Ordered By`, the law's zero-equivalence must coincide with Presentation Sameness of the values being ordered.
The law must be stable for the presented value and cannot depend on ambient state or executable callback authority.
The choice of an order law does not authorize Output to sort or otherwise form the value.

Observable order participates in Presentation Sameness. Physical representation order or an order used solely for
compiler processing does not become outward meaning.

### 4.18. External Denotation and Authority Isolation

The Established Outward Result carries the declared external value, not the internal authority from which its
information was formed. It must not provide access to Core material, Established References or internal lifecycle
control through that result. Information about a Fact does not establish a Fact outside the machine (ADR-0068
Section 18).

A closed immutable value may denote an external target without establishing any property of that target or authority
to access it. An opaque value is eligible only when its resolved meaning fixes all required observable distinctions.
Opacity cannot hide behavior or live resource authority.

The exclusion of behavior and capability follows ADR-0073 Sections 5.3–5.5 and applies to the complete outward value.
A capability remains excluded even if represented as an immutable scalar. A reference-valued description does not
itself grant dereference authority. No external value may depend on a live internal object for its complete meaning.

### 4.19. Actual Output Judgment

#### 4.19.1. Judgment Criterion

Output judges whether the lawfully supplied information satisfies its declared presentation as external material.
The judgment has three conditions:

- **Presentation Conformance:** The outward presentation satisfies the selected Output meaning under Sections 4.6–4.8
  and 4.15–4.17.
- **Information Correspondence:** The entire presented information preserves the meaning supplied under Section 4.5.
  Presentation Sameness under Section 4.17 governs the comparison of legal values.
- **External Boundary Conformance:** The result satisfies the immutability and authority isolation laws of Sections
  4.16 and 4.18.

For example, a presentation with a valid `amount` coordinate does not satisfy Output if the presented amount differs
from the amount formed by Publication. Shape conformance alone cannot establish information correspondence.

The judgment consumes the established Publication result rather than repeating its formation judgment or outward
authorization. Output introduces no user-defined predicate or additional formation law. A separately performed
check is not required when satisfaction of the obligation is already established lawfully. Judgment ownership remains
with Output.

#### 4.19.2. Whole Judgment and Outcome

One judgment covers the complete presentation for the applicable Output application. Direct coordinates and their
constituents do not establish independent Output judgments. Output establishes one whole outcome:

- **`Presented`:** The complete presentation satisfies Section 4.19.1. The Established Outward Result is external
  material under Section 4.1.
- **`Refused`:** An entered Output judgment establishes a violation of its presentation obligation. No Established
  Outward Result is formed.

Partial conformance grants no external-material authority. Every independently ascertainable violation retains its
attribution; a violation cannot justify inventing a result for a judgment whose determining information is no longer
trustworthy. The complete judgment law of ADR-0067 Section 15 applies within Output's own scope.

#### 4.19.3. Judgment Entry and Exceptional Boundary

Lawful entry requires the complete Basis and applicable relation of Section 5.10.1. Non-entry under ADR-0063 Section
4.7.2
is not `Refused`. In particular, a refused Publication or information formed for another Output cannot establish an
Output refusal merely by failing to supply the required meaning.

`Refused` requires an actual, established violation of Section 4.19.1. A compiler or realization failure alone does
not establish that result. An incomplete or indeterminate judgment and an unavailable observation follow their
owning laws in ADR-0063, ADR-0057 and ADR-0074. The latter remains Proposed. Later delivery failure is governed by
Section 4.11 and does not revise the Output outcome. Section 4.5 preserves prior Contract outcomes.

### 4.20. Definition Meaning and Completeness

An Output Definition is determined by two elements:

**Direct Presentation Surface**

Defines the presentation form and, for a Named-coordinate Presentation, its complete nominal direct coordinate
surface under Sections 4.6–4.7.

**Resolved Presentation Value Meaning**

Defines the complete meaning of the whole value or each direct coordinate. It includes the constituent relations
and semantic bases that determine the presentation under Sections 4.8 and 4.15–4.18. Exact separately owned Law
or Definition references participate where they determine that meaning; interpretation evidence alone is not a
meaning determinant.

The selected Operation and Publication do not determine this Definition. Their selection and actual supply belong
to the applicable relations. The Occurrence Basis Requirement Law belongs to this meaning as defined in Section 5.10.1.

#### 4.20.1. Context Independence

An Output Authority at one Version must have the same complete Definition Meaning in every selecting context.
Multiple Operations may select that Definition without incorporating their Result or Publication Mapping into it.
Neither the order of selection nor a default context can resolve conflicting meanings. The exact selection relation
belongs to the IDL Binding (Section 5.8.3).

#### 4.20.2. Semantic Equality

Definition Meaning Equality requires equality of both determinants under their owning laws. A matching host shape
or equal actual values cannot substitute for that comparison. Presentation Sameness remains the value relation of
Section 4.17.

Source provenance and realization do not determine equality. Nominal coordinate order follows Section 4.7.
Definition Meaning Equality does not merge distinct Authorities or Versions. Equality of a narrower observation
has only the scope defined by its Protocol; ADR-0075 governs current validity and lawful reuse.

### 4.21. Definition Identity and Version

The Authority and Version identify one complete Output Definition under ADR-0053 and ADR-0063 Section 6. No additional
Authority-Local Definition Coordinate is required. Direct coordinates and their constituents have no separate
Contract Version.

An independent user-owned Output follows the explicit Version declaration law of ADR-0053. For direct Value Type
authoring (Section 5.2), Kontrakt owns the standard Whole-value Output Authority for the exact resolved value domain
and manages its Version. The user need not declare a Version for that selection. The applicable contract environment
must determine the exact Version; the host type spelling or a compiler release number cannot determine it by itself.

Selecting the same standard Definition from another Operation creates another selection, not another Output Authority.
Identical type spellings do not establish that the resolved domains or applicable Versions agree. Independent user-owned
Definitions retain their identity even when their presentation meanings agree with a standard Definition.

A change to Definition Meaning under the same Authority requires a different Version. The owner of the Authority bears
that responsibility. A change of representation or implementation that preserves the complete meaning requires no new
Version. Selection of a different value domain is distinct from revision of an existing Authority.

---

## 5. V1 User Authoring API and Canonical Output Material

### 5.1. Frontend Discipline

Output authoring declares a single outward presentation independently of the Publication relation. The existing IDL
slot supports direct Value Type authoring and selection of an eligible host declaration (Section 5.2). No separate
Output DSL or split declaration is needed.

Source eligibility follows ADR-0047 and ADR-0073. A host declaration provides structural evidence under Section 4.6;
constructor execution does not form Output information. The V1 authoring profile excludes inheritance as a means of
composing Output declarations and does not admit unresolved declaration type parameters. Closed resolved generic
value meanings remain eligible under Section 4.15. Source interpretation follows ADR-0079.

### 5.2. Output Authoring Forms

#### 5.2.1. Whole-value Presentation

A direct Value Type in the IDL Output slot designates the corresponding Kontrakt-owned Whole-value Presentation
under Section 4.21. For example:

```text
flow:
    output Long
```

The same form permits an eligible closed structured value:

```text
flow:
    output List<String>
```

Neither declaration requires a user-defined carrier or a separate Output declaration. The direct type must resolve
to a complete eligible value meaning under Section 4.15.

#### 5.2.2. Named-coordinate Presentation

A supported host declaration can express the named surface directly. For example, a Kotlin final class with
primary-constructor `val` properties:

```kotlin
class PlaceOrderOutput(
    val orderId: String,
    val amountMinor: Long,
    val currency: String,
)
```

A Kotlin data class or Java 17+ record may express the same kind of presentation:

```java
public record PlaceOrderOutput(
        String orderId,
        long amountMinor,
        String currency
) {
}
```

These examples show the payload surface; the required user-owned Version declaration is governed by ADR-0053 (Section
4.21) and is omitted here. It does not introduce an outward coordinate.

The IDL selects the declared Output:

```text
flow:
    output PlaceOrderOutput
```

The declaration nominates an independent Output Authority; its resolved direct coordinates supply the presentation
meaning. Section 4.6 distinguishes this form from direct Whole-value authoring, even if it has only one coordinate.

#### 5.2.3. Zero-Adapter Direct Carrier

A selected host declaration may provide both source evidence and the external carrier when it realizes the complete
immutable presentation and passes the applicable ADR-0073 gate. The direct-support path includes the forms in
Section 5.2.2. A direct Whole-value declaration likewise requires no additional carrier declaration.

Carrier eligibility does not make a host object's identity part of the Output Definition. Section 6.2 governs
representation freedom. A source declaration that cannot preserve all distinctions of the presentation is not an
eligible direct carrier.

### 5.3. V1 Flatness Law

Source authoring must preserve the direct presentation surface defined in Section 4.6 and the constituent closure
law of Section 4.16. A structured value is not a nested Output declaration.

### 5.4. Output Absence Uses the IDL Slot

The authoring surface must express whole-Output absence through Section 4.10 rather than a carrier declaration.

### 5.5. Explicit Absence Source Law

A source form may express the presence and choice distinctions of Section 4.8 only through a complete and unambiguous
mapping to their resolved meaning. Host-language defaults and implicit omission do not declare absence.
The applicable host representation must satisfy ADR-0073.

### 5.6. Output Has No User Mapping Layer

Output authoring declares presentation meaning, not source-to-target formation. The latter is authored under ADR-0058.
There is no second mapper between the complete Published Target Information and the selected Output.

### 5.7. Failure Output Authoring Boundary

A separate Failure-specific authoring or binding law is not established here (Section 4.12).

### 5.8. Resolved Output HIR

Output specializes the Resolved HIR Candidate Protocol of ADR-0071 Section 8.9. Both authoring forms of Section 5.2
resolve to the same Candidate vocabulary. The Definition and its IDL selection remain distinct subjects.

#### 5.8.1. Candidate References

Output defines three typed reference domains:

```text
OutputDefinitionCandidateRef
OutputIDLBindingCandidateRef
ResolvedOutputCoordinateRef
```

`OutputDefinitionCandidateRef` designates one current Definition Candidate at its exact Output Authority and resolved
Version candidate coordinate (Section 4.21). It is not an Established Definition Reference.

`OutputIDLBindingCandidateRef` designates one Operation-local Output selection. Different selections of the same
Definition retain distinct Binding Candidate References. The typed domain preserves the Output role without an
additional role coordinate.

`ResolvedOutputCoordinateRef` designates an unambiguous direct nominal coordinate within its exact
`OutputDefinitionCandidateRef`. Neither a source location nor a constituent of the coordinate's value identifies
a direct coordinate. A conflicting nominal declaration has no unique coordinate reference; the complete conflicting
surface remains observable under Section 5.8.2.

A Target Designation distinguishes the whole value of an exact `OutputDefinitionCandidateRef` from an exact
`ResolvedOutputCoordinateRef` within that Definition. Whole-value designation follows Section 4.7. It needs no
separate Reference Domain or synthetic coordinate. Designation alone does not establish lawful formation.

#### 5.8.2. Complete Definition Candidate Meaning

The Candidate exposes both determinants of Section 4.20 in resolved form. Meaning owned by another producer remains
available through its exact reference and legal observation. Required qualification evidence follows ADR-0071 and
does not become an additional determinant.

**Direct Presentation Surface**

Preserves the declared presentation form and its whole-value designation meaning where provided. A Named-coordinate
surface retains every nominal declaration, including its multiplicity before judgment. For example:

```text
amount: Long
amount: Int
```

Both resolved declarations remain part of the Candidate; neither takes precedence. Section 5.8.1 governs their
referenceability. An otherwise resolved empty named surface remains available for the Definition Judgment.

**Resolved Presentation Value Meaning**

Preserves the complete interpreted value meaning of the whole value or each direct coordinate. The governing
presentation laws and meaning-determining semantic references of Section 4.20 must be resolved before Seal.

The common source interpretation law of ADR-0079 applies to both authoring forms. Interpretation must determine
whether the IDL designates a direct Value Type or selects an independent Output declaration. Publication's Target
Designation is resolved against the declared Output meaning, not by discovering new coordinates in a host object.
Neither the Publication Mapping nor actual supplied information is a component of this Candidate.

#### 5.8.3. Output IDL Binding Candidate

A Binding Candidate identifies the exact selecting `OperationDefinitionCandidateRef` and selected
`OutputDefinitionCandidateRef`. It requires no additional qualifier. The Publication relation and its Target
correspondence remain under ADR-0058.

Every selection must preserve the consistency law of Section 4.20.1. The complete current set of relevant contexts
must agree; previously observed contexts cannot establish completeness for a changed set. Conflicting meanings at
one Authority and Version cannot form a unique Definition Candidate. Common coverage and contextual consistency
follow ADR-0071 and ADR-0077.

The Binding Candidate remains independent of Definition Meaning. Explicit absence under Section 4.10 creates no
Binding Candidate.

#### 5.8.4. Resolved Output HIR Candidate Protocol

The reference domains of Section 5.8.1 support the following observations under ADR-0071 Section 8.9:

```text
Output Definition Candidate Projection
    exact OutputDefinitionCandidateRef
    complete Output Definition Candidate meaning

Output IDL Binding Candidate Projection
    exact OutputIDLBindingCandidateRef
    exact selecting OperationDefinitionCandidateRef
    exact selected OutputDefinitionCandidateRef

Fine-Grained Semantic Projections
    Output Candidate Target Surface Projection
    Output Selected Target Meaning Projection
    Output Selection Projection
```

The **Output Definition Candidate Projection** exposes the Authority, resolved Version candidate coordinate and
complete meaning of Section 5.8.2, with required evidence. Definition Meaning Equality follows Section 4.20.2.
Equality of the observation also preserves the exact subject and exposed reference correspondence.

The **Output IDL Binding Candidate Projection** exposes the complete relation of Section 5.8.3. Equality concerns
that selection, not the selected Definition's value meaning or its compatibility with Publication.

**Output Candidate Target Surface Projection**

Exposes the complete declared target surface of one exact `OutputDefinitionCandidateRef`. The observation identifies
the presentation form and whether the declaration provides a whole-value designation. For a named surface it exposes
every direct nominal declaration, including multiplicity and each unambiguously referenceable
`ResolvedOutputCoordinateRef`. Empty and conflicting surfaces remain observable.

Publication uses this observation to prepare Target Coverage under ADR-0058 Section 4.6.1 without observing every
value meaning. Equality covers the presentation form and nominal composition, including multiplicity, whole-value
designation availability in the declared surface and exposed reference correspondence. Declaration order is not
significant. A change confined to value meaning need not change the surface content. This observation does not judge
target eligibility or Formation completeness.

**Output Selected Target Meaning Projection**

Exposes the complete resolved meaning of one exact Target Designation within the Definition:

```text
exact OutputDefinitionCandidateRef
+ exact resolved target designation within that Definition
    -> complete resolved target meaning
```

The selected target may be the whole value or a direct coordinate (Section 5.8.1). The complete whole-value meaning
includes its required constituent relations. Observation of one direct coordinate does not require unrelated coordinate
meanings. Equality preserves the exact subject, designation and complete selected meaning. An unresolved designation
or unavailable observation cannot supply a target meaning or establish its absence.

The two target projections support different information requirements of Publication. The former supplies the
complete target extent; the latter supplies the meaning required to prepare a particular Formation Relation. Neither
assumes Publication's judgment authority.

**Output Selection Projection**

Observes the exact Operation at the Output role under the common single-selection law of ADR-0071 Section 8.2:

```text
Output Selection Projection
    exact OperationDefinitionCandidateRef
    Selected
        exact OutputIDLBindingCandidateRef
```

```text
Output Selection Projection
    exact OperationDefinitionCandidateRef
    Explicit Absence
```

Equality covers the selecting subject and complete selection state. Explicit Absence creates no Binding Candidate.
An unresolved or competing selection, or an unavailable observation, does not establish absence. The observation
alone does not establish the legality of omitting Output.

**Example**

For `PlaceOrderOutput` in Section 5.2.2, assume complete interpretation and qualification. `O` identifies its exact
Definition Candidate and `V` denotes its resolved Version candidate coordinate. The example expands only the target
`amountMinor` in the selected-target observation.

```text
Output Definition Candidate Projection
    OutputDefinitionCandidateRef O
    Authority PlaceOrderOutput
    resolved Version candidate coordinate V
    Named-coordinate Presentation
        orderId -> complete resolved text meaning
        amountMinor -> complete signed 64-bit integer meaning
        currency -> complete resolved text meaning

Output Candidate Target Surface Projection
    Definition O
    Named-coordinate Presentation
        orderId -> ResolvedOutputCoordinateRef I
        amountMinor -> ResolvedOutputCoordinateRef M
        currency -> ResolvedOutputCoordinateRef C

Output Selected Target Meaning Projection
    Definition O
    target M
    complete signed 64-bit integer meaning

Output IDL Binding Candidate Projection
    OutputIDLBindingCandidateRef B
    selecting OperationDefinitionCandidateRef OP
    selected OutputDefinitionCandidateRef O

Output Selection Projection
    Operation OP
    Selected B
```

The surface example abbreviates any whole-value designation supplied by the declaration. The complete observation
preserves that distinction. For `output Long`, the corresponding surface and selected-target observations are:

```text
Output Candidate Target Surface Projection
    Definition W
    Whole-value Presentation

Output Selected Target Meaning Projection
    Definition W
    whole-value designation
    complete signed 64-bit integer meaning
```

`W` denotes the exact Candidate of the applicable Kontrakt-owned Authority and Version. These are logical observations;
the reference labels do not prescribe a physical representation. The complete Definition observation follows the same
Protocol for both forms.

**Legal Observation**

Completeness and equality concern each declared observation. An omission from a narrower projection is not semantic
absence. Cross-generation correspondence, current reference validity and reuse follow ADR-0071 and ADR-0075.
Projections create no independent HIR subject or additional Contract authority.

#### 5.8.5. HIR Seal and Establishment Handoff

Seal follows ADR-0071 Section 4.8. Output requires the complete determinants of Section 5.8.2, contextual consistency
under Section 5.8.3 and the required exact semantic references. Source interpretation and qualification must be
complete. Each Binding must identify a referenceable Definition, with the required observations available in a
coherent HIR scope.

A complete but unlawful presentation, such as a duplicate coordinate or an empty named surface, remains subject
to the Definition Judgment. Unresolved value meaning or an ambiguous required Target Designation cannot supply
complete meaning for its dependent Candidate. Conflicting Definition meanings under the same Authority and Version
cannot be sealed as one Definition. A competing selection cannot be observed as a completed single selection.

Common Candidate isolation under ADR-0071 Section 6 allows independent sealed Candidates to remain visible despite
unrelated interpretation failure. Individual visibility does not complete the enclosing selection scope. Seal
certifies resolution, not satisfaction of Output law.

Handoff follows ADR-0071 Sections 7 and 8.9.3. Definition Establishment requires the legal Candidate observations
and the authoritative Version prerequisite under ADR-0053 and ADR-0063. All meaning and evidence needed for the
judgment must be available; missing interpretation cannot be reconstructed at Establishment. Once its lawful entry
conditions are met, the Definition Judgment may be performed early without repeating an already established check.
An interpretation failure does not establish a Refusal for a judgment that never entered.

Established consumers use Section 5.11 rather than treating HIR observations as authoritative results.
Output Definition Establishment and Binding follow Section 5.9.

### 5.9. Output Definition Establishment and Binding

#### 5.9.1. Definition Judgment

An Output role must first be assigned under ADR-0071 Section 4.12. An eligible host declaration alone does not
establish an Output Contract. Once its Candidate is complete, the Definition may be established independently of
the Operation that selects it.

Under ADR-0063, the judgment consumes the complete Definition Candidate of Section 5.8.2 from Visible HIR and
requires its authoritative Version Binding. It judges the declared surface under Sections 4.6–4.8 and the
resolved value meaning under Sections 4.15–4.18. Interpretation and qualification remain with their respective
owners; the judgment does not perform them again.

```text
complete resolved Candidate
+ legal Output Definition meaning
    -> Established Output Definition

complete resolved Candidate
+ meaning that violates the Output Definition law
    -> Output Definition Refusal
```

Establishment concerns the whole Definition. A direct coordinate gains no independent Definition authority.
A Definition Refusal concerns the declared obligation, not the actual `Refused` outcome of Section 4.19.2.
A missing prerequisite cannot establish a refusal of a judgment that did not enter. It must not suppress a
violation already decidable on a lawful independent path. Non-entry follows ADR-0063 Section 4.7.2.

#### 5.9.2. Definition-Time Required Basis

Output requires no Definition-time Required Basis. The completed meaning of Section 4.20 supplies the subject
of the judgment. A meaning-determining semantic reference is not by itself a Basis Requirement; authoritative
Version Binding remains a distinct prerequisite.

Consequently, no Definition-time Basis Resolution, Basis Binding, Complete Basis, Applicability, arbitration
or independent Composition Judgment is required by Output. Neither an Established Operation Definition nor a
Binding to one is a prerequisite to the independent Definition Judgment. Actual presentation is not a Definition-time
obligation.

Publication requires the exact Established Output Definition under ADR-0058 Section 5.9.2. Output must not require
that Established Publication Definition in return. The reverse direction of actual information supply is governed
by Section 5.10.1, not by a cyclic Definition dependency.

#### 5.9.3. Established Output Definition Material

Output establishes a Definition under ADR-0063 Sections 4 and 6.

**Identity**

`EstablishedOutputDefinitionRef` identifies the exact Owning Output Authority Binding and Version Binding under
Section 4.21. The Established Reference is distinct from the Candidate Reference of Section 5.8.1.

**Meaning**

Preserves both determinants of Section 4.20, including the exact relations to separately owned meaning that
determines the presentation. The established meaning must be observable without reconstructing it from the Source
or originating HIR. Section 5.10.1 defines its reusable application requirement.

`EstablishedOutputCoordinateRef` identifies a direct nominal coordinate of one exact `EstablishedOutputDefinitionRef`.
The established surface has unique direct coordinates under Section 4.7. The whole value is designated through the
Definition Reference and its established whole-value designation, not a separate Whole-value Reference.

For the declaration in Section 5.2.2, the established meaning may be observed as follows. `O` identifies the
established Definition; `V` abbreviates its authoritative Version Binding.

```text
Established Output Definition
    EstablishedOutputDefinitionRef O
    Authority PlaceOrderOutput
    Version V
    Direct Presentation Surface
        Named-coordinate Presentation
            orderId
            amountMinor
            currency
    Resolved Presentation Value Meaning
        orderId -> complete resolved text meaning
        amountMinor -> complete signed 64-bit integer meaning
        currency -> complete resolved text meaning
```

Each coordinate retains its exact ownership correspondence. The example abbreviates any eligible whole-value
designation; the complete meaning preserves it. Direct Value Type authoring uses the same Definition Material,
with the applicable Kontrakt-owned Authority and Version and a Whole-value Presentation.

The Definition owns its direct coordinate relations and any direct relation required by its established presentation
meaning. Selecting Operations and Publication Target relations belong to their respective owners, not to the
Output Definition. Section 5.11.3 governs their observation boundary.

#### 5.9.4. IDL Binding Establishment

The applicable IDL Binding law consumes the Output Binding Candidate of Section 5.8.3 and the exact Established
Operation and Output Definitions to which it corresponds. The selected Output must be the Definition designated
by that Candidate, including its Authority and Version. Structural compatibility cannot substitute another Definition.

Successful Binding establishes the Operation-local Output selection. Output introduces no independent Binding
Material, Established Binding Reference or Binding Authority. Explicit absence creates no such relation.

Publication owns its Source and Target correspondence under ADR-0058 Section 5.9.4; Output Binding does not
judge it or require an Established Publication Definition. The applicable Composition must still establish the
legality of the outward path. A missing Definition prevents the dependent Binding from entering. Binding or
Composition failure does not revise an independently established Output Definition.

#### 5.9.5. Canonical Contract World Placement

The complete Established Output Definition belongs to the Canonical Contract World under ADR-0063. Direct
coordinates are part of their owning Definition. The presence of Output and Publication in one World does not
establish a selection or Composition between them.

The World does not require an actual Output Occurrence to exist. Occurrence meaning under Section 5.10 belongs
to its exact application, not to the Definition World. Its backing and retention remain independent of that
semantic placement.

### 5.10. Output Occurrence Establishment

#### 5.10.1. Occurrence Basis, Applicability, and Composition Boundary

The following Occurrence Basis Requirement Law belongs to Output Definition Meaning under ADR-0063 Section 8.
It follows from the supply obligation of Section 4.5 rather than constituting a third declared determinant of
Section 4.20.

```text
requirement coordinate
    publishedTargetInformation

required meaning
    one Established Publication Occurrence whose whole outcome is Published
    and whose complete target information is lawfully supplied
    for the exact Output application

cardinality
    exactly one

permitted absence
    no
```

The required observation is the Published Target Information Projection of ADR-0058 Section 5.11.2. Its Output
Definition correspondence must agree with the exact applied Established Output Definition. The applicable
Composition supplies the exact Occurrence; equal information from a different Occurrence does not satisfy that
relation. The complete observation is required, not merely the `Published` outcome.

Output requires no independent Basis for the Operation Result or the earlier Core judgments. It consumes the
formed target information, not the Publication Occurrence's internal Basis. The actual outward presentation
is the subject of Output's own judgment, not a separately established prerequisite.

The qualified selection under Section 5.9.4 and applicable Composition are prerequisites to entry. The lawful
Binding of the supplying Publication Occurrence is Applicable without additional Output-owned context.
Complete Basis requires exactly one such Applicable Basis under ADR-0063 Sections 7–8. Singularity concerns
the full applicable supply relation, not merely a previously observed eligible Occurrence. Output introduces
no arbitration, independent supply selection or combination of Publication results.

An incomplete or ambiguous supply prevents entry under Section 4.19.3. Where Output is explicitly absent and
the applicable Composition permits absence, no Output requirement is instantiated. Absence is not permitted for
an instantiated requirement.

#### 5.10.2. Exact Output Occurrence

`EstablishedOutputOccurrenceRef` identifies one semantic application of the exact Established Output Definition.
The qualified Operation-local selection and actual outward Composition relation supplying the exact Publication
Occurrence distinguish that application. No further identity coordinate is required where those relations already
identify it exactly.

Section 4.19.2 fixes the application unit. One exact application establishes at most one whole Output Occurrence
result. Re-evaluation, computation reuse or a physical retry within that application does not create another
Occurrence. A distinct lawful application has its own identity, even when the supplied information and presented
value agree with an earlier application. Repeated observation or subsequent external delivery does not itself
constitute another Output application.

An Occurrence begins at lawful entry, not during preparation or non-entry. The application must be distinguishable
for attribution before completion. Its applied Definition and actual supply relation remain fixed, including their
applicable World and Version, under ADR-0063 Sections 7.6–7.7. Later World selection cannot replace either within
that application.

The Established Reference becomes observable only after the whole judgment has been reliably established. No
independent active Occurrence Material or Application Reference is required. Direct coordinates do not acquire
Occurrence References, and neither result alternative requires its own Reference Domain.

#### 5.10.3. Established Output Occurrence Material

Output establishes its own Occurrence Material under ADR-0063 Sections 4.4.1 and 7.6.

**Identity**

The exact `EstablishedOutputOccurrenceRef` identifies the application defined in Section 5.10.2.

**Meaning**

Preserves the exact applied `EstablishedOutputDefinitionRef` and the semantic application attribution of Section
5.10.2. The complete determining semantic basis includes the actual `publishedTargetInformation` Binding to its
supplying Established Publication Occurrence. A relation already determined by the attribution need not be expressed
again. The meaning includes the whole established outcome under Section 4.19.2.

For `Presented`, the outcome contains the complete Established Outward Result. Its value preserves the exact target
correspondence of the applied Definition. Equal values at different coordinates remain distinguishable by their
coordinate meaning. The result alone is external material under Section 4.1; the Occurrence and its internal
attribution remain subject to internal observation authority. No independent Outward Result Material Family or
Reference is required.

For example, an application of `PlaceOrderOutput` may establish the following meaning. The values and reference
labels abbreviate their exact established meanings.

```text
Established Output Occurrence
    exact EstablishedOutputOccurrenceRef
    exact applied EstablishedOutputDefinitionRef
    exact semantic application attribution
    complete determining semantic basis
        publishedTargetInformation -> exact Applicable Basis Binding to the supplying EstablishedPublicationOccurrenceRef
    whole outcome Presented
    complete Established Outward Result
        orderId -> "ORD-100"
        amountMinor -> 5000
        currency -> "KRW"
```

Only the declared outward value crosses the boundary. The result does not acquire the internal References or
Basis attribution shown in this observation. Section 4.18 governs authority isolation.

For `Refused`, the outcome contains the complete established refusal attribution. Each refusal identifies the
violated obligation under Section 4.19.1, its exact subject and the actual established violation meaning. The
subject may be the whole presentation or a direct coordinate. Where a violation concerns a constituent relation,
its exact scope is retained without introducing an independent constituent Judgment or Reference. An undeclared
coordinate cannot be assigned an Established Output Coordinate Reference. Attribution does not require repeating
meaning already fixed by the applied Definition.

For example, a presentation of `amountMinor` that fails to preserve the supplied amount may establish:

```text
Established Output Occurrence
    exact EstablishedOutputOccurrenceRef
    exact applied EstablishedOutputDefinitionRef
    exact semantic application attribution
    complete determining semantic basis
        publishedTargetInformation -> exact Applicable Basis Binding to the supplying EstablishedPublicationOccurrenceRef
    whole outcome Refused
    complete refusal attribution
        target amountMinor
            violated obligation Information Correspondence
            established violation of the supplied value meaning
```

A refused application establishes no Outward Result. It need not retain the successfully presented parts or the
entire unlawful presentation. Any separate evidence and its retention follow their owning laws; refusal attribution
grants no authority to disclose the material that caused the violation. Failure attribution and cardinality follow
ADR-0057. Several violations of one whole Output obligation do not establish several Output judgments.

Only a reliably established whole outcome supplies complete Occurrence Material. An incomplete or indeterminate
judgment must not be represented as an Established Occurrence merely because a violation has already been
ascertained. Its independently established attribution remains subject to Section 4.19.2 and the applicable
exceptional-result law. Neither the occurrence nor its result imposes an independent retention obligation.

### 5.11. Established Output Semantic Protocol

Output specializes the common Protocol of ADR-0063 Section 11. Its Established Reference Domains are defined in
Sections 5.9.3 and 5.10.2. They support the following observations:

```text
Established Output Definition Projection
Established Output Occurrence Projection
Direct Established Relation Projection

Fine-Grained Established Output Projections
    Established Output Target Surface Projection
    Established Output Selected Target Meaning Projection
    Output Occurrence Outcome Projection
    Established Outward Result Projection
    Output Refusal Attribution Projection
```

The Direct Established Relation Projection belongs to ADR-0063. No separate Output-specific relation protocol or
Authority-specific Material Family is required. The observation scopes below determine the exposed meaning, not
independent storage requirements. Identity or correspondence already determined by an exact Reference need not be
expressed twice.

#### 5.11.1. Definition Observations

**Established Output Definition Projection**

Exposes one exact `EstablishedOutputDefinitionRef` and the complete established meaning of Section 5.9.3. The
observation preserves its Authority and Version and includes the applicable requirement law of Section 5.10.1.
Separately owned meaning remains observable through its exact relations; the projection need not expand every
referenced Definition. Equality preserves the exact Definition and its complete exposed meaning, including direct
established relations that determine it.

**Established Output Target Surface Projection**

Exposes the complete established target extent of one exact `EstablishedOutputDefinitionRef`:

```text
Established Output Target Surface Projection
    exact EstablishedOutputDefinitionRef
    complete established target surface
```

The surface distinguishes the presentation forms and eligible whole-value designation under Section 4.7. In a
Named-coordinate Presentation each declared coordinate retains its exact nominal identity and Reference.
Establishment guarantees the legal surface; no separate component for unlawful multiplicity is needed. The
observation allows Publication to judge complete Target Coverage without observing each value meaning.

Equality preserves the exact Definition and entire exposed target extent, independent of declaration order.
A change confined to a coordinate's value meaning need not change the surface content. It does not imply equality
of References across Definitions.

**Established Output Selected Target Meaning Projection**

Exposes the complete meaning of an exact established target designation:

```text
exact EstablishedOutputDefinitionRef
+ exact established target designation within that Definition
    -> complete established target meaning
```

The designation selects the whole value or an exact `EstablishedOutputCoordinateRef` under Section 5.9.3. A
whole-value observation includes the constituent relations required for its complete meaning. A direct-coordinate
observation need not include unrelated coordinates or their meanings. The complete Target Surface determines whether
a designation exists; unavailability of an observation cannot establish its absence.

Equality preserves the exact Definition and designation together with the complete selected meaning. The two target
observations provide the different information requirements of Publication under ADR-0058. They do not judge its
Formation Relation.

For the Definition of Section 5.9.3, the target observations may have the following meaning. `I`, `M` and `C`
identify its exact established coordinates.

```text
Established Output Target Surface Projection
    Definition O
    Named-coordinate Presentation
        orderId -> I
        amountMinor -> M
        currency -> C

Established Output Selected Target Meaning Projection
    Definition O
    target M
    complete signed 64-bit integer meaning
```

The surface example abbreviates any eligible whole-value designation. A direct Whole-value Definition uses the
same observations with a whole-value designation and its complete resolved meaning. No separate selected-coordinate
or whole-value projection is required.

#### 5.11.2. Occurrence Observations

**Established Output Occurrence Projection**

Exposes one exact `EstablishedOutputOccurrenceRef` and the complete Material of Section 5.10.3. Equality preserves
the exact Occurrence and its entire established meaning. The internal attribution is not part of the external
material surface.

**Output Occurrence Outcome Projection**

Exposes one exact `EstablishedOutputOccurrenceRef` and its whole `Presented` or `Refused` outcome, independently
of its detailed result or refusal meaning. Equality preserves the exact Occurrence and the exposed outcome.
The outcome may remain observable when its detailed Material is unavailable, provided the observation itself
can be supplied lawfully.

**Established Outward Result Projection**

Exposes the complete external result of a `Presented` Occurrence:

```text
Established Outward Result Projection
    exact EstablishedOutputOccurrenceRef
    exact Output Definition correspondence
    complete Established Outward Result
```

The applied Definition determines Output correspondence; it need not be expressed again where already determined.
The observation exists only for `Presented` and requires no duplicate outcome component. It retains the internal
correspondence for authorized consumers without adding it to the external value under Section 5.10.3.

Equality preserves the exact Occurrence and Definition correspondence together with the complete value meaning
under Section 4.17. Presentation Sameness of two external results cannot substitute one Occurrence for another.
No independent direct-coordinate value projection is required; a consumer may access constituent values of the
complete result without establishing a separate result for them.

**Output Refusal Attribution Projection**

Exposes one exact `EstablishedOutputOccurrenceRef` and its complete established refusal attribution under Section
5.10.3. It exists only for `Refused`. Equality preserves the exact Occurrence and all its established violation
meaning. This observation supplies Output-owned attribution to an appropriate Failure or Diagnostic consumer;
it does not itself establish their authority or an outward failure-disclosure relation.

Neither outcome-specific observation represents the opposite outcome as an empty result. Unavailability of
existing Material follows ADR-0063 Section 11.6 and cannot establish an outcome or revoke one. Value absence
under Section 4.8 remains distinct from unavailable observation.

#### 5.11.3. Direct Relations, Legal Consumption, and Reuse

The common Direct Established Relation Projection exposes relations already owned by Output. For a Definition,
these are its direct coordinate ownership and any direct established semantic relations required by Section 5.9.3.
For an Occurrence, the relations include the applied Definition and actual determining Basis, with the exact
application attribution required by Section 5.10.2. A relation does not grant authority to observe the target's
entire meaning. IDL selection and its Explicit Absence remain with the IDL Protocol; Binding and Composition
remain with their respective owners. Output does not acquire reverse Publication Target relations by being consumed.

Publication consumes the complete established Target Surface and selected meanings needed for its Definition
Judgment under ADR-0058. Output consumes the Published Target Information Projection under Section 5.10.1, not
arbitrary internal information reachable from that observation. The Established Outward Result Projection supplies
the complete outward value for the authorized handoff under Section 4.1. Its internal attribution remains subject
to Section 4.18.

Other consumers obtain their required Output meaning through these observations and the applicable common Protocol.
Derived verification or realization meaning belongs to the Product that establishes it (ADR-0075). A consumer's
need for derived information does not establish another Output projection or authority. Reference Judgment uses the
contractual meaning and lawful determining information, not the tested outcome as its own expected result.

Equality has the scope of each declared observation. Reuse follows ADR-0063 Sections 11.4–11.8 and ADR-0075.
Current validity of an entire Target Surface requires coverage of its complete membership, not merely validity of
previously observed coordinates. A selected target observation preserves its exact correspondence and complete
meaning. Equal contents do not permit replacement by an unrelated Definition or Occurrence. Computation sharing
must preserve each actual application's attribution and whole outcome.

---

## 6. Contract and Implementation Boundary

### 6.1. Contract Processing

Kontrakt must satisfy the Output obligation under Section 4.19 using the lawful supply of Section 4.5. User
implementation does not own that obligation.

### 6.2. Representation Freedom

The distinction between Publication and Output is semantic. A realization may share their physical representation
or fuse processing while preserving the lawful supply under Section 5.10.1 and their independent whole outcomes.
Neither a separate carrier nor a separate execution step is required. Representation cannot create or change
Contract authority.

### 6.3. Encoding and Transport Are Outside Output Authority

Encoding and transport are external obligations under Section 4.11. They do not determine Output meaning.

### 6.4. External Adapters Begin After the Output Boundary

An external adapter acting on the Output result receives the external material established under Section 4.1. It has
no authority through Output to obtain additional internal information. Any further transformation belongs to the
external activity, not to the established Output.

### 6.5. Contract Preservation

Every realization must preserve the exact application and established meaning of Section 5.10. The external
material actually made available through Output must be the result established by its judgment, with the same
complete value meaning. Neither partial conformance nor an intermediate formation authorizes an earlier handoff.
The authority isolation of Section 4.18 applies to the actual external result.

When satisfaction of the Output obligation has been lawfully established, its calculation need not be repeated.
Eliminating such work must preserve the whole outcome, its attribution and the required observations of Section
5.11. Realization and Product consumption remain governed by ADR-0073 and ADR-0075.

---

## 7. Verification, Determinism, and Incremental Extensibility

The independent conformance path under ADR-0071 Section 19.1 and ADR-0075 Sections 20–22 must preserve the
Output obligation throughout its realization. It must distinguish the following Output-specific observations:

- The complete interpreted presentation and its selected target meaning, retaining unlawful multiplicity before
  Definition Judgment (Section 5.8).
- The exact Established Definition and the qualified Output selection (Section 5.9).
- The lawful supply of the actual Publication Occurrence and the whole Output outcome, including any established
  refusal attribution (Section 5.10).
- The external-material boundary: the result actually presented must preserve the complete supplied information
  without transferring internal authority (Sections 4.19 and 6.5).

Verification cannot repair a presentation by introducing a formation relation or inferring an undeclared selection.
The reference path must be capable of judging the obligation independently of the realization being verified.
Legal observation and reuse follow Section 5.11.

Clean and incremental computation must preserve the same contractual meaning under Section 4.14. Neither parallel
evaluation nor computation sharing may change an application's identity, judgment or attribution. Current coverage
of selecting contexts follows Section 5.8.3; the complete target extent follows Section 5.11.3. No reuse strategy
may infer current validity from equality alone.

Definition revision follows Section 4.21. A change to Publication's formation relation is not by itself a change
to Output meaning; the affected relation must still satisfy its owning laws. Protocol evolution and changes in
compiler realization do not require a new Output Version unless they change the Contract meaning. Protocol and
Product stability remain governed by ADR-0063 Section 11.8 and ADR-0075. Output provides no independent
compatibility or automatic conversion authority.

---

## 8. Deferred Decisions

Failure outward formation remains with the applicable Failure and Publication laws (Section 4.12). The external
disclosure and retention of Diagnostic Evidence remain with their owning laws; observation alone grants no
Output disclosure authority.

Whole-Machine Composition owns the scheduling and applicable relations of the outward path. The common Compiler
Result law remains with ADR-0074, which is Proposed. These matters do not change the Output judgment defined here.

The package spelling of Kontrakt-owned frontend support symbols is implementation-facing API work and does not
become canonical Contract identity.

Earlier role descriptions in `What Is Contract`, ADR-0046, ADR-0047, ADR-0048 and ADR-0049 require reconciliation
where they conflict with the revised presentation and formation laws. Other owning ADRs are not revised here.