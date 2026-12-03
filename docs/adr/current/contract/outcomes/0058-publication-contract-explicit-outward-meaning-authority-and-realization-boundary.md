# ADR-0058: Publication Contract, Explicit Outward Exposure Authority, and Core Exit Boundary

## Status

Accepted

## Date

2026-08-17

## Related

- `../../../../the-most-important-thing/what-contract-is.md`
- `../../../../todo/verification/kontrakt-verifier-implementation-plan.md`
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
authority. An adapter has no authority to decide what may cross either boundary.

The Operation declares its result independently of the Interface Output (ADR-0088). The two need not share a
representation or an information surface. Publication declares the relation between them and limits outward exposure
to that relation.

```text
Interface Input
    -> Lowering
    -> Operation parameter supply

Established Operation Result
    -> Publication
    -> Output Presentation
    -> external adapter / realization
```

Lowering and Publication own corresponding formation boundaries. They need not have mirrored processing stages or
inverse transformations. Publication starts with established information and does not repeat inbound Canonicalization.

`What Contract Is` introduced the distinction between factual meaning and public authority. ADR-0049 separated Fact
from Publication and Output Presentation. This ADR preserves that distinction while making the outward formation
relation explicit.

---

## 2. Problem

Implementation reachability does not grant outward authority. A serializable return value, for example, may contain
information that the machine is not permitted to expose. Host-language visibility cannot decide that obligation.
Reachability likewise grants no authority to change established information. The physical representation of a change
is an implementation choice; a different Contract value must be established under its owning law.

A selection-only Publication cannot determine how an independently declared Output is formed. Requiring the Operation
to return the Output shape would instead couple the action's result to its external presentation. An implicit mapper
would hide the formation relation in implementation.

Publication must declare that relation without acquiring authority over the source or target definitions. It must not
re-establish Core truth, invent business meaning or repeat another Contract's judgment.

---

## 3. Decision Drivers

- **Explicit formation.** The Operation Result and Output remain independent. Publication declares their permitted
  formation relation (Sections 4.1–4.6).
- **Outward authority.** Only information designated by that relation may be used for its declared target. Other Core
  information remains sealed (Sections 4.2–4.4).
- **Exact semantic dependency.** Publication consumes the source and target meanings supplied by the IDL selection.
  Its Definition and the actual selection relation remain distinct (Sections 4.6, 4.9 and 4.16).
- **Contract meaning.** Host declarations provide frontend evidence. Neither reachability nor representation determines
  Publication authority.
- **Determinism.** The same established result and applicable Contract meaning must yield the same Publication meaning
  (Section 4.14).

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

The formation relation is static. Each mapping explicitly designates the source information, the Output target and
how that target is to be formed. The mappings themselves define the permitted outward use; a second whitelist is
unnecessary.

For example, consider these independently declared information surfaces:

```text
Operation Result
    orderId
    amount
    currency
    providerCode
    internalRiskScore

Output
    id
    total
    currency

Publication relation
    orderId -> id
    amount -> total
    currency -> currency
```

The relation permits `orderId` to form `id`, `amount` to form `total` and `currency` to form `currency`. Neither
`providerCode` nor `internalRiskScore` may be used. The example expresses semantic correspondence, not frontend syntax.

Formation follows the applicable principles of ADR-0067 Sections 9–10. Publication consumes completed type and callable
meaning under the common Type Subsystem. The same law applies whether the source uses an explicitly declared Fact or
Contract Infiltration under ADR-0088 Section 5.4. Publication owns no independent conversion semantics. Its authority
stops at outward formation; it cannot derive new business information or obtain information outside the declared source.

### 4.4. Publication Closes the Surface Before Output Presentation

Publication supplies the information required by the applicable Output through the declared relation. It must form
that information completely for a successful outward formation. Partial formation does not establish a complete
Publication result.

Output owns the independently declared outward meaning. It consumes the formed target information, not an unrestricted
source surface from which it may select again. It has no authority to recover sealed Core material or to extend the
Publication relation.

The formed surface is Contract meaning. It does not require a particular runtime wrapper or generated carrier.

### 4.5. Successful Result Publication Is Partial

Publication need not use the entire Operation Result. Its source designations may address the whole result value or
eligible information coordinates within it. Coordinate meaning and lawful observation remain with their owning
authorities.

