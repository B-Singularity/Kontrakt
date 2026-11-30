# ADR-0088: Operation Declaration, Resolved Semantic Surface, and Realization Boundary

## Status

Draft

## Date

2026-11-30

## Related

- `docs/the-most-important-thing/what-contract-is.md`
- `docs/design/overview/kontrakt-compiler-total-architecture-map-design-draft.md`
- ADR-0046: IDL-First Interface Contract Frontend, Generated Host Interface, and Operation Realization Boundary
- ADR-0047: One-Dimensional Contract Presentations, Pipeline-Slot Selection, and Backend Realization Boundary
- ADR-0055: Whole Machine, Pipeline Composition, and Contract Concurrency
- ADR-0053: Version Contract, Sovereign Contract Revision History, and Realization Boundary
- ADR-0063: Contract Establishment, Identity, Applicability, and Composition
- ADR-0064: Input Contract, Explicit Boundary Presentation, and External-Authority Boundary
- ADR-0065: Admission Contract, Explicit Continuation Judgment, and Deterministic Evaluation Boundary
- ADR-0066: Canonicalization Contract, Inbound Representation Control, Stable Representative, Canonical Bytes, and
  Explicit Omission
- ADR-0067: Lowering Contract, Explicit Source-to-Core-Fact Relation, Compiler-Derived Realization, and Core Entry
  Boundary
- ADR-0068: Fact Contract, Explicit Immutable Core Information, Sameness, and Vocabulary
- ADR-0069: Invariant Contract, Fact-Local Standing Integrity Law, Deterministic Judgment, and Establishment Gate
- ADR-0071: Resolved Contract HIR Semantic Boundary, Deterministic Visibility, Lifecycle, and Reuse
- ADR-0073: JVM Platform-Native Contract Ratification and External Contract Infiltration Boundary
- ADR-0074: Compiler Result, Explicit Unsuccessful Result, Recovery, and Observation Boundary
- ADR-0075: Compiler-Produced Material and Knowledge, Protocol-Mediated Consumption, Validity, Reuse, and Incremental
  Boundaries
- ADR-0077: Contract Relation Infrastructure — Relation Information Preparation, Source Candidates, and Coverage
- ADR-0079: Type Interpretation and Semantic Binding
- ADR-0081: Collections and Structured Data
- ADR-0084: One-Dimensional Standard-Library Semantic Acquisition and Interpretation Boundary
- ADR-0057: Failure Contract, Explicit Machine Failure, Attribution, and Realization Boundary
- ADR-0058: Publication Contract, Explicit Outward Exposure Authority, and Core Exit Boundary
- ADR-0059: Output Presentation Contract, Explicit Outward Result Shape, and Machine Exit Boundary

---

## 1. Context

An Interface defines the interaction surface of a machine. An Operation defines an action available through that
surface. These are Contracts: their meaning comes from the obligations the machine declares, rather than the programs
that realize them (`What Is Contract`, Sections 4–6).

The Interaction Manifest makes the independent Contracts governing an action visible without transferring their
authority to the Operation. Input and Output govern the external boundary, while the Operation declares the action
itself. This separation allows a participant to use a simple interaction surface without reducing the obligations
governing the machine.

ADR-0046 establishes the IDL-first model and distinguishes the external Interaction surface from the Operation
realization surface. This ADR defines the Operation's own meaning and its handoff to the latter surface. It concerns the
first contract compilation boundary: the declared meaning, its resolved HIR representation, its establishment and the
generated Operation realization interface. Frontend formation algorithms, external Interaction interface generation, and
the detailed compilation of user programs are outside its scope.

Sections 1–7 define the contractual foundation of Operation, including its callable surface and the meaning of its entry
and completion. Sections 8–14 reserve work for subsequent design; their unfilled headings do not establish additional
laws. Section 15 records the unresolved boundaries.

## 2. Problem

Separating the obligations previously concealed within a routine leaves a distinct question: what does declaring the
action itself obligate the machine to provide? The Operation needs a meaning of its own without becoming a container for
every Contract governing an Interaction. Its identity must distinguish actions even when they share a name. Neither a
generated method nor the program behind it can supply missing contractual meaning.

The same distinction matters at completion. A program may finish and produce material without satisfying the declared
result of the action. The machine must preserve the difference between these events and the authority of the judgments
on which completion depends.

## 3. Decision Drivers

