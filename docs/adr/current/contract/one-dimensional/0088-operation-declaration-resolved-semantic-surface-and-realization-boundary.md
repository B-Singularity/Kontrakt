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

ADR-0046 distinguishes the external Interaction surface from the Operation realization surface. This ADR concerns the
IDL Operation: its declared meaning, Resolved Operation HIR, establishment and legal consumption. The generated
Operation realization interface is a separate compiler product with its own HIR and established material. Its detailed
semantic design belongs to the corresponding product design, as does that of the generated external Interaction
interface.
This ADR defines the Operation meaning that those products and later Realization compilation may consume. Frontend
formation algorithms and the detailed compilation of user programs remain outside its scope.

Sections 1–7 define the contractual foundation, including the callable surface and the meaning of entry and completion.
Section 8 defines the resolved candidate surface and identifies the remaining protocol proposals. Sections 9–14 record
the agreed establishment and handoff boundaries and reserve the remaining work for subsequent design. Unfilled headings
establish no additional laws. Section 15 records the unresolved boundaries.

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

The Operation owns the declaration of the action, including the factual information required by its parameters and the
information it undertakes to produce as its declared result. Successful completion grants the declared result authority,
subject to the applicable judgments (Section 7; `What Is Contract`, Sections 12.17 and 14). This is distinct from
establishing a Fact or authorizing an outward claim.

The declaration is authored directly in the IDL. It does not select a separately authored Operation carrier. Its
resolved meaning is a Primary HIR Contract subject under ADR-0071 Section 8.2; resolution alone does not establish
authority. Operation is a Contract in its own right, not a one-dimensional role selected by the Manifest.

### 4.2. Interface and Interaction Scope

Interface and Operation have distinct obligations. The Interface defines the interaction surface, and each Operation
defines an action within that scope. Enclosing scope identifies where an action is declared; it does not absorb the
Operation's authority. Within the Interface, each Operation is the unit around which its Contract pipeline is composed
(ADR-0055). An external invocation requests that flow; it does not itself establish entry to the Operation Realization.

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
ADR-0046 remains a requirement, with Publication explicitly declared even when it authorizes all eligible material
(Section 7.5). The compiler must not invent a selection or a supply relation to make an otherwise incomplete machine
executable.

Lowering serves the selected Operation's pipeline by forming candidates for its declared Fact parameters. The Lowering
Definition fixes the Fact meaning of each target; its IDL Binding qualifies the correspondence to the actual Operation
(ADR-0067 Sections 7–11). Fact establishment and Invariant judgment precede the lawful use of those Facts where
required.
The Operation owns its parameter requirements, not their formation. Fact vocabulary membership, or observation of a
Composite constituent, does not grant independent participation or change authority (ADR-0068 Section 15).

### 4.4. Declaration and Realization Boundary

The action is declared independently of its realization. The user supplies a program that satisfies the declared action
through the generated Operation realization interface. That interface expresses the established Operation meaning needed
for implementation. It is a compiler product, not a second authored Contract or the source of authority (ADR-0046
Sections 5–7 and 14). Its own representation and establishment are distinct from those of the IDL Operation (Section
10).

**Operation Realization and the Closed Core**

Operation Realization executes within the Contract Core. The Realization axis also applies outside the Core; the axis
identifies a responsibility, not an information or authority boundary. Within the Core, implementation may use temporary
mutable data, helpers and eligible library operations. Their use must preserve the declared information and obligations.

The Realization may construct local information and combine it with its supplied values. Constructing an instance of a
Fact carrier for internal computation does not itself establish a Fact or require independent Fact establishment merely
for that use. The declared result remains the sole surface for factual information produced for contractual use (Section
7).

The Realization must not acquire information from live external sources or perform effects on external resources. Such
activity belongs outside the Core. Neither a dependency supplied by an external container nor an ordinary helper call
grants external authority (ADR-0073 Sections 5 and 9.8–9.9).

Framework integration and dependency injection belong to the external Interaction boundary or its external application.
The Operation Realization must not be managed or intercepted by an external framework. Registration, injection,
lifecycle management, caching or transaction annotations cannot establish a second execution or judgment path within
the Core. External technology may participate through the applicable external boundary under ADR-0073 Section 12;
it must not carry its authority into the Operation.

Attribution of Core code is subject to the completed type and declaration interpretation required by the applicable
compiler laws. A type, callable or annotation must have an exact, eligible meaning for its use. An eligible type alone
does not qualify all its operations or annotation effects. Host-language annotations whose effects are understood and
admissible may be used; annotations introducing external framework control or unverified executable reachability may
not. Unknown or open effects cannot be admitted merely because their source types resolve. The actual closure judgment
belongs to ADR-0073, including its ratification and realization verification rules. ADR-0084's 1D library interpretation
boundary does not impose a separate catalog-only restriction on user Realization.

The following distinctions describe the contractual boundary, not a prescribed runtime lifecycle:

| Meaning         | Contractual role                                                                    |
|-----------------|-------------------------------------------------------------------------------------|
| Invocation      | A request to perform the declared action in an Interaction.                         |
| Entry           | The lawful boundary at which the action may proceed under the applicable judgments. |
| Realization     | The implementation that satisfies the declared obligations.                         |
| Execution       | The actual performance of the realization.                                          |
| Result Material | Material produced by that performance for the applicable result-side judgments.     |
| Completion      | Satisfaction of the declared action's result obligations under those judgments.     |

Producing result material does not establish successful completion. Where the declared result requires establishment
under an exact Fact Contract, the applicable Invariant and movement judgments belong to completion itself. Failure of a
required judgment means that the
declared result has not been produced as such. The Fact, Invariant and movement authorities remain the owners of their
judgments. Operation grants declared result authority only on successful completion; Publication independently grants
outward claim authority, and Output governs its representation.

The declaration does not prescribe a single host call, sequential execution, purity, idempotence, transactionality or a
particular algorithm. Any such obligation must arise from an applicable law rather than the mere existence of an
Operation. Different realizations may use common implementation machinery if they preserve the obligations of each
declared action. Equal results alone do not justify substituting one execution for another. Sections 6–7 develop the
contractual meaning of entry and completion. Each actual Operation application has its own occurrence identity; the
need for separate Established Occurrence Material remains open (Section 7.4).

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

Operation Definition Meaning is the complete meaning of the action declared by the Operation itself. Operation Identity
and the explicit Version identify the Definition under Sections 5.1 and 5.6. Two determinants express its declared
obligations.

**Parameter Meaning**

Defines the declared parameter coordinates, their order and their resolved semantic requirements. This is the
Operation's
internal signature, not the external Input Presentation. Each coordinate expresses its factual participation requirement
without a second declaration. The lawful supply of material is a separate relation (Section 6).

**Declared Result Meaning**

Defines the result obligation independently of the material the Realization produces. All factual information produced
by the action for contractual use must be conveyed through this result. The applicable result-side judgments determine
whether the obligation is satisfied (Section 7).

A semantic reference required by either determinant contributes its declared meaning. Referencing an independent
Contract does not make the entire referenced Definition part of the Operation's own Definition. The Manifest's
selections and the meaning established by composition remain distinct. Source provenance, compiler generation,
generated host representation and implementation-dependent analysis are not Operation Definition determinants merely
because they are available to a consumer.

Definition determinants and judgment dependencies serve different purposes. For example, changing an applicable
Admission may change the legality of an Interaction without changing the Operation's own Definition. A consumer must
still validate the dependencies of its particular result under ADR-0075; unchanged Operation meaning is not proof
that every dependent judgment remains valid.

The directly declared Operation is itself the resolved Definition Candidate (Section 8.1). It needs no second HIR
subject to express that meaning. The Operation has its own Established Definition Material; the exact established
reference, protocol and judgment remain for Section 9.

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
collapse Contract identities. The authored reference law is defined below; host representation belongs to the separate
interface product design (Section 10).

Each overload is a distinct Contract. Two declarations with the same Operation Identity are not distinct overloads and
must not be merged or accepted as separate Operations merely because their manifests or implementations differ. Every
Operation reference and invocation must identify its intended action unambiguously. A newly added overload must not
silently redirect an existing binding to another action.

**Authored Operation Designation**

An independently authored Operation reference must use the full declaration form, including the `operation` keyword,
name, ordered named parameters with their types, and declared result meaning or `none`. The Interface Semantic Scope
must be determined explicitly by the applicable declaration or reference context. For example:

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

A relation structurally declared within its owning Operation need not repeat the declaration. This does not authorize
independent references by name alone. Whether a mismatch in authored parameter names or their correspondence to
positions must cause designation refusal remains to be confirmed. The exact grammar of qualification and invocation
correspondence remains open;
Section 8.2 distinguishes the authored designation from its resolved reference.

A difference in external Input alone does not imply a difference in the internal Operation signature. The two surfaces
remain independent under ADR-0046 Section 6. When selected one-dimensional Definitions differ, each applicable selection
retains its own meaning. Reuse of the remaining Definitions is subject to their binding and applicability laws, not to
name equality. No additional Input alternative Contract is introduced to accommodate overloading. Generic Operation
declarations
are excluded under Section 5.4. The existing Input value law is unchanged. Distinguishing multiple external Interaction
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
supplied meaning; it does not carry authority by virtue of its host type (Section 6). A Lowering target addresses a
parameter by its nominal coordinate and requires its exact Versioned Fact Definition to match under the Binding law
of ADR-0067. A shared name or host representation is insufficient.

### 5.3. Operation Result Position

The declared result is the information the action undertakes to produce on successful completion. The Operation declares
one result position or its Explicit Absence. A single result position may describe a scalar, structured or collection
value under the applicable type and Fact laws. Independent multiple result positions are not admitted. A structured
result need not be a separately declared
Composite Fact. Where it is one, the Composite must have its own factual meaning.

The presence or absence of the result position and its resolved meaning participate in Operation Identity. The declared
result must not be inferred from the program's return type or from the selected Output. The external Output governs
outward presentation, not the internal result obligation.

