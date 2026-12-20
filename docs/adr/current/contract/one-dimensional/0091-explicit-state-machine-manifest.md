# ADR-0091: Explicit State Machine Manifest

## Status

Accepted

## Date

2026-12-15

## Revision Boundary

This Draft derives from the 2026-12-14 revision of ADR-0050. ADR-0050, accepted on 2026-07-26,
remains in force pending coordinated replacement. ADR-0089 and ADR-0090 are Accepted and govern
State and State Transition respectively.

Section 14 proposes a coordinated change to ADR-0089 Section 8 and ADR-0090 Sections 6–7 and 11.1.
Those texts still allow independent member establishment and require Established State Definitions
for Transition Definition judgment. Acceptance requires alignment on the joint boundary, Endpoint
dependencies and the treatment of conflicting declarations in Section 13.

Machine membership and IDL selection remain explicit. Java and Kotlin authors use the same
declaration surface, with Enum Entries as the basic State carrier. Each State retains its
Machine-qualified identity. Authors need not redeclare an existing pipeline condition as a State.
Section 20 identifies the remaining dependencies.

## Related

- `docs/the-most-important-thing/what-contract-is.md`
- ADR-0045: Contract Pipeline Package Architecture, Explicit State-Machine Axis, and Compiler Realization Mirror
- ADR-0046: IDL-First Interface Contract Frontend, Generated Host Interface, and Operation Realization Boundary
- ADR-0047: One-Dimensional Contract Presentations, Pipeline-Slot Selection, and Backend Realization Boundary
- ADR-0051: Budget Contract
- ADR-0052: Capacity Contract
- ADR-0053: Version Contract
- ADR-0054: Policy Contract
- ADR-0055: Whole Machine, Pipeline Composition, and Contract Concurrency
- ADR-0056: Governance Contract (Proposed)
- ADR-0057: Failure Contract, Explicit Machine Failure, Attribution, and Realization Boundary
- ADR-0058: Publication Contract
- ADR-0059: Output Presentation Contract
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
- ADR-0089: State Contract
- ADR-0090: State Transition Contract

---

The Draft17, Communication, Fullstack, Extreme, Production and Security architecture textbooks are non-normative
research background. Their implementation alternatives are not adopted by this extraction.

## 1. Context

In `OrderMachine`, the movement `Submit` ends at `Submitted` and `Close` starts there.
The Manifest declares `Submitted` once. Both movements refer to that same member.

An Interaction can select the entire vocabulary and its movements under one Machine name
and Version. Several Interactions can use the same Definition while Kontrakt keeps the
current condition of each Application separate.

## 2. Problem

Suppose a second declaration names the movement from `Draft` to `Submitted` as `Resubmit`.
Both names resolve, and both endpoints belong to the vocabulary. Examining either declaration
alone would miss the conflict. Only the complete Machine reveals that two names claim one
directed pair.

This raises two questions for the compiler. How can it report the conflict without losing either
declaration? If it rejects the Machine, what prevents a member that passed its own judgment from
surviving as an authoritative Definition of that rejected Version?

After successful establishment, a consumer may need just `Submit`.
It must be able to rely on that movement's membership without inspecting every other declaration
or mistaking an identically named movement in another Machine for this one.

## 3. Decision Drivers

- **Complete membership.** The Manifest must account for every declaration. A duplicate must
  remain visible long enough to explain why the Machine cannot establish.
- **One establishment boundary.** Members can be judged separately. None may acquire authority
  ahead of the Machine to which it belongs.
- **Precise observations.** Reading one member should require only the evidence for that use.
  Ruling out an additional member requires coverage of every possible match.
- **Stable use across change.** A new Machine Version must leave an active Application's movements
  interpretable under the Version that governs it.

## 4. Manifest Ownership and State-Machine Axis

### 4.1. Ownership and Integration Boundary

The Manifest closes a set of State and Transition declarations under one Machine Authority.
It owns membership and the correspondence between the two roles. Each member keeps its own
meaning under ADR-0089 or ADR-0090. The cross-authority constraints of ADR-0050 still apply.

These three 1D Contracts require no user realization interface. Kontrakt's internal State Machine
subsystem fulfills them under its own contracts. The 332-item worklist of 2026-12-15
is a discussion inventory. A separate ADR need not introduce another 1D role.

### 4.2. Axis Meaning

Within a Flow, the selected Machine constrains progress wherever an admitted use depends on
one of its members. For example, partial fulfillment may require an active order while leaving
its condition unchanged. The required basis must hold through the declared use boundary (ADR-0089 Sections 5 and 10.7).

No implementation may establish an unauthorized movement, even when the violation becomes
detectable only at runtime.

### 4.3. Authority and Selection Scope

An Interaction can select an existing Machine without changing its membership or establishing
a current condition. A use outside the selection's scope needs a lawful relation to that same
Machine. A matching name or host type cannot extend the scope (ADR-0047 and Section 6).

### 4.4. Independent Judgment Authority

For a request to `Submit`, Machine membership identifies the declared movement and guarantees
that its endpoints belong to the selected vocabulary. The request must also identify the
Application whose condition supplies the source (Section 8).

If that condition fails the source requirement, State owns the refusal and the Transition
Judgment cannot enter. If the source is `Satisfied` and the other prerequisites hold, the
Transition Judgment returns `Permitted`. Section 9 determines what must establish together
before the target becomes current. Sharing computation or storage preserves these distinctions (ADR-0089 Section 8.6 and
ADR-0090 Section 8).

## 5. Machine Meaning and Closure

### 5.1. Machine Meaning

A Machine names one closed movement surface. Its authority stays the same whether one Operation
uses it or several share it. An enclosing implementation object cannot define that authority.

A compiler may derive an implementation from the declared relation. The declaration prescribes
neither a workflow nor a call sequence. It grants no Operation permissions.

### 5.2. Vocabulary and Relation Closure

A Machine declares a finite, flat State vocabulary and Transition relation. Each direct declaration may
participate only once in its role. Every selected Transition endpoint belongs to the vocabulary except the
intrinsic origin source.

Lexical containment alone grants no membership. A reusable carrier acquires membership in each Machine through
its own declared relation. A foreign State Definition cannot substitute for a member merely because both refer
to the same carrier Entry.

The carrier admits empty membership sections. Section 14.2 determines whether the resolved
relation is lawful. No inferred State or movement can repair it.

### 5.3. Nominal Coordinates and Multiplicity

The flat carrier uses two roles, `states` and `transitions` (ADR-0089 Section 6 and Section 12).
A coordinate designates a declaration. Spelling and order add no identity.

Legal membership is set-like. Applying that rule while acquiring a Candidate would erase repeated
selections before judgment. Section 13.4 preserves the evidence needed to distinguish a duplicate
from a collision or an ambiguous reference. Sharing a representation cannot merge independently
identified Definitions (ADR-0089 Section 7 and ADR-0090 Section 6).

### 5.4. Origin Condition

A Machine has no default initial State. Its first State can establish only through an approved
movement from `Unestablished`, the positive origin condition of that Application. The vocabulary
contains no Entry for Origin, and no movement can target it.

If several movements start at Origin, the applicable use must identify one unambiguously.
An unavailable or damaged condition cannot justify starting again (ADR-0089 Section 9).

### 5.5. Sink and Closure

A sink has no outgoing Transition in the complete relation. It needs no terminal-State declaration.
Reaching a sink proves neither Operation success nor completion. Other obligations may remain,
and consumers may still need resources or prior observations (ADR-0090 Section 9).

### 5.6. Independent Machine Surfaces

Each Machine surface has an independent identity and closed relation. Common names or backing do not imply a
shared current condition.

