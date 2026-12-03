# ADR-0058: Publication Contract, Explicit Outward Exposure Authority, and Core Exit Boundary

## Status

Accepted

## Date

2026-08-17

## Related

- `../../../../the-most-important-thing/what-contract-is.md`
- `../../../../todo/verification/kontrakt-verifier-implementation-plan.md`
- ADR-0088: Operation Declaration, Resolved Semantic Surface, and Realization Boundary
- ADR-0077: Contract Relation Infrastructure — Relation Information Preparation, Source Candidates, and Coverage
- ADR-0075: Compiler-Produced Material and Knowledge, Protocol-Mediated Consumption, Validity, Reuse, and Incremental
  Boundaries
- ADR-0071: Resolved Contract HIR Semantic Boundary, Deterministic Visibility, Lifecycle, and Reuse
- ADR-0068: Fact Contract, Explicit Immutable Core Information, Sameness, and Vocabulary
- ADR-0067: Lowering Contract, Explicit Source-to-Core-Fact Relation, Compiler-Derived Realization, and Core Entry
  Boundary
- ADR-0063: Contract Establishment, Identity, Applicability, and Composition
- ADR-0057: Failure Contract, Explicit Machine Failure, Attribution, and Realization Boundary
- ADR-0056: Governance Contract, Policy-World Control, and Selection Boundary
- ADR-0055: Whole Machine, Pipeline Composition, and Contract Concurrency
- ADR-0054: Policy Contract, Explicit Operating Modes, Self-Contained Contract Worlds, and Interface Binding Boundary
- ADR-0053: Version Contract, Sovereign Contract Revision History, and Realization Boundary
- ADR-0052: Capacity Contract, Explicit Safe Operating Memory Limits, and Realization Boundary
- ADR-0051: Budget Contract, Explicit Allowance, Contract-Scoped Resource Limits, and Backend Realization Boundary
- ADR-0050: State, State Transition, Explicit State Machine Manifest, and the State-Machine Axis
- ADR-0049: Flow Contract Processing — Fact, Invariant, Publication, and Output Presentation
- ADR-0048: Flow Contract Processing — Boundary Refinement and Core Entry
- ADR-0047: One-Dimensional Contract Presentations, Pipeline-Slot Selection, and Backend Realization Boundary
- ADR-0046: IDL-First Interface Contract Frontend, Generated Host Interface, and Operation Realization Boundary
- ADR-0045: Contract Pipeline Package Architecture, Explicit State-Machine Axis, and Compiler Realization Mirror

---

## 1. Context

A machine may know more than it is allowed to say. Establishment within the Contract Core does not confer outward
authority. An external adapter cannot decide what may cross either boundary.

The Operation declares its result independently of the Interface Output (ADR-0088). Publication connects the two
without requiring a shared representation or information surface.

```text
Interface Input
    -> Lowering
    -> Operation parameter supply

Established Operation Result
    -> Publication
    -> Output Presentation
    -> external adapter / realization
```

Lowering and Publication own corresponding formation boundaries, not necessarily inverse transformations.
Publication starts with established information rather than repeating inbound Canonicalization. This extends the
separation of factual meaning and public authority introduced in `What Contract Is` and ADR-0049.

---

## 2. Problem

A serializable return value may contain information that the machine is not permitted to expose. Host-language
visibility cannot determine outward authority or authorize changes to established information.

Selection alone cannot determine how an independently declared Output is formed. Requiring the Operation to return
the Output shape would couple its result to external presentation; an implicit mapper would hide the relation in
implementation. Publication must declare that relation without taking over the source or target authority.

---

## 3. Decision Drivers

- **Explicit formation.** The Operation Result and Output remain independent (Sections 4.1–4.6).
- **Outward authority.** Only declared formation is permitted; other Core information remains sealed (Sections 4.2–4.4).
- **Exact semantic dependency.** Definition meaning is distinct from the selection that supplies its context (Section
  4.16).
- **Implementation independence.** Host representation supplies no outward authority.
- **Determinism.** Publication preserves the meaning of each applicable formation (Section 4.14).

---

## 4. Contract Decision

### 4.1. Publication Is Outward Formation Authority

Publication is the Contract that declares the permitted formation relation from an established Operation Result to
independently declared Output information. Its relation determines both how the outward information may be formed and
the exact extent of its outward exposure authority.

```text
Established Operation Result
    -> explicit Publication formation relation
    -> formed Output information
```

The relation authorizes its designated source solely for the formation of its declared target. It does not grant a
separate right to expose the source. The information formed for the target is the outward-authorized material.

### 4.2. The Core Is Sealed Until Material Reaches Publication

No Core meaning becomes public merely because it has been established or can be reached by implementation.

Publication consumes only the established result of the applicable Operation (ADR-0088, Section 7). It cannot obtain
other Core information directly. If such information is needed for outward formation, it must first be lawfully
included in that Operation's result.

Within the result, information outside the declared relation remains sealed. No negative hiding rule is required.

This sealing concerns outward Contract authority. Diagnostic processing may observe Core material under its own Contract
without making that material public.

### 4.3. Explicit Formation Relation and Positive Authorization

The static formation relation explicitly designates the source, its Output target and how that target is formed.
The mappings constitute the positive authorization; no second whitelist is required.

For example, an Operation Result may contain `orderId`, `amount`, `currency`, `providerCode` and `internalRiskScore`.
An independently declared Output requires `id`, `total` and `currency`:

```text
orderId -> id
amount  -> total
currency -> currency
```

Only the three designated sources may be used for their respective targets. This example describes semantic
correspondence, not frontend syntax.

Formation follows ADR-0067 Sections 9–10 and consumes completed type and callable meaning from the Type Subsystem.
The same law applies to an explicitly declared Fact and to Contract Infiltration under ADR-0088 Section 5.4.
Publication owns neither independent conversion semantics nor the formation of new business information.

### 4.4. Publication Closes the Surface Before Output Presentation

A successful Publication forms the complete information required by the applicable Output under Section 4.6.1.
Output consumes that formed surface rather than selecting again from an unrestricted source. It retains its own
presentation authority but cannot extend the relation or recover sealed Core material.

### 4.5. Successful Result Publication Is Partial

Publication need not use the entire Operation Result. Its source designations may address the whole result value or
eligible information coordinates within it. Coordinate meaning and lawful observation remain with their owning
authorities.

A whole-value mapping is an explicit relation, not a wildcard. It permits use of the declared value meaning as a
whole, not arbitrary access to its host representation. Publication introduces no independent information traversal law.