A present result must describe immutable factual information under Section 5.4. Where it declares an exact Fact
Definition, that Definition and the applicable judgments govern its establishment. For directly declared types, the
infiltrated factual meaning and constraints of Section 5.4 apply. Ordinary temporary computation within the Realization
remains permitted under Section 4.4.

### 5.4. Resolved Type and Value Meaning

**Operation has a Fact-only information boundary.** Its parameter and present result meanings must describe complete,
immutable information eligible for the Contract Core. This includes resolved primitive, text and structured values, not
only explicitly declared Fact carriers. Operation consumes the common Type Subsystem's resolved meaning rather than
maintaining an independent value inventory.

The resolved value must satisfy the applicable closed-value and information-completion laws. Its schema and constituent
meanings must be determined at compilation; the actual information must be complete before the applicable judgment and
remain stable through its use. Runtime determination of the value within that meaning is permitted. Open or recursive
value schemas excluded by the applicable law, mutable backing that can change observed information, and deferred
semantic determination are not admissible Core information. Deferred physical materialization of already determined
information is distinct from deferred determination (ADR-0068 Sections 5.1 and 6; ADR-0073 Section 5; ADR-0081).

A primitive or structured value may be factual information without a separately authored nominal Fact carrier. For
example, the following declaration does not require a `LongFact` carrier solely because its parameter and result are
`Long`:

```text
operation calculate(value: Long): Long
```

**Contract Infiltration.** An eligible Java or Kotlin type already defines factual value meaning and constraints on that
meaning. Under ADR-0073, Operation consumes the qualified, resolved meaning as infiltrated Fact and Invariant meaning.
For example, `Long` supplies its signed 64-bit integer domain; it does not supply an undeclared business constraint
such as a positive transfer amount.

This use creates no hidden Versioned Fact Definition, synthetic Fact carrier, implicit Invariant Contract or additional
establishment authority. An explicitly declared Fact or Invariant retains its own meaning and judgment. Interpretation
alone is insufficient to establish the lawful supply or result of an actual application. A collection of independent
Facts also requires a participation and supply law (ADR-0081; Section 6). ADR-0068 and ADR-0069 require reconciliation
with this use of infiltrated meaning (Section 15).

**Generic types and Operation declarations.** An Operation must declare fully resolved parameter and result meanings.
Fully resolved generic and structured types are permitted subject to the same eligibility laws. A Generic Operation
with its own type parameters, including one intended for later instantiation, is not admitted. Its signature
and applicable Contract meanings must be complete without a later choice by the caller. For example:

```text
operation sort(values: List<Long>): List<Long>
```

This does not restrict eligible generic helpers or compiler specialization of Realization. Neither changes the declared
Operation Identity or substitutes for a Contract judgment.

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

Each Operation owns exactly one explicitly declared Version Identity under the ownership and revision principles of
ADR-0053. No default or synthesized Version is permitted. A compiler generation, artifact version or fingerprint does
not become a user-declared Contract Version. The exact authoring grammar remains open.

A change in Operation Definition Meaning requires a new Version when it continues the same Authority. A change to a
selected Contract, a supply relation or a Realization does not by itself change the Operation's Version if its own
Definition Meaning is unchanged. Historical observations remain attributable to the meaning under which they were
established.

An ordinary change to the Operation name or identity-bearing signature creates a new Authority. Continuity across such
a change requires an explicit Kontrakt-aware revision and a new Version. Adding a distinct overload creates a separate
Authority. ADR-0053 governs revision history; similarity does not establish continuity or compatibility. Its ownership
and revision provisions require reconciliation with Operation (Section 15).

## 6. Factual Participation and Operation Handoff

### 6.1. Fact Vocabulary and Operation-Specific Participation

Fact vocabulary membership defines which Facts belong to the machine's declared vocabulary. Operation Parameter
Meaning determines which factual information the action requires. Actual participation is established through the
applicable supply relation (ADR-0068 Section 15; Section 6.2).

A parameter directly declaring an exact Fact meaning expresses the corresponding participation requirement for that
coordinate. The user need not repeat the same requirement in another declaration. This is a meaning of the IDL
declaration, not an inference from a host parameter type. It neither selects actual Fact material nor grants
unrestricted access to other Facts of that kind. Actual participation and parameter supply remain separately subject to
their laws.

Participation permits only the declared use of information. It grants no authority to modify established immutable
information or to establish undeclared results. The declared result is the sole surface through which the action
produces factual information for contractual use (Section 7.2).

### 6.2. Parameter Requirements and Lawful Fact Supply

In the established Fact-based entry path, the Operation receives ordinary host values representing lawfully
participating Established Facts (ADR-0067 Section 17). An applicable supply relation must identify the source material
and its exact parameter coordinate. All declared coordinates must be supplied, with the required meaning and
multiplicity preserved. A relation with multiple eligible sources must establish the required correspondence without
arbitrary selection.

A single source may supply more than one coordinate where the declared relation permits it. Equality of types does not
establish a relation or require that sources be distinct. A parameter's value domain is not a search domain granting
access to every matching Fact.