A whole-value mapping is an explicit relation, not a wildcard. It permits use of the declared value meaning as a
whole, not arbitrary access to its host representation. Publication introduces no independent information traversal law.

A new Result coordinate receives no outward authority merely because it is added. Where the meaning of a whole-value
designation changes, the affected Definition and Binding must be qualified under Sections 4.9 and 4.16–4.17.

### 4.6. Source and Target Meaning

Publication consumes the declared Operation Result and Output meanings supplied by its IDL selection. A designation
addresses the whole value or an eligible information coordinate under the corresponding owning law. The Publication
declaration does not repeat their types or establish an independent source or target schema.

The Definition owns the formation relation between those meanings, including the requirements that determine its
completeness. Operation and Output retain their respective declaration authorities. Section 4.16 distinguishes the
meaning required by the Definition from the exact selection preserved by its Binding.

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

A declaration or an established Definition does not supply actual result information. Publication may use only the
established result lawfully supplied for its applicable exit under ADR-0088. Equal values or a shared Definition cannot
substitute for that attribution.

Returning an already established Fact does not require Publication to establish the Fact again. It is the exact
Operation Result that supplies the source, not the existence of the Fact elsewhere in the Core.

### 4.8. Explicit Formation and Absence

Identical source and target meanings do not imply a formation relation. Where an outward formation is required, it
must have an explicit Publication relation. The absence of Publication supplies no implicit mapping.

An Operation with an absent result supplies no Result information for Publication. Publication cannot turn completion
into a result value or invent a value for a missing source. Where no outward formation is required, no synthetic empty
Publication is needed. Other role selections and obligations remain governed by their owning laws.

### 4.9. Publication Scope Comes from Existing Binding

Publication is an independent Definition selected through the existing IDL role (ADR-0046 and ADR-0047). It does not
declare another Operation or Policy World scope, select an Output, or choose the external recipient. Delivery channel
and runtime selection also belong elsewhere.

The IDL selection supplies the declared Result and Output meanings needed to interpret the Definition. The Binding
preserves the exact selection relation within the applicable World. It must qualify the correspondence without changing
the complete Definition meaning. Different Operations may select the same Publication Definition only under the
consistency law in Section 4.16 and a lawful Binding for each selection.

Actual application follows the applicable Interaction exit, using the exact source under Section 4.7. Role selection
and actual supply are distinct. This scope comes from the authored Contract graph rather than runtime inference.

### 4.10. Publication Does Not Own Core Mutation or Re-entry

Publication cannot establish new Core meaning or revise an established Operation Result. It does not redo Admission or
Invariant judgment. State and Transition meaning also remain with the State-Machine authority. Publication cannot feed
published material back into another Core judgment. Its outcome does not change an already established Operation
completion (ADR-0088, Section 7.4).

Once published material leaves the Contract Machine, it is external material. If it later enters this or another
Contract Machine, it must gain authority again through the receiving machine's inbound boundary.

### 4.11. Diagnostic Meaning Is Separate

Diagnostic Evidence explains machine processing. Its existence does not make it outward Contract material.

The later Diagnostic Evidence / Retention ADR decides how such evidence is retained. Publication remains limited to the
established Operation Result.

### 4.12. External Adapters Are Outside Publication Authority

Publication and Output Presentation complete Kontrakt's outward Contract work before an external adapter takes physical
control of delivery.

```text
Contract Machine
    -> established Operation Result
    -> Publication
    -> formed Output information
    -> Output Presentation

external implementation
    -> adapter
    -> outside system
```

An unsuccessful delivery after that handoff does not revise an established Publication outcome. If another Contract
Machine must govern that external work, it needs its own explicit boundary.

### 4.13. Inbound and Outbound Authority Remain Separate

External representation has no inward Contract authority merely because it arrives. Core material has no outward
Contract authority merely because it can be emitted.

Inbound contracts govern how outside material gains Core authority. Publication governs the permitted outward formation
from the established Operation Result. These boundaries do not require mirrored stages or reverse transformations.

### 4.14. Publication Is Deterministic