A new Result coordinate receives no outward authority merely because it is added. Where the meaning of a whole-value
designation changes, the affected Definition and Binding must be qualified under Sections 4.9 and 4.16–4.17.

### 4.6. Source and Target Meaning

The IDL selection supplies the declared Operation Result and Output meanings. A designation addresses a whole value
or eligible coordinate under its owning law; Publication declares no additional source or target schema.
Section 4.16 defines the resulting Definition meaning independently of its Binding.

#### 4.6.1. Mapping Cardinality and Completeness

Each mapping forms one target from one designated source. The source may remain unused or occur in several distinct
mappings, but each required target must be formed exactly once. Repeated identical mappings are duplicates rather than
one mapping. Formation of a whole Output value cannot be combined with formation of its individual coordinates.

The relation must cover the complete target surface required by the selected Output. A coordinate whose value may
lawfully express absence still requires its mapping. No implicit relation, default or independently supplied constant
can complete the surface. A mapping cannot consume the target of another mapping; its source must resolve against the
Operation Result even when a target has the same name.

Joint formation does not authorize computation across multiple sources. The applicable callable and formation laws of
ADR-0067 Sections 7–10 govern each mapping.

### 4.7. Exact Actual Source Attribution

Publication may consume only the established Result lawfully supplied for its exact applicable exit under ADR-0088.
An equal value from another application cannot substitute for it. An already established Fact need not be
established again: the exact Operation Result supplies the source, not the Fact's existence elsewhere in the Core.
Section 5.10.1 defines the actual supply requirement.

### 4.8. Explicit Formation and Absence

Identical source and target meanings do not imply a formation relation. Where an outward formation is required, it
must have an explicit Publication relation. The absence of Publication supplies no implicit mapping.

An Operation with an absent result supplies no Result information for Publication. Publication cannot turn completion
into a result value or invent a value for a missing source. Where no outward formation is required, no synthetic empty
Publication is needed. Other role selections and obligations remain governed by their owning laws.

### 4.9. Publication Scope Comes from Existing Binding

The existing IDL role selects an independent Publication Definition (ADR-0046 and ADR-0047). It supplies the
interpretation context under Section 4.16.1. Publication declares no additional Operation or Policy World scope
and does not select an Output. Delivery routing and runtime selection belong to their respective authorities.

The Binding qualifies the exact selection in the applicable World under Section 5.9.4. Actual application follows
the authored Interaction exit and the supply law of Section 4.7, not runtime inference.

### 4.10. Publication Does Not Own Core Mutation or Re-entry

Publication forms outward information without establishing new Core meaning or revising the Operation Result. It
neither repeats another Core judgment nor feeds published material back into one. Its outcome cannot change an
established Operation completion (ADR-0088 Section 7.4).

Material that leaves the Contract Machine must gain authority through the receiving machine's inbound boundary
if it later enters a Contract Machine.

### 4.11. Diagnostic Meaning Is Separate

Diagnostic Evidence has its own observation and retention law. Its availability grants no outward authority (Section
4.2).

### 4.12. External Adapters Are Outside Publication Authority

External delivery follows Publication and Output Presentation (Section 6.4). Delivery failure cannot revise an
established Publication outcome. A Contract Machine governing that external work requires its own explicit boundary.

### 4.13. Inbound and Outbound Authority Remain Separate

Inbound and outbound authority are independent. Inbound processing establishes authority for external material;
Publication governs outward formation from the established Operation Result. Neither boundary requires a mirrored
stage or reverse transformation.

### 4.14. Publication Is Deterministic

For the same applicable Contract meaning and complete actual Basis, every valid execution must preserve the formation
meaning and its attribution. Neither runtime order nor external lookup can determine outward authority. Established
source meaning must remain unchanged through its use. The exact outcome and its determining relations remain immutable
once established; later judgments, Versions or Worlds do not revise them.

An incomplete or unlawful relation cannot be repaired through runtime selection. Malformed Publication declarations
are invalid at definition time.

### 4.15. Actual Application and Judgment

#### 4.15.1. Actual Contractual Obligation

An entered Publication application must satisfy the complete formation relation of Sections 4.1–4.6.1 for its
actual Result. Outward authority is established only by the successful whole outcome of Section 4.15.4.

#### 4.15.2. Required Meaning and Application Scope

One Publication Occurrence covers the entire formation relation for the exact Operation application of Section 4.7.
Individual mappings do not establish independent Occurrences. Section 5.10 defines the required Basis and application
identity.

#### 4.15.3. Judgment Criterion and Scope

Publication judges whether the declared formation relation is satisfied by the actual source information under the
applicable type and callable meanings. Its judgment covers every independently reachable mapping within that relation,
following the complete judgment law of ADR-0067 Section 15. The judgment consumes separately owned meanings rather than
repeating their judgments.

#### 4.15.4. Establishment and Outcome Meaning

Publication establishes one whole outcome for its completed Occurrence Judgment:

- **`Published`:** Every required mapping satisfies the declared formation law. The complete formed target information
  acquires outward authority.
- **`Refused`:** The Publication Judgment establishes that its formation requirement is not satisfied. Each refusal
  retains its attribution to the exact mapping and target under the applicable formation law.

Partial formation grants no outward authority. Refusal is determined by the established formation law, not by a host
exception alone. Judgment entry and the distinction between non-entry, unavailable observation and indeterminate
results follow ADR-0063 Sections 4.7.2 and 11.6.

`Published` does not establish external delivery, the Output's own judgment or completion of the Interaction. The
established outcome retains its attribution and remains immutable under Section 4.14. Section 5.10.3 defines the
complete Established Publication Occurrence Material.

### 4.16. Definition Meaning and Completeness

A Publication Definition Candidate owns the complete resolved meaning of its outward formation law. Its Definition
determinants are:

**Source Meaning**

Defines the Operation Result meaning required by the formation relation. A coordinate requires its nominal designation
and the complete meaning of its lawful observation. A whole-value designation requires the complete declared result
meaning. Operation information unrelated to formation is not a determinant merely because it belongs to the selected
Operation.

**Target Meaning**

Designates the exact selected Output Definition, including its Authority and Version, and defines its complete
information requirements for formation. The meaning of each eligible target designation determines coverage under
Section 4.6.1. Publication does not redeclare the Output's requirements or acquire its judgment authority.

**Formation Relation**

