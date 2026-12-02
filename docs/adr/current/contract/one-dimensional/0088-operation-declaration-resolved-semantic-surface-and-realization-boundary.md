# ADR-0088: Operation Declaration, Resolved Semantic Surface, and Realization Boundary

## Status

Accepted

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

An Interface defines the interaction surface of a machine; an Operation declares an action within that surface.
The Interaction Manifest selects the independent Contracts that govern the action (ADR-0046). Input and Output
own the external boundary rather than the Operation's internal signature.

This ADR defines the IDL Operation and how its meaning is resolved, established and consumed. Section 10
distinguishes it from the generated interfaces and the program that implements it. The detailed laws of those
products and the Realization, as well as frontend formation algorithms, remain outside this ADR.

## 2. Problem

Declaring an action creates obligations that must be distinguished from those of the other Contracts governing its
Interaction. The machine must identify the action even when several declarations share a name. Neither a generated
method nor its implementation supplies missing declaration meaning.

Producing material during execution is not necessarily successful completion of the declared action. The machine
must distinguish these events and preserve the authority of the judgments on which completion depends.

## 3. Decision Drivers

The declaration must identify the action unambiguously and express the information it requires and undertakes to
produce, without absorbing the obligations of the Contracts governing its Interaction. It must distinguish the
successful completion of the declared action from the mere production of result material by its realization.

## 4. Operation Meaning and Authority

### 4.1. Operation as an IDL Contract Subject

**An Operation is a Contract defining an action available through the interaction surface of a machine.**

By declaring it, the machine undertakes to provide the action and satisfy its obligations on successful
completion. An action is not limited to computation, and its purpose or name does not create additional
obligations. Operation owns its parameter and declared result requirements. It grants result authority on
successful completion (Sections 4.5 and 7; `What Is Contract`, Sections 12.17 and 14).

The Operation is authored directly in the IDL rather than selected as a separately authored carrier or a
one-dimensional role. It is a Primary HIR Contract subject under ADR-0071 Section 8.2.

### 4.2. Interface and Interaction Scope

An Operation is declared within an Interface Semantic Scope and is the unit around which its Contract pipeline
is composed (ADR-0055). Interaction and Operation retain independent identities under ADR-0046 Sections 5–6.
Invocation through the declared external surface requests the flow but does not establish lawful entry. Executing
the same computation outside that route is not a lawful Interaction.

Permission to proceed follows the applicable judgments, not the existence of a callable target. The cardinality
and full Composition law between Interaction and Operation remain with their owning design; physical access
control belongs to realization and security design.

### 4.3. Operation Declaration and One-Dimensional Contract Selection

Operation Definition Meaning is independent of the Manifest's selections and Interface-level standing laws.
Different Operations, including overloads, may explicitly select the same Contract Definitions where the applicable
Binding and Composition laws permit it. Sharing a name, signature component or implementation implies neither
selection nor inheritance (ADR-0046 and ADR-0047).

A complete Operation declaration, a complete role selection state and an executable Interaction are distinct.
Explicit Absence of a role is governed by its owning law. The minimum Input/Output authoring path must preserve
explicit Lowering as specified in Section 6.5; exit selection follows its owning laws (Section 7.4). Missing
selections or supply relations must not be inferred. Lowering forms the required information but does not define
Operation parameters (Section 6).

### 4.4. Declaration and Realization Boundary

The user realizes the declared action through the generated Operation realization interface, an independent
compiler product that consumes established Operation meaning (Section 10; ADR-0046 Sections 5–7 and 14).

Operation Realization executes within the Contract Core. The Realization axis identifies a responsibility, not
an information boundary. Eligible helper and library calls are permitted under the closure and ratification laws
of ADR-0073. ADR-0084 does not restrict user Realization to the 1D library catalog. Internal information
construction and other implementation details belong to the Operation Realization design.

The following distinctions describe the contractual boundary, not a prescribed runtime lifecycle:

| Meaning         | Contractual role                                                                    |
|-----------------|-------------------------------------------------------------------------------------|
| Invocation      | A request to perform the declared action in an Interaction.                         |
| Entry           | The lawful boundary at which the action may proceed under the applicable judgments. |
| Realization     | The implementation that satisfies the declared obligations.                         |
| Execution       | The actual performance of the realization.                                          |
| Result Material | Material produced by that performance for the applicable result-side judgments.     |
| Completion      | Satisfaction of the declared action's completion obligations under those judgments. |

The declaration specifies obligations without prescribing an execution strategy. Shared implementation
machinery is permitted if it preserves each action's obligations. Sections 6–7 define entry and completion;
Section 10 defines the handoff to generated products and Realization.

### 4.5. Operation Definition Meaning and Determinants

Operation Definition Meaning consists of the obligations declared by the Operation itself. Its Identity and
explicit Version identify the Definition (Sections 5.1 and 5.6). Two determinants express its obligations.

**Parameter Meaning**

Defines the declared parameter coordinates, their order and resolved semantic requirements. This internal signature
expresses each coordinate's factual participation requirement without a second declaration. It is distinct from
external Input Presentation and from actual supply (Section 6).

**Declared Result Meaning**

Defines the result obligation independently of actual material. All information produced by the action for
contractual use must be conveyed through this result under the applicable judgments (Section 7).

A reference required by either determinant contributes its declared meaning without absorbing the referenced
Contract's entire Definition. Selection and Composition belong to their own authorities (Section 4.3).
Provenance and compiler-owned meaning are not additional determinants. The generated host representation and
implementation-dependent knowledge remain outside Definition Meaning, as does compiler generation. For
example, changing Admission may affect Interaction legality without changing the Operation Definition.
Dependent product validity follows ADR-0075.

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

Contract Identity, invocation correspondence and host representability are distinct. The identity law does not
authorize ambiguous invocation or an unrepresentable host signature. Host overload resolution and erasure must
preserve the distinctions required by Section 10.

Each overload is a distinct Contract. Two declarations with the same Operation Identity are not distinct overloads and
must not be merged or accepted as separate Operations merely because their manifests or implementations differ. Every
Operation reference and invocation must identify its intended action unambiguously. A newly added overload must not
silently redirect an existing binding to another action.

**Authored Operation Designation**

An independently authored Operation reference must use the full declaration form. It begins with the
`operation` keyword and name, followed by the ordered named parameters with their types. It must also specify
the declared result meaning or `none`. The applicable declaration or reference context must explicitly
determine the Interface Semantic Scope. For example:

```text
operation calculate(value: Long): Result
operation reset(): none
```