Interaction–Operation Composition owns the lawful supply of material to the Operation. The Operation declares the
required meaning, not its source. For Lowering, the explicit formation mappings and the qualified IDL Binding already
determine the target-to-parameter correspondence (Section 6.3). No second user-authored supply relation is required for
those targets. Other supply paths require their own explicit relations. A source may be:

- Eligible inbound information directly supplied without formation or conversion under Section 6.6.
- A Fact established through the current Interaction.
- An existing Established Fact available for lawful participation in that context.

The last case grants no general Fact lookup or repository authority. Supply preserves judgment–use correspondence:
the information actually used must be the information whose use is established as lawful. A missing or unresolved
supply cannot be repaired by inventing material, selecting an unrelated Fact or implicitly providing a default.

CRI prepares relation information under ADR-0077 where required. It does not establish Fact, participation or
composition authority. A lawfully established relation may be realized by direct value supply; no Operation-specific
relation broker or dynamic lookup is required. The authoring and binding laws for supply other than the qualified
Lowering path remain open, as does the complete Composition law.

### 6.3. Lowering Formation and Operation Parameter Independence

Lowering owns the formation of complete Fact candidates for the selected Operation's parameters. Its target syntax is
`parameter:FactKind.coordinate` (ADR-0067 Section 7). The Definition declares the nominal parameter requirement and
fixes its Fact meaning without repeating the Operation signature. The IDL Binding must match every declared target to
one parameter of the selected Operation by both name and exact Versioned Fact Definition. The Operation alone owns
its parameter surface; the Lowering declaration cannot add or redefine a parameter. Each target must be complete before
Core entry. Lowering cannot leave a factual coordinate for the Realization to fill.

For example, `left:Account.id` and `right:Account.id` address different formation targets for the parameters of
`operation compare(left: Account, right: Account): ComparisonResult`. Both candidates must be complete under the same
Fact Definition. If both candidates establish equal factual material under that Definition, they denote the same Fact
without losing either parameter correspondence (ADR-0068). A missing parameter or a different Fact Authority or Version
makes the Binding unlawful rather than changing the Lowering Definition (ADR-0067 Sections 8 and 11).

The handoff follows ADR-0067 Section 17: candidate formation, applicable judgments, lawful Fact establishment and
parameter supply are distinct obligations. Every declared Lowering target must be formed and lawfully supplied through
the qualified Binding, even if the Realization does not read that parameter. An Operation parameter need not be a target
of the selected Lowering, but any other supply must satisfy Section 6.2. The entire parameter surface must be supplied
without conflicting sources before lawful entry.

The correspondence must preserve the material established from each target of the exact Lowering application (ADR-0067
Sections 14.2–14.3). It is not a lookup by type, name or equal value. The end of external-presentation
authority is preserved. The Realization receives ordinary values at the corresponding parameters, not the erased
Input or Lowering presentation, authority wrappers or implementation context.

### 6.4. Composite Fact and Constituent Observation

Lawful participation of a Composite Fact permits observation of its constituent material within that Composite's
declared meaning. It does not authorize independent participation of an Atomic Fact merely because its material is
contained in the Composite or is equal to a constituent. Any independent participation or change requires its own lawful
relation (ADR-0068 Sections 15–16).

Explicit relations and aggregates between independent Facts belong to the Operation domain under ADR-0068 and ADR-0069.
They require lawful participation of the information on which they depend. Calculating an aggregate establishes neither
a new Fact nor a new standing Invariant. Collection type interpretation alone does not decide the eligible Fact
population, order, multiplicity or completeness of an independent participation relation.

A complete, finite collection may be supplied as a single structured value or as a collection of independently
participating Facts. The latter requires an explicit relation that determines its source domain, membership and
coverage. It preserves multiplicity and any semantically required order, and distinguishes a lawfully empty collection
from unavailable or incomplete supply. Operation retains only requirements it owns in its Parameter Meaning;
Composition owns actual supply. V1 consumes a lawfully supplied complete finite collection, not an implicit search of
all Facts. The precise declaration and binding vocabulary remains open.

### 6.5. Applicable Fact and Invariant Judgments

Declaring an Operation makes an action available; a request to perform it does not establish lawful entry. The
applicable composition law determines whether the required independently owned judgments and the Operation's
participation and supply obligations have been satisfied. In the Fact-based path, the required Fact, Invariant and
movement judgments and lawful establishment must precede the use of that information as specified by ADR-0067
Section 17. Successful Lowering alone does not establish entry; the qualified Binding and the applicable supply
obligations of Sections 6.2–6.3 must also be satisfied.

The Operation declares the information and relationships needed by the action. It does not perform the entry judgment,
repeat standing laws as private preconditions or own the execution boundary that realizes those laws. The applicable
Composition and compiler subsystems retain those responsibilities. Where an obligation is statically discharged, its
meaning must remain satisfied; where it requires an actual-value judgment, that judgment must be preserved in the
realized machine.

### 6.6. Minimum Input and Output Path

The minimal authoring surface remains governed by ADR-0046 Section 9. Explicit Absence of a role does not waive an
obligation required by the declared action. The Fact-only boundary of Section 5.4 applies to all parameters and present
results. Publication remains explicit, including in the minimal path (Section 7.5).