Defines the correspondence between designated sources and targets, distinguishing whole values from individual
coordinates. It preserves every declared mapping and its multiplicity under Section 4.6.1. Each mapping specifies direct
formation without semantic conversion or formation through a resolved callable. The latter preserves the explicit
placement of the source as receiver or argument and the meaning and order of its static arguments. The applicable
Formation Meaning follows ADR-0067 and the Type Subsystem, including any partiality and refusal law.
Section 4.15 defines the judgment criterion and scope.

**Application Requirement Law**

Defines the reusable `operationResult` requirement and its application scope under Sections 4.15.2 and 5.10.1.
Its actual Basis Binding and supplied Result belong to the application rather than the Definition.

Each determinant retains the exact separately owned meaning that determines it. This includes a required Authority,
Definition or Version relation and any meaning-determining refinement, bounds or Contract Law. A Basis relation
belongs to the determinant only where it determines that meaning; judgment prerequisites and interpretation evidence
alone are not determinants.

#### 4.16.1. IDL Context and Binding

The declared IDL selection supplies the source and target meanings needed to interpret the Publication Definition.
The determinants must be complete before the Candidate becomes Visible HIR (ADR-0071 Section 4.14). Interpretation
may use the declared selection before its Binding Candidate is complete (ADR-0071 Section 4.16), without requiring
whole Composition Establishment. The selection remains a separate Binding relation. Establishment cannot reconstruct
missing determinants from it, source syntax or backend behavior.

Several selections may use the same Publication Definition when their contexts determine the same complete meaning.
In particular, they must designate the same exact Output Definition. Every selection of one Authority and Version
must satisfy this consistency law. Neither discovery order nor a default context may determine the Definition.
Conflicting meanings require distinct Authorities or Versions rather than merging or implicit specialization.

An unselected declaration may remain source material. Without the required role and contextual meaning it cannot
become a complete Definition Candidate or Established Definition. ADR-0071 Sections 4.12–4.14 and the common frontend
and Composition laws govern selection and Candidate formation.

#### 4.16.2. Semantic Equality

Definition Meaning Equality requires equality of all four determinants under their applicable Producer-owned equality
laws. Matching coordinate names and host types cannot substitute for the required meanings. Equal computed values,
even computational equivalence over the entire source domain, do not by themselves establish Definition Meaning
Equality.

Independent mapping order, source provenance and physical mapping indices do not determine meaning. Order required
by an owning law, including callable argument order, remains significant. Interpretation preserves declared multiplicity
even when it violates Section 4.6.1; removing an illegal duplicate before judgment would change the Candidate's meaning.

Definition Meaning Equality is distinct from exact Definition Identity. Equality of a particular legal observation
does not establish equality of the whole Definition, current validity or reuse eligibility. ADR-0063 Section 11 and
ADR-0075 govern these distinctions. Section 5.8.4 defines the Candidate observations; Section 5.11 defines the
Established Semantic Protocol.

### 4.17. Definition Identity and Version

Each independent Publication Authority declares exactly one Version Identity under ADR-0053. The Authority and Version
identify one complete Definition Meaning under ADR-0063 Section 6. Different Authorities retain their identities even
when their formation meanings agree. Source position, host object identity and physical hashes do not establish that
identity.

A change to any Definition determinant requires a different Version Identity. An exact referenced Definition or Version
is subject to the same law where that reference determines the Publication meaning. A change of the designated Output
Authority or Version changes Target Meaning even when its information requirements agree. Changes to unrelated Operation
information, independent mapping order, equivalent import spelling or realization do not require a new Version when the
complete Definition Meaning remains unchanged.

A new selection must still qualify its own Binding. Unchanged Definition Meaning does not establish the validity of a
new application or permit an old Binding to be reused without current qualification.

---

## 5. V1 User Authoring API and Canonical Publication Material

### 5.1. Frontend Discipline

V1 uses a separate declaration-only DSL selected by the IDL `publication` slot. It declares formation rather than
a host carrier or user mapper.

Publication declares its own Version under Section 4.17. Examples omit Version only to illustrate syntax; no
implicit Version is supplied. Its spelling follows the common frontend law.

### 5.2. V1 Publication Source Grammar

Each relation uses `source -> target` or `source -> target : method`, as in the Lowering DSL (ADR-0067 Section 7).
The source and target positions identify their respective information surfaces through the selected Operation and
Output.
An individual coordinate is designated by name; a whole value is designated by its declared type. A type designation
refers to the existing meaning rather than declaring a new type requirement.

```text
publication DepositPublication {
    accountId   -> id
    amountMinor -> amount
}
```

An explicit callable may form the required representation:

```text
import java.lang.Long

publication ReferencePublication {
    transactionId -> id
    transactionId -> referenceText : Long.toString(transactionId, 16)
}
```

Callable formation follows ADR-0067 Sections 7–10. The application designates its one source exactly once as receiver
or argument. Remaining arguments are literals or statically resolved constants with complete meanings. The callable
must be exactly qualified; imports do not relax that law. No implicit argument or default is supplied.

Where the applicable declared meanings admit whole-value formation, the same grammar applies:

```text
publication CalculatePublication {
    Long -> Int : Long.toInt()
}
```

This example illustrates the whole-value syntax; the conversion is lawful only under the applicable resolved
Type and Formation laws. A whole value may also form a named target (`Long -> total`), or a coordinate may form a
whole value (`accountId -> Long`). A direct whole-value relation such as `Long -> Long` requires no identity callable.
All such designations remain subject to the owning information-surface laws. There is no separate whole-value keyword.

Omitting the callable declares formation without semantic conversion under ADR-0067 Section 9. Matching names or types
never supply a missing mapping. Section 4.6.1 governs cardinality and complete target formation.

### 5.3. IDL Binding

The interface IDL selects one exact Publication source symbol through the existing Publication slot.

```text
operation deposit(command: DepositCommand): DepositRecorded {
    manifest {
        flow:
            input       DepositInput
            lowering    DepositLowering
            publication DepositPublication
            output      DepositOutput
    }
}
```

The declaration does not repeat the Operation, Output or Policy World. Interpretation follows Section 4.16.1;
Binding follows Section 5.9.4. Policy World composition syntax remains with its owning frontend.

### 5.4. Positive Authorization in Source

Only an explicit formation relation grants outward authorization. There is no separate publish command, negative
exclusion rule or material wildcard. A whole-value relation follows Section 4.5.

### 5.5. Source Resolution