Operation must express the obligations of a declared action independently of its purpose or implementation technique.
The declaration must be sufficiently rich to support the applicable judgments, while preserving the independence of the
other Contracts.

Resolution and judgment must be deterministic under the same semantic inputs and applicable basis. Established meaning
is immutable; a change of implementation or physical representation must not change the obligation. The machine must
identify the intended action without ambiguity and prevent one action, implementation or occurrence from acquiring
another's authority merely through a shared name or representation.

The meaning must also support efficient realization. V1 and subsequent incremental, parallel and optimized
implementations must preserve the same obligations. Semantic distinctions do not mandate separate objects, repeated
runtime lookups or particular compiler passes. A participant should not need knowledge of the machinery to use the
declared surface.

## 4. Operation Meaning and Authority

### 4.1. Operation as an IDL Contract Subject

**An Operation is a Contract defining an action available through the interaction surface of a machine.**

By declaring an Operation, the machine undertakes to provide that action through its Interface and to satisfy the
obligations of the declared action when it completes successfully. Removing the declaration removes that obligation. An
Operation may represent a calculation, an observation or a change, among other actions; none of these implementation or
application categories defines its contractual role. A human purpose may guide the declaration, but the name or presumed
purpose of an action creates no additional obligation.

The Operation owns the declaration of the action, its factual participation and change meaning as explicitly bound under
ADR-0068 Section 15, and its declared result. Successful completion grants the declared result authority, subject to the
applicable judgments (Section 7; `What Is Contract`, Sections 12.17 and 14). This is distinct from establishing a Fact
or authorizing an outward claim.

The declaration is authored directly in the IDL. It does not select a separately authored Operation carrier. Its
resolved meaning is a Primary HIR Contract subject under ADR-0071 Section 8.2; resolution alone does not establish
authority. Operation is a Contract in its own right, not a one-dimensional role selected by the Manifest.

### 4.2. Interface and Interaction Scope

Interface and Operation have distinct obligations. The Interface defines the interaction surface, and each Operation
defines an action within that scope. Enclosing scope identifies where an action is declared; it does not absorb the
Operation's authority.

An Interaction and its selected Operation retain their independent semantic identities under ADR-0046 Sections 5–6. The
declared external surface is the participant's contractual route to the action. Access to an implementation outside this
route does not constitute a lawful Interaction merely because it can execute the same computation. Enforcement of the
physical access boundary belongs to realization and security design.

The existence of an action as a callable target is distinct from permission to perform it in a particular Interaction.
The applicable judgments govern that permission. The cardinality and full composition law between Interaction and
Operation remain for the corresponding composition design.

### 4.3. Operation Declaration and One-Dimensional Contract Selection

The Interaction Manifest declares which independent Contracts govern the action. A selection retains its own binding
meaning at its owning scope under ADR-0046 and ADR-0047. Neither the Operation nor the Manifest takes ownership of the
selected Definition's meaning. Interface-level standing laws retain their own authority as well.

An Operation may share selected Contract Definitions with another Operation through explicit selection, provided the
applicable binding and composition laws accept those selections. A shared name, signature component or implementation
does not establish such a relation. Sharing is not inheritance; declaring an overload does not reuse the other
Operation's Contract.

A complete Operation declaration, a complete role selection state, and an executable Interaction are different
conditions. A role may be explicitly absent where its owning law permits it. The minimal Input/Output authoring path of
ADR-0046 remains a requirement; no additional role is made mandatory by this section. The compiler must not invent a
selection or a supply relation to make an otherwise incomplete machine executable.

Lowering forms Fact candidates under its own law (ADR-0067 Section 17). Fact establishment and Invariant judgment
precede the lawful use of those Facts where required. The Operation's explicit participation and parameter requirements
are separate from that formation. Fact vocabulary membership, or observation of a Composite constituent, does not grant
independent participation or change authority (ADR-0068 Section 15).

### 4.4. Declaration and Realization Boundary

The action is declared independently of its realization. The user supplies a program that satisfies the declared action;
the generated Operation realization interface expresses the resolved signature for this purpose. The generated interface
is a compiler product, not a second authored Contract or the source of authority (ADR-0046 Sections 5–7 and 14).

The following distinctions describe the contractual boundary, not a prescribed runtime lifecycle:

| Meaning         | Contractual role                                                                    |
|-----------------|-------------------------------------------------------------------------------------|
| Invocation      | A request to perform the declared action in an Interaction.                         |
| Entry           | The lawful boundary at which the action may proceed under the applicable judgments. |
| Realization     | The implementation that satisfies the declared obligations.                         |
| Execution       | The actual performance of the realization.                                          |
| Result Material | Material produced by that performance for the applicable result-side judgments.     |
| Completion      | Satisfaction of the declared action's result obligations under those judgments.     |

Producing result material does not establish successful completion. Where the declared result must stand as Fact, the
applicable Invariant and movement judgments belong to completion itself. Failure of a required judgment means that the
declared result has not been produced as such. The Fact, Invariant and movement authorities remain the owners of their
judgments. Operation grants declared result authority only on successful completion; Publication independently grants
outward claim authority, and Output governs its representation.

The declaration does not prescribe a single host call, sequential execution, purity, idempotence, transactionality or a
particular algorithm. Any such obligation must arise from an applicable law rather than the mere existence of an
Operation. Different realizations may use common implementation machinery if they preserve the obligations of each
declared action. Equal results alone do not justify substituting one execution for another. Sections 6–7 develop the
contractual meaning of entry and completion. The need for separate occurrence material remains open (Section 15).

The Operation defines obligations, not the machinery that judges or realizes them. Contract establishment, analysis,
verification and execution formation retain their respective responsibilities. The verifier consumes established
Contract meaning and the original Realization to judge conformance; its results do not amend that meaning or establish
successful completion of a future application. Execution Formation uses the established meaning and the required
verification results to form a lawful execution. Required actual-value judgments remain part of that execution. ADR-0073
governs Realization closure; ADR-0075 governs the ownership and lawful consumption of compiler-produced knowledge.

The compiler architecture distinguishes semantic relations from product dependencies and from the control flow of a
Realization. An obligation does not prescribe the order of compiler passes or the physical order of computations.
Analysis Manager, Pass Manager and query orchestration may coordinate the work and preserve valid results, but their
mechanisms do not determine Contract authority. Their concrete design belongs to the corresponding subsystem, as
described by the compiler architecture map and the supporting V1/V2, modern compiler and security architecture
documents.

### 4.5. Operation Definition Meaning and Determinants

Operation Definition Meaning is the complete meaning of the action declared by the Operation itself. The following
determinants identify the parts of that meaning. Their detailed domains and relation laws are developed in Sections 5–7.

**Action Identity**

Identifies the declared action within its Interface scope by the name and resolved Operation signature (Section 5.1).
The action's name does not convey an undeclared behavioral obligation.

**Parameter Meaning**

Defines the declared parameter coordinates and their resolved semantic requirements. This is the Operation's internal
signature, not the external Input Presentation. The lawful supply of parameter material is a separate relation.

**Factual Participation and Change Meaning**

Defines the Operation-owned explicit relations that determine which factual material participates in the action and the
change meaning it declares, where applicable. These relations preserve the distinction between observation and
independent participation. They neither establish the referenced Facts nor decide their integrity.

**Declared Result Meaning**

Defines the result obligation of the action independently of the material its realization actually produces. The
applicable result-side judgments determine whether that obligation is satisfied; the common completion law of Section
4.4 applies without having to be repeated in each declaration.

A semantic reference required by any of these determinants contributes its declared meaning. Referencing an independent
Contract does not make the entire referenced Definition part of the Operation's own Definition. The Manifest's
selections and the meaning established by composition remain distinct from the Operation's own meaning. Source
provenance, compiler generation, generated host representation, and implementation-dependent analysis are not Operation
Definition determinants merely because they are available to a consumer.

Definition determinants and judgment dependencies serve different purposes. For example, changing an applicable
Admission may change the legality of an Interaction without changing the Operation's own signature or participation
declaration. A consumer must still validate the dependencies of its particular result under ADR-0075; unchanged
Operation meaning is not proof that every dependent judgment remains valid.

Operation Definition Meaning is required. This does not decide whether it needs a separate Definition Candidate,
Established Definition Material, Definition Reference or Version Binding. Those choices follow the owning laws and
actual consumer requirements under ADR-0063 Sections 4.2–4.3 and ADR-0071 Section 4.13, and remain open in Section 15.

## 5. Operation Declaration and Nominal Coordinates

### 5.1. Declaration Scope and Operation Identity

Distinct Operations may share a name within an Interface. Distinct names are recommended for distinct contractual
actions so that the declaration communicates the difference directly. Naming quality is a recommendation, not an
additional legality judgment.