For the same applicable Contract meaning and complete actual Basis, every valid execution must preserve the formation
meaning and its attribution. Neither runtime order nor external lookup can determine outward authority. Established
source meaning must remain unchanged through its use. The exact outcome and its determining relations remain immutable
once established; later judgments, Versions or Worlds do not revise them.

An incomplete or unlawful relation cannot be repaired through runtime selection. Malformed Publication declarations
are invalid at definition time.

### 4.15. Actual Application and Judgment

#### 4.15.1. Actual Contractual Obligation

An entered Publication application must form the complete information required by the selected Output from the
established Operation Result according to its declared formation relation. Successful formation establishes outward
authority for the formed information within that relation.

#### 4.15.2. Required Meaning and Application Scope

Publication requires the established result of the exact Operation application for which its outward formation is
declared (Section 4.7). One Publication Occurrence covers the complete formation relation; individual mappings do not
establish independent Publication Occurrences.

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
established outcome retains its attribution and remains immutable under Section 4.14.

### 4.16. Definition Meaning and Completeness

A Publication Definition Candidate owns the complete resolved meaning of its outward formation law. Its Definition
determinants are:

**Source Meaning**

Defines the Operation Result meaning required by the formation relation. A coordinate requires its nominal designation
and the complete meaning of its lawful observation. A whole-value designation requires the complete declared result
meaning. Operation information unrelated to formation is not a determinant merely because it belongs to the selected
Operation.

**Target Meaning**

Defines the complete information requirements of the selected Output, including the meaning of its eligible target
designations. This meaning determines target coverage under Section 4.6.1; Publication does not redeclare the Output's
requirements or acquire its judgment authority.

**Formation Relation**

Defines the correspondence between designated sources and targets, distinguishing whole values from individual
coordinates. It preserves every declared mapping and its multiplicity under Section 4.6.1. Each mapping specifies direct
formation without semantic conversion or formation through a resolved callable. The latter preserves the explicit
placement of the source as receiver or argument and the meaning and order of its static arguments. Completed formation
meaning, applicability, partiality and refusal follow the owning laws of ADR-0067 and the Type Subsystem. The relation
includes the formation judgment criterion and scope of Section 4.15.

**Application Requirement Law**

Defines the reusable law governing the required result meaning and semantic application scope in Section 4.15.2.
The actual Basis Binding, Operation Occurrence and result values belong to the application rather than the Definition.

Each determinant preserves the exact separately owned meanings that determine it, including required Authority,
Definition and Version relations. Any refinement, bounds, Law or Basis that determines formation meaning belongs to
the corresponding determinant. Information used only to interpret, verify or realize the Definition is not thereby a
semantic determinant. Required Basis and evidence for a lawful judgment remain distinct from Definition meaning and
follow their owning laws.

#### 4.16.1. IDL Context and Binding

The declared IDL selection supplies the source and target meanings needed to interpret the Publication Definition.
These contextual determinants must be complete before its Candidate becomes Visible HIR under ADR-0071 Section 4.14.
The specific selection remains a separate Binding relation. Interpretation may use the declared selection without
requiring a complete Binding Candidate or whole Composition Establishment as its prerequisite. Establishment cannot
reconstruct missing determinants from the Binding, source syntax or backend behavior.

Several selections may use the same Publication Definition when their contexts determine the same complete meaning.
Every selection of one Authority and Version must satisfy this consistency law. Discovery order or a default context
cannot determine the meaning, and conflicting contexts cannot be merged or specialized into different Definitions
with the same Identity. Distinct meanings require explicitly distinct Authorities or Versions.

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
ADR-0075 govern these distinctions. Section 5.8.4 defines the Candidate observations; the Established semantic
protocol remains open (Section 8).

### 4.17. Definition Identity and Version

Each independent Publication Authority declares exactly one Version Identity under ADR-0053. The Authority and Version
identify one complete Definition Meaning under ADR-0063 Section 6. Different Authorities retain their identities even
when their formation meanings agree. Source position, host object identity and physical hashes do not establish that
identity.

A change to any Definition determinant requires a different Version Identity. An exact referenced Definition or Version
is subject to the same law where that reference determines the Publication meaning. Changes to unrelated Operation
information, independent mapping order, equivalent import spelling or realization do not require a new Version when the
complete Definition Meaning remains unchanged.