A source designation resolves against the declared Result Meaning of the selected Operation under Sections 4.5–4.9.
Coordinate and whole-value designations must resolve unambiguously under the applicable declaration and type laws.
Host accessibility cannot supply a missing designation.

### 5.6. Target Resolution

A target designation resolves against the selected Output's declared meaning under Sections 4.6 and 4.9. Neither host
naming conventions nor type compatibility can supply a missing formation relation. The target surface is interpreted
completely so the owning Judgment can determine coverage.

### 5.7. Completed Semantic Interpretation

Completed interpretation preserves the determinants of Section 4.16, including every declared Mapping occurrence.
Resolution must not repair an unlawful relation. Candidate completeness and its handoff follow Section 5.8;
Definition legality follows Section 5.9.

### 5.8. Resolved Publication HIR

Publication specializes the Resolved HIR Candidate Protocol of ADR-0071 Section 8.9. Its Definition Candidate exposes
the
meaning determined by Section 4.16. The IDL Binding Candidate identifies the exact selection of that Definition.

#### 5.8.1. Candidate References

Publication defines two typed reference domains:

```text
PublicationDefinitionCandidateRef
PublicationIDLBindingCandidateRef
```

`PublicationDefinitionCandidateRef` designates one exact current Definition Candidate of a Publication Authority at its
resolved Version candidate coordinate (Section 4.17). No additional Definition coordinate is required. Selecting the
same Definition from another Operation does not create a new Definition Identity.

`PublicationIDLBindingCandidateRef` designates one exact Operation-local Publication selection. Each selection retains
its own Binding Candidate even when several selections designate the same Definition. The typed domain preserves the
Publication role without an independent role coordinate.

Source and target designations use the semantic references of their respective producers. The single declared Result
position is observed through the Operation Declared Result Projection of ADR-0088 Section 8.5. Where a source
designation addresses a declared Fact coordinate, it uses `ResolvedFactCoordinateRef` under ADR-0068 Section 19.3.
The corresponding Fact Kind remains identified by its `FactDefinitionCandidateRef`. Output owns the designation of its
required
information surface; its corresponding reference and observation laws remain ADR-0059 work (Section 8).

An individual Mapping is part of the Definition rather than a separately identified Candidate. The target-qualified
observation in Section 5.8.4 identifies the relevant portion of the declared relation without an independent Mapping
Reference. Provenance can distinguish repeated declarations under ADR-0071 Section 10.

#### 5.8.2. Complete Definition Candidate Meaning

The Candidate exposes all four determinants of Section 4.16 in resolved form. Separately owned meaning is
available through the exact reference and legal observation of its producer.

**Source Meaning**

Preserves each required Result designation and its resolved meaning. The identity of the selecting Operation is
not itself a determinant merely because it supplies context.

**Target Meaning**

Preserves the exact selected Output Candidate relation, including its Authority and resolved Version. The complete
required information surface remains observable independently of the mappings, including any unmapped coordinate.

**Formation Relation**

Preserves the complete meaning of each declared Mapping under Section 4.16, including its multiplicity. For example,
three completely interpreted declarations may designate the same source and target with two distinct formations:

```text
transactionId -> referenceText : Long.toString(transactionId, 10)
transactionId -> referenceText : Long.toString(transactionId, 10)
transactionId -> referenceText : Long.toString(transactionId, 16)
```

The first meaning occurs twice and the second once. Neither is discarded nor given precedence. Missing target
formation and mixed whole-value and coordinate formation likewise remain as declared for the Definition Judgment.
Physical sharing is permitted if multiplicity remains observable. Section 4.16.2 governs order.

**Application Requirement Law**

Preserves the reusable requirement of Section 5.10.1 for the entire relation, not an actual Basis Binding or Result.

#### 5.8.3. Publication IDL Binding Candidate

A Binding Candidate identifies the exact `OperationDefinitionCandidateRef` and the selected
`PublicationDefinitionCandidateRef`. No additional qualifier is required. The Output selection supplies Target
Meaning under Section 4.16.1 rather than another Binding component.

Consistency under Section 4.16.1 applies to the complete current set of relevant selecting contexts. Agreement among
previously observed contexts is insufficient if the set has changed or is not known to be complete. A new selection
must contribute its meaning even if the earlier Definition content is unchanged. Coverage follows ADR-0077
Section 7.3 and ADR-0071 Section 15.

Conflicting contextual determinants cannot form one exact Definition Candidate or several Definitions at the same
Authority and Version. Unlike an unlawful but completely interpreted Mapping relation, such a conflict lacks a
unique resolved target. Section 4.16.1 also governs unselected declarations.

#### 5.8.4. Resolved Publication HIR Candidate Protocol

The reference domains of Section 5.8.1 support the following observations under ADR-0071 Section 8.9:

**Publication Definition Candidate Projection**

Exposes one exact `PublicationDefinitionCandidateRef`, its Authority and resolved Version candidate coordinate. The
complete meaning of Section 5.8.2 must be available through this observation. Necessary qualification evidence retains
its own boundary under ADR-0071; it does not become a fifth Definition determinant.

Definition Meaning Equality follows Section 4.16.2. Equality of the complete observation also preserves its exact
subject and exposed reference correspondence. Sharing Definition content does not identify separate Candidates.

**Publication IDL Binding Candidate Projection**

Exposes the complete selection relation of Section 5.8.3:

```text
Publication IDL Binding Candidate Projection
    exact PublicationIDLBindingCandidateRef
    exact selecting OperationDefinitionCandidateRef
    exact selected PublicationDefinitionCandidateRef
```

The typed reference domain expresses the role; Section 5.8.3 defines the complete relation. Equality covers that
relation, not the selected Definition's Formation Meaning or Output compatibility.

**Publication Mapping Surface Projection**

Exposes the complete declared source-to-target relation of one exact `PublicationDefinitionCandidateRef`. Each pair
retains its resolved designations and the number of declared occurrences, irrespective of how those occurrences form
the target. The projection supports coverage-related work without requiring observation of every Formation Meaning.
Complete coverage still requires the independently declared Target Meaning of Section 5.8.2.

**Publication Selected Mapping Meaning Projection**

Observes all declared Mapping Meanings for one exact target within the Definition:

```text
exact PublicationDefinitionCandidateRef
+ exact resolved target designation within its Target Meaning
    -> complete declared Mapping meanings for that target
```

The observation distinguishes whole-value targets from coordinates and preserves all Mapping Meanings under Section
5.8.2, including equal occurrences.