Operation Identity is determined by the following semantic coordinates:

```text
Interface Semantic Scope
    + Operation Name
    + Ordered Resolved Parameter Types
    + Resolved Declared Result Meaning
    → Operation Identity
```

The identity-bearing signature is derived from the meaning declared in the IDL. The ordered parameter type sequence
distinguishes parameter arity and type order. The declared result distinguishes different result meanings, including
Explicit Absence. Parameter names remain part of the complete signature meaning but do not distinguish overloads. A
generated Java or Kotlin method signature or JVM descriptor is not the identity-bearing signature.

For example, `measure(sensor: Sensor): Temperature` and `measure(sensor: Sensor): Pressure` denote distinct Operations.
Changing `sensor` to `target` alone does not distinguish another overload. A change in the order of equal parameter
types may change the correspondence between coordinates and positions without changing Operation Identity.

Contract Identity, unambiguous invocation correspondence and host representability are separate concerns. An
identity-bearing signature may distinguish declarations that a host language cannot express under the same method name.
Such a distinction does not authorize an ambiguous invocation or an unrepresentable generated interface. The applicable
correspondence and generation laws must resolve these concerns; neither host overload resolution nor type erasure may
collapse Contract identities. The exact reference and host representation laws remain for Sections 8 and 10.

Each overload is a distinct Contract. Two declarations with the same Operation Identity are not distinct overloads and
must not be merged or accepted as separate Operations merely because their manifests or implementations differ. Every
Operation reference and invocation must identify its intended action unambiguously. A newly added overload must not
silently redirect an existing binding to another action. The reference and resolution laws must preserve that
correspondence.

A difference in external Input alone does not imply a difference in the internal Operation signature. The two surfaces
remain independent under ADR-0046 Section 6. When selected one-dimensional Definitions differ, each applicable selection
retains its own meaning. Reuse of the remaining Definitions is subject to their binding and applicability laws, not to
name equality. No additional Input alternative Contract or required generic Operation parameter is introduced to
accommodate overloading. The existing Input value law is unchanged. Distinguishing multiple external Interaction
declarations for the same Operation is a separate composition question.

The identity law extends the nominal-handle account in ADR-0071 Section 4.5 to include the resolved signature. Its
related reference and consumer laws require reconciliation before closure (Section 15). The encoding of an identity and
the algorithm used to resolve overload references remain outside this decision.

### 5.2. Operation Parameters

A parameter is a named coordinate of the information that the declared action requires to be supplied. Each parameter
has a name and a resolved type meaning. The names must be unique within the Operation, including when several parameters
have the same type. An `OperationParameterRef` identifies the coordinate within the exact Operation by its name; a
declaration position or host parameter index does not replace that identity (ADR-0071 Section 4.5).

Declaration order determines the correspondence between the named coordinates and the ordered callable surface. Renaming
a parameter changes its coordinate and Definition Meaning, but does not by itself change Operation Identity. Any
relation that addresses that coordinate must remain valid under the changed declaration.

The parameter declaration specifies the required meaning rather than the actual material supplied in an application.
Type interpretation and lawful supply are distinct. The ordinary host value provided to the Realization represents the
supplied meaning; it does not carry authority by virtue of its host type (Section 6).

### 5.3. Operation Result Position

The declared result is the information the action undertakes to produce on successful completion. The Operation declares
one result position or its Explicit Absence. A single result position may describe a structured value under the
applicable type and Fact laws; it does not limit the number of independently declared factual changes. A Composite Fact
must have its own factual meaning rather than serve as a substitute for an otherwise undefined multiple-result law.

The presence or absence of the result position and its resolved meaning participate in Operation Identity. The declared
result must not be inferred from the program's return type or from the selected Output. The external Output governs
outward presentation, not the internal result obligation.

Where a result must stand as Fact, the corresponding Fact Definition and applicable laws govern its establishment. Other
result material remains outside Fact authority (ADR-0068 Section 15). Whether a non-Fact meaning may serve as a fully
established declared result, and under which consumption law, remains open. This distinction does not prohibit a
Realization from calculating ordinary values.

### 5.4. Resolved Type and Value Meaning

Parameter and result declarations consume the applicable Type Subsystem's resolved meaning. Operation introduces no
independent value inventory. A type being interpretable does not establish that a value of that type can be supplied to
the action, participate as Fact or become an authoritative result.

