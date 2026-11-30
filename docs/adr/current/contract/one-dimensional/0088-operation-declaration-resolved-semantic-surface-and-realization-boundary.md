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
- ADR-0074: Compiler Result, Explicit Unsuccessful Result, Recovery, and Observation Boundary
- ADR-0075: Compiler-Produced Material and Knowledge, Protocol-Mediated Consumption, Validity, Reuse, and Incremental
  Boundaries
- ADR-0077: Contract Relation Infrastructure — Relation Information Preparation, Source Candidates, and Coverage
- ADR-0079: Type Interpretation and Semantic Binding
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

The decisions recorded in Sections 1–5 concern the contractual foundation of Operation. The remaining headings reserve
work for subsequent design; they do not establish additional laws. Section 15 records the unresolved boundaries.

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
declared action. Equal results alone do not justify substituting one execution for another. Detailed entry, completion
and occurrence laws remain open (Sections 6–7 and 15).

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
    + Resolved Operation Signature
    → Operation Identity
```

The signature is the meaning declared in the IDL and resolved under the applicable laws, not a generated Java or Kotlin
method signature or JVM descriptor. Its precise identity determinants, including the role of parameter names, order,
types and result meaning, remain to be defined in Sections 5.2–5.5. This law does not adopt a host-language overload
resolution scheme.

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

### 5.3. Operation Result Position

### 5.4. Resolved Type and Value Meaning

### 5.5. Declaration Multiplicity, Order, and Explicit Absence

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

### 6.2. Parameter Requirements and Lawful Fact Supply

### 6.3. Lowering Formation and Operation Parameter Independence

### 6.4. Composite Fact and Constituent Observation

### 6.5. Applicable Fact and Invariant Judgments

### 6.6. Minimum Input and Output Path

## 7. Result Declaration and Outward Handoff

### 7.1. Declared Result Meaning and Actual Result Material

### 7.2. Result-Side Fact Formation and Change Proposal Boundary

### 7.3. Result-Side Establishment and Movement Boundary

### 7.4. Successful Result and Failure Source Boundaries

### 7.5. Publication and Output Presentation Dependencies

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

The contractual foundation in Sections 4–5 records the current decisions. The following work remains open; the unfilled
sections are reserved for that work.

- The precise resolved signature determinants of Operation Identity, the parameter and result domains, cardinality,
  order and absence, and unambiguous overload reference and invocation rules (Section 5).
- Factual participation, change meaning, supply and relation completeness, including the minimal Input/Output path
  (Section 6).
- Entry, result formation, completion, failure attribution, and the need for an independent occurrence identity or
  material (Sections 6–7 and 9).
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
of business computation terminology in ADR-0046 must not restrict the scope of the contractual action defined here.
These are follow-up amendments, not changes to those ADRs made by this draft. The full Interface/Interaction and Whole
Machine composition law, external Interaction interface generation, frontend formation algorithms, and body-dependent
MIR and backend design remain outside this ADR's detailed scope.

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