An eligible target may have zero, one or several declared mappings before judgment. Zero is a complete observation of
non-formation for that target only when the designation resolves exactly and its entire Mapping observation is
available. An unknown target or an unavailable observation is not such an absence.

The two Mapping projections deliberately expose different extents of meaning. For the relation example in Section
5.8.2, their respective contents may be observed as follows:

```text
Publication Mapping Surface Projection
    Definition P
    transactionId -> referenceText
        multiplicity 3

Publication Selected Mapping Meaning Projection
    Definition P
    target referenceText
    transactionId -> referenceText : Long.toString(transactionId, 10)
        multiplicity 2
    transactionId -> referenceText : Long.toString(transactionId, 16)
        multiplicity 1
```

`P` denotes the exact Definition Candidate. The designations and callable expressions abbreviate their resolved
meanings in this example; the Protocol does not return unresolved source text. The counts illustrate semantic
multiplicity rather than required storage fields.

Equality of a Mapping Surface observation covers the entire declared relation of designations and its multiplicity.
It does not compare the complete Formation Meaning of each occurrence. Equality of a Selected Mapping Meaning
observation covers the exact target and all of its declared Mapping Meanings with their multiplicity. Both comparisons
preserve the applicable subject and reference correspondence under ADR-0071 Section 9.

Changing a static argument may leave Mapping Surface content unchanged while changing a selected Mapping Meaning.
Adding a required Output coordinate may change Target Meaning without changing either Mapping observation. Coverage
cannot be inferred from unchanged mappings. Reuse follows ADR-0071 Sections 15–17.

**Publication Selection Projection**

The exact Operation is the subject of the Publication selection observation under the common role selection law of
ADR-0071 Section 8.2. It exposes one of the following states:

```text
Publication Selection Projection
    exact OperationDefinitionCandidateRef
    Selected
        exact PublicationIDLBindingCandidateRef
```

```text
Publication Selection Projection
    exact OperationDefinitionCandidateRef
    Explicit Absence
```

Equality covers the exact selecting subject and the complete selection state. A selected state includes the exact
Binding Reference. Explicit Absence observes non-selection without creating a Binding Candidate. It cannot be inferred
from missing or
unresolved selection, competing selections or unavailable observation. The absence observation does not establish that
Publication may
lawfully be omitted from the Interaction.

#### 5.8.5. HIR Seal and Establishment Handoff

HIR Seal follows ADR-0071 Section 4.8. Publication requires the complete determinants of Section 5.8.2 and contextual
consistency under Section 5.8.3. Each Binding must designate a referenceable Definition; observations must agree
within the coherent HIR scope.

Complete but unlawful Mapping relations remain subject to the Definition Judgment. Incomplete Source or Target
Meaning and incomplete callable interpretation cannot supply a complete Candidate. Explicit Absence of the declared
Result or of the required Output selection supplies no corresponding determinant. Such absence is not an unresolved
selection and cannot be replaced with a fictitious empty surface. Section 5.8.3 governs contextual conflicts.

Early static verification may perform the Definition Judgment once its lawful entry requirements are met. An already
lawfully performed check need not be repeated. A prior failure in interpretation does not establish a Definition
Refusal for a judgment that never entered.

Handoff follows ADR-0071 Sections 7 and 8.9.3. Seal does not satisfy the authoritative prerequisites of Section
5.9.2. Independent Candidate isolation follows ADR-0071 Section 6; it cannot conceal a conflict among contexts
selecting the same Definition.

### 5.9. Publication Definition Establishment and Binding

#### 5.9.1. Definition Judgment and Result

Publication Definition Judgment determines whether a complete Candidate satisfies Sections 4.3–4.9 and 4.16.
It judges the declared use of completed type and callable meaning. A lawful partial formation may still fail for an
actual value; neither proof of universal success nor a conforming Operation Realization is required for Definition
Establishment.

Legal entry follows Section 5.8.5 and the Version Binding law of ADR-0053 and ADR-0063 Section 6.3. Required Basis
follows Section 5.9.2. A violation decidable independently of an external Established Definition does not require
that Definition as a prerequisite. For example, a repeated target is unlawful even if its source Fact or target
Output cannot be established. This requires no separate physical judgment order.

```text
complete resolved Candidate
+ legal Publication Definition meaning
    -> Established Publication Definition

complete resolved Candidate
+ meaning that violates the Publication Definition law
    -> Publication Definition Refusal
```

Successful Establishment requires all applicable prerequisites and establishes the whole Definition. No individual
mapping acquires separate authority. A Definition Refusal concerns the declared law rather than an actual `Refused`
outcome. Failed prerequisites must not conceal a violation already decidable on a lawful independent path. Non-entry and
indeterminate judgment results follow ADR-0063 Section 4.7.2.

#### 5.9.2. Definition-Time Required Basis

Publication requires the exact Established Output Definition designated by its Target Meaning. The Output's own
Establishment supplies the authoritative requirement that Publication must form; Publication cannot establish that
requirement on its behalf. For the dependent Definition Judgment, the requirement is:

```text
requirement coordinate
    requiredOutputDefinition

required meaning
    the exact Established Output Definition designated
    by the complete Publication Target Meaning

cardinality
    exactly one

permitted absence
    no
```

Where Source Meaning directly designates a Fact Definition or its owned coordinates, Publication also requires that
exact Established Fact Definition. Each distinct required Fact Definition instantiates one requirement:

```text
requirement coordinate
    exact required source Fact Definition

required meaning
    the designated Established Fact Definition
    with its exact Authority, Version and complete meaning

cardinality
    exactly one per distinct required Definition

permitted absence
    no
```

Several coordinates of the same Fact require only one Established Definition as Basis; their source relations
remain distinct. A directly designated whole Fact likewise requires its exact Definition. General values create no
synthetic Fact requirement. Constituent requirements remain with ADR-0068 Section 19.8.

A separately owned Contract Law contributes another Definition-time requirement only where its owning law requires
prior authoritative Establishment for Publication. Compiler interpretation dependencies alone do not create Required
Basis. The Publication Version prerequisite remains independent of these requirements.

The selecting Operation supplies the context for Source Meaning under Section 4.16.1. Its entire Established
Definition is not a Publication Definition-time requirement merely because it supplies that context. The exact
Operation Definition is required for Binding under Section 5.9.4. Actual Result supply belongs to Section 4.15.2.