The designation identifies the target using the identity law above. Its parameter names identify the declared
coordinates
in order; they do not create another overload discriminator. Parameter and result types match by their exact resolved
identity-bearing meanings. Assignability, implicit conversion and inference from another Contract's selections cannot
select a different Operation. A name alone or a partial signature is not an admissible independent designation, even
when only one Operation has that name.

A relation structurally declared within its owning Operation need not repeat the declaration. This does not
authorize independent references by name alone. Section 8.2 distinguishes the authored designation from its
resolved reference. Qualification and invocation grammar belong to the applicable frontend law. Section 11
records the deferred question of parameter-name and position correspondence.

Different external Inputs need not imply different internal Operation signatures (ADR-0046 Section 6). Selection
sharing follows Section 4.3; overloading introduces no Input alternative Contract and does not change the Input
value law. Section 5.4 excludes Generic Operation declarations. Distinguishing multiple external Interaction
declarations for one Operation remains a Composition question.

The identity law extends the nominal-handle account in ADR-0071 Section 4.5 to include the resolved signature.
The encoding of an identity and the algorithm used to resolve overload references remain outside this decision.

### 5.2. Operation Parameters

A parameter is a named coordinate of the information that the declared action requires to be supplied. Each parameter
has a name and a resolved type meaning. The names must be unique within the Operation, including when several parameters
have the same type. An `OperationParameterRef` identifies the coordinate within the exact Operation by its name; a
declaration position or host parameter index does not replace that identity (ADR-0071 Section 4.5).

Declaration order determines the correspondence between the named coordinates and the ordered callable surface. Renaming
a parameter changes its coordinate and Definition Meaning, but does not by itself change Operation Identity. Any
relation that addresses that coordinate must remain valid under the changed declaration.

A declaration specifies the required meaning rather than actual material. The ordinary host value represents the
lawfully supplied information; its type alone grants no authority. Section 6 defines supply and exact Lowering
target correspondence.

### 5.3. Operation Result Position

The declared result is the information the action undertakes to produce on successful completion. The
Operation declares one result position or its Explicit Absence. A single result position may describe any
eligible value under the applicable type and Fact laws, including a structured or collection value.
Independent multiple result positions are not admitted. A structured result need not be a separately declared
Composite Fact. Where it is one, the Composite must have its own factual meaning.

The declared result participates in Identity (Section 5.1) and must not be inferred from a host return type or
selected Output. A present result obeys the information boundary of Section 5.4 and, where it declares a Fact,
the applicable Fact and result-side judgments of Section 7. Output independently governs outward presentation.

### 5.4. Resolved Type and Value Meaning

**Operation has a Fact-only information boundary.** Its parameters and present result describe complete, immutable
information eligible for the Contract Core. A separate Fact Contract is not required for every value; eligible
primitive, text and structured values use the common Type Subsystem's resolved meaning.

The closed-value and completion laws of ADR-0068 Sections 5.1 and 6, ADR-0073 Section 5 and ADR-0081 apply.
Schema and constituent meanings must be determined at compilation. Actual values may be determined at runtime,
but information must be complete before judgment and stable through use. The cited laws govern which open or
recursive schemas are excluded. Backing may not change the observed information, and semantic determination
must not be deferred. Deferred physical materialization of already determined information remains distinct.

For example, no `LongFact` carrier is required for:

```text
operation calculate(value: Long): Long
```

**Contract Infiltration.** Kontrakt uses existing Java and Kotlin contracts under the responsible subsystems'
interpretation, including within explicitly declared Facts. Their eligibility, ratification and closure follow
ADR-0073. For instance, `Long` provides its signed 64-bit integer domain, not an undeclared positive-amount
constraint.

This use of existing type, operation and library contracts creates neither a new value category nor a separate
judgment. It introduces no synthetic carrier, hidden Versioned Fact Definition or implicit Invariant. Explicit
Fact and Invariant authorities retain their meaning. Interpretation does not establish actual supply or
completion; collection interpretation also does not establish independent constituent participation (Section
6.4).

**Generic types and Operation declarations.** Fully resolved generic and structured types are permitted under
the same eligibility laws. Generic Operations with their own type parameters, including ones intended for later
instantiation, are not admitted. The signature and applicable Contract meanings must be complete without a
later choice by the caller.

```text
operation sort(values: List<Long>): List<Long>
```

Eligible generic helpers and compiler specialization of Realization remain permitted without altering Operation
Identity or replacing required judgments. Type aliases and source spelling do not distinguish Operations whose
resolved identity-bearing meanings are equal. Host representation must preserve those distinctions (Section 10).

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

Absence of a result position is distinct from absence of a selected role and from a present position whose type
admits an absent or empty value. Such a value must satisfy its own value and supply or result law. Failed
resolution or unavailable material cannot establish `none`. Host `Unit` or `void` may represent result-position
absence where appropriate, but do not supply its meaning.

An Operation with no parameters or no result position remains an action with its own obligations. These absences do not
select or deselect other Contracts, eliminate an applicable judgment or imply successful completion.

### 5.6. Operation Meaning, Semantic Equality, and Version Boundary

Nominal identity identifies the declared action; equality of the complete Definition Meaning determines whether its
obligations are the same. Distinct identities remain distinct even when their parameter or result meanings coincide. A
change in a Definition determinant need not change identity when that determinant does not participate in the identity
law of Section 5.1.

Equality of a narrower observation establishes neither complete Definition equality nor current validity (ADR-0071 and
ADR-0075). Representation and reuse follow ADR-0063 Section 11 and ADR-0075.

Each Operation owns exactly one explicitly declared Version Identity under the ownership and revision principles of
ADR-0053. No default or synthesized Version is permitted. A compiler generation, artifact version or fingerprint does
not become a user-declared Contract Version. Authoring grammar belongs to the frontend.

A change in Operation Definition Meaning requires a new Version when it continues the same Authority. A change to a
selected Contract, a supply relation or a Realization does not by itself change the Operation's Version if its own
Definition Meaning is unchanged. Historical observations remain attributable to the meaning under which they were
established.

An ordinary change to the Operation name or identity-bearing signature creates a new Authority. Continuity across such
a change requires an explicit Kontrakt-aware revision and a new Version. Adding a distinct overload creates a separate
Authority. ADR-0053 governs revision history; similarity does not establish continuity or compatibility.

## 6. Factual Participation and Operation Handoff

### 6.1. Fact Vocabulary and Operation-Specific Participation

Fact vocabulary membership is distinct from actual participation (ADR-0068 Section 15). A parameter declaring an
exact Fact meaning expresses the participation requirement at that coordinate without a separate user declaration.
Neither this requirement nor the corresponding host type selects actual Fact material or grants unrestricted access
to other Facts of that kind. Actual participation follows Section 6.2. Participation permits the declared use of
immutable information, not modification or undeclared contractual results (Section 7.2).