An Interaction may select several Machines within one Flow. Each retains its own State and movement
relation, including when Machines reuse a carrier (ADR-0089 Section 4.2). Coordination follows Sections 9
and 10.6. Selection alone creates no product State or joint obligation.

## 6. Interface, Operation and Interaction Composition

### 6.1. Definition and Selection

The Interaction Manifest selects the **whole Machine** through an explicit IDL Binding.
Selecting `OrderMachine` makes its declared members available for qualified use without listing
them again in IDL. Registering it at Interface scope alone grants no Interaction access.

The selection leaves the Operation Definition unchanged unless its own law specifies otherwise (ADR-0046, ADR-0047 and
ADR-0088).

### 6.2. Movement, Observation and Absence

Consider three uses of `OrderMachine` from Section 12.2.

| Use              | What the Machine contributes                                                                                             |
|------------------|--------------------------------------------------------------------------------------------------------------------------|
| Require `Draft`  | Identifies the condition that must already hold in the applicable Application. The requirement cannot initiate `Create`. |
| Observe `Draft`  | Identifies the member to test. The observation grants no permission to move.                                             |
| Request `Submit` | Identifies the declared movement from `Draft` to `Submitted`. The request alone does not establish the target.           |

These uses introduce no new 1D roles. Explicit absence at a role means that no Machine relation
applies there. A failed lookup cannot supply that meaning (Section 13.3).

### 6.3. Selection Cardinality and Correspondence

A short reference such as `Draft` is sufficient only if the declarations and Bindings in the
entire admitted scope identify one qualified meaning. If two Machines in that scope both admit
`OrderState.Draft` for this use, the Enum Entry alone cannot distinguish them. A global search
or the availability of one carrier cannot settle the choice.

Distinct Bindings remain distinguishable even when they select the same Machine. Resolution may
converge only where the owning laws establish the same reference and applicable meaning.
Where a use permits omission of a Transition reference, its context and the complete relevant
relation must still identify one movement (ADR-0090 Section 4.2).

Kontrakt traces each use through its IDL Binding to the Machine in the originating Flow (Section 8). An Operation name
or State label alone cannot identify the Application.

### 6.4. Composition Boundary

For each admitted use, the selected Machine must supply the required observations for the
declared subject at the specified boundary. An Operation-bound use requires the exact
Operation Definition. One successful example cannot demonstrate coverage of all admitted cases.

Composition may require movements to establish together (Section 9). It cannot add an edge or
redirect a declared endpoint. The Interaction's declared dependencies determine logical progress.
Host call order supplies no missing dependency or implicit total order.

A State may recur at a later logical position. Composition checks the resulting progression
for cycles under ADR-0090 Section 4.3.

## 7. Relationship to the Contract Pipeline

### 7.1. Inbound Boundary

A successful inbound pipeline establishes no State by itself. If Core entry also requires
a movement, the movement must belong to the selected Machine and the request must satisfy
its own establishment conditions (ADR-0067 Section 17). Movement cannot convert an Input
or bring an earlier presentation back into the Core.

### 7.2. Core and Result-Side Boundary

Suppose an Operation requests `Submit` and must establish `Submitted` together with a result
Fact. The request identifies the movement. The returned material supplies the Fact candidate for
the independent judgments in Section 9.1. Neither the Operation's arguments nor its return value can
authorize the movement.

Successful Operation Completion requires every applicable result-side movement obligation to
be satisfied. Checking the outcome of `Submit` at completion consumes the original request's
result without issuing a second request (ADR-0088 Section 7 and ADR-0090 Section 9.1).

### 7.3. Outward Boundary

Establishing `Submitted` does not by itself authorize a public claim that the order was submitted.
That claim requires express authority under both Publication and Output. A later Publication
refusal or delivery failure cannot undo an independently established movement or Core result (ADR-0058 Section 4.12 and
ADR-0059 Section 4.10).

### 7.4. Budget, Capacity, Policy and Governance

A permitted movement may still lack Budget or Capacity. Satisfying either resource obligation
cannot authorize the movement. Section 9 applies when their results must establish together.

The applicable World qualifies the Machine use (Section 17). A Policy selection cannot grant
movement permission or silently change a declared edge. Observing a State cannot select a
Policy or change the governing World (ADR-0054 Section 3.7).

### 7.5. Independent Continuation

At a boundary that requires movement, a successful movement cannot compensate for another
unsatisfied obligation. If one judgment refuses, every independently reachable judgment
at that boundary must still proceed. This requirement imposes no execution order (ADR-0057 Section 4.3.3).

### 7.6. Contract Results as Movement Basis

A movement can rely on another Contract's established result only when both laws admit the
declared dependency. The result must belong to the required application and be usable at the
specified boundary. A generic success flag that loses this correspondence is insufficient.

Use the producer's judgment as established (ADR-0063 and ADR-0075). Distinguish a prerequisite
from a result that must establish together with the movement (Section 9.1).

### 7.7. Dependencies and No Hidden Workflow Authority

A movement judgment requires Complete Basis. If a Fact must establish together with `Submit`,
the joint outcome cannot also be a prerequisite for judging `Submit`. A provisional result
cannot resolve that dependency cycle (ADR-0063 Section 8.7 and ADR-0090 Section 8.2).

Observing a State or requesting a movement cannot trigger another Contract. Neither action
can select a new Interaction or repeat a pipeline position.

## 8. Machine Application Within a Flow

### 8.1. Application Identity and Lifetime

A Machine Application is the use of a selected Machine within one actual Flow. Kontrakt manages
its identity and lifetime internally. The author supplies neither an identifier nor a storage key
and writes no lifecycle code.

**Each Application has exactly one current condition.** It starts at Intrinsic Origin (Section 5.4).
After the first successful movement, one member State is current even if the vocabulary spans
several Enums. Section 6.3 identifies the Application for each request or observation. Section 17
governs the meaning of its condition.

Suppose two Flows select the same Machine for the same order number. Each has its own Application.
Equal arguments or Facts cannot make the Flows share a current State. Sharing a carrier or physical
storage has no such effect either. Previously published information entering the second Flow
passes through its ordinary Input boundary (ADR-0055 Section 3.4).

### 8.2. Continuity and Completion

Delegating a call within the same qualified use preserves the Application and request attribution.
A fresh request has its own Movement Application. Revalidation or repeated internal work on an existing
request creates no new request (ADR-0090 Section 8.1).

If Kontrakt reconstructs a condition during the Flow, it must establish continuity of the exact
Application, applicable meaning and authoritative condition. Equal payload or retained history alone
cannot supply that evidence. Incomplete or untrusted material cannot establish a condition.

When the Flow ends, the Application can no longer serve as a source for movement. Retained results
remain attributable to that Flow for as long as their consumers require them. Section 9.3 governs
failure at an earlier boundary. This lifetime rule introduces no durability, restart or recovery protocol.

## 9. Joint Establishment and Independent Obligations

### 9.1. Scope of Joint Establishment

A movement and a Fact change may establish independently. When their declared obligations
require joint establishment, Kontrakt presents one internal Change Proposal to the independent
judgments (ADR-0069 Sections 16–17). Users neither declare nor inspect it. Another change may
join only through an admitted Composition under its owning law.

The lifetime of a Machine Application does not determine transaction scope. The Transaction ADR
settles whether a transaction covers a Stage, a Flow or another boundary.

### 9.2. Indivisibility and Observation

One indivisible establishment may include movements from several Machine Applications in the Flow (Section 10.6). Each
Application can contribute at most one successful movement. A second movement
would either reuse the displaced source or require the first target to have established already (ADR-0090 Section 8.6).