Basis Resolution, Binding and Complete Basis follow ADR-0063 Section 8. Each requirement needs its exact applicable
Definition, not an equal surface from another Authority or Version. Section 5.9.1 governs independent violations.
Publication introduces no separate Definition Applicability or arbitration judgment.

The required Output Definition must be independently established. Its own Definition Establishment cannot require the
Publication Definition that depends on it. The later consumption of formed information belongs to Output's actual
application law. ADR-0059 must preserve this distinction (Section 8).

#### 5.9.3. Established Publication Definition Material

Successful Definition Establishment produces one Established Publication Definition under ADR-0063 Section 4.3.1.

**Identity**

The exact `EstablishedPublicationDefinitionRef` identifies the Definition under its Owning Publication Authority
Binding and Version Binding. Section 4.17 requires no additional Definition coordinate. Authority and Version need
not be duplicated outside the reference.

**Meaning**

Preserves the four determinants of Section 4.16, including their determining established relations. Target Meaning
designates the exact Established Output Definition of Section 5.9.2. Source Meaning retains any direct established
Fact relation, including its exact coordinate meaning. Separately established Contract Laws that determine formation
remain referenced under their owning laws.

These relations belong to their respective determinants rather than a separate component or duplicate Basis Binding.
Establishment preserves the resolved relation; sharing a Basis source does not collapse distinct declaring relations.
The actual Basis and IDL selections remain separately owned. Inverse relations to selecting Operations need not be
retained by the Definition.

The authoritative reference is established by the whole judgment, not by retyping `PublicationDefinitionCandidateRef`.
The complete meaning must remain interpretable without originating HIR or source under ADR-0063 Section 11.
No independent Mapping Reference is introduced.

#### 5.9.4. IDL Binding Establishment

The existing IDL Binding law establishes the exact Publication selection. It consumes the Binding Candidate of
Section 5.8.3 and the corresponding Established Operation and Publication Definitions. Publication specifies the
following correspondence requirements for that judgment:

- The selected Candidate must correspond to the exact Established Publication Definition identified by the selection.
  An equal Definition under another Authority or Version cannot substitute for it.
- The selecting Operation's Established Declared Result Meaning must supply the exact Source Meaning required by
  the Publication Definition. This correspondence consumes the declared result observation of ADR-0088 Section 9.4.
- The exact Output selected in the same Operation context must be the Output Definition designated by the
  Established Publication Target Meaning. An equal information surface is insufficient.

The Output selection is observed under its own IDL law. Its Definition already forms a direct relation of the
Established Publication Definition; it does not require a duplicate Publication Definition Basis at Binding.
The correspondence may consume an already qualified relation rather than repeat the contextual interpretation of
Section 5.8.3. Binding cannot change the established formation relation to obtain a match.

Successful Binding establishes the following exact selection relation under the applicable IDL law:

```text
Established Publication selection
    exact selecting EstablishedOperationDefinitionRef
    exact selected EstablishedPublicationDefinitionRef
```

The role remains structurally expressed under Section 5.8.3. The common IDL law identifies this relation without
requiring a separate Established Binding Reference. Publication introduces no independent Binding Material or Authority.

Failure of the correspondence concerns the selection rather than the already Established Publication Definition.
Missing authoritative prerequisites prevent dependent entry. ADR-0077 Section 14.1 governs relation preparation
without transferring ownership of the Binding. Successful Publication Binding does not establish Output's own
Binding or the entire outward Composition. The applicable Composition law determines whether the selected
relations complete the Interaction, including whether Publication may be absent. Actual applicability remains
separate under Section 4.15.2.

#### 5.9.5. Established Definition Observation and World Placement

The Established Semantic Protocol (Section 5.11) exposes the complete Definition independently of originating HIR.
Successful Establishment guarantees the cardinality and coverage of Section 4.6.1; an Established Mapping observation
need not represent unlawful multiplicities. Consumers may use those established properties without repeating the
Definition Judgment. They do not establish actual formation success.

The Canonical Contract World exposes complete Established Publication Definitions under ADR-0063 Section 10, including
the direct relations required by the consumer. Visibility of the Definition alone establishes neither complete
selection nor Composition. Actual Occurrences remain outside the default Definition World.

### 5.10. Publication Occurrence Establishment

#### 5.10.1. Occurrence Basis and Applicability

The Application Requirement Law of Section 4.16 instantiates one Required Basis for each Publication application:

```text
requirement coordinate
    operationResult

required meaning
    one Established Operation Occurrence whose whole completion is Successful
    and whose present established result is lawfully supplied for the exact Publication application

cardinality
    exactly one

permitted absence
    no
```

The applicable outward Composition determines the exact supplying Operation Occurrence. Basis Binding connects
`operationResult` to that Occurrence. The required completion and present result are observed under ADR-0088
Section 9.4. A different Occurrence cannot supply the Basis merely because its result is equal. Every Mapping in
Section 4.15.2 consumes its designated source from this same result.

A successful Operation with declared result `none` cannot satisfy this requirement. A present result whose value
lawfully expresses absence remains a present result under its owning value law. Where Publication is explicitly
absent and the Composition permits that absence, no Publication requirement is instantiated.

The qualified Operation-local selection of Section 5.9.4 and applicable Composition are prerequisites to the
application. The Fact and Output Definition relations already established under Section 5.9 do not create further
Occurrence-time requirements. Section 4.7 governs consumption of an established Fact result.

Under ADR-0063 Sections 7–8, the lawful Binding of the exact supplying Occurrence is Applicable without additional
Publication-owned context. Complete Basis requires exactly one such Applicable Basis. An incomplete or ambiguous
supply prevents entry, not a Publication Refusal. No Publication-owned arbitration is introduced.

#### 5.10.2. Exact Publication Occurrence

`EstablishedPublicationOccurrenceRef` identifies one semantic application of the exact Established Publication
Definition. The application is distinguished by its qualified Operation-local selection and the actual outward
Composition relation supplying the exact Operation Occurrence. An application relation already determined by these
relations requires no additional identity coordinate.

Section 4.15.2 fixes the unit of application. One exact outward application establishes at most one Publication
Occurrence result. Re-evaluation or reuse of formation computations does not create another application. A distinct
application requires a distinct lawful semantic application relation; equal results do not merge such applications.

The Occurrence begins at lawful entry; preparation and non-entry create no Occurrence. The application must be
distinguishable for attribution before completion. Its exact applied Definition and supply relation remain fixed
throughout the application, including their applicable World and Version. Later World selection cannot substitute
a different Definition or Basis within that application.

