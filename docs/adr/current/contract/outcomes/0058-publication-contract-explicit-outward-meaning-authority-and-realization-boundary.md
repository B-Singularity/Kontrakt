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
- **Independent scope.** The declared requirements are distinct from their correspondence in the selected Binding
  (Sections 4.6–4.9).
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

A new Result coordinate receives no outward authority merely because it is added. A whole-value requirement whose
meaning has changed must be qualified again under the applicable Version and Binding laws (Section 4.9).

### 4.6. Declared Source and Target Requirements

A Publication Definition fixes the source and target meanings required by its relation. Its source requirement
addresses the declared Operation Result (Section 4.5). Its target requirement addresses a whole Output value or an
eligible coordinate of the independently declared Output. A coordinate requirement fixes its nominal designation and
required value meaning.

Neither requirement creates the information it describes. Operation and Output retain their respective definitions.
Publication owns the correspondence and permitted formation between those requirements.

### 4.7. Exact Actual Source Attribution

A declaration or an established Definition does not supply actual result information. Publication may use only the
Established Operation Result lawfully supplied for its applicable exit, through the exact result attribution governed
by ADR-0088 Section 9.4. Equal values or a shared Definition cannot substitute for that attribution.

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

The existing Binding identifies the selected Operation and Output within the applicable World. Their meanings must
satisfy the Publication requirements under Section 4.6. Binding cannot change the declared relation. Different
Operations may select the same Publication Definition where each Binding is lawful.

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

A failure after that handoff is not turned back into a Failure of this Publication Contract. If another Contract Machine
must govern that external work, it needs its own explicit boundary.

### 4.13. Inbound and Outbound Authority Remain Separate

External representation has no inward Contract authority merely because it arrives. Core material has no outward
Contract authority merely because it can be emitted.

Inbound contracts govern how outside material gains Core authority. Publication governs the permitted outward formation
from the established Operation Result. These boundaries do not require mirrored stages or reverse transformations.

### 4.14. Publication Is Deterministic

For the same applicable Contract meaning and established result, every valid execution must preserve the formation
meaning and its attribution. Neither runtime order nor external lookup can determine outward authority. Established
source meaning must remain unchanged through its use.

An incomplete or unlawful relation cannot be repaired through runtime selection. Malformed Publication declarations
are invalid at definition time.

---

## 5. V1 User Authoring API and Canonical Publication Material

### 5.1. Frontend Discipline

V1 Publication is authored in a separate Kotlin or Java source declaration and selected through the interface IDL's
`publication` slot.

The host declaration is source evidence only. It is never instantiated for Contract authority. Package placement and
runtime class identity do not survive as authority. Resolution lowers the declaration into canonical Kontrakt material.

The manifest is declaration-only. Inheritance cannot add Publication meaning, and generic type arguments cannot encode
it. An annotation cannot establish Publication authority. Methods and callbacks are not Publication entries. The
constructors never execute.

```text
restricted host-language Publication declaration
    ↓
IDL publication slot selection
    ↓
resolution of declared Publication meaning
    ↓
qualification in the applicable Binding
```

The IDL supplies the Publication role. The applicable Binding qualifies its declared requirements under Section 4.9.

### 5.2. V1 Publication Source Grammar

The existing declaration-only manifest discipline of Section 5.1 remains in force. The former selection-only grammar
cannot express the formation relation adopted in Section 4.3. The concrete syntax for declaring that relation remains
open (Section 8).

### 5.3. IDL Binding

The interface IDL selects one exact Publication source symbol through the existing Publication slot.

```text
operation placeOrder(...) : OrderResult {
    contractPipeline {
        ...
        publication PlaceOrderPublication
        ...
    }
}
```

The Publication declaration does not repeat the Operation or Policy World. It declares its own source and target
requirements; their correspondence to the selected meanings follows Section 4.9.

The exact textual syntax for Policy World composition remains owned by the Policy and Governance frontend work.

### 5.4. Positive Authorization in Source

Only an explicit formation relation grants outward authorization. There is no separate publish command, negative
exclusion rule or material wildcard. A whole-value relation follows Section 4.5.

### 5.5. Source Resolution

A source designation must resolve against the declared source requirement and the selected Operation Result under
Sections 4.5–4.9. Host accessibility cannot supply a missing designation.

### 5.6. Target Resolution

A target designation must resolve against the declared target requirement and the applicable Output under Sections
4.6 and 4.9. Neither host naming conventions nor type compatibility can supply a missing formation relation.

### 5.7. Canonical Publication Material

Canonical Publication material must preserve the meaning of the declared formation relation (Section 4). Its
requirements must remain distinguishable from their correspondence in the applicable Binding. The complete material
and its establishment boundary remain open (Section 8).

Host declaration structure does not survive as Publication authority. The backend may encode the established meaning
in any deterministic representation.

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

This ADR does not choose a concrete Publication IR or runtime carrier.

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

Verification must preserve the source and target requirements and their exact correspondence (Sections 4.5–4.9).
Unknown designations are invalid. The relation must be explicit; type compatibility alone supplies neither a mapping
nor outward authority. The detailed mapping cardinality and completeness laws remain open (Section 8).

No executable authoring form may add Publication meaning. The concrete authoring grammar remains open (Section 5.2).

Build strategy does not change Publication meaning. Clean and incremental compilation must agree. Cache reuse must agree
with recomputation. Parallel execution cannot change the formation meaning.

Incremental invalidation follows exact dependencies. Changes to the Result or Output surface affect Publication
material that depends on the changed meaning. Reuse remains subject to current validity; equality alone cannot confer
outward authority.

Persisted Publication IR and compiler caches remain implementation material. Their storage versions are separate from
Contract Version.

---

## 8. Deferred Decisions

The detailed formation law remains open, including mapping cardinality and the conditions for complete formation.
The exact actual application and establishment meaning are also open.

The declaration's determinants and semantic equality remain to be specified, together with its Version boundary.
The concrete authoring grammar and complete resolved HIR are deferred. The Definition and Binding establishment laws,
actual application material and semantic consumption protocol remain open.

The package spelling of frontend support symbols is deferred. Their package names do not become Contract authority.

The scheduling relation between active processing boundary completion and establishment of the Operation Result
remains Whole-Machine work. This ADR requires only that Publication receive the already-established result.

Diagnostic Evidence / Retention will define how diagnostic material is retained and observed while preserving the rule
that diagnostic availability does not grant outward authority.

ADR-0059 and related earlier ADRs require separate reconciliation where they assume selection-only Publication or
prohibit its relation to Output coordinates. The outward handling of Failure is outside this Contract; its ownership
and any resulting amendment to Publication remain for separate design.

These deferred decisions do not reopen the sealed-by-default rule, explicit formation relation, existing role selection
or the separation between Publication and Output Presentation.

---