A new selection must still qualify its own Binding. Unchanged Definition Meaning does not establish the validity of a
new application or permit an old Binding to be reused without current qualification.

---

## 5. V1 User Authoring API and Canonical Publication Material

### 5.1. Frontend Discipline

V1 Publication is declared in a separate declaration-only DSL and selected through the interface IDL's `publication`
slot. The declaration contains the explicit formation relation, not a host carrier or a user mapper. Host type and
callable references supply interpretation evidence; their physical representation grants no authority.

Publication declares its own Version under Section 4.17. The examples below omit the Version declaration only to
illustrate formation syntax. The common DSL spelling of Version authoring remains with the frontend; no implicit
Version is supplied.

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

Each callable application must designate its one source exactly once, as receiver or argument. Other arguments are
literals or statically resolved constants with complete meanings. The method is one qualified callable application;
nested calls, additional runtime sources, computed arguments, open dispatch and user callbacks are excluded. Imports
do not weaken the requirement for exact resolution. No implicit argument insertion or default value is permitted.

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

The Publication declaration does not repeat the Operation, Output or Policy World. The selected meanings determine the
complete interpretation under Sections 4.9 and 4.16; the exact selection is qualified by its Binding. The exact textual
syntax for Policy World composition remains owned by the Policy and Governance frontend work.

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

The completed interpretation preserves all Definition determinants in Section 4.16. Resolution uses the selected
Result and Output meanings and the completed callable interpretation where applicable. Every mapping and its declared
multiplicity must remain observable; resolution cannot remove duplicates or supply missing relations to make a
Candidate legal. Complete interpretation is distinct from the Publication-owned legality judgment.

Unresolved meaning cannot enter Visible HIR under ADR-0071. Section 5.8 defines Resolved Publication HIR. The
Establishment boundary remains open (Section 8). The backend may encode established meaning in any deterministic
representation.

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

The Candidate preserves the four determinants of Section 4.16 as resolved Publication meaning. An external meaning
that determines the Definition remains available through the exact reference and legal observation of its producer.

**Source Meaning**

A whole-value designation retains the complete declared Result Meaning. A coordinate designation retains the nominal
coordinate and the meaning required for its lawful observation. The exact separately owned meaning of the designated
information must survive resolution. Information used to find that designation is not itself part of the Source Meaning
unless it determines formation. In particular, the identity of the selecting Operation does not become a determinant
merely because that Operation supplies the interpretation context.

**Target Meaning**

The Candidate retains the complete required information surface of the selected Output, including the resolved meaning
of each eligible target. Its scope is independent of the declared mappings. An unmapped required coordinate therefore
remains observable even when no part of the Formation Relation refers to it.

**Formation Relation**

Each resolved Mapping retains its source and target designations under Section 4.16. Whole-value formation remains
distinguishable from coordinate formation. Direct formation is a complete declared meaning in its own right. Where a
callable is declared, the Mapping retains its completed Formation Meaning under Section 4.16. The source
placement and the ordered meaning of static arguments must be observable. The applicable formation judgment law of
Section 4.15 is part of the relation.

Every declared Mapping occurrence survives interpretation. For example, the following three declarations have the
same source and target designations but two distinct Formation Meanings:

```text
transactionId -> referenceText : Long.toString(transactionId, 10)
transactionId -> referenceText : Long.toString(transactionId, 10)
transactionId -> referenceText : Long.toString(transactionId, 16)
```

Assuming complete qualified callable interpretation, the first Formation Meaning occurs twice and the second occurs
once. Neither is discarded nor given precedence. The complete relation retains all three occurrences for the
Definition Judgment applying Section 4.6.1. Missing target formation and mixed whole-value and coordinate formation are
likewise preserved as declared. Physical sharing of identical meanings is permitted when their multiplicity remains
observable. Mapping order is governed by Section 4.16.2.

**Application Requirement Law**

The Candidate exposes the reusable result requirement and application scope of Section 4.15.2. The law applies to the
complete declared Formation Relation. It contains no actual Operation Occurrence or selected result value. The
Occurrence-time Required Basis specification remains open (Section 8).

#### 5.8.3. Publication IDL Binding Candidate