The Established Occurrence Reference becomes observable only when the whole judgment result has been reliably
established. No independent active Occurrence Material is required. Publication introduces neither a Mapping Occurrence
Reference
nor a separate result or refusal Reference.

#### 5.10.3. Established Publication Occurrence Material

Publication establishes its own Occurrence Material under ADR-0063 Sections 4.4.1 and 7.6.

**Identity**

The exact `EstablishedPublicationOccurrenceRef` identifies the application defined in Section 5.10.2.

**Meaning**

Preserves the exact applied `EstablishedPublicationDefinitionRef` and the semantic application attribution of
Section 5.10.2. The complete determining semantic basis retains the actual `operationResult` Binding and its
exact Established Operation Occurrence. A relation already determined by this attribution need not be expressed
again. The meaning also includes the whole established outcome defined in Section 4.15.4.

For `Published`, the outcome includes the complete outward-authorized target information. Each target retains
its exact correspondence under the applied Definition, including the whole-value designation where applicable.
Equal formed values do not collapse distinct target designations. No separate authorization result or per-Mapping
success Material is required.

For example, the `DepositPublication` relation in Section 5.2 may establish the following meaning. The names and
values abbreviate their exact established meanings:

```text
Established Publication Occurrence
    exact EstablishedPublicationOccurrenceRef
    exact applied EstablishedPublicationDefinitionRef
    exact semantic application attribution
    complete determining semantic basis
        operationResult -> exact Applicable Basis Binding to the supplying EstablishedOperationOccurrenceRef
    whole outcome Published
    complete outward-authorized target information
        id     -> 100
        amount -> 5000
```

For `Refused`, the outcome includes the complete established refusal attribution under Section 4.15. Each refusal
identifies the exact Mapping through its applied Definition and target designation. Section 4.6.1 guarantees this
correspondence for an Established Definition. The attribution preserves the actual formation-owned refusal meaning,
not merely the declaration of a possible refusal. All refusals established within the required judgment scope remain
observable irrespective of their discovery order.

For a relation with a partial formation of `referenceText`, a refused application may have the following observation:

```text
Established Publication Occurrence
    exact EstablishedPublicationOccurrenceRef
    exact applied EstablishedPublicationDefinitionRef
    exact semantic application attribution
    complete determining semantic basis
        operationResult -> exact Applicable Basis Binding to the supplying EstablishedOperationOccurrenceRef
    whole outcome Refused
    complete refusal attribution
        target referenceText
            exact established formation refusal meaning
```

A refused application establishes no outward-authorized target information. Successful intermediate formations
need not be included in its Occurrence Material. Any separate retention of such information follows the owning
Compiler Product or Diagnostic Evidence law; it grants no Publication authority. Failure attribution and cardinality
follow ADR-0057. Publication does not establish another Failure merely by recording its whole outcome.

Only a reliably established whole outcome supplies complete Occurrence Material. If a refusal has been established
but the required judgment scope has not been completed, its lawful attribution remains with the entered judgment.
It cannot stand for the complete Occurrence outcome. Section 4.15.4 governs non-entry and indeterminate results.

The established outcome and attribution remain immutable under Section 4.14. Occurrence observation follows
ADR-0063 Sections 9 and 11 independently of originating HIR. World placement follows Section 5.9.5.

### 5.11. Established Publication Semantic Protocol

The Established Semantic Protocol of ADR-0063 Section 11 exposes Publication through the reference domains defined
in Sections 5.9.3 and 5.10.2. The common Direct Established Relation Projection applies to their direct relations.
The following observations define the Publication-specific Protocol.

#### 5.11.1. Definition Observations

**Established Publication Definition Projection**

Exposes one exact `EstablishedPublicationDefinitionRef` and its complete Established Definition Meaning under
Section 5.9.3. Equality preserves the exact subject and the complete observation. The Application Requirement Law
is observable here; it requires no separately named Publication projection.

**Established Publication Source Meaning Projection**

Exposes the exact Definition reference and its complete Source Meaning. Binding may use this observation for
Section 5.9.4 without observing the complete Formation Relation. The exact Output Definition correspondence is
available through the common Direct Established Relation Projection. The required Output information remains
observable under the Output's owning Protocol. Equality preserves the exact Definition and its complete Source Meaning.

**Established Publication Mapping Surface Projection**

Exposes the complete established source-to-target relation of one exact `EstablishedPublicationDefinitionRef`.
The designations distinguish whole values from coordinates. Section 5.9.5 guarantees the relation's established
cardinality; no independent multiplicity component is required. A consumer may observe the entire correspondence
without reading each complete Formation Meaning. Equality preserves the exact Definition and the complete exposed
relation of designations, independent of Mapping order under Section 4.16.2.

**Established Publication Selected Mapping Meaning Projection**

Exposes the complete established Mapping Meaning for one exact mapped target designation:

```text
exact EstablishedPublicationDefinitionRef
+ exact established mapped target designation
    -> complete established Mapping Meaning
```

The target selects exactly one Mapping under Section 5.9.5. Its meaning includes the source designation and the
complete Formation Meaning of Section 4.16. Separately owned meaning remains observable through the required exact
relations. A whole-value Mapping is selected by its whole-value designation, not by an individual coordinate of
that value. The Mapping Surface determines whether a designation has a Mapping. A request that designates no
Mapping cannot supply this observation; unavailable backing is not evidence of non-formation.

Equality preserves the exact Definition and target together with the complete Mapping Meaning. The distinction
between surface content and selected Formation Meaning follows Section 5.8.4; content equality does not identify
separate Definitions.

#### 5.11.2. Occurrence Observations

**Established Publication Occurrence Projection**

Exposes one exact `EstablishedPublicationOccurrenceRef` and the complete Material of Section 5.10.3. Equality
preserves the exact reference and its entire established meaning. The internal attribution is not an outward
information surface.

**Publication Occurrence Outcome Projection**

Exposes one exact `EstablishedPublicationOccurrenceRef` and its whole `Published` or `Refused` outcome, without
its Basis or detailed result information. Equality preserves the exact occurrence and the exposed outcome.

**Published Target Information Projection**

Exposes the complete outward-authorized target information of a `Published` Occurrence:

```text
Published Target Information Projection
    exact EstablishedPublicationOccurrenceRef
    complete outward-authorized target information
    exact Output Definition correspondence
```