### 6.2. Parameter Requirements and Lawful Fact Supply

At entry, the Operation receives ordinary host values representing lawfully supplied information (ADR-0067
Section 17). Every parameter requires a supply of its exact declared meaning; a Fact parameter requires lawful
participation of the applicable Established Fact. The relation must identify the source material and its exact
parameter coordinate, preserving multiplicity without arbitrary selection. One source may supply several
coordinates where permitted; equal types neither establish a relation nor require distinct sources.

Interaction–Operation Composition owns supply. For the inbound path defined here, the source is the complete
value or lawfully Established Fact resulting from the selected Lowering of the current Interaction. All external
Input supply passes through explicit Lowering, even without conversion. Its mappings and qualified IDL Binding
provide the correspondence (Section 6.3), with no second user-authored supply relation.

No independent internal Fact supply path is introduced. Restoration under ADR-0068 preserves Fact authority, not
supply authority; another supply path would require its own lawful Composition relation. ADR-0055 excludes other
pipelines' internal information. Information returned through an external application must again enter as external
Input. The parameter's value domain grants no search authority.

The actual material used must be the material whose use was established as lawful. Missing or unresolved supply
cannot be replaced by invented material, unrelated Facts or defaults. CRI may prepare relation information under
ADR-0077 but establishes no supply authority. Direct value supply is permitted; no independent relation broker or
dynamic lookup is required. The full Composition law remains with its owner.

A parameter may require a complete Composite Fact or collection value under ADR-0068 and ADR-0081. A lawfully
empty collection is a complete value, not unavailable supply. The declaration introduces no separate constituent
participation requirement or collection supply surface; independent Fact participation follows ADR-0068.

### 6.3. Lowering Formation and Operation Parameter Independence

Lowering forms complete candidates for Operation parameters under ADR-0067 Sections 7–11. Its explicit target
requirements (`parameter:Type` or `parameter:FactKind.coordinate`) identify the nominal parameter and resolved
value meaning without repeating the Operation signature; a mapping without conversion still declares a relation.
The Binding must match every target to one parameter by name and exact resolved type meaning, including Fact
Authority and Version where applicable. Lowering cannot add or redefine parameters. A missing or mismatched
parameter makes the Binding unlawful, not a change to the Lowering Definition.

For example, `left:Account.id` and `right:Account.id` address distinct targets of
`operation compare(left: Account, right: Account): ComparisonResult`. Both candidates must be complete. Equal
factual material under the same Fact Definition denotes the same Fact without merging the parameter
correspondences (ADR-0068). Whole-value targets such as `left:Long` and `right:Long` likewise remain distinct.

Formation and the applicable judgments through Fact establishment and supply follow ADR-0067 Section 17. Every
declared Lowering target must be formed completely and lawfully supplied before entry, even if the Realization
does not read that parameter. For the inbound path, Composition must establish one lawful supply for every
Operation parameter without conflicting sources.

Complete Lowering formation is not complete parameter coverage. A Lowering covering only part of the surface
may be complete but cannot satisfy the Operation's entry requirements.

Supply preserves the exact target correspondence of the actual Lowering application (ADR-0067 Sections
14.2–14.3). A lookup based on type, name or equal value cannot substitute for that correspondence.
External-presentation authority ends at lawful Core entry. Realization receives ordinary values rather than
Input or Lowering presentations, authority wrappers or implementation context.

### 6.4. Applicable Fact and Invariant Judgments

Lawful entry requires the applicable Composition and Binding, with complete supply under Sections 6.2–6.3. It
also requires the applicable Fact and Invariant judgments, as well as movement judgments where required. Fact
use must follow establishment under ADR-0067 Section 17. Successful Lowering alone is insufficient.

Operation declares the required information and relationships. It owns neither a separate entry judgment nor
the execution boundary of standing laws, and does not keep private copies of those laws. Statically discharged
obligations must remain satisfied, and required actual-value judgments must be preserved.

### 6.5. Minimum Input and Output Path

The minimal authoring path of ADR-0046 Section 9 preserves the information boundary of Section 5.4 and all
applicable inbound obligations (Section 6). In particular, external Input supply still requires explicit
Lowering. The outward path follows its owning laws (Section 7.4). Explicit Absence of a role does not waive a
required obligation.

For example, a `Long` source may supply a `Long` parameter without a conversion or synthetic Fact carrier:

```text
lowering CalculateLowering {
    amount -> value:Long
}
```

A `String` source may instead use an explicitly qualified parsing callable under the same law. Collection
values follow Section 6.2. Declared Fact targets require their complete factual surfaces and applicable
judgments. Combining sources into new information belongs to Operation Realization. The minimal path retains
explicit Lowering and introduces no inferred Fact or implicit selection. Nor does it introduce an Input
alternative Contract.

An empty parameter surface requires no supply or synthetic empty Lowering; all remaining obligations and selections
follow Composition.

## 7. Result Declaration and Outward Handoff

### 7.1. Declared Result Meaning and Actual Result Material

Producing actual result material does not establish the declared result. Fact authority establishes information as
Fact; result authority establishes that information as the result of a successful application of the declared
action. Neither type correspondence nor equal values alone establishes result attribution.

Returning an already Established Fact does not require new Fact Establishment merely because it is observed or
restored. A new candidate requires its applicable judgments even when its information equals an existing Fact (ADR-0068
Section 5.3). Neither path alone establishes the application's result authority, and no separate
user-authored formation or reuse mode is required. Sections 7.3 and 9.4 govern exact attribution.

For other eligible result values, the declared resolved meaning and constraints apply (Section 5.4); no additional
Fact or Invariant Contract is synthesized.

### 7.2. Result Authority and Completion Requirements

The declared result is the sole Operation-owned surface for factual information produced for contractual use.
A structured result may convey several pieces of information without introducing multiple result positions (Section
5.3). Constituent authority follows ADR-0068.

An action declaring `none` has no result material and cannot produce an additional contractual Fact through a
separate Operation-owned path. Applicable State and movement obligations may still apply.

Successful completion requires satisfaction of all applicable result-side judgments and movement obligations.
The owning Contracts and Composition govern their establishment boundaries, including the indivisible boundary
of ADR-0069 Section 16 where applicable. Realization verification does not replace required actual-material
judgments. Section 7.3 defines the Operation-owned completion meaning.

### 7.3. Successful Result and Failure Source Boundaries

Successful completion means that the action satisfies its applicable completion obligations, including every
judgment required for the present declared result. For `none`, the applicable completion obligations still
apply. A host return does not establish completion of an actual application. Neither Definition Establishment
nor Realization verification establishes it.