Direct Supply permits an eligible inbound value to cross into the Core without Lowering when no conversion or new
information formation is required. The applicable Input, Admission and Canonicalization obligations must have been
satisfied, and the source must be explicitly related to the exact parameter with the required resolved meaning.
External-presentation authority ends at the lawful Core entry boundary; it is not carried into the Operation.

For example, an inbound `Long` may supply a `Long` parameter without forming a synthetic Fact carrier. Parsing a
`String` into a `Long`, combining source coordinates into newly formed information or establishing a separate declared
Fact requires the applicable formation and judgment laws. Direct Supply is not a new transformation language.

No inferred Fact Definition, automatic Lowering, implicit selection or new Input alternative Contract is introduced.
A complete declaration and an executable Interaction remain distinguishable. Sections 7.1–7.5 govern the result and
outward boundaries. The exact Direct Supply authoring and binding laws remain open. The selected Lowering's
parameter correspondence follows Section 6.3.

## 7. Result Declaration and Outward Handoff

### 7.1. Declared Result Meaning and Actual Result Material

The declared result determines what the action undertakes to produce. Actual result material is what the Realization
produces for that obligation. Material production alone does not establish that the declared result has been produced
(Section 4.4).

Fact authority and result authority are distinct. Fact authority establishes information as Fact. Declared result
authority establishes that material is the result of the successful application of the declared action. Neither equality
of values nor correspondence of types alone establishes that relationship. The same distinction applies when an action
returns information that is already established as Fact.

Result attribution relates the exact Operation application to its lawfully established result. Merely observing or
restoring the same authoritative information does not require new Fact establishment under ADR-0068 Section 5.3.
Forming a new candidate does require its applicable judgments, even if its information equals a previously established
Fact. Neither case by itself establishes the new application's result authority. No separate user-authored reuse or
formation mode is required; the exact basis and consumer protocol remain to be defined.

For a result expressed through an infiltrated type, its applicable factual meaning and constraints govern the actual
material (Section 5.4). No extra Fact or Invariant Contract is synthesized for completion.

### 7.2. Result-Side Fact Formation and Change Proposal Boundary

The declared result is the sole Operation-owned surface for factual information produced by the action for contractual
use. A structured result may convey several pieces of information; this does not introduce multiple independent result
positions. Constituent material does not automatically acquire independent Fact authority.

The Kontrakt realization may form an internal Change Proposal from the result in accordance with the applicable Fact,
Invariant and composition laws. A Change Proposal is not a user-authored or user-observed Contract (ADR-0069 Section
16). Its internal formation belongs to realization and execution formation, not to the Operation Definition. The
Operation declares no independent additional Fact Formation obligation or result channel.

An action declaring `none` has no result material and cannot form an additional contractual Fact through a separate
Operation-owned path. Selected State and movement obligations may still apply. Successful completion without a result
position grants no authority to an invented result value. The Operation declaration requires no candidate wrapper or
Change Proposal carrier in the user implementation. Correspondence between the declared result and actual Realization
material remains subject to the generation and realization laws.

### 7.3. Result-Side Establishment and Movement Boundary

Where the declared result requires Fact establishment, the applicable Fact and Invariant judgments govern that
establishment. State and movement retain their independent authority. Composition determines which proposed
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

**Operation Occurrence Identity.** Every actual Operation application must have an exact identity and be distinguishable
from other applications, including concurrent applications of the same Definition with equal parameters and results.
The identity is distinct from the Definition Identity, the static application site and any physical execution handle.
Under ADR-0063 Sections 4.5 and 6.5, the same semantic application remains one occurrence even when its computation is
repeated, shared or optimized. Separate applications must not be merged because their results or physical computations
are equal.

An exact Operation Occurrence Reference must distinguish the application for its required semantic lifetime. Result,
Failure, Diagnostic and resource attribution use that distinction under their owning laws. Identity must not acquire
contractual ordering meaning from scheduling, worker assignment, allocation order or a physical address. This law
establishes no new Budget or Capacity subject, requires no universal runtime occurrence
object and prescribes no globally persistent identifier or physical encoding.

The result and completion must remain attributable to the exact application that established them. The applicable
meaning and context must remain coherent with the judgments that established it. Subsequent recovery or a change of
World does not rewrite an established outcome. Non-entry, successful completion with no result, unsuccessful completion
and an indeterminate outcome must remain distinguishable under ADR-0057 and ADR-0063. Crash remains distinct from an
established Failure. No additional Completion Contract or universal outcome carrier is introduced.

The precise occurrence reference coordinates, the need for separate Established Occurrence Material and the detailed
observation protocol remain open. No execution history, retry or recovery mechanism is prescribed here.

### 7.5. Publication and Output Presentation Dependencies

Publication consumes the authoritative Core exit material and grants outward claim authority under ADR-0058. Output
Presentation governs the representation of an authorized claim under ADR-0059. Neither establishes Operation completion
or repairs a failed result-side judgment. A failure in a subsequent independent outward judgment does not
retrospectively change an already established completion; the enclosing Interaction's outcome follows its composition
law.