Even across Applications, a movement that requires another movement's established target must
follow it in a separate establishment (Section 7.7).

Across all participants, every required judgment must apply to the same complete proposal at
establishment (ADR-0090 Section 8.6). The rules for indivisibility and coherent observation in ADR-0089
Sections 9.6 and 10.7 apply to the entire proposal.

### 9.3. Earlier Results and Later Obligations

At failure, Kontrakt preserves the actual condition and accounts for every request. Each available
result retains its judgment and establishment attribution. A pending request or an uncertain outcome
cannot establish that the target was reached (ADR-0090 Section 9).

Consider two ways an Operation can fail after requesting `Submit`.

| What happened                                                              | Condition at failure                                                                  |
|----------------------------------------------------------------------------|---------------------------------------------------------------------------------------|
| `Submit` succeeded independently before later work failed.                 | `Submitted` remains current unless a later movement replaced it.                      |
| `Submit` required joint establishment with a result Fact that was refused. | The proposal never established `Submitted`. Earlier independent establishments stand. |

The Operation outcome alone cannot tell the two cases apart.

Recording the failure under ADR-0057 neither inserts a `Failure` State nor requests a Transition.
Joining movement to outward formation or delivery requires express authority from the
participating Contracts.

## 10. Contract Concurrency and Interference

### 10.1. Contractual Concurrency

Two uses interfere when one constrains what the other may observe or establish. For example,
a shared Fact or resource obligation can couple different Machines. Matching State names or
Machine identities alone cannot establish interference. Neither can physical contention (ADR-0055).

### 10.2. Competing Movements

Two movement applications may observe the same source and independently obtain permission. This does not
authorize both target changes. Each successful establishment requires the condition and joint obligations
applicable at its own boundary.

If `Fill` and `Cancel` lead from `Active` to different targets, establishment of one prevents permission based
solely on the prior `Active` condition from justifying the other on the same Machine application. Neither
movement gains priority from this restriction.

### 10.3. Ordering of Accesses

When the order of accesses affects a required observation, the governing Contracts must determine
the necessary order and its scope. This applies to reads and movement requests on the same
Machine Application as well as coordinated uses under Section 10.6. A partial order suffices.
Composition checks the declared dependencies. The canonical machine plan must preserve their
semantic order (ADR-0057 Section 4.3.3).

For example, reading the current condition before a successful `Fill` can yield `Active`, while
reading it afterwards yields `Filled`. The final State is the same in both cases. Even two requests
for the same movement can differ in which request established the target (ADR-0090 Section 8.6).

If the required order is missing, the use is inadmissible. Kontrakt cannot supply it by choosing
the first request to finish, imposing a fixed tie-breaker or declaring every request a business failure.
Section 10.5 governs accesses that preserve the same observations in either order.

### 10.4. Coherent Observation Under Interference

Several individually valid observations may be incompatible. A consumer must obtain a combination lawful for
its exact application, preserving the applicable source and complete required results under the declared joint
establishment relations.

Historical truth does not ensure current applicability. A later observation cannot retroactively authorize an
earlier unlawful use. Coherence covers the requested meaning, not unrelated material globally.

### 10.5. Independent Work and Semantic Equivalence

For the same governing Definitions and World, the complete basis and admitted order must
determine the required outcome. Independent work may be rearranged only if each required
observation retains its meaning and attribution.

The compiler may prove independence from established relations and qualified realization
knowledge. Lack of a known conflict is insufficient. Topology alone cannot reveal the effects
of outstanding work or actions that preserve State.

### 10.6. Cross-Machine and Whole-Machine Composition

Within a Flow, a joint obligation or ordering constraint must identify the participating
Applications and what each owes. Each Machine retains its movement authority. Coordination
across independent Cores requires an explicit relation under ADR-0055.

## 11. Relationship to the Implementation Pipeline

### 11.1. Realization Boundary

**Operation author.** The author owns the business algorithm and decides which movements its
branches request for a given result.
A branch may make any number of explicit requests, including none. The author may delegate a
call to a helper. Kontrakt cannot infer a missing call from a return value or run another
Operation to reach a State (ADR-0090 Sections 5.3–5.5).

**Kontrakt.** Kontrakt maintains the current condition and supplies the access in Section 12.5.
It enforces the required judgments at their declared boundaries. The caller cannot assign a
State or turn a failed request into successful Operation Completion by returning a value.

The compiler derives execution from the applicable obligations. It may reject a proven illegal
use before execution. Where legality depends on actual conditions, Kontrakt checks them at
runtime. Inconclusive analysis supplies no refusal.

Kontrakt handles scheduling and synchronization internally. It also manages memory, so the user
needs no Machine coordination code.

### 11.2. Preservation Across Execution and Communication

A logical dependency need not create a separate execution stage or message. Section 19.2
governs the preservation of meaning when work is combined or separated.

The consumer must obtain the required observation. Receipt of a notification alone cannot
establish State or applicability. A missing notification cannot establish that no movement occurred.

### 11.3. Effect and Completion Boundary

An indivisible movement gives no general guarantee about external effects. The realization
may claim only the atomicity it can support. If State establishment fails, that failure alone
cannot authorize repeating a non-repeatable effect. A physical retry must preserve the exact
Application and every required observable effect.

## 12. Authoring and Source Qualification

### 12.1. Source Boundary

The frontend obtains Machine meaning from admitted declarative source. Explicit selection
and membership grant roles under ADR-0046, ADR-0047 and ADR-0071, subject to platform law.
Host shape alone grants no role.

Acquisition must preserve one coherent interpretation of the complete declaration. Provenance
identifies the evidence without granting movement authority. Ambiguity or an unsupported
construct leaves the affected meaning unresolved. Partial recovery cannot fill that gap.

### 12.2. Machine Authoring Surface

Java and Kotlin authors use the same declaration-only Machine DSL. The `states` section selects
Enum Entries. Each named row in `transitions` declares a directed movement and makes it a member
of the Machine. The following example uses the illustrative syntax of ADR-0090 Section 5.1.

```text
import example.order.contract.OrderState

machine OrderMachine {
    version Stable

    states {
        OrderState.Draft
        OrderState.Submitted
        OrderState.Closed
    }

    transitions {
        Create : Unestablished -> Draft
        Submit : Draft         -> Submitted
        Close  : Submitted     -> Closed
    }
}
```

An import shortens a reference without selecting a member. A short endpoint name must resolve
uniquely within the declared membership. The Interaction selects `OrderMachine` once under
Section 6.1. No separate host declaration or executable registration is required for a Transition.

The frontend interprets selected declarations under ADR-0079 and the owning 1D law without
instantiating Enums or executing user code. ADR-0085's internal type architecture remains Draft.

### 12.3. Resolved Meaning and Provenance

Resolving an Enum Entry identifies its source declaration. Forming a Machine-qualified State
Candidate also requires its declared membership. The frontend resolves each membership occurrence
and its endpoints under the applicable Authority and Version candidate coordinates.

File layout and acquisition order carry no movement meaning. The same applies to incidental
host details such as allocation history and Enum ordinals. Section 13.5 governs when different
spellings or presentations denote the same meaning.

### 12.4. No Authored Realization

Authors declare a movement without a body or guard. They cannot attach a dispatcher or
callback to choose a movement, or supply an independent executable predicate.

A Machine has no expression language of its own. Any evaluated result it consumes remains
subject to the supplying Contract's expression law (Section 7.6). This includes its guarantees of totality,
determinism and termination.

### 12.5. Generated Machine Access