Operation grants result authority only on successful completion (`What Is Contract`, Sections 12.17 and 14).
The independently owned judgments and Composition determine whether its obligations are fulfilled; there is no
separate completion engine or verification pass repeating those judgments.

Refusal of a required judgment prevents success but does not itself establish that all applicable processing has
completed. Section 9.6 governs failure attribution and boundary completion under ADR-0057.

**Operation Occurrence Identity.** Every actual Operation application has an exact identity. Neither the
Definition nor a static application site identifies a particular application, and physical execution handles
do not determine that identity.

A fresh lawful entry begins a new occurrence, even when its parameters and results equal those of an earlier
application. Repeated computation within one semantic application, including re-evaluation or speculation,
does not create another occurrence. Computation sharing and equal results do not merge independent
applications. An Interaction that never reaches lawful entry creates no Operation occurrence (ADR-0063
Sections 4.5 and 6.5).

The exact application must remain distinguishable throughout its required semantic lifetime. Result and
Failure must retain their attribution, as must Diagnostic and resource accounting. Contractual order is
independent of scheduling and physical storage arrangements. The applied Definition and the actual Interaction
and Composition relations must remain attributable.

Operation introduces no new Budget or Capacity subject. Its identity law imposes no universal occurrence
object or globally persistent identifier. It requires no execution history or retry and recovery mechanism (Section
9.4).

Occurrence identity exists before completion. Established Occurrence Material arises only when a reliable
whole completion meaning has been established; each completed occurrence has one immutable completion meaning (Section
9.4). Later recovery or a changed World cannot rewrite it. Section 9.6 distinguishes established
completion from non-entry and outcomes that establish no completion. Successful `none` remains distinct from
unsuccessful completion. No additional Completion Contract or universal outcome carrier is introduced.

### 7.4. Result Handoff

The established result of a successful Operation is available for lawful consumption under Section 9.4.
Result authority does not confer outward authority.

Subsequent Publication and Output processing follow ADR-0058 and ADR-0059. Neither establishes Operation
completion nor repairs a failed result-side judgment. Their outcomes do not change an already established
Operation completion; the Interaction's outcome follows Composition.

## 8. Resolved Operation HIR

### 8.1. Complete Resolved Operation Meaning

Operation specializes Resolved Contract HIR under ADR-0071. The directly declared Operation subject identifies one
exact Operation Identity and resolved Version candidate coordinate. It expresses the complete resolved Definition
Meaning through the two determinants of Section 4.5, without a separate Definition Candidate subject.

**Resolved Parameter Meaning**

Exposes the entire ordered parameter surface and the complete resolved value meaning of every declared coordinate.
It includes exact references to separately owned meaning that determines a parameter's requirement, including a Fact
Authority and Version where applicable. A collection parameter retains its complete declared value meaning under
Section 6.2; no independent constituent participation requirement is inferred from its type.

**Resolved Declared Result Meaning**

Exposes the one declared result's complete resolved value meaning or Explicit Absence. The same exact-reference law
applies to present result meaning. Neither actual result material nor a second factual change surface belongs here.

Both determinants may expose complete meaning through exact producer-owned references under ADR-0071. Unresolved
source types are insufficient. Resolution and qualification evidence remains with its producer, not a Definition
determinant.

The Occurrence Basis Requirement is observable from Parameter Meaning and the common supply law of Section 6. The
Occurrence Identity and completion laws of Section 7 apply without redundant per-Definition fields. Any genuinely
Operation-owned application requirement must remain observable; the HIR contains no actual occurrence, actual basis
binding or judgment result.

For example, the following declaration has the resolved candidate meaning illustrated below. The notation is a logical
observation, not an IDL grammar or physical schema.

```text
operation transfer(source: Account, destination: Account, amount: Long): TransferResult

Operation Definition Candidate
    exact OperationDefinitionCandidateRef
    exact Operation Identity
    resolved Version candidate coordinate

Resolved Parameter Meaning
    source      Account
    destination Account
    amount      Long

Resolved Declared Result Meaning
    TransferResult
```

Each displayed type stands for its exact complete resolved meaning, not merely a name. Candidate resolution establishes
neither Definition nor actual factual authority. The generated realization interface remains a separate HIR product.

### 8.2. Operation References and Coordinates

Operation specializes the typed reference domains of ADR-0071:

```text
OperationDefinitionCandidateRef
OperationParameterRef
```

`OperationDefinitionCandidateRef` replaces the former nominal `OperationRef`. It designates one exact current resolved
Operation Definition Candidate at its resolved Version candidate coordinate, under the Identity law of Section 5.1.
It is not a separate reference to an Identity-only HIR subject. `OperationParameterRef` designates a direct parameter
by its exact owner reference and nominal coordinate (Section 5.2), not a host parameter index.

The authored designation and the resolved candidate reference are distinct. Resolution must identify the exact
Operation Identity in the applicable scope, with its declared parameter coordinates and result meaning.
Resolution must distinguish an absent target from an unresolved designation. Duplicate Identity is a separate
conflict. None establishes Explicit Absence of a reference. A resolved reference does not establish the
legality of the relation that consumes it.

The common Version candidate coordinate is sufficient to express Version meaning. No separate Result reference
domain is required. The sole declared result position is observed through its owning candidate and fixed role.
The deferred correspondence question for independent authored designations is recorded in Section 11.

Candidate references grant no established Definition or occurrence authority and cannot establish Required
Basis. Candidate reference observation and validity follow ADR-0071, including its post-Establishment
consumption law. Encoding remains Design.

### 8.3. Information Retention and Semantic Equality

The Candidate preserves the entire declared parameter surface, including order, multiplicity and completed coordinate
collisions. A complete but unlawful declaration is not an incomplete interpretation. For example:

```text
operation calculate(value: Long, value: Int): Long
```

Both parameter declarations remain observable, although their shared name cannot resolve to a unique
`OperationParameterRef`. Declaration legality is judged by the owning authority, not repaired during HIR formation.
Unresolved meanings remain subject to the common visibility law.

The resolved result distinguishes a present value meaning from Explicit Absence. A type's original spelling may be
erased from semantic meaning when its resolved meaning is preserved. Exact Authority, Version and semantic dependencies
must not be erased merely because host representations coincide. Provenance and qualification evidence retain their
owning boundaries under ADR-0071.

The following comparisons specialize the common equality law; none substitutes for current validity:

- Operation Identity compares the determinants of Section 5.1. Parameter names are not overload discriminators.
- Parameter Meaning compares the complete ordered relation between nominal coordinates and resolved value meanings,
  including declared multiplicity and collisions.