A fully resolved generic value or structured type is considered under the same applicable laws as other resolved
meanings. This does not settle generic Operation declarations, their specialization or identity. A collection of
independent Facts requires a participation and supply law in addition to the collection's value meaning (ADR-0081).

Type aliases and source spelling do not distinguish Operations when their resolved identity-bearing meanings are equal.
Host representation, including erasure, must preserve the distinctions made by those meanings. The exact type reference
and host correspondence requirements remain for Sections 8 and 10.

### 5.5. Declaration Multiplicity, Order, and Explicit Absence

An Operation may declare zero or more parameters. An explicitly empty parameter list expresses that there is no
parameter coordinate to supply. Every declared parameter must be supplied under its applicable law; omission of a
required supply is not a value of that parameter.

The result declaration is mandatory, including when the result position does not exist. `none`, the existing canonical
vocabulary for Explicit Absence (ADR-0053 Section 3.2), expresses the absence of the result position. It is neither a
type nor a result value. Omitting the result declaration leaves the Operation incomplete.

The following examples illustrate the declaration meaning; the complete IDL grammar remains for the frontend design:

```text
operation reset(): none
operation measure(sensor: Sensor): Measurement
```

The same absence vocabulary applies to unselected one-dimensional roles at their owning selection scope. Such a role's
Explicit Absence and the absence of an Operation result are distinct meanings, not a new Contract shared by the two. The
result position may instead declare a type that admits an absent or empty value. Such a value satisfies a declared
position only under its applicable value and supply or result law; it does not erase the position. Failed resolution and
unavailable material do not establish Explicit Absence. Host `Unit` or `void` may represent the absence of a result
position where appropriate, without supplying Contract meaning.

An Operation with no parameters or no result position remains an action with its own obligations. These absences do not
select or deselect other Contracts, eliminate an applicable judgment or imply successful completion.

### 5.6. Operation Meaning, Semantic Equality, and Version Boundary

Nominal identity identifies the declared action; equality of the complete Definition Meaning determines whether its
obligations are the same. Distinct identities remain distinct even when their parameter or result meanings coincide. A
change in a Definition determinant need not change identity when that determinant does not participate in the identity
law of Section 5.1.

Equality of an individual consumer observation does not establish equality of the complete Definition or current
validity. ADR-0075 governs the reuse of compiler-produced results, and ADR-0071 governs current candidate references.
Physical sharing of equal material may preserve these distinctions without requiring the machine to allocate or compare
full signatures at each execution.

A change in an obligation is a change in Contract meaning. Historical observations must remain attributable to the
meaning under which they were established. ADR-0053 defines Version as a coordinate of an owning Contract Authority, but
its current ownership law does not enumerate Operation. Whether Operation owns a Version independently, or is identified
historically by another established contract context, remains open. A compiler generation, artifact version or
fingerprint does not silently become a user-declared Contract Version. The continuity of authority across a change in
signature is part of the unresolved evolution law.

## 6. Factual Participation and Operation Handoff

### 6.1. Fact Vocabulary and Operation-Specific Participation

Fact vocabulary membership defines which Facts belong to the machine's declared vocabulary. The Operation's own bindings
define which factual information participates in the action and the change meaning it declares (ADR-0068 Section 15).

A parameter directly declaring an exact Fact meaning expresses the corresponding participation requirement for that
coordinate. The user need not repeat the same requirement in another declaration. This is a meaning of the IDL
declaration, not an inference from a host parameter type. It neither selects actual Fact material nor grants
unrestricted access to other Facts of that kind. Actual participation and parameter supply remain separately subject to
their laws.

Participation permits only the declared use of information. It does not grant change authority. The Operation's explicit
change meaning governs proposed factual changes without allowing modification of established immutable information. The
exact additional authoring relations for such changes remain open.

### 6.2. Parameter Requirements and Lawful Fact Supply

In the established Fact-based entry path, the Operation receives ordinary host values representing lawfully
participating Established Facts (ADR-0067 Section 17). An applicable supply relation must identify the source material
and its exact parameter coordinate. All declared coordinates must be supplied, with the required meaning and
multiplicity preserved. A relation with multiple eligible sources must establish the required correspondence without
arbitrary selection.

A single source may supply more than one coordinate where the declared relation permits it. Equality of types does not
establish a relation or require that sources be distinct. A parameter's value domain is not a search domain granting
access to every matching Fact.