Kontrakt generates access to the selected Machine for the applicable Interaction. The Binding
identifies the authorized use within the Application. The Operation's factual signature stays
unchanged. A helper or service may receive this access within the same use (Section 8.2).
It cannot carry authority into another Flow or replace another Interaction's Binding.

**Observation.** The caller may read the current condition or test for an exact member State (ADR-0089 Section 10.2). A
read preserves the condition at the observation boundary. A later
movement cannot change that observation. The test yields `false` at Intrinsic Origin. If the Entry is
outside the Machine or the observation is unavailable, the test yields no valid Boolean answer.
The author may branch on these observations using ordinary host-language control flow.
Generated access offers no separate movement eligibility query. A successful State test neither
reserves a movement nor supplies the required source judgment.

**Movement.** Each generated movement method requests its exact declared Transition and returns
no result value. For example, the following calls request `Submit` from Section 12.2.

```kotlin
orderMachine.submit()
```

```java
orderMachine.submit();
```

A return from the call alone establishes neither success nor failure. For example, a request
may still depend on a result Fact that the Operation has yet to supply. Kontrakt tracks each
request internally and applies the completion and failure rules of ADR-0090 Sections 9.1 and 10.3.

**Host representation.** The frontend and SDK determine host names and observation types, including
the representation of Entries from different Enums. Generation must preserve exact member
correspondence through name collisions and delegation. Retained declarations must remain usable
without the Kontrakt runtime (ADR-0090 Sections 5.3 and 11.1). Realization determines how to supply
access. This Contract requires no particular injection mechanism or runtime object.

## 13. Resolved State Machine HIR

### 13.1. Resolved State Machine Definition Candidate

The Candidate identifies the exact Machine Authority and resolved Version candidate coordinate.
Two determinants define the Machine's meaning.

**Declared State Vocabulary** covers every State membership occurrence and its resolved condition.

**Declared Transition Relation** covers every Transition membership occurrence and its resolved
movement, including the directed Source and Target under ADR-0090 Section 6. A pair of endpoints
alone cannot identify a Transition.

```text
Resolved State Machine Definition Candidate
    Machine Authority
    Resolved Version Candidate Coordinate
    Declared State Vocabulary
        StateDefinitionCandidateRef for each unambiguous occurrence
    Declared Transition Relation
        StateTransitionDefinitionCandidateRef for each unambiguous occurrence
```

Authority and Version qualify Definition identity separately from these determinants (ADR-0053 and
Section 17). The resolved coordinate supplies no authoritative Version Binding. Physical Generation
does not determine Version.

The following example uses the member labels from ADR-0089 Section 7.3. They identify exact
references within the example. Their order and spelling impose no storage or identity requirements.

```text
Resolved State Machine Definition Candidate
    Machine Authority
        → OrderMachine
    Resolved Version Candidate Coordinate
        → OrderMachine / Stable
    Declared State Vocabulary
        StateDefinitionCandidateRef S1 → OrderState.Draft
        StateDefinitionCandidateRef S2 → OrderState.Submitted
        StateDefinitionCandidateRef S3 → OrderState.Closed
    Declared Transition Relation
        StateTransitionDefinitionCandidateRef T1 → Create
        StateTransitionDefinitionCandidateRef T2 → Submit
        StateTransitionDefinitionCandidateRef T3 → Close
```

The State Transition Candidate Endpoints Projection (ADR-0090 Section 6.4) supplies the following
relations through the three Transition references.

| Transition  | Source                             | Target |
|-------------|------------------------------------|--------|
| T1 · Create | Intrinsic Origin (`Unestablished`) | S1     |
| T2 · Submit | S1                                 | S2     |
| T3 · Close  | S2                                 | S3     |

`S2` belongs to the vocabulary once. Its two endpoint roles add no State membership occurrences.
Intrinsic Origin has no State Definition Candidate.

### 13.2. Candidate Reference and Shape

`StateMachineDefinitionCandidateRef` identifies one exact current State Machine Definition Candidate
under ADR-0071 Section 4.5. One Machine Authority owns one Machine Definition per Version.

```text
StateMachineDefinitionCandidateRef
    Resolved Version Candidate Coordinate
        → exact Machine Authority / Version Identity
```

Only members require an authority-local coordinate. ADR-0089 Section 7.2 and ADR-0090 Section 6.2
define their reference domains. Each member shares the Machine qualification and retains its own
declaration correspondence. Direct observations preserve the owning Candidate and role.

Members can resolve their Nominal Machine Scope and Version before the complete Machine Candidate
exists. The scope must agree with the completed Candidate's nominal identity. A scope reference
alone cannot identify the complete Candidate or establish membership.

Reference kinds remain distinct even with shared encoding. Candidate references cannot satisfy
Established Definition or actual Application requirements.

### 13.3. Membership and Use Placement

For the selection in Section 6.1, the selecting IDL/HIR subject retains each occurrence
under ADR-0046 and ADR-0071.

| Relation              | Information retained                                                      |
|-----------------------|---------------------------------------------------------------------------|
| Selection             | The selecting subject and the scope of its role.                          |
| Target                | The exact Machine reference with the applicable qualifiers.               |
| State or movement use | The qualified member reference retained by the subject declaring the use. |

The selecting law determines cardinality and any source restrictions. HIR must distinguish
explicit non-selection from an unresolved reference.

### 13.4. Information Retention and Cardinality

The Candidate retains all resolved membership occurrences, including duplicates and declaration
collisions. For example, `S1, S1, S2, S3` has four occurrences. Removing the second `S1` would conceal
a violation before judgment. Two distinct Transitions with equal endpoints also remain distinguishable.

A coordinate collision can leave every declaration fully interpreted while preventing selection by
that coordinate. The owning membership role preserves each declaration's complete resolved meaning,
multiplicity and attribution. It exposes no ambiguous Member Reference. Section 13.6 illustrates this
case. Source locations can distinguish evidence without becoming identity coordinates.

Complete coverage includes an explicitly empty domain. Incomplete acquisition cannot establish
emptiness. If a declaration itself lacks required meaning, such as a uniquely resolved Target,
ADR-0071 governs the affected observation.

Each Transition has one Source and one Target. Acquisition order and host parameter order may remain
as provenance but carry no movement meaning in the flat profile.

### 13.5. Semantic Equality and Convergence

ADR-0063 and ADR-0071 govern identity and equality. State and Transition meaning follow ADR-0089
Section 7 and ADR-0090 Section 6 respectively.

| Comparison          | Required agreement                                                                                                                                                       |
|---------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Candidate Reference | The same exact current State Machine Definition Candidate.                                                                                                               |
| Candidate meaning   | Both determinants in Section 13.1 agree for every member identity and meaning. Multiplicity and resolved conflicts must match. Compare Version qualification separately. |
| Complete Projection | The same subject under the same Authority and Version qualification, with full agreement on meaning and direct references.                                               |

Different admitted carriers converge only when their roles and authoritative identities agree
as well as their determinants. Equal content cannot merge distinct nominal or Versioned Definitions.
Non-determining evidence may remain with its producer. Neither erasing the carrier nor comparing
its content establishes current validity.

### 13.6. Resolved State Machine HIR Candidate Protocol

The **State Machine Definition Candidate Projection** exposes the exact Candidate Reference and
the complete meaning in Section 13.1 under ADR-0071's read-only protocol. In the following example,
`M1` identifies the Candidate above. Each member label denotes its full typed reference.

```text
State Machine Definition Candidate Projection
    StateMachineDefinitionCandidateRef M1
    Machine Authority
        → OrderMachine
    Resolved Version Candidate Coordinate
        → OrderMachine / Stable
    Declared State Vocabulary
        → S1, S2, S3
    Declared Transition Relation
        → T1, T2, T3
```