- Declared Result Meaning compares the complete resolved result meaning or Explicit Absence.
- Complete Definition Meaning preserves both determinants and the exact action identity. Versioned Definition Identity
  additionally distinguishes the Version coordinate under Section 5.6.

For example, exchanging `source: Account` and `destination: Account` changes Parameter Meaning but not Operation
Identity. Different Versions may have equal Definition content without being the same Versioned Definition. Reference
equality and equality of a complete consumer observation follow their own laws (ADR-0071 and ADR-0075).

### 8.4. Direct Relations and Role Selection

The HIR preserves exact direct semantic relations of parameter and result meanings, including separate coordinates
that refer to the same meaning. No relation broker or additional determinant is required.

Operation-local selections use the IDL Binding Candidate law of ADR-0071 Section 4.13. Selection is distinct from
both the Operation and selected Definition (Section 4.3). For Lowering, the Binding Candidate identifies the selection
under ADR-0067 Section 11.4; the selected Definition owns its target requirements and mappings. Binding qualifies
the exact Operation correspondence, while Composition establishes actual supply (Section 6). The Operation Candidate
does not need to carry Lowering mappings.

### 8.5. Resolved Operation HIR Semantic Protocol

The read-only Candidate Protocol of ADR-0071 applies to the Operation reference domains in Section 8.2 and the common
`ContractInterfaceRef`.

**Operation Definition Candidate Projection**

The complete observation exposes the exact current candidate, including its Identity and Version candidate
coordinate. Both determinants of Section 8.1 must be observable in full. Equality preserves the entire
observation under Section 8.3. It grants no established authority.

Operation specializes the following fine-grained Candidate projections:

**Operation Candidate Parameter Surface Projection**

Exposes the complete ordered parameter surface of the exact candidate. Each nominal coordinate includes its
reference where unambiguous. The observation preserves completed multiplicity and conflicts, including a
complete but unlawful surface whose colliding coordinates have no unique parameter reference.

Equality compares the exact candidate and the whole ordered surface, including multiplicity and exposed
reference correspondence. A consumer can inspect coverage without reading every value meaning. A complete
empty surface is legal under Section 5.5.

**Operation Selected Parameter Meaning Projection**

Exposes one exact `OperationParameterRef` and its complete resolved parameter meaning under Section 8.1, including
the value meaning and any declared participation requirement. Equality preserves the entire observation. A consumer
preparing a candidate relation can observe that parameter without reading unrelated parameter or result meanings. For
example, Lowering target correspondence requires the nominal coordinate and resolved type
meaning, including the applicable Fact Definition and Version. Preparing that correspondence grants no authority to
establish the Binding; its judgment consumes the appropriate Established meaning (Section 9.4).

**Operation Declared Result Projection**

Exposes the complete declared result meaning of one exact `OperationDefinitionCandidateRef`, including Explicit Absence
when declared. Equality preserves both the reference and the result meaning. No independent result reference is needed.

For example, a surface observation may expose the ordered coordinates `source`, `destination` and `amount`.
A supply relation claiming to cover the whole surface lacks coverage if it names only `source` and `amount`. In the
inbound path of Section 6.3, the selected Lowering must cover that surface, and each target must correspond to its
exact parameter. These observations do not themselves establish the Binding or actual supply. A separate
selected-parameter observation can expose the complete `Long` meaning of `amount`.

The common Candidate Protocol and ADR-0075 govern observation and reuse. Complete surface reuse requires
current closure over the entire membership, not merely validity of previously observed coordinates. After
Establishment, authoritative consumers use Section 9.4 under ADR-0071 Section 8.9.3. Logical observations do
not prescribe storage or Query boundaries.

### 8.6. HIR Seal and Declaration Legality Boundary

Under the Seal and coherent visibility laws of ADR-0071, a visible Operation Candidate must expose the
complete resolved meaning specified in Section 8.1. Its references must be exact and current. Recovery
placeholders and unresolved or unsupported required meaning cannot satisfy Seal. Seal establishes
completeness, not declaration legality.

Completed duplicate parameter declarations remain observable under Section 8.3 and are refused by the owning
judgment. Duplicate Operation identities remain conflicts; neither kind of conflict permits an arbitrary exact
reference. Independent complete Candidates may be visible while another declaration is unresolved, provided their
observation is coherent; this does not establish complete Interface membership.

Declaration legality has its own judgment. Neither Lowering Binding nor actual supply is judged by it; host
representability also retains its own judgment. An incompatible Lowering selection is not repaired in either
Candidate. Resolution or Seal failure retains its own attribution and does not create a Definition Refusal for
a judgment that did not enter (Section 9.6). Early verification and reuse follow the common laws without
changing judgment entry or ownership.

## 9. Declaration Establishment and Composition Boundary

### 9.1. Operation Declaration Legality and Owning Judgments

Operation Definition judgment applies the declaration laws of Sections 4–5 to one exact complete Candidate. It
judges the legality of the entire parameter surface and the admissibility of the declared parameter and result
meanings at the Core information boundary. This includes coordinate uniqueness, the prohibition of Generic
Operation declarations and the declared parameter and result shape under Section 5.5. Interpretation and
qualification are consumed as completed results; the Operation does not repeat their judgments or reinterpret
the underlying types.

Legal entry requires Section 8.6 and the exact Version Binding under ADR-0053 and ADR-0063. Any applicable
Basis of Section 9.2 is also required. Selection and actual supply are not prerequisites; nor are generated
interfaces or Realization. Each related judgment retains its owning authority, including Binding and the Fact
and Invariant judgments of Section 6. Host representability and Realization closure remain separate (Section 10).

A violation decidable from the complete Candidate requires no Established Fact Definition that is unnecessary
to that judgment. For example, a completed duplicate parameter name is unlawful regardless of whether the
referenced Fact Definitions can be established. Section 9.2 defines the Basis for the dependent judgment path;
a failed prerequisite must not be used to conceal a violation already decidable on a lawful independent path.
This distinction prescribes no physical judgment order. Operation Definition judgment does not prove existence
of a conforming Realization or successful completion for every input.

The two Operation-owned Definition results are:

```text
complete resolved Candidate
+ legal Operation Definition meaning
    -> Established Operation Definition

complete resolved Candidate
+ meaning that violates the Operation Definition law
    -> Operation Definition Refusal
```

Successful Establishment requires all applicable prerequisites, including Complete Basis where required. The entire
Definition is the minimum successful establishment unit; no parameter or result position acquires independent
authority. Section 9.6 governs unsuccessful results and attribution.

### 9.2. Established Dependencies and Required Basis Boundary