The source may be a Fact established through the current Interaction or another Established Fact whose participation and
use are lawful in the applicable context. Supply preserves judgment–use correspondence: the information actually used
must be the information whose use is established as lawful. A missing or unresolved supply cannot be repaired by
inventing material, selecting an unrelated Fact or implicitly providing a default.

CRI prepares relation information under ADR-0077 where required. It does not establish Fact, participation or
composition authority. A lawfully established relation may be realized by direct value supply; no Operation-specific
relation broker or dynamic lookup is required. The exact supply relation authoring and the participation of collections
of independent Facts remain open.

### 6.3. Lowering Formation and Operation Parameter Independence

Lowering owns the complete formation of its declared target Fact candidates. The Operation owns its participation and
parameter requirements. Neither the number of Lowering targets nor their names determine the Operation's parameter
coordinates. Lowering must fulfill its own formation obligations even when the Operation does not consume every target.
An Operation parameter need not be a target of the selected Lowering.

The handoff follows ADR-0067 Section 17: candidate formation, applicable judgments, lawful Fact establishment and
parameter supply are distinct obligations. The end of external-presentation authority is preserved. The Realization
receives the required ordinary values, not the erased Input or Lowering presentation, authority wrappers or
implementation context. No implicit source-to-parameter relation is introduced by the declaration.

### 6.4. Composite Fact and Constituent Observation

Lawful participation of a Composite Fact permits observation of its constituent material within that Composite's
declared meaning. It does not authorize independent participation of an Atomic Fact merely because its material is
contained in the Composite or is equal to a constituent. Any independent participation or change requires its own lawful
relation (ADR-0068 Sections 15–16).

Explicit relations and aggregates between independent Facts belong to the Operation domain under ADR-0068 and ADR-0069.
They require lawful participation of the information on which they depend. Calculating an aggregate establishes neither
a new Fact nor a new standing Invariant. Collection type interpretation alone does not decide the eligible Fact
population, order, multiplicity or completeness of an independent participation relation.

### 6.5. Applicable Fact and Invariant Judgments

Declaring an Operation makes an action available; a request to perform it does not establish lawful entry. The
applicable composition law determines whether the required independently owned judgments and the Operation's
participation and supply obligations have been satisfied. In the Fact-based path, the required Fact, Invariant and
movement judgments and lawful establishment must precede the use of that information as specified by ADR-0067
Section 17.

The Operation declares the information and relationships needed by the action. It does not perform the entry judgment,
repeat standing laws as private preconditions or own the execution boundary that realizes those laws. The applicable
Composition and compiler subsystems retain those responsibilities. Where an obligation is statically discharged, its
meaning must remain satisfied; where it requires an actual-value judgment, that judgment must be preserved in the
realized machine.

### 6.6. Minimum Input and Output Path

The minimal authoring surface remains governed by ADR-0046 Section 9. An Explicit Absence of a role is not a waiver of
the obligations required by the declared action. The existing Fact-based Core entry law applies when the Operation
relies on factual information. Ordinary non-Fact computation inside the Realization does not itself establish a lawful
direct supply from external Input.

The design must still reconcile a minimal executable Input/Output path with the Core entry law. The admissibility and
lawful supply of non-Fact parameters remain open. No inferred Fact, automatic Lowering, implicit selection or new Input
alternative Contract is introduced to close that gap. A complete declaration and an executable Interaction must remain
distinguishable.

## 7. Result Declaration and Outward Handoff

### 7.1. Declared Result Meaning and Actual Result Material

The declared result determines what the action undertakes to produce. Actual result material is what the Realization
produces for that obligation. Material production alone does not establish that the declared result has been produced
(Section 4.4).

Fact authority and result authority are distinct. Fact authority establishes information as Fact. Declared result
authority establishes that material is the result of the successful application of the declared action. Neither equality
of values nor correspondence of types alone establishes that relationship. The same distinction applies when an action
returns information that is already established as Fact.

The exact relation by which an existing Established Fact may become the result of a new Operation application remains
open. Merely observing or restoring the same authoritative information does not require new Fact establishment under
ADR-0068 Section 5.3. Forming a new candidate does require its applicable judgments, even if its information equals a
previously established Fact. Neither case by itself establishes the new application's result authority.

### 7.2. Result-Side Fact Formation and Change Proposal Boundary

The Operation declares its result and applicable factual change meaning. The Kontrakt realization may form an internal
Change Proposal in accordance with those declarations. A Change Proposal is not a user-authored or user-observed
Contract (ADR-0069 Section 16). Its internal formation belongs to realization and execution formation, not to the
Operation Definition.