**Fine-Grained Semantic Projections**

The two membership projections cover their entire respective roles under Section 13.4.

```text
Machine Candidate State Membership Projection
    StateMachineDefinitionCandidateRef M1
    StateDefinitionCandidateRef S1
    StateDefinitionCandidateRef S2
    StateDefinitionCandidateRef S3

Machine Candidate Transition Membership Projection
    StateMachineDefinitionCandidateRef M1
    StateTransitionDefinitionCandidateRef T1
    StateTransitionDefinitionCandidateRef T2
    StateTransitionDefinitionCandidateRef T3
```

For a separate Candidate `M2`, two rows name `Submit` under the same Machine qualification.
Both endpoint pairs resolve. The complete role can expose the conflict directly.

```text
Machine Candidate Transition Membership Projection
    StateMachineDefinitionCandidateRef M2
    Nominal Machine Scope                → OrderMachine
    Resolved Version Candidate Coordinate → OrderMachine / Stable
    StateTransitionDefinitionCandidateRef T1 → Create
    Conflicting declarations
        Nominal Movement    Source    Target
        Submit              S1        S2
        Submit              S1        S3
```

Neither row can supply a unique selection of `Submit`. The two declarations remain attributable
even if their endpoints coincide.

The **Machine Selected Member Meaning Projection** exposes one unambiguously resolved member in
its declared role. The exact reference provides the member's complete meaning through ADR-0089
Section 7.4 or ADR-0090 Section 6.3. The example expands the movement and endpoints of `T2` under
the shared `OrderMachine / Stable` qualification.

```text
Machine Selected Member Meaning Projection
    StateMachineDefinitionCandidateRef M1
    Membership Role
        → Transition
    Selected Member
        → StateTransitionDefinitionCandidateRef T2
    Selected Member Meaning
        Nominal Movement → Submit
        Nominal Machine Scope → OrderMachine
        Resolved Version Candidate Coordinate → OrderMachine / Stable
        Source → StateDefinitionCandidateRef S1
        Target → StateDefinitionCandidateRef S2
```

For each Projection, equality requires the same subject in the same role. The exposed meaning
and reference correspondence must agree over the entire requested scope. Reading one member
leaves the others unexamined. Endpoint observations alone cannot prove lawful membership.
Candidate observations confer no movement permission and establish no actual condition.

Derived analysis remains outside Candidate meaning (Section 16.7). CRI may prepare compiler-time
relations under ADR-0077 Section 14.7. Selection legality and current State interpretation remain
with their respective authorities.

### 13.7. HIR Seal and Legal Establishment Entry

Seal preserves the source interpretation and its correspondence to the judgment. The required
meaning and direct relations must be complete for the observation unit.

| Observation                          | Seal boundary                                                                                                         |
|--------------------------------------|-----------------------------------------------------------------------------------------------------------------------|
| Complete membership of `M2`          | Both conflicting declarations in Section 13.6 remain visible with their attribution. Machine can judge the collision. |
| Unique selection of `Submit` in `M2` | The reference remains unresolved. The dependent judgment cannot enter.                                                |
| Partial Projection                   | Only its declared scope is covered. Incomplete or recovered material cannot stand for complete membership.            |

Seal decides neither legality nor Binding. A fully resolved violation, including a prohibited
cycle, belongs to the responsible judgment. Seal failure belongs to the compiler under ADR-0071
and cannot produce a refusal for a judgment that never entered.

### 13.8. Handoff and Protocol Evolution

Section 14 consumes visible HIR. Every determinant must be traceable to its outcome. Establishment
cannot recover omitted meaning from the original source or host objects. Compiler-private
knowledge cannot supply it either.

An extension may add qualified Machine observations without changing Definition meaning.
A consumer cannot silently drop an unsupported requirement or interpret it as absence.
ADR-0071 and ADR-0075 govern observation lifetime.

## 14. State Machine Definition Establishment

### 14.1. Judgment Subject and Entry

Each authority judges its own complete, visible Candidate under the exact Owning Authority and the
Machine Version Binding corresponding to the resolved coordinate. Section 13.6 supplies the Machine
observation. Member judgments use ADR-0089 Section 7.4 and ADR-0090 Section 6.3. A combination of
legal Projections suffices when it covers everything the judgment requires (ADR-0063 Section 4.7.1).

| Authority        | Subject                              | What the judgment determines                                                              |
|------------------|--------------------------------------|-------------------------------------------------------------------------------------------|
| State            | One nominal condition                | Whether the exact declaration and Machine scope satisfy State law.                        |
| State Transition | One named movement                   | Whether its directed Source and Target correspond to the declared movement in that scope. |
| Machine          | One complete vocabulary and relation | Whether the declarations can participate together under Section 14.2.                     |

The selecting Interaction and its Operation contribute no Definition prerequisite. Actual conditions
and requests arise only on application.

### 14.2. Membership Legality and Closure

Machine checks the complete roles in Sections 5.2–5.3 against four requirements.

- Each member coordinate must designate exactly one declaration.
- Each ordinary Source and every Target must identify the exact State in this vocabulary.
- Each directed pair admits at most one Transition, including pairs that start at Intrinsic
  Origin (ADR-0090 Section 4.2).
- At least one Transition must lead from Intrinsic Origin to a member State.

The last requirement rules out an empty vocabulary or relation while allowing several first
movements (Section 5.4).

A Machine may contain unreachable States, unreachable Transitions or disconnected parts. Reachability
analysis can identify them under Section 16.7. A sink may still support observation or continuation.
A cycle in the State graph alone cannot decide the legality of a composed progression (Section 6.4).

### 14.3. Independent Judgments and Semantic Dependencies

Resolving a short Endpoint name requires enough of the State declaration scope to prove a unique
target. It need not wait for the complete Transition relation. For example, interpreting `Submit`
requires exact references to `Draft` and `Submitted`. Its judgment can use those resolved meanings
without waiting for every State judgment to finish.

Machine uses the direct Endpoint observations of ADR-0090 Section 6.4 to judge their correspondence
across the vocabulary. Each authority relies on guarantees already supplied by the others. Only an
actual dependency delays a judgment. In particular, a completed collision in Section 13.4 can be
judged even when the conflicting coordinate cannot supply an individual Member Reference.

### 14.4. Joint Definition Establishment

One Machine Definition and all its declared State and State Transition Definitions acquire authority
together. Each owner retains its judgment and establishes its own Definition. The indivisible boundary
is reached when all three conditions hold.

1. Every required member judgment and the Machine judgment have succeeded for the same complete
   declaration under the qualification in Section 14.1.
2. The participating Definitions correspond exactly to the judged membership. Every direct relation
   resolves coherently within that result, including each Transition's correspondence to the State
   Definitions that establish with it.
3. The judgments and their prerequisites remain valid at establishment. Coverage still supports
   every claim of completeness, uniqueness and absence, including the exclusion of additional
   conflicting members.

Before that boundary, independent work may use lawful Candidate observations and judgment evidence.
No participant gains a new Established Definition Reference early. At the boundary each Definition
has its own identity and exact direct relations (Section 15). A consumer may then observe a narrower
Projection under Section 16 without reconstructing the full Machine.

A change between judgment and establishment requires current evidence for every affected guarantee.
For example, an added Transition can invalidate pair uniqueness while preserving each previously
observed Endpoint. Unaffected evidence may remain usable under Section 18. Neither an earlier
attempt nor a shared Generation number proves that the observations belong together.

### 14.5. Definition-Time Required Basis and Applicability