Operation Definition Establishment requires the exact Established Fact Definitions directly designated by its lawful
resolved Parameter Meaning and present Declared Result Meaning. A requirement belongs to the dependent Definition
judgment, not to each use of the same Definition. For each distinct required exact Fact Authority and Version, the
judgment instantiates the following requirement:

```text
requirement coordinate
    exact required Fact Definition

required meaning
    the designated Established Fact Definition
    with its exact Authority, Version and complete meaning

cardinality
    exactly one per distinct required Definition

permitted absence
    no
```

For `operation transfer(source: Account, destination: Account, amount: Long): Receipt`, the two Account parameters
require the same exact Established Account Definition when they designate the same Versioned meaning. The Receipt
result requires its exact Established Definition. Each declaring relation remains observable even when several
relations share a Basis requirement. The `Long` parameter creates no Fact Definition requirement.

A structured or collection value requires a Fact Definition as Basis only where its resolved meaning directly
requires that Definition. A referenced Composite's own constituent Basis remains Fact-owned under ADR-0068 Section
19.8; the Operation does not duplicate it. Actual collection supply retains the obligations of Section 6. No
result-position requirement is instantiated for `none`.

Where no Fact Definition is required, the Definition-time Required Basis Law and its corresponding Resolution,
Binding and Complete Basis are `NOT-APPLICABLE`. Completed compiler interpretation and qualification
dependencies alone do not create Contract Required Basis. Version Binding remains a separate prerequisite. An
ordinary resolved value type requires neither a synthetic Fact Definition nor an implicit Invariant (Section
5.4).

The common Required Basis and Applicability laws of ADR-0063 Section 8 apply. Each exact required Definition
must be currently and lawfully available for the dependent judgment. Structural substitution and Version
fallback are not permitted. Missing or inapplicable Basis prevents entry, not a second Definition Refusal.
Section 9.1 covers violations that do not require that Basis. This requirement law establishes neither actual
participation nor a separate Definition selection judgment; Binding and Composition remain independent.

### 9.3. Interface and Interaction Composition

A complete Established Operation Definition determines the information required at entry. The applicable Composition
establishes the exact selection, Binding, supply and entry relations under Sections 6–7. This ADR defines the
Operation's requirements for those relations, not the full Interface and Interaction Composition law.

**Occurrence-time Required Basis**

Parameter Meaning determines the reusable Basis Requirement Law. Composition instantiates it for the exact
application before entry. Each declared parameter has its own requirement under ADR-0063 Section 8.1. For a parameter
that declares an exact Fact
Definition, the requirement is:

```text
requirement coordinate
    exact declared parameter

required meaning
    one lawfully supplied Established Fact
    under the exact declared Fact Definition

cardinality
    exactly one

permitted absence
    no
```

For a parameter declaring another eligible complete value, the requirement is:

```text
requirement coordinate
    exact declared parameter

required meaning
    one Established source providing the complete value of the declared meaning
    under the exact lawful parameter correspondence

cardinality
    exactly one

permitted absence
    no
```

In the inbound path, the source for the latter requirement is the exact Established Lowering Occurrence whose
whole outcome is `Lowered`. Its complete candidate correspondence must provide the required value under the
applicable supply relation. Several parameter requirements may bind to that same Occurrence without merging their
correspondences. No synthetic Fact or separate value authority is required. For a Fact parameter, the applicable Fact
establishment and supply must concern the same information.
The requirements for `left: Account` and `right: Account` are distinct even when both are supplied the same Established
Fact. The correspondence to each exact parameter remains observable.

The common Required Basis and Applicability laws of ADR-0063 Sections 7–8 apply. Composition establishes one
applicable source per parameter and closure over the complete set in the same application context. Equal or
independently Established material from another application is insufficient. Incomplete, ambiguous or
inapplicable supply prevents entry without establishing an Operation Occurrence result (Section 9.6).

The Operation consumes these exact supply relations; it does not repeat their judgments. Earlier Input,
Canonicalization and Admission obligations remain with their respective authorities and Composition. Their material
need not be duplicated as independent Operation Basis merely because it contributed to supply. The exact applied
Definition and any determining applicability context must remain coherent with the actual entry and completion (Section
9.4). No separate entry judgment, Entry Material or Parameter Supply Material is required by this ADR.

For an empty parameter surface, the parameter-derived Occurrence-time Required Basis Law is `NOT-APPLICABLE`.
Its Resolution, Binding and Complete Basis are also `NOT-APPLICABLE`. Other applicable entry and completion
obligations are unaffected. The result-side obligations arise under Sections 7.1–7.3; actual result material
is not an entry prerequisite.

### 9.4. Established Operation Meaning and Legal Consumer Observation

Successful Definition Establishment produces one complete Established Operation Definition under ADR-0063 Section 4.3.1.
Its meaning is distinct from Resolved Operation HIR and from the established material of the generated realization
interface.

**Identity**

The exact `EstablishedOperationDefinitionRef` identifies the Definition under its Owning Operation Authority Binding
and Version Binding.

**Meaning**

Preserves both complete determinants of Section 4.5 and their required direct established relations. It includes the
direct relation to each parameter and the exact Established Fact Definition designated by a parameter or present result
where required by Section 9.2. Separately owned meaning may be observed through exact references. Sharing a Basis
source does not collapse distinct declaring relations or transfer Fact authority to Operation.

The Occurrence Basis Requirement remains observable from Parameter Meaning and the supply law of Section 6, as
in Section 8.1. It adds no Definition determinant. The Definition describes the requirement rather than the
actual application: actual parameter supply, Basis Binding and result material belong to the occurrence
boundary. Selections and Composition, as well as generated interfaces and Realization, retain their respective
owners. The Definition need not retain inverse relations to its consumers. Provenance remains separate.

**Established Reference Domains**

For its Definition, Operation owns the following Established reference domains:

```text
EstablishedOperationDefinitionRef
EstablishedOperationParameterRef
```

An Operation Authority owns one independently addressable Definition per Version (Section 5.6). The exact
Authority and Version Binding identify `EstablishedOperationDefinitionRef`; no Authority-Local Definition
Coordinate is required. The Owning Authority Binding is directly recoverable, not inferred from an Interface,
host declaration or physical containment. Identity conflicts and Version history follow ADR-0063 Section 6 and
ADR-0053.

`EstablishedOperationParameterRef` identifies a direct parameter through its exact
`EstablishedOperationDefinitionRef` and nominal coordinate. Declaration order remains part of Parameter
Meaning but does not replace coordinate identity. A parameter has no independent authority or Version. Its
relation requires no separate Definition Material. The single declared result position is observed through its
owning Definition without another reference domain.