A Publication Binding Candidate identifies the selection made by an exact `OperationDefinitionCandidateRef` and the
`PublicationDefinitionCandidateRef` it designates. No independent Binding qualifier is required. The surrounding IDL
context remains available under its own selection law. In particular, the Output selection is not another component of
the Publication Binding; it supplies the Target Meaning under Section 4.16.1.

The declared IDL selection may supply interpretation context before the Binding Candidate is complete, as provided by
ADR-0071 Section 4.16. The resulting Definition must already expose its contextual determinants before Establishment.

For a given Publication Authority and Version, the consistency law of Section 4.16.1 applies to the complete set of
relevant selecting contexts in the current semantic scope. Agreement among previously observed contexts is insufficient
if that set has changed or is not known to be complete. A newly added selection must contribute its required meaning to
the consistency check even if the earlier Definition content has not changed. The coverage of the relevant selection
scope follows ADR-0077 Section 7.3 and the dependency observation law of ADR-0071 Section 15.

Conflicting contextual meanings cannot be exposed through one exact Definition Candidate Reference. Nor may they be
published as independent Definitions at that same Authority and Version. A conflict in Definition formation differs
from a complete Definition whose declared Mapping relation violates Section 4.6.1. The former lacks a unique resolved
Definition target; the latter has a complete meaning available for judgment. An unselected declaration remains subject
to Section 4.16.1.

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

The Publication role is represented by the typed observation and reference domain. No duplicate role coordinate or
independent selecting-context component is required. Equality preserves the entire selection observation. It does not
compare the selected Definition's full Formation Relation or establish the compatibility of the selected Output.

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

A designation distinguishes a whole-value target from an eligible Output-owned coordinate. Each observed Mapping
exposes its complete meaning under Section 5.8.2, including any separately owned meaning that determines formation.
The observation preserves multiplicity even when several occurrences have equal Formation Meaning.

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

A change to a callable's static argument may leave the Mapping Surface content unchanged while changing the selected
Mapping Meaning. Adding a required Output coordinate can change complete Target Meaning without adding a mapping.
Unchanged Mapping observations cannot certify complete coverage in that case. Reuse of any narrow observation remains
subject to current dependency validity under ADR-0071 Sections 15–17.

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
Binding Reference. Explicit Absence observes non-selection without creating a Binding Candidate. Missing or unresolved
selection, competing selections and unavailable
observation cannot establish that state. The absence observation does not establish that Publication may
lawfully be omitted from the Interaction.

#### 5.8.5. HIR Seal and Establishment Handoff

HIR Seal follows ADR-0071 Section 4.8. For Publication, completeness requires the entire Definition meaning of Section
5.8.2 and contextual consistency under Section 5.8.3. A Binding Candidate must identify a referenceable Definition
through its complete selection relation. The observations in Section 5.8.4 must agree within the applicable coherent
HIR scope.

The complete Target Meaning and the declared Formation Relation must remain distinguishable through Seal. A resolved
missing mapping, repeated target or mixed whole-value and coordinate formation is subject to the Publication Definition
Judgment, not repaired by HIR construction. The same distinction applies when the completed formation meaning violates
Publication law. Unresolved required Source or Target Meaning, or incomplete callable interpretation, cannot supply a
complete Candidate. Explicit Absence of the declared Result or required Output selection cannot be replaced with
a fictitious empty surface. Conflicting contextual determinants remain subject to Section 5.8.3.

Early static verification may perform the Publication-owned Definition Judgment when its lawful entry requirements
are satisfied. It need not repeat an already lawfully performed check or execute a separate physical pass. The
ownership of a failure remains with the entered judgment; an earlier resolution failure does not create a Publication
Definition Refusal for a judgment that never entered.

Establishment consumes the complete current Candidate through this Protocol under ADR-0071 Section 7. Its separately
owned authoritative prerequisites are determined by the applicable establishment law (Section 8). A successful Seal
or an equal Mapping observation cannot satisfy an authoritative Required Basis or establish the selected Definition.
Post-Establishment consumption follows ADR-0071 Section 8.9.3.

A failure in an unrelated Publication does not invalidate a complete Candidate when their determinant closures remain
independent and observation is coherent (ADR-0071 Section 6). This isolation cannot conceal a conflict between
contexts selecting the same Definition. The common conformance law of ADR-0071 Section 19.1 applies to the observations
defined here.