Publication is mandatory as an explicit whitelist of material eligible for outward use. An explicit `all` selection
permits all material eligible under that Publication's applicable exit law; it is not an implicit default, permission to
expose arbitrary Core information or a bypass of Publication. Neither absence nor a failed Publication judgment permits
a direct Output path.

The IDL Output Presentation independently defines the actual outward shape. It may explicitly name an eligible scalar
type (`output Long`, in illustrative IDL notation) rather than require a synthetic named carrier. This declaration is
distinct from the internal
Operation result even when both use the same resolved type. Output may select only material authorized by Publication;
it is neither inferred from the Operation result nor required to expose all authorized material.

ADR-0058 and ADR-0059 require reconciliation for infiltrated factual results, explicit `all` and direct scalar Output
Presentation. The exact exit binding and the applicability of Publication and Output when a result position is absent
remain open. No new outward authority follows from the declaration of `none`.

## 8. Resolved Operation HIR

### 8.1. Complete Resolved Operation Meaning

Operation specializes Resolved Contract HIR under ADR-0071. The directly declared Operation subject identifies one
exact Operation Identity and resolved Version candidate coordinate. It expresses the complete resolved Definition
Meaning through the two determinants of Section 4.5, without a separate Definition Candidate subject.

**Resolved Parameter Meaning**

Exposes the entire ordered parameter surface and the complete resolved value meaning of every declared coordinate.
It includes exact references to separately owned meaning that determines a parameter's requirement, including a Fact
Authority and Version where applicable. A requirement for independent collection participation remains distinguishable
from an ordinary structured value.

**Resolved Declared Result Meaning**

Exposes the one declared result's complete resolved value meaning or Explicit Absence. The same exact-reference law
applies to present result meaning. Neither actual result material nor a second factual change surface belongs here.

Both determinants may expose meaning through exact producer-owned references rather than copy it. An unresolved
source type is insufficient. Infiltrated type meaning and constraints retain their existing owners (Section 5.4).
Evidence necessary for resolution and qualification remains lawfully available from its producer under the common
HIR rules; it is not an Operation Definition determinant.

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
Operation Identity in the applicable scope, with its declared parameter coordinates and result meaning. An absent
target, an unresolved designation and a duplicate Identity remain distinguishable; none is Explicit Absence of a
reference. A resolved reference does not establish the legality of the relation that consumes it.

The common Version candidate coordinate is sufficient to express Version meaning. The proposed observation model
requires no separate Result reference domain. The sole declared
result position can be observed through its owning candidate and fixed role. The parameter name and order consistency
condition for independent authored designations remains to be confirmed (Section 5.1).

Candidate references establish neither a Definition, Required Basis nor actual occurrence authority. ADR-0071 governs
current reference validity, observation and post-Establishment consumption. These logical domains prescribe no
physical layout, reference storage or encoding.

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

Parameter and result meanings retain their exact direct semantic relations. Two parameters of the same type remain
separate coordinates and may refer to the same resolved meaning without being merged. No independent relation broker
or Definition determinant is introduced.

Role selections retain the existing IDL Binding Candidate law of ADR-0071 Section 4.13. A selection at an
Operation-local
role remains distinct from the Operation's own Definition and from the selected Definition. Changing a selection does
not by itself change Operation Definition Meaning. For a selected Lowering, the Binding Candidate identifies
the selection under ADR-0067 Section 11.4. The selected Lowering's target requirements are resolved within its
Definition;
the actual Operation parameter correspondence is qualified by the applicable Binding judgment. The Operation Candidate
need not carry the Lowering mappings. Other source-to-parameter relations and the full Composition law remain subject
to their respective designs (Section 6.2).

### 8.5. Resolved Operation HIR Semantic Protocol

The read-only Candidate Protocol of ADR-0071 applies to the Operation reference domains in Section 8.2 and the common
`ContractInterfaceRef`.

**Operation Definition Candidate Projection**

The complete observation exposes the exact current candidate, its Identity and Version candidate coordinate, and both
determinants of Section 8.1. It does not grant established authority.

The following finer observation boundaries are proposed, pending explicit confirmation of the Protocol vocabulary:

**Operation Candidate Parameter Surface Projection**

Exposes the complete ordered parameter surface of the exact candidate, with nominal coordinates and their references
where unambiguous. It preserves completed multiplicity and conflicts. A consumer can inspect coverage without reading
every value meaning; comparison preserves nominal composition and order.

**Operation Selected Parameter Meaning Projection**

Exposes the complete resolved meaning of the exact selected parameter. It supports a candidate relation's resolution
against that requirement without reading unrelated parameter or result meanings. For example, a Lowering Binding
consumer needs the exact nominal coordinate and Versioned Fact meaning to qualify the target under Section 6.3.

**Operation Declared Result Projection**

Exposes the exact candidate's declared result meaning or Explicit Absence. No independent result reference is needed.

