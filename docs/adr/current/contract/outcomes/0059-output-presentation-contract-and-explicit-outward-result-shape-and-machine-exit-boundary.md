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

The Operation's Output position selects one Output Presentation or uses explicit absence under the applicable IDL slot
law (ADR-0046 and ADR-0047). The selected presentation is independent of the source structure of the Operation Result.
The applicable relation must identify that Output exactly; neither an implementation return type nor successful
Publication selects it by implication.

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

The Output obligation is distinct from the formation obligation: the supplied information must appear as a complete
outward result under the declared presentation, preserving its meaning. Satisfaction of this obligation requires no
second judgment of an already established Publication formation law. The distinction in authority does not require
another computation or separately materialized information.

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

For the same applicable Output meaning and lawfully supplied complete information, every valid realization must
establish the same outward presentation meaning. Implementation choices cannot determine any of its distinctions.
An established Output result remains unchanged by later judgments or Contract revisions.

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

---

## 5. V1 User Authoring API and Canonical Output Material

### 5.1. Frontend Discipline

An Output declaration expresses one immutable outward presentation. It declares the target meaning independently of
the Publication relation (Section 4.7). A supported host declaration is source evidence for that meaning, not a
required runtime carrier. Ordinary host classes are preferred where they express the complete declared surface.

Output authoring contains no executable behavior. A constructor provides structural
source evidence; its execution has no Contract meaning. The V1 source profile does not use inheritance or generic
type parameters to encode Output declarations. Annotations and runtime DSLs do not define Output meaning under
that profile. Runtime discovery and recursive Contract composition are excluded. These restrictions on authoring
do not exclude closed resolved generic value meanings under Section 4.15.

Source interpretation follows ADR-0079. The remaining Output-specific authoring and direct-carrier decisions are
deferred in Section 8.

### 5.2. Required-Coordinate Kotlin Form

A simple Named-coordinate Presentation may be expressed through an ordinary Kotlin class with primary-constructor
`val` properties:

```kotlin
class PlaceOrderOutput(
    val orderId: String,
    val amountMinor: Long,
    val currency: String,
)
```

The class nominates the Output declaration. Its properties express direct nominal coordinates and their declared
value meanings under Sections 4.6–4.7. The names need not match the Operation Result; the correspondence belongs to
Publication. Host class behavior provides no additional Output meaning.

Java and Kotlin may use different supported source forms that preserve the same declared presentation. The exact
source profiles and carrier qualification are not completed by this example.

### 5.3. V1 Flatness Law

Source authoring must preserve the direct presentation surface defined in Section 4.6 and the constituent closure
law of Section 4.16. A structured value is not a nested Output declaration.

### 5.4. Output Absence Uses the IDL Slot

The authoring surface must express whole-Output absence through Section 4.10 rather than a carrier declaration.

### 5.5. Explicit Absence Source Law

A source form may express the presence and choice distinctions of Section 4.8 only through a complete and unambiguous
mapping to their resolved meaning. Host-language defaults and implicit omission do not declare absence. The precise
Java and Kotlin source forms remain deferred.

### 5.6. Output Has No User Mapping Layer

Output authoring declares presentation meaning, not source-to-target formation. The latter is authored under ADR-0058.
There is no second mapper between the complete Published Target Information and the selected Output.

### 5.7. Failure Output Authoring Boundary

A separate Failure-specific authoring or binding law is not established here (Section 4.12).

### 5.8. Canonical Output Presentation and Binding Material

The reusable Output declaration and its selection context are distinct. Canonical Output meaning must preserve the
presentation defined in Section 4 without incorporating Publication's source-to-target formation relation. The
selected Output has its own Authority and Version under ADR-0053.

The detailed Definition determinants, Resolved HIR and Established Material laws remain to be completed. This section
does not establish a new Binding Material or Reference Domain.

---

## 6. Contract and Implementation Boundary

### 6.1. Contract Processing

Kontrakt must satisfy the Output obligation using the lawful supply of Section 4.5. User implementation does not own
that obligation. The decision on a distinct actual Judgment and its outcome law remains deferred.

### 6.2. Representation Freedom

The logical distinction between Publication and Output does not mandate distinct physical representations or a
separate execution step. Any realization must preserve their respective obligations and the external-material
boundary. Representation cannot create or change Contract authority.

### 6.3. Encoding and Transport Are Outside Output Authority

Encoding and transport are external obligations under Section 4.11. They do not determine Output meaning.

### 6.4. External Adapters Begin After the Output Boundary

An external adapter acting on the Output result receives the external material established under Section 4.1. It has
no authority through Output to obtain additional internal information. Any further transformation belongs to the
external activity, not to the established Output.

### 6.5. Contract Preservation

The compiler's representation and Product consumption remain governed by their owning laws, including ADR-0073 and
ADR-0075. No implementation strategy may broaden the lawful supply of Section 4.5 or the external authority boundary
of Section 4.18.

---

## 7. Verification, Determinism, and Incremental Extensibility

Verification must preserve the Output-specific obligations in Sections 4–6. The exact Definition and actual
application judgment criteria will be completed with their respective establishment laws. Verification cannot infer
an undeclared selection or repair a presentation by introducing a formation relation.

Changing a direct coordinate's nominal identity, presence law or resolved value meaning changes the presentation
subject to ADR-0053. A change to Publication's formation relation is not by itself a change to that presentation.
The affected relation must still satisfy the applicable selection and formation laws.

Compiler Product validity and lawful reuse follow ADR-0075. Clean and incremental computation must preserve the
same Output meaning under Section 4.14. Detailed Output observation and dependency requirements remain deferred.

---

## 8. Deferred Decisions

The exact Java and Kotlin authoring forms, including whole values and absence-capable coordinates, remain open. The
presentation distinctions in Section 4 are not deferred. The detailed authoring profile and direct-carrier eligibility
must be resolved against ADR-0073 and ADR-0079.

The exact IDL binding and composition law, Definition determinants and identity rules remain to be completed. The
Resolved Output HIR, its Protocol and seal, and Definition Establishment must provide the target meaning required by
ADR-0058 without introducing a cyclic dependency on Publication.

The independent actual Judgment, its result law and the need for an Output Occurrence remain open. Subsequent work
must define the exact actual supply relation, any required Basis and the legal observations of established Output
meaning. These decisions must preserve Section 4.5 without repeating Publication's judgment.

Failure outward formation remains deferred to the applicable Failure and Publication laws (Section 4.12). Diagnostic
Evidence and Retention do not acquire Output disclosure authority through their own observation law.

The exact package names of Kontrakt-owned Output frontend vocabulary are implementation-facing API work and do not
become canonical Contract identity.

ADR-0046, ADR-0048 and ADR-0049 contain older Output assumptions that require later reconciliation where they conflict
with the revised presentation and formation laws. Other owning ADRs are not revised here.

---

## 9. Consequences

Deferred until the remaining Output Contract decisions are complete.