---

## 6. Contract and Implementation Boundary

### 6.1. Contract Meaning and Representation

Runtime carriers may represent the established Operation Result or Publication material, but representation does not
grant outward authority.

The Contract owns the declared formation relation and the closed formed surface. Backend representation may change as
long as sealed material never becomes available to Output Presentation as Contract material.

### 6.2. Publication Realization

A backend realizes the established Publication relation. The user supplies no mapper implementation.

It may precompute or specialize the physical access path. It may also erase a runtime Publication object entirely. Those
choices cannot change the formation meaning or make host-language accessibility part of Publication meaning.

Publication is not a runtime interception mechanism or an access-control object. A wrapper, annotation, or reflection
scan cannot establish Publication meaning.

### 6.3. Handoff to Output Presentation

Publication and Output Presentation may be physically fused by an optimized backend, but their Contract authorities stay
distinct.

```text
semantic Publication
        -> formed Output information

semantic Output Presentation
        -> closed external representation

optimized backend
        -> may realize both in one physical path
```

Fusion is valid only when the Publication boundary remains recoverable and the resulting representation uses no sealed
Core material.

### 6.4. External Adapters and Frameworks

External implementation receives material only after Publication and Output Presentation have completed the outward
Contract boundary. It does not gain direct Contract authority over sealed Core material.

Language access control remains an implementation concern rather than a substitute for Publication authority.

Once Output Presentation has handed material to an external adapter, failures in that adapter are outside this
Publication Contract.

### 6.5. Backend Architecture Constraints

This ADR does not choose a physical Publication HIR layout or runtime carrier.

Any backend must preserve two dependency boundaries:

```text
Publication -> arbitrary Core material          forbidden
Output Presentation -> sealed Core material     forbidden
```

Caching reuses compiler products but cannot create authority. A cached Publication product is valid only while the
canonical material on which it depends remains valid.

V1 may use ordinary generated JVM machinery. Later backends may specialize the same Contract without changing its
meaning.

---

## 7. Verification, Determinism, and Incremental Extensibility

Verification must preserve the source and target meanings and their exact correspondence (Sections 4.5–4.9). Unknown
designations are invalid. Mapping cardinality and completeness follow Section 4.6.1. Actual judgments and outcomes
must preserve Section 4.15; Definition meaning, equality and Version follow Sections 4.16–4.17.

No executable authoring form may add Publication meaning. The authoring grammar and completed interpretation follow
Section 5.

Build strategy does not change Publication meaning. Clean and incremental compilation must agree. Cache reuse must agree
with recomputation. Parallel execution cannot change the formation meaning.

Incremental invalidation follows exact dependencies. Changes to the Result or Output surface affect Publication
material that depends on the changed meaning. Reuse remains subject to current validity; equality alone cannot confer
outward authority.

Persisted Publication IR and compiler caches remain implementation material. Their storage versions are separate from
Contract Version.

---

## 8. Deferred Decisions

Section 5.8 defines the Resolved Publication HIR boundary. Subsequent design must determine the Definition-time
Required Basis and Definition and Binding establishment laws. The actual application work will specify the
Occurrence-time Required Basis under Section 4.15.2, its Applicability, exact Occurrence identity and Established
Material. The Established semantic consumption protocol will define the lawful observation of the Operation Result and
Publication-owned meaning. Integrated closure will follow those decisions.

The package spelling of frontend support symbols is deferred. Their package names do not become Contract authority.

The scheduling relation between active processing boundary completion and establishment of the Operation Result
remains Whole-Machine work. This ADR requires only that Publication receive the already-established result.

Diagnostic Evidence / Retention will define how diagnostic material is retained and observed while preserving the rule
that diagnostic availability does not grant outward authority.

ADR-0059 and related earlier ADRs require separate reconciliation where they assume selection-only Publication or
prohibit its relation to Output coordinates. ADR-0059 must define the Output-owned Candidate references and observations
required by Section 5.8 before the cross-Contract Protocol can be closed. The outward handling of Failure is outside
this Contract; its ownership and any resulting amendment to Publication remain for separate design.

These deferred decisions do not reopen the sealed-by-default rule, explicit formation relation, existing role selection
or the separation between Publication and Output Presentation.