The result position and the factual changes of an action have separate cardinality. An action declaring `none` may still
declare factual changes or be governed by selected movement. Additional proposed Fact material is not automatically a
declared result. A successful completion without a result position grants no authority to an invented result value.

The Operation's declaration does not require the user to construct candidate wrappers or a Change Proposal carrier. How
the declared changes correspond to the actual Realization and its material remains subject to the authoring, generation
and realization laws.

### 7.3. Result-Side Establishment and Movement Boundary

Where a declared result or factual change requires Fact establishment, the applicable Fact and Invariant judgments
govern that establishment. State and movement retain their independent authority. Composition determines which proposed
materials must establish indivisibly under ADR-0069 Section 16. Successful individual judgments do not grant partial
authority within that boundary.

The applicable judgments and establishment must concern the same complete, stable information and exact application.
Independent results established outside the proposal are not undone by its refusal. This is the existing indivisible
establishment law, not an additional transaction or persistence guarantee of Operation.

Verification of the original Realization must establish the required conformance before that Realization is lawfully
used. It is not a substitute for the owning judgments over actual material. Analysis, verification and execution
formation consume the Operation's declared obligations; their products and algorithms remain outside its Definition
Meaning. Physical fusion, reordering or discharge of judgment computations is permitted only under the applicable
preservation laws.

### 7.4. Successful Result and Failure Source Boundaries

Successful completion means that the declared action has satisfied its applicable completion obligations. When a result
position is present, the material must fulfill the declared result meaning and survive every judgment required for its
establishment as that result. When it is absent, the applicable completion obligations still apply. A host return, a
successful declaration establishment or a successful Realization verification does not establish completion of an actual
application.

Operation owns this contractual meaning of completion and grants declared result authority only on successful completion
(`What Is Contract`, Sections 12.17 and 14). The owning judgments and their composition determine whether the required
obligations are fulfilled. The Operation does not own a completion engine or a verification pass that repeats those
judgments. The generated machine realizes them according to the applicable compiler products and laws.

A refusal of a required judgment prevents the corresponding successful completion; Failure remains attributable to its
owning law under ADR-0057. Non-entry does not create an Operation failure for a judgment that was never reached.
Containment or propagation of a failure does not establish an additional failure merely because the enclosing action did
not complete. Independently reachable judgments and their distinct results remain governed by the boundary completion
law of ADR-0057 Section 4.3.3.

The result and completion must remain attributable to the distinguishable contractual application that established them.
Equal result material or the number of physical calls does not identify that application. The applicable meaning and
context must remain coherent with the judgments that established it. Subsequent recovery or a change of World does not
rewrite an already established outcome. Indeterminate outcomes and Crash remain distinct from established Failure under
ADR-0057. The need for independent Operation occurrence identity or material, and the corresponding observation
protocol, remain open; no execution history, retry or recovery mechanism is prescribed here.

### 7.5. Publication and Output Presentation Dependencies

Publication consumes the authoritative Core exit material and grants outward claim authority under ADR-0058. Output
Presentation governs the representation of an authorized claim under ADR-0059. Neither establishes Operation completion
or repairs a failed result-side judgment. A failure in a subsequent independent outward judgment does not
retrospectively change an already established completion; the enclosing Interaction's outcome follows its composition
law.

The current successful Publication path consumes an established Operation Result Fact. A lawful non-Fact result or the
absence of a result position must not be treated as authorization to publish arbitrary material. The corresponding
outward consumption and applicability laws remain to be reconciled with ADR-0058. No new outward authority follows from
the declaration of `none`.

## 8. Resolved Operation HIR

### 8.1. Complete Resolved Operation Meaning

### 8.2. Operation References and Coordinates

### 8.3. Information Retention and Semantic Equality

### 8.4. Direct Relations and Role Selection

### 8.5. Resolved Operation HIR Semantic Protocol

### 8.6. HIR Seal and Declaration Legality Boundary

## 9. Declaration Establishment and Composition Boundary

### 9.1. Operation Declaration Legality and Owning Judgments

### 9.2. Established Dependencies and Required Basis Boundary

### 9.3. Interface and Interaction Composition

### 9.4. Established Operation Meaning and Legal Consumer Observation

### 9.5. Canonical Contract World Placement

### 9.6. Unsuccessful Result and Failure Attribution