For example, a proposed surface observation may expose the ordered coordinates `source`, `destination` and `amount`.
A supply relation claiming to cover the whole surface lacks coverage if it names only `source` and `amount`. A selected
Lowering need not cover the whole surface; its targets must match their parameters under Section 6.3. These observations
do not themselves establish the Binding or actual supply. A separate selected-parameter observation can expose the
complete `Long` meaning of `amount`.

Each fine-grained projection is complete for its declared observation, not for the entire Definition. Equality of
content alone does not establish equality of an observation that includes an exact reference. Neither establishes
current validity.
Physical representation, Query boundaries and storage need not mirror these logical observation boundaries. After
Establishment, authoritative consumers use an appropriate established surface under ADR-0071 Section 8.9.3.

### 8.6. HIR Seal and Declaration Legality Boundary

The common Seal and coherent visibility law of ADR-0071 applies. A visible Operation Candidate must have a complete
resolved Identity, Version, parameter surface and result meaning. Its exact references must be valid for the current
generation. Recovery placeholders or unsupported required semantic meaning cannot stand in for a complete candidate.
Seal establishes completeness of interpretation, not Declaration legality.

A fully interpreted duplicate parameter coordinate remains observable under Section 8.3 and is refused by the owning
Declaration judgment. No exact reference may arbitrarily select a colliding coordinate. Unresolved type meaning cannot
be published as complete. Duplicate Operation identities must remain observable as conflicts, and a purported exact
candidate reference cannot resolve arbitrarily to either declaration. Recovery information grants no candidate
authority.

For example, a resolved `calculate(value: Long): Long` and `reset(): none` may be independently visible when their
own required meaning is complete, even if another declaration has an unresolved type. Their visibility does not prove
complete Interface membership. Independent formation or parallel scheduling must preserve the same coherent generation
and exact membership law; completion order determines no Contract identity or semantic order.

Declaration legality, Lowering Binding legality, actual supply and generated host representability remain separate
judgments. A complete but incompatible Lowering selection is subject to the applicable Binding judgment, not a repair
of the Operation or Lowering Candidate. An unsuccessful resolution or Seal retains its owning failure attribution; it is
not a Declaration refusal for a judgment that never entered. Early verification and reuse follow the common preservation
and validity rules without changing legal entry or the owning judgment.

## 9. Declaration Establishment and Composition Boundary

### 9.1. Operation Declaration Legality and Owning Judgments

### 9.2. Established Dependencies and Required Basis Boundary

### 9.3. Interface and Interaction Composition

### 9.4. Established Operation Meaning and Legal Consumer Observation

The IDL Operation has its own established material, distinct from its Resolved Operation HIR and from the established
material of the generated realization interface. This separation concerns the meaning and legal observation of each
product; it does not prescribe independent allocations or duplicate storage. The exact established material, references,
protocol and required judgments remain to be defined under ADR-0063, ADR-0071 and ADR-0075.

### 9.5. Canonical Contract World Placement

### 9.6. Unsuccessful Result and Failure Attribution

## 10. Generated Host API and Contract Compilation Boundary

This section concerns the handoff from the IDL Operation to independent generated products. It does not define their
own detailed representation laws.

### 10.1. Established Meaning as API Generation Input

Generation consumes legally observable established Operation meaning and any other applicable established meanings.
Neither a retained candidate HIR nor the host artifact may supply missing authoritative meaning. The required
observations
and exact dependencies of generation remain to be defined.

### 10.2. Generated Operation Realization Interface

The generated realization interface has its own HIR and established material as an independent compiler product. Its
signature must express the Operation's Fact-only boundary. The generated external Interaction interface is likewise a
separate product with its own HIR and established material; it serves the external surface, not the implementation
surface. These product boundaries do not introduce new Contract authorities or place the host representation among the
Operation's Definition determinants.

The formation and establishment laws, references, correspondence and protocols of the generated interfaces belong to
their respective designs. Product establishment must not be confused with Contract Establishment under ADR-0063.

### 10.3. Host Signature and Semantic Coordinate Correspondence

### 10.4. Host Representation Eligibility and Generation Failure

### 10.5. Generated Artifact Authority and Host Compilation Boundary

## 11. Handoff to Realization Compilation

### 11.1. Operation Declaration and Realization Correspondence

### 11.2. Contract World and Operation Body MIR Inputs

Once the relevant meaning is established, consumers needing Contract authority use the established Operation meaning
through its legal protocol or a lawful derivation of that meaning (ADR-0071). Consumers needing host representation or
member correspondence use the qualified generated interface product and the admitted Realization as appropriate. A host
signature is not a substitute for Contract meaning; the IDL HIR is not a substitute for established authority.

These boundaries do not require every MIR consumer or runtime execution to retain or repeatedly consult each upstream
product. The precise downstream observation and preservation requirements remain to be defined.

### 11.3. Declaration-Time Meaning and Body-Dependent Knowledge

### 11.4. Realization Verification, Execution Formation, and Backend Boundary

## 12. Determinism, Reuse, and Optimization Boundary

### 12.1. Current Validity and Coherent Observation

A demanded compiler product may be obtained from an existing artifact or material when it is qualified for current
reuse under ADR-0075. The compiler need not execute its production work again when the demand can be satisfied lawfully
from that result. Mere existence is insufficient. Work and materialization that are not required by an applicable
obligation or current demand need not be performed.