None of these Definition judgments requires a member to have established independently.
An ordinary endpoint identifies a State Candidate. Intrinsic Origin requires no State Definition.
The successful judgments in Section 14.4 belong to the same establishment. Treating its outputs
as prior Basis would create a cycle under ADR-0063 Section 8.7.

The following classifications apply only to Definition judgment.

| Requirement                                    | Status                      |
|------------------------------------------------|-----------------------------|
| Owning Authority and Version Binding           | Required under Section 14.1 |
| Required Basis instances and their resolution  | `NOT-APPLICABLE`            |
| Basis Binding and Complete Basis               | `NOT-APPLICABLE`            |
| Separate Applicability or arbitration judgment | `NOT-APPLICABLE`            |

Binding and Composition retain their own requirements under Section 6. Actual Movement follows
ADR-0090 Section 8.

### 14.6. Definition Judgment Results and Attribution

Under the current carrier law, lawful entry leaves no further independent State or Transition
Definition violation. A successful member judgment satisfies only its share of Section 14.4.
Machine owns the following distinctions.

| Case                                                               | Result and attribution                                                                                                                           |
|--------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------|
| All joint conditions hold                                          | The complete group establishes as shown in Section 14.7.                                                                                         |
| Machine finds a membership violation after entry                   | One State Machine Definition Refusal identifies the qualified Candidate. It preserves each violated obligation with all implicated declarations. |
| A required input is unresolved, unavailable or inapplicable        | The dependent judgment cannot enter. The prerequisite retains its own attribution.                                                               |
| Loss of trust or compiler failure leaves the outcome indeterminate | Preserve the uncertainty under ADR-0063 Section 4.7.2. Neither success nor refusal may be inferred.                                              |

If joint establishment fails, the attempt establishes no new participant Definition. Earlier
independent results remain intact. A later failure elsewhere cannot undo a completed joint
establishment. World visibility and durable history publication follow ADR-0063 Sections 6.9 and
10.7–10.8 and ADR-0053 Section 4.3.

**Conflict attribution.** Consider a Candidate with three independent violations.

- The vocabulary lists `Closed` twice.
- Both `Submit` and `Resubmit` declare `Draft → Submitted`.
- No movement starts at Intrinsic Origin.

The repeated `Closed` leaves both endpoints of `Submit` unambiguous. Machine can therefore report
all three violations in one refusal. In `M2` (Section 13.6) the conflict concerns the name
`Submit`, which two declarations claim for different pairs.

Continue every independently reachable judgment while its inputs remain trustworthy. Preserve each
established violation with its own declaration evidence through the end of compilation so the final
diagnostics report all conflicts. A late result must still match the Candidate it judged. Grouping
diagnostics must preserve independent causes and must never invent a failure for an unentered judgment.

### 14.7. Establishment Example and Handoff

For `M1` in Section 13.6, the three State judgments cover `S1–S3` and the three Transition judgments
cover `T1–T3`. Machine judges their complete relation. The labels below identify the seven results
of this one successful establishment.

```text
State Machine Definition Candidate Projection     M1
Owning Authority Binding                          OrderMachine
Version Binding                                   OrderMachine / Stable
Successful State judgments                        S1, S2, S3
Successful State Transition judgments             T1, T2, T3
Successful Machine membership judgment            M1
Current correspondence and coverage               Section 14.4
    → Joint Definition Establishment
        M1 → M
        S1 → D1     S2 → D2     S3 → D3
        T1 → E1     T2 → E2     T3 → E3
```

If the Target of `Close` cannot resolve, the complete relation is unavailable even when `Submit`
can be judged. No smaller Machine takes the place of `M1`.

## 15. Established Material, Identity and World Placement

### 15.1. Established State Machine Definition Material

Machine owns one Definition with two direct membership relations. In the example from Section 14.7,
the six member references preserve the complete vocabulary and movement relation. Each member
retains the meaning established by its own authority.

```text
Established State Machine Definition
    EstablishedStateMachineDefinitionRef           M
    Owning Authority Binding                       OrderMachine
    Version Binding                                OrderMachine / Stable
    Established State Vocabulary
        EstablishedStateDefinitionRef              D1 → OrderState.Draft
        EstablishedStateDefinitionRef              D2 → OrderState.Submitted
        EstablishedStateDefinitionRef              D3 → OrderState.Closed
    Established Transition Relation
        EstablishedStateTransitionDefinitionRef    E1 → Create
        EstablishedStateTransitionDefinitionRef    E2 → Submit
        EstablishedStateTransitionDefinitionRef    E3 → Close
```

| Transition  | Source           | Target |
|-------------|------------------|--------|
| E1 · Create | Intrinsic Origin | D1     |
| E2 · Submit | D1               | D2     |
| E3 · Close  | D2               | D3     |

The Transition Definitions supply these endpoints directly (ADR-0090 Section 7.3). The single
membership of `D2` supports both uses. Intrinsic Origin has no State Definition. Membership and
joint establishment introduce no additional Definition, group identity or transaction reference.

### 15.2. Definition Identity, Equality and Integrity

Machine owns one Established reference domain. One Definition per Version requires no additional
authority-local coordinate (Section 13.2).

```text
EstablishedStateMachineDefinitionRef M
    Version Binding → OrderMachine / Stable
```

The Owning Authority Binding must be directly recoverable. The Version Binding may supply it.
ADR-0089 Section 8.3 and ADR-0090 Section 7.3 retain the authority-local coordinates of the members.

| Comparison                    | Required agreement                                                                                                                |
|-------------------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Nominal Machine Identity      | The same Machine Authority.                                                                                                       |
| Definition Meaning            | Both roles contain the same nominal declarations with the same meanings. Directed endpoints must correspond. Order is immaterial. |
| Versioned Definition Identity | Nominal Machine Identity and exact Version Identity.                                                                              |
| Established Reference         | The same exact authoritative Definition.                                                                                          |

Membership binds each member to its declared role under the Machine's Authority and Version.
That qualification alone cannot identify the right endpoint. Replacing the Target of `E2`
with `D3` would violate the established direction even though both States belong to `M`.

The Definition remains intelligible without the originating HIR. Candidate references cannot
supply Established authority. Lawfully established Candidates may correspond to the same Definition
when identity and meaning agree (ADR-0063 Section 6.4). ADR-0053 governs conflicts at one Version.

### 15.3. Application and Occurrence Correspondence

The Binding and Flow correspondence in Section 8 identifies the Machine Application without
requiring a separate Application or current-condition reference.

To identify which visit to `Draft` established the condition, follow the successful request's
`EstablishedMovementOccurrenceRef` to its Target Establishment (ADR-0089 Section 10.3 and
ADR-0090 Section 8.7). An unsuccessful request records its intended target and causes but
supplies no such establishment. Neither a source judgment nor Permission alone supplies a completed
Movement Occurrence.

Machine establishes no additional result over these occurrences. Independent Established Machine
Occurrence Material, Reference and Projection are `NOT-APPLICABLE`.

### 15.4. Canonical Contract World

The Canonical Contract World contains the Machine and each jointly established member as separately
referenceable Definitions, together with authoritative Bindings under their owning laws. Actual
Applications, conditions and Movement results retain their applicable World and Version outside
Definition membership. World visibility alone says nothing about an Application's availability.

After joint establishment a consumer may observe `E2` alone when its required relations are coherent (ADR-0063 Section
10.7). If `E3` is unavailable, an independently supported observation of `E2` may
remain usable. A claim covering all endpoints requires sufficient evidence. Loss of trust in
the joint establishment itself precludes reliance on any participant whose authority depends on it.

## 16. Established Semantic Protocol and Legal Consumption