Established references become observable only after coherent whole Definition Establishment; Candidate references
cannot be retyped as Established references. Distinct Candidates may correspond to the same Established Definition
through lawful Establishment or currently qualified reuse, without enduring one-to-one correspondence. The
Established meaning must be interpretable independently of source and originating HIR. The common reference and
representation laws of ADR-0063 Sections 6 and 11 apply: Authority and Version need not be duplicated outside
the Definition reference, and shared immutable backing may preserve meaning without transferring authority.

**Established Operation Semantic Protocol**

Operation specializes the read-only Established Semantic Protocol of ADR-0063 Section 11 using the reference domains
above:

```text
Established Operation Definition Projection
Direct Established Relation Projection

Fine-Grained Established Operation Projections
    Established Operation Parameter Surface Projection
    Established Operation Selected Parameter Meaning Projection
    Established Operation Declared Result Projection
```

**Established Operation Definition Projection**

Exposes one exact `EstablishedOperationDefinitionRef` and the entire Established Definition:

- Owning Operation Authority and Version.
- Complete Meaning.
- Direct established relations.

Equality preserves the whole observation. Consumers obtain the established declaration without reinterpreting HIR,
source or the generated host signature.

**Established Operation Parameter Surface Projection**

Exposes the entire ordered parameter surface of one exact Definition, including each `EstablishedOperationParameterRef`.
Established legality guarantees unambiguous coordinates. The surface may be empty under Section 5.5. Composition can
observe the complete supply requirement surface without reading every parameter's value meaning.

Equality preserves the exact Definition and its entire ordered parameter surface, including nominal
coordinates and reference correspondence. This observation supplies no actual parameter material or
established supply relation.

**Established Operation Selected Parameter Meaning Projection**

Exposes one exact `EstablishedOperationParameterRef` and its complete established parameter meaning under the
Meaning law above. The observation includes any declared participation requirement and the required direct
Established Fact Definition relations. Equality preserves the reference and entire exposed meaning. Lowering
Binding may use this observation to judge the exact target correspondence under Section 6.3. The Operation
does not supply the Fact-owned coordinate meanings that Lowering must observe under ADR-0068.

**Established Operation Declared Result Projection**

Exposes the complete declared result meaning of one exact `EstablishedOperationDefinitionRef`. A present
result includes the required direct Established Fact Definition relations where applicable; an absent position
is observed as Explicit Absence. Equality preserves the reference and entire exposed result meaning. Result
Composition and generated interface products may observe the declared obligation independently of unrelated
parameter meanings. This projection exposes neither actual result material nor successful completion or
outward Publication authority.

**Direct Established Relation Projection**

ADR-0063 Section 11.4 applies to Operation-owned direct established relations. HIR selections, established
Binding and Composition relations remain with their respective owners.

**Observation and Reuse**

Observation and current validity follow ADR-0063 Sections 11.5–11.7 and ADR-0074. Complete parameter surface
observation can establish coordinate absence; the Declared Result Projection can establish `none`. Neither
omitted observations nor unavailable material establish absence.

Equal value meanings do not equate distinct Versioned Definitions or parameter references. Currently qualified
reuse of a calculation observing only common value meaning must not substitute an old reference for the current
one. Reuse of a complete surface or relation observation requires closure over the current membership and order,
not merely the validity of previously observed coordinates. Dependent result validity follows Section 4.5;
reuse follows ADR-0063 Section 11 and ADR-0075.

**Established Operation Occurrence Material**

Operation establishes the completion meaning of its own actual application (Section 7.3). This requires independent
Established Occurrence Material under ADR-0063 Sections 4.4.1 and 7.6. Fact authority and Operation result authority
remain distinct even when an action returns the same Established Fact that it received.

**Identity**

The exact `EstablishedOperationOccurrenceRef` identifies one semantic application whose whole completion has been
established under Section 7.3. It is distinct from the Definition and parameter reference domains. The application
must remain distinguishable before completion for lawful attribution, without requiring a separate active-occurrence
Material or authorizing observation of an unestablished result. The reference creates no independent Version or
Authority; the applied Definition reference already determines the exact Version.

**Meaning**

Preserves the following meaning of the actual application:

- The exact applied Established Operation Definition.
- Attribution to its Interaction and applicable Composition. This records the actual relations required by the
  owning laws, not a new Interaction reference domain.
- The complete determining semantic basis under ADR-0063 Section 7.6. It includes the exact applicable Basis
  Bindings and their source material, with any determining context or law not otherwise fixed. The parameter
  supply correspondence of Section 9.3 must remain observable.
- Its established completion meaning, defined below.

A later lookup of the current Definition, World or supply cannot replace the actual attribution. Result
attribution preserves the exact result-side relations required by Sections 7.1–7.3 without acquiring their
judgment authority.

The whole completion meaning is:

- **`Successful`:** All applicable completion obligations have been satisfied. For a present declared result, the
  completion includes the exact lawfully established result. For `none`, it records Explicit Absence of that result.
- **`Unsuccessful`:** The entered application has reliably completed without satisfying its successful completion
  obligations, under Section 9.6. It grants no successful result authority and creates no additional Failure merely
  by recording this outcome.

Only a reliably established whole completion is observable as Established Operation Occurrence Material. No
completion may be synthesized for a non-entered or active application. The same restriction applies to
indeterminate outcomes and Crash (Section 9.6). A later independent outward failure does not change an already
established completion.

For example, a lawfully completed application of `operation add(left: Long, right: Long): Long` may have the following
semantic observation. The supplied values stand for their complete meanings and exact lawful supply relations.

```text
Established Operation Occurrence
    exact EstablishedOperationOccurrenceRef
    exact applied EstablishedOperationDefinitionRef
    exact Interaction and applicable Composition attribution
    complete determining semantic basis
        left -> exact lawful supply of 10
        right -> exact lawful supply of 20
    whole completion Successful
    established result 30
```

If the Operation has a Fact result, the completion observes the exact Established Fact and its result attribution.
It does not replicate the Fact's authority or require a new Fact when the result lawfully denotes an already
Established Fact. Equal information and equal computations do not equate the results' application attribution.

Established Occurrence meaning must be interpretable independently of originating HIR and physical
Realization. Exact references suffice to preserve attribution without duplicating upstream material or
intermediate computations. The material lifetime and representation laws of ADR-0063 Sections 9 and 11 apply;
necessary observations must remain available throughout lawful use, without requiring permanent execution
history. A stale or reclaimed reference must not resolve to another application. Reference knowledge alone
grants no access or Publication authority.

**Established Operation Occurrence Semantic Protocol**

The read-only Protocol of ADR-0063 Section 11 exposes the following occurrence observations:

```text
Established Operation Occurrence Projection
Direct Established Relation Projection
Operation Occurrence Completion Projection
Operation Established Result Projection
```

**Established Operation Occurrence Projection**

Exposes one exact `EstablishedOperationOccurrenceRef` and its complete Material as defined above. Equality
preserves the reference and the complete Material described above. It is available only for an Established
Occurrence under the applicable observation law.

The common Direct Established Relation Projection defined above applies to occurrence-owned direct relations as
well. Relations owned by other Contracts or Composition remain with their owners. No independent Parameter Basis
projection is required.

**Operation Occurrence Completion Projection**

Exposes the exact occurrence and its whole `Successful` or `Unsuccessful` completion meaning. It does not expose
unrelated Basis or result information. Equality preserves the occurrence reference and the exposed completion
outcome; equal outcomes alone do not identify the same application.

**Operation Established Result Projection**

Exposes the exact occurrence and its established declared result on successful completion, including Explicit Absence
for `none`. Equality preserves the occurrence reference and the complete exposed result meaning, including exact
Fact authority where applicable. This observation grants no outward claim authority. The single result position needs
no additional result reference.

For an `Unsuccessful` completion the successful Result Projection is unavailable, not an observation of
Explicit Absence. An unentered or incomplete application has no established completion to observe.
Indeterminate outcomes and Crash establish no synthetic completion (Section 9.6). Neither these outcomes nor
unavailable backing may be interpreted as success, refusal or `none`. Failure and Diagnostic observations
remain governed by their owning laws.

Occurrence projections follow ADR-0063 Sections 11.5–11.7. Joint observations must concern the same exact
application and determining context. Historical result equality does not establish current applicability or
permission for a new application. Reuse preserves independent completion authority and does not transfer result
attribution (Section 7.3).

### 9.5. Canonical Contract World Placement

The Canonical Contract World exposes complete Established Operation Definitions through Section 9.4 under ADR-0063
Section 10. Its consumer-specific closure must include the required direct Established Fact Definition relations.
Independent complete Definitions may be visible before unrelated work; visibility of one Operation proves neither
complete Interface membership nor established Composition or generated products. Partial World coverage does not
permit a partial Established Definition or entry by a consumer whose required closure is unavailable.

The relation states of ADR-0063 Section 10 apply. In particular, a declared `none` is valid absence;
unresolved result meaning is not. A future occurrence need not exist for the Definition to be complete.
Resolved HIR and provenance remain separate from Definition Meaning, and compiler products retain their own
boundaries. Actual parameter and result material belong to the occurrence-specific family under ADR-0063
Section 10.5, not the default Definition World.

World membership does not establish Policy membership or the Binding and Composition relations of an
Operation. World generation and physical location do not determine its Definition or occurrence identity. The
common World laws of ADR-0063 Section 10 apply.

World failure retains compiler attribution and does not revoke an independently Established Operation
Definition. Current Establishment is distinct from World visibility and durable Version-history publication (ADR-0063
Sections 6.9 and 10.6–10.8). Retained backing must be currently qualified. World changes or
reclamation affect availability, not the historical applied Definition or occurrence attribution.

### 9.6. Unsuccessful Operation Completion

Operation Definition Refusal belongs to Section 9.1. Non-entry and compiler failure follow ADR-0063 Section
4.7.2 and ADR-0074; failure of a prerequisite or a downstream product does not establish an Operation Definition
Refusal. World failure follows Section 9.5.

| Situation                                  | Operation meaning                                                                                   |
|--------------------------------------------|-----------------------------------------------------------------------------------------------------|
| Failure before lawful entry                | No Operation Occurrence.                                                                            |
| Refusal of a required judgment after entry | Successful completion is impossible; whole completion is not yet established by that refusal alone. |
| Reliable whole unsuccessful completion     | `Unsuccessful` under Section 9.4, without a successful result.                                      |
| Completion cannot be reliably established  | No Established Completion is synthesized.                                                           |

Failure attribution and the obligations of the active processing boundary follow ADR-0057, including its
Sections 4.3.3–4.3.7. Recording `Unsuccessful` neither duplicates nor replaces the owning Failure.
Indeterminate outcomes and Crash do not establish completion by themselves. Unavailable material grants no
dependent entry and does not revoke an established completion (Section 9.4).

## 10. Downstream Semantic Handoff

### 10.1. Generated Interface Correspondence

Generation consumes the required Established Operation observations of Section 9.4 and any other applicable
Established meaning. The generated Operation realization interface and external Interaction interface are
independent compiler products, each with its own HIR and established material. The former expresses the
Operation's Fact-only internal signature; the latter serves the external surface under ADR-0046. Neither
creates another Contract authority or Definition determinant.

The realization interface must preserve the exact Operation Definition and each nominal parameter's position
and meaning. Its result representation preserves the declared result meaning or Explicit Absence. Equal types
do not permit exchanging parameter coordinates. The Interaction interface preserves its own external
correspondence rather than replacing the internal signature.

Host representation eligibility is distinct from Operation declaration legality. A host restriction or signature
collision must not merge, redirect or redefine distinct Operation identities. Generation failure does not undo
Definition Establishment. The respective product designs govern formation, representation and Establishment
under ADR-0063 and ADR-0075.

### 10.2. Realization Correspondence

Realization compilation preserves the exact correspondence between the Established Operation Definition, qualified
generated realization interface and acquired user implementation. Equal signatures or computations cannot justify
substituting another Operation's Realization. Neither retained Candidate HIR nor a host artifact substitutes for
Established authority. Lawful use requires current product validity and the applicable Realization verification
under ADR-0073 and ADR-0075. Body-dependent knowledge cannot change the declared obligations or establish a
future occurrence's result.

## 11. Deferred Reference Question

If a consumer requires an independently authored Operation designation, its governing reference law must determine
whether a mismatch in parameter names or their correspondence to positions causes designation refusal. Section 5.1
already defines the identity-bearing signature. This ADR introduces no separate user reference surface.

## 12. Consequences

An action has independent declared obligations and Version without absorbing the Contracts selected for its
Interaction. Overloads are distinct Contracts, including those distinguished by result meaning. Independent authored
designations must identify the full declared signature rather than rely on host overload resolution.

The Fact-only boundary admits eligible resolved values without synthetic Fact carriers or Generic Operation
declarations. Explicit Lowering covers external supply; a single declared result surface excludes an independent
factual change channel. Operation result authority does not confer outward authority.

Independent Definition and generated interface products allow their respective meaning and validity to be judged
separately. Independent Occurrence Material preserves the exact completion and result attribution of each application
without requiring persistent execution history. The remaining Composition and Realization boundaries retain their
own authority (Sections 9.3 and 10).