The applied Definition determines Output correspondence (Section 5.9.3). This observation exists only for a
`Published` Occurrence and needs no duplicate outcome component. Target-to-value correspondence follows Section
5.10.3; the Output relation need not be stored again.

Equality preserves the exact Occurrence and Output correspondence together with the complete exposed information.
An equal value surface for another Output Definition or another application cannot substitute for this observation.
No independent selected-target value projection is required. A consumer may access individual values of the
complete result without turning a partial formation into a successful supply.

**Publication Refusal Attribution Projection**

Exposes one exact `EstablishedPublicationOccurrenceRef` and its complete established refusal attribution under
Section 5.10.3. It is available only for a `Refused` Occurrence. Equality preserves the exact Occurrence and all
of its established refusal meaning, including the exact target correspondence. This observation supplies the
Publication-owned meaning to an appropriate Failure or Diagnostic consumer; it establishes no Failure or outward
failure-disclosure authority.

Neither outcome-specific projection represents the opposite outcome as an empty successful observation. A failure
to observe existing Material is governed by ADR-0063 Section 11.6. It cannot establish either outcome.

#### 5.11.3. Legal Consumption and Reuse

Publication consumes the Operation Established Result Projection of ADR-0088 Section 9.4 under Section 5.10.1.
Formation may use only the Source Meaning declared by the applied Definition. Fact-owned coordinate observations
remain governed by ADR-0068. The whole Result observation does not extend the permitted source surface of Sections 4.2
and 4.5.

Output consumes the Published Target Information Projection supplied for its exact application under the applicable
Composition. Its Formation Input is the complete outward-authorized information, not the Publication Occurrence's
Basis or internal attribution. Knowing a reference in an observation grants no further consumption authority.
Output-owned application law remains with ADR-0059.

The common Direct Established Relation Projection exposes relations already owned by Publication, including the
exact Output and directly required Fact relations of its Definition. For an Occurrence it exposes the applied
Definition and the actual determining Basis relations. IDL selections and their Explicit Absence remain with the
owning IDL/HIR Protocol; established Binding and Composition relations remain with their respective owners.

Observation and reuse follow ADR-0063 Sections 11.4–11.7 and ADR-0075. Equal content permits no substitution of a
different Definition or Occurrence reference. Complete relation and refusal observations require current validity of
the entire scope, not an unchanged subset. Computation sharing preserves each application's exact Basis and outcome.

---

## 6. Contract and Implementation Boundary

### 6.1. Contract Meaning and Representation

Representation may change without changing Publication meaning. A runtime carrier of the Operation Result or formed
information grants no additional authority; the sealed boundary of Sections 4.2–4.4 applies to every realization.

### 6.2. Publication Realization

The compiler derives Publication realization from the established relation rather than a user mapper. It may
specialize access or eliminate a Publication object altogether. Neither a wrapper nor runtime interception can
establish Publication meaning.

### 6.3. Handoff to Output Presentation

An optimized backend may fuse Publication and Output Presentation while preserving their separate authorities and
legal observations. The complete `Published` outcome must be established before formed information acquires outward
authority (Section 5.10.3). Output consumption follows Section 5.11.3.

### 6.4. External Adapters and Frameworks

External adapters receive material after Publication and Output Presentation complete the outward Contract boundary.
They gain no authority over sealed Core material. Delivery after this handoff remains outside Publication (Section
4.12).

### 6.5. Backend Architecture Constraints

Publication requires no particular HIR layout or runtime carrier. Every backend preserves these semantic consumption
boundaries:

```text
Publication -> arbitrary Core material          forbidden
Output Presentation -> sealed Core material     forbidden
```

These restrictions govern formation inputs, not independently authorized compiler verification. Reuse follows
Sections 5.8.3 and 5.11.3. V1 may use generated JVM machinery; later realizations must preserve the same Contract
meaning.

---

## 7. Verification, Determinism, and Incremental Extensibility

Verification preserves the formation relation under Sections 4.5–4.9 and its whole judgment under Section 4.15.
Definition meaning and Version follow Sections 4.16–4.17. The independent conformance path of ADR-0071 Section 19.1
and ADR-0075 Sections 20–22 must distinguish the following Publication-specific observations:

- The complete declared relation before judgment, including unlawful multiplicity and context-dependent determinants.
- Exact Source and Target correspondence in the Established Definition and its qualified selection.
- The actual supplying Operation Occurrence and the complete Publication outcome, including every required refusal
  attribution.
- The outward consumption boundary: no unapproved source or partially formed target gains outward authority.

Clean and incremental compilation must preserve the same meaning. Computation reuse and parallel evaluation cannot
change the judgment or its attribution. Current coverage of selecting contexts follows Section 5.8.3; Established
observation and reuse follow Section 5.11.3. Persisted semantic material and caches remain implementation material
whose storage versions are independent of Contract Version.

---

## 8. Deferred Decisions

The package spelling of frontend support symbols remains deferred; it confers no Contract authority.

Whole-Machine design owns the scheduling relation between active processing boundary completion and Operation Result
Establishment. Publication requires an already established Result.

Diagnostic Evidence and Retention own diagnostic observation and retention under Section 4.11.

ADR-0059 must reconcile its selection-only model with Sections 4.1–4.6 and define the Output-owned references and
observations required by Sections 5.8–5.11. Its Definition Establishment must remain independent of Publication
Establishment (Section 5.9.2); actual consumption follows Section 5.11.3. The outward handling of Failure remains
separate work under ADR-0057. Earlier role descriptions in ADR-0046, ADR-0047 and `What Contract Is` require
reconciliation with the explicit formation model. These deferred matters do not reopen Publication's authority.

---

## 9. Consequences

### Positive

The Operation may establish an internal result without coupling its meaning to an external representation. Publication
makes outward formation explicit while leaving information outside the declared relation sealed. Output receives a
complete formed information surface rather than an unrestricted source.

The compiler can derive outward realization from established Contract meaning without requiring a user mapper. Exact
application attribution remains independent of the physical realization.

### Negative

A change to the designated Output Definition requires a corresponding Publication revision, even when the new Output
has the same information surface. Reuse across different outward requirements is therefore more restrictive than reuse
based on structural compatibility.

Explicit formation requires the author to declare every required target relation. The compiler cannot silently repair
an incomplete declaration through naming conventions or defaults.

### Neutral

Publication and Output Presentation remain independently owned semantic boundaries even when the backend realizes
them together. An intermediate Publication carrier is unnecessary when realization preserves the established meaning
and its legal observations.

Outward authority does not guarantee external delivery.