### 16.1. Protocol Boundary

A read-only Machine observation identifies the exact subject and the scope for which Kontrakt
guarantees a complete, valid answer (ADR-0063 Section 11 and ADR-0075). The consumer may rely
on that answer without acquiring the right to manage or reconstruct private material.
Source evidence cannot replace the observation. No separate transport is required.

### 16.2. Established State Machine Definition Projection

The Projection exposes all material in Section 15.1. Equality requires the same qualified
Definition with both determinants intact. Every direct relation must agree, even when the
referenced members are read separately (ADR-0063 Section 11.3).

```text
Established State Machine Definition Projection
    EstablishedStateMachineDefinitionRef M
    Owning Authority Binding  → OrderMachine
    Version Binding           → OrderMachine / Stable
    Established State Vocabulary     → D1, D2, D3
    Established Transition Relation  → E1, E2, E3
```

The Binding owner supplies the selection qualified under Section 13.3. A consumer can distinguish
two uses of the same Definition without treating either Binding as movement permission.

### 16.3. Direct and Fine-Grained Definition Observations

The **Direct Established Relation Projection** preserves the exact source, role and target.
For membership, the target is a typed member reference. Each of the two **Membership Projections**
covers one entire role. Equality requires the same Machine reference and the same complete set of
member references in that role, irrespective of order.

```text
Direct Established Relation Projection
    Source → M
    Role   → Transition Membership
    Target → E2

Established Machine State Membership Projection
    Machine → M
    States  → D1, D2, D3

Established Machine Transition Membership Projection
    Machine     → M
    Transitions → E1, E2, E3
```

**Selecting a member.** Combine the direct membership above with the member owner's Projection.
For example, the following observation supplies the direction of `Submit`.

```text
Established State Transition Endpoints Projection
    EstablishedStateTransitionDefinitionRef E2
    Source → D1
    Target → D2
```

The two observations identify the edge in `M` without repeating its legality judgment. A consumer
needing the full movement law uses the Established State Transition Definition Projection instead (ADR-0090 Section
10.1). For `Draft`, combine the State membership of `D1` in `M` with the Established
State Definition Projection of `D1` (ADR-0089 Section 10.1).

A test generator requiring every direct edge needs complete Transition membership and the endpoints
of **every** member, yielding the table in Section 15.1. A consumer checking for isolated States also needs
complete State membership because a member may have no incident edge. Direct relations may be
restricted or re-indexed under ADR-0063 Section 11.4 without creating inverse ownership.

### 16.4. Machine Application Observation

Kontrakt identifies the Application through the existing Flow, IDL and Machine records under
Sections 6.3 and 8. The labels illustrate that correspondence within one use.

```text
Machine Application Observation
    Application                   → A1
    Actual Flow                   → F1
    Qualified Machine Use         → U1
    Applicable Machine Definition → M
    Applicable World              → W1
```

Equality preserves the exact Application and all exposed relations. At boundary `b1` the Current
Establishment Condition Projection for `A1` may report `Established(D1)`. An Exact State Test for
`D2` at that boundary then yields `false` (ADR-0089 Section 10.2). Neither observation identifies
which request established `D1`. That question requires the successful result in Section 15.3.

### 16.5. Coherence, Coverage and Availability

A consumer can exclude a direct edge from `D1` to `D3` only with complete coverage of that question.
The full relation above suffices, as does a lawful restriction covering every possible match.
Reading only `E2` proves where it leads and leaves other movements unexamined. A consumer drawing
a new conclusion owns that judgment.

A coherent observation must preserve the relevant Definition and World correspondence. Actual
observations also retain their Application and required boundaries (Sections 9–10). A common
Generation or matching State name cannot reconcile incompatible observations.

Missing or untrusted material proves neither absence nor Intrinsic Origin. A restricted view
cannot establish what lies outside the authorized domain. ADR-0063 Section 11.6 governs failure
to supply a required observation.

### 16.6. Consumer Authority and Disclosure

Observing a declared movement confers no establishment authority. A consumer cannot infer
an undeclared movement or permission from implementation behavior.

Possession of a member reference grants no right to disclose it. Section 7.3 applies to public
State claims. Internal selections and failure evidence remain subject to their disclosure laws.

### 16.7. Derived Knowledge Boundary

From `Submit` and `Close` a consumer can establish that `Closed` is reachable from `Draft`.
That conclusion adds no direct edge to the Machine. Nor can the path alone establish what
an Operation will do or whether two uses can proceed independently (Section 10.5).

The analysis remains responsible for its assumptions and protocol. Its result may discharge
an obligation only under Section 19. The Machine Definition requires no particular analysis
or index.

## 17. Version and Governed Application Boundary

### 17.1. Machine Version and Definition Changes

Under a continuing Machine Authority, a change to either determinant in Section 15.1 requires
a new Machine Version (ADR-0053).

| Change                                                         | Effect on the Machine Version                    |
|----------------------------------------------------------------|--------------------------------------------------|
| Add or remove a member                                         | Changes the vocabulary or movement relation.     |
| Change a State's nominal declaration or rename a Transition    | Changes member meaning.                          |
| Change an endpoint, including an origin source                 | Changes the directed relation.                   |
| Reorder declarations or change only the carrier representation | Preserves the Version when meaning is unchanged. |
| Select the same Machine from another Interaction               | The selection alone requires no revision.        |

Suppose `OrderMachine / Next` adds `Cancel` from `Draft` to `Closed` to the example in Section 15.1.
Every member takes the new Version Binding, including those whose individual meaning is unchanged.

| Definition   | Stable     | Next |
|--------------|------------|------|
| OrderMachine | M          | M′   |
| Draft        | D1         | D4   |
| Submitted    | D2         | D5   |
| Closed       | D3         | D6   |
| Create       | E1         | E4   |
| Submit       | E2         | E5   |
| Close        | E3         | E6   |
| Cancel       | Undeclared | E7   |

Retaining every previous movement does not establish compatibility for all uses. A consumer relying
on `Submit` as the only departure from `Draft` loses that guarantee. The applicable use determines
which distinctions matter.

### 17.2. Applicable World and Machine Qualification

Visibility in the Canonical Contract World does not activate a Definition. The actual use follows
its statically established World or the applicable governed arrangement. Where Governance is
required, preserve the exact applicable Governance Binding under its owning law (ADR-0054
Sections 3.4–3.10 and the proposed ADR-0056 Sections 4.11–4.12).

For example, `Normal` and `Emergency` may both select `OrderMachine / Stable` with different
Admission and Budget obligations. Sharing `M` preserves its declared movements without making
the two uses interchangeable.

### 17.3. Active Machine Application Continuity

**One Machine Application retains one exact Machine Definition throughout its lifetime.** This
Contract provides no migration to another Definition within that Application. Publication of
a World neither moves a State nor ends a Flow.

Suppose `A1` uses `Stable` when a successor arrangement makes `Next` applicable to a new
Application `A2`. Where coexistence is admitted, `A1` retains its condition under `Stable` and
`A2` starts at Intrinsic Origin under `Next`. Only `A2` has the new `Cancel` declaration.
Shared resource obligations may still constrain both.

A Machine may first be accessed after a Policy change. The applicable Binding depends on
the governed use, even if access was prepared earlier or the first call was delayed.
The Binding holds for that governed application, whose scope need not span the whole Flow.
Continuity of the Machine alone grants no permission for later work.

### 17.4. Pending Movements and Joint Obligations

A pending request retains its original Application and exact Transition. Suppose `Submit` under
`Stable` has received Permission and awaits a result Fact when a successor Binding becomes
available. The request can still establish if its original grounds and all joint obligations hold
at establishment (ADR-0090 Section 8.5). The change alone neither cancels it nor redirects it to
`Submit` under `Next`.