## 10. Generated Host API and Contract Compilation Boundary

### 10.1. Established Meaning as API Generation Input

### 10.2. Generated Operation Realization Interface

### 10.3. Host Signature and Semantic Coordinate Correspondence

### 10.4. Host Representation Eligibility and Generation Failure

### 10.5. Generated Artifact Authority and Host Compilation Boundary

## 11. Handoff to Realization Compilation

### 11.1. Operation Declaration and Realization Correspondence

### 11.2. Contract World and Operation Body MIR Inputs

### 11.3. Declaration-Time Meaning and Body-Dependent Knowledge

### 11.4. Realization Verification, Execution Formation, and Backend Boundary

## 12. Determinism, Reuse, and Optimization Boundary

### 12.1. Current Validity and Coherent Observation

### 12.2. Semantic Dependencies and Producer-Owned Results

### 12.3. V1 Reuse and Early Cutoff

### 12.4. V2 Incremental Reuse and Invalidation

### 12.5. Physical Representation and Optimization Freedom

## 13. Compiler Conformance and Independent Verification

### 13.1. Declaration and Reference Conformance

### 13.2. HIR and World Protocol Conformance

### 13.3. Generated API and Realization Handoff Conformance

### 13.4. Authority Preservation and Security

## 14. Relationship to Neighboring Contracts

## 15. Open in This Section

The contractual foundation in Sections 4–7 records the current decisions. The following work remains open; the unfilled
sections are reserved for that work.

- Unambiguous overload reference and invocation correspondence, the exact IDL grammar, generic Operation declarations
  and specialization, and whether independent multiple result positions are needed (Section 5).
- Non-Fact parameter and declared result domains, lawful supply and result establishment, and the minimal executable
  Input/Output path (Sections 5–7).
- The exact authoring and composition relations for independent Fact participation, additional factual changes and
  parameter supply, including collection coverage, ordering and multiplicity (Section 6).
- The relation by which an existing Established Fact becomes the declared result of a new application, the need for
  independent occurrence identity or material, the completion observation protocol, and the outward applicability and
  consumption law for non-Fact or absent results (Section 7; ADR-0058).
- The ownership of Version, historical identity and continuity of authority across changes, including signature changes
  (Section 5.6; ADR-0053).
- The representation and observation of Operation meaning in HIR, including whether a separate Definition Candidate is
  required (Section 8).
- Declaration establishment, owning judgments, Required Basis, applicability, composition, Established Definition
  Material and references, the Established Semantic Protocol and World placement (Section 9).
- The generated Operation realization interface as a compiler product, its host representation and legal consumption
  (Section 10).
- Realization correspondence, derived knowledge, downstream consumer requirements, V1/V2 reuse, security and independent
  conformance (Sections 11–13).

**Cross-ADR reconciliation.** ADR-0071 Section 4.5 describes Operation identity using the nominal handle alone; its
reference law and consumers must be reconciled with Section 5.1. Earlier descriptions of Lowering targeting Operation
parameters in ADR-0046 Section 6, ADR-0071 Section 4.5 and ADR-0077 must be reconciled with ADR-0067 Section 17. The use
of business computation terminology in ADR-0046 must not restrict the scope of the contractual action defined here. The
successful Result Fact path of ADR-0058 requires reconciliation with any future non-Fact or absent-result outward law;
no such extension is established by this draft. These are follow-up amendments, not changes to those ADRs made by this
draft. The full Interface/Interaction and Whole Machine composition law, external Interaction interface generation,
frontend formation algorithms, and body-dependent MIR and backend design remain outside this ADR's detailed scope.

## 16. Consequences

An action has its own declared obligations without absorbing the independent Contracts that govern its Interaction. A
participant may use a small surface while the machine retains the richer meaning needed to judge the action.
Implementations may be replaced or shared without redefining the declared action.

Overloading remains available without treating a shared name as a contractual relationship. Including the resolved
signature in identity requires precise reference and correspondence laws, and adds a potential dependency on the
eligible overload domain. This cost must be accounted for by the relevant consumers rather than hidden by host
resolution or a physical identifier. Distinct naming is recommended to keep the declaration clear.

The distinction between action identity, Definition Meaning, applicable obligations and implementation supports narrow
dependency boundaries and reuse without making those techniques sources of authority. The actual legality and
profitability of such reuse remain subject to the owning laws. This Draft does not yet establish the complete HIR, World
or generated interface protocol.