The independently defined Operation and interface products retain their own validity and equality conditions. A reused
artifact must not bypass required verification or a current judgment. These principles apply at both the Contract
compilation and the later Realization compilation boundaries.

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

Sections 4–8 record the current contractual decisions and distinguish the remaining candidate protocol proposals.
Sections 9–14 record the agreed establishment and handoff boundaries. The following work remains open. Unfilled
headings are reserved for subsequent design.

- Exact IDL grammar, Version authoring, qualification and invocation correspondence for the full Operation designation,
  including confirmation of parameter name and order consistency (Section 5).
- The complete Lowering Binding Establishment and its established observations under ADR-0067, and the remaining
  source-to-parameter authoring and composition laws for Direct Supply, other Fact supply and independent collection
  participation, including coverage, ordering and multiplicity (Section 6). The parameter-qualified Lowering target
  and correspondence laws are defined in Section 6.3 and ADR-0067; their detailed establishment and consumption
  protocols remain subject to the owning designs.
- Exact result attribution basis, occurrence reference coordinates, the need for independent Established Occurrence
  Material, and the detailed completion observation protocol (Section 7).
- Exact Publication `all` and scalar Output binding laws, including applicability when no result position exists
  (Section 7.5; ADR-0058 and ADR-0059).
- Confirmation of the fine-grained Candidate Protocol vocabulary of Section 8.5 and its precise consumer observation
  boundaries. The common HIR rules and the approved candidate meaning and reference domain remain applicable.
- Declaration establishment, owning judgments, Required Basis, applicability, composition, the exact established
  Operation material and references, the Established Semantic Protocol and World placement (Section 9).
- The exact Operation observations needed by the generated interfaces and their legal consumption boundary (Section 10).
  Detailed generated interface HIR, product establishment, host representation and correspondence laws belong to their
  separate designs.
- Realization correspondence, derived knowledge, downstream consumer requirements, V1/V2 reuse, security and independent
  conformance (Sections 11–13).

**Cross-ADR reconciliation.** ADR-0071 Section 4.5 describes Operation identity using the nominal handle alone; its
reference law and consumers must be reconciled with Sections 5.1 and 8.2. ADR-0053 Sections 3.2 and 3.4 require the
Operation ownership and revision law of Section 5.6. The Lowering target descriptions in ADR-0046 Section 6,
ADR-0071 Section 4.5 and ADR-0077 must distinguish the Definition's parameter-qualified Fact requirement from the
actual Operation parameter qualified by the IDL Binding under ADR-0067 Sections 7–11 and 17. The use of business
computation terminology in ADR-0046 must not restrict the scope of the contractual action defined here.

ADR-0068 Sections 4 and 6.1 distinguish Fact authority under an exact Versioned Fact Definition from type
interpretation.
ADR-0068 and ADR-0069 require reconciliation with the infiltrated Fact and Invariant meaning of Section 5.4, and their
participation and change laws must preserve the parameter and result boundary of Sections 6–7. Direct Supply requires
corresponding reconciliation of the Core entry law. ADR-0058 and ADR-0059 require reconciliation for infiltrated
results,
mandatory explicit Publication including `all`, and independently declared scalar Output. Publication authority is not
bypassed. The separate generated interface products require product-specific establishment laws consistent with ADR-0063
and ADR-0075, rather than an extension of Contract authority.
These are follow-up amendments or design tasks, not changes to those ADRs made by this draft. The full
Interface/Interaction and Whole Machine composition law, detailed generated interface design, frontend formation
algorithms, and body-dependent MIR and backend design remain outside this ADR's detailed scope.

## 16. Consequences

An action has its own declared obligations without absorbing the independent Contracts that govern its Interaction. A
participant may use a small surface while the machine retains the richer meaning needed to judge the action.
Implementations may be replaced or shared without redefining the declared action.

Overloading remains available without treating a shared name as a contractual relationship. Independent references
explicitly designate the full declared signature. Resolution still depends on the exact scope, resolved meaning and
absence of a conflicting Identity. That dependency must be accounted for by the relevant consumers rather than hidden
by host resolution or a physical identifier. Distinct naming is recommended to keep the declaration clear.

Operation boundaries retain immutable factual information, including qualified infiltrated type meaning and constraints.
The Closed Core permits eligible implementation techniques without allowing external framework control or new authority
paths. Fully resolved generic value types remain available without admitting Generic Operation declarations. A single
result surface avoids an independent factual change channel. Explicit Publication bounds the independently declared
Output Presentation.

The distinction between action identity, Definition Meaning, applicable obligations and implementation supports narrow
dependency boundaries and reuse without making those techniques sources of authority. The actual legality and
profitability of such reuse remain subject to the owning laws. Separate Operation and generated interface products
permit
independent reuse when their respective current validity conditions are satisfied. Independent Version and occurrence
identity preserve historical and concurrent application attribution without prescribing physical identity storage. This
Draft does not yet establish the complete Candidate or World protocol, nor the separate generated interface protocols.