For a joint movement of several Machines, preserve each participant's qualification and every
declared constraint on their combination. An indivisible arrangement cannot be assembled from
parts of incompatible Bindings. Independent Machines need no common Version name or Policy merely
because they participate together.

## 18. Current Validity, Reuse and Semantic Preservation

### 18.1. Current Validity and Joint Establishment

A prior computation may satisfy an individual judgment when it supplies the required guarantee
for the current subject. Section 14.4 still applies to the complete current group. For example,
if a revision adds `Resubmit` with the same endpoints as `Submit`, eligible work on the unchanged
members cannot establish any Definition in the rejected group.

Prior evidence of a violation remains useful only for the current declarations to which it
corresponds. Reusing it must preserve independent judgments, new conflicts and current diagnostic
attribution through the boundary in Section 14.6. An earlier success cannot replace a current
refusal. Rejected reuse alone supplies no refusal (ADR-0075 Sections 13 and 19).

### 18.2. Membership and Coverage Changes

In Section 17.1, `Submit` retains its nominal movement and direction. The endpoint observation is
now `E5` from `D4` to `D5`. Both complete membership Projections change because every member
reference changes. Earlier computation may support the current result only with exact current
correspondence.

Even when the Machine remains unchanged, adding a second eligible Binding may defeat unique
resolution of a short State reference. A claim of uniqueness, absence or complete coverage
requires the whole relevant domain, including evidence that no additional match was missed.

### 18.3. Application and Judgment Correspondence

Equal inputs may permit shared computation. Each judgment and outcome must still be attributable
to the right request in the right Application.

A later visit to `Draft` cannot prove that the earlier establishment persisted. The use determines
whether it needs the current condition or continuity of a particular establishment (ADR-0089 Section 10.7).

Lawful observation of a historical result preserves its original grounds without judging it again
under the current World. Reliance on that result for a new movement requires current qualification
through the applicable use boundary.

### 18.4. Preservation of Derived Knowledge

An unchanged answer may depend on different relations. Suppose the only path from `Draft` to
`Closed` now passes through `Reviewing` instead of `Submitted`. A consumer needing only reachability
may avoid further work once its exact observation is re-established. The current justification must
account for the new path so that removing its final edge cannot leave a stale positive answer.

A claim of independence may depend on another Machine's access to shared Capacity or on Operation
effects even when the local topology is unchanged. The analysis owner preserves those assumptions
and the relevant coverage. Unrelated observations need no such dependency.

For the same legal basis, incremental and clean formation must preserve the same Machine
observations, including their authority and scope (ADR-0075 Sections 17 and 22).

## 19. Semantic Preservation and Independent Conformance

### 19.1. Replaceable Realization

Kontrakt may specialize execution or omit intermediate representations under Section 19.2.
All realizations must meet the same obligations. This leaves the choice of storage and scheduling
open and requires no particular mechanism for access or coordination.

### 19.2. Preservation of Judgment and Establishment

Proof or reuse can discharge work only for the exact application covered by the guarantee.
The absence of a proof supplies no evidence of a violation. A proof for one application cannot
authorize another.

Combining work or omitting a physical read must preserve the meaning of each intermediate
judgment and the attribution of its result. Every required observation must remain available at
its declared boundary. Optimization cannot erase a required occurrence, invent a result or move
an establishment across that boundary.

### 19.3. Concurrency, Communication and Security

**Concurrent use.** Physical reordering cannot select a different winner without the ordering
authority required by Section 10. The consumer must obtain a coherent observation of the required
subject even when no separate transfer occurs. Publication and storage lifetime must support
that guarantee under the applicable ownership rules.

**Authority isolation.** Preserve the scope established during resolution through Binding and
actual use. An Enum value supplied by an implementation or exposed publicly cannot prove State
establishment. An equal value from another Machine or Application cannot discharge the requirement.
Section 18.2 applies when resolution results are reused.

**Failure boundaries.** A Machine cannot rely on stale or corrupted material. Reuse must respect
access restrictions across trust boundaries. Resource exhaustion cannot establish a contractual
refusal. Neither can a missing observation or an indeterminate execution outcome.

### 19.4. Independent Conformance

Verification must derive its expectations independently of the realization under review. Generated
code and retained analyses cannot certify their own correctness. Compare each required observation
with the owning result for the actual Application and its basis under the established Definitions
and Bindings.

| Case                                     | What an independent check must distinguish                                                             |
|------------------------------------------|--------------------------------------------------------------------------------------------------------|
| Incomplete input or unlawful declaration | A judgment that could not enter versus one that entered and found a violation.                         |
| Rejected Machine                         | No new member acquires authority, even if every member computation was reused.                         |
| Shared carrier or identical State names  | Each State belongs to the correct Machine Authority.                                                   |
| Multiple Bindings                        | Each request reaches the right Application. A matching final State cannot excuse a substitution.       |
| Stale observation or incompatible Worlds | Every required observation is valid for the use it supports.                                           |
| Competing requests or repeated attempts  | The result identifies which request established the target and preserves the other judgments.          |
| Failure during establishment             | A physical failure cannot stand for refusal. A partial result cannot stand for complete establishment. |

Separate designs govern test generation and proof mechanisms. Scheduling remains a realization choice.

## 20. Remaining Dependencies and Coordinated Alignment

### 20.1. Responsibilities of Related Contracts

| Machine use                                      | Where the remaining detail belongs                                                                                                        |
|--------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Select a Machine or qualify a short name         | IDL and Frontend specify role grants and cardinality. They also determine declaration syntax and host names.                              |
| Require a condition or consume a movement result | The Interaction and supplier identify the use position and preservation boundary. Composition checks that supply covers the use.          |
| Order or join movements                          | Composition checks the obligations in Sections 9–10. Transaction defines the scope of atomicity and any isolation or rollback guarantees. |
| Use a Machine across a change of World           | Policy and Governance supply the applicable arrangement and cross-scope constraints. Governance determines the effect of withdrawal.      |
| Report a State or failed movement                | Section 7.3 limits public claims. Failure and Diagnostic Evidence govern the presentation and retention of failure information.           |

Retry and recovery policy remain deferred. No additional Machine declaration or implicit
control path follows from these dependencies.

### 20.2. Alignment Before Acceptance

The coordinated revision in the Revision Boundary must also reconcile the following texts.

- **ADR-0089 Section 7.3 and ADR-0090 Section 8.1.** Attribute the selection to the IDL subject
  and membership to Machine (Section 13.3).
- **ADR-0090 Section 5.** Align the examples that return a value from a movement call with
  Section 12.5 while preserving the internal outcome and its attribution.
- **What Contract Is Sections 12.11–12.12 and ADR-0046–0047.** Reconcile selection and movement
  examples with the single declaration of each movement, Intrinsic Origin and derived sinks.
- **ADR-0057 Section 4.5 and ADR-0069 Sections 17–18.** Preserve source refusal and dependent
  judgment non-entry. Distinguish cyclic establishment dependencies from the forward progression
  required by ADR-0090 Section 4.3.
- **ADR-0050.** Coordinate replacement of the combined State-Machine law with ADR-0089 and
  ADR-0090. This Draft alone changes no Accepted Contract.

## 21. Consequences

A Machine can be reused across Interactions without carrying a current State from one Flow to the
next. Within a Flow, Kontrakt can specialize access to the selected members and combine physical
work while preserving each request's meaning. A verifier can therefore distinguish two executions
that end in the same State but differ in which request established it or where a failure occurred.