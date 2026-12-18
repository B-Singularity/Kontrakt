# ADR-0090: State Transition Contract

## Status

Accepted

## Date

2026-12-15

## Revision Boundary

Extracted from the 2026-12-14 Draft of ADR-0050. That Draft revises ADR-0050, Accepted on 2026-07-26, but has not
superseded it. This extraction is a Draft, not a transfer of Accepted authority. It does not by itself authorize moving
the Accepted ADR to the historical directory.

ADR-0089 governs State. This Draft defines the directed movement, its application and the observations
that follow from its result. ADR-0091 retains Machine authority. Section 13 identifies the decisions
that still affect acceptance and the alignment required across the State-Machine Axis.

Existing pipeline situations need no duplicate user State declaration. The State Machine master worklist (2026-12-15)
inventories questions for review and grants no Contract authority.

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
- ADR-0063: Contract Establishment, Occurrence, Applicability, and Semantic Dependency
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
- ADR-0089: State Contract (Accepted)
- ADR-0091: Explicit State Machine Manifest (Draft)

---

## 1. Context

Kontrakt lets an Operation request a declared move without implementing state management.
State owns the condition, Transition the directed move and Machine the complete relation.

## 2. Problem

Several requests may obtain Permission from the same source. Once one succeeds, the others may
no longer have a valid basis for establishment. The target label alone cannot tell which request
succeeded or why.

## 3. Decision Drivers

Preserve the independent movement judgment, exact endpoint correspondence and lawful current-condition use.
Declaration order, completion order and implementation behavior confer no priority. The compiler may derive
control without imposing a particular dispatcher, scheduling mechanism or runtime representation.

## 4. Movement Meaning and Authority

### 4.1. Movement Meaning

A Transition names one permitted direction of movement within a Machine. Its Definition Meaning has four
determinants.

| Determinant           | Meaning                                                                          |
|-----------------------|----------------------------------------------------------------------------------|
| Nominal Movement      | The named Transition declaration within the Machine.                             |
| Nominal Machine Scope | The Machine authority that qualifies the declaration.                            |
| Source                | Either Intrinsic Origin (`Unestablished`) or one declared State of that Machine. |
| Target                | One declared State of the same Machine.                                          |

State judges the source condition for the exact Application (ADR-0089 Section 8.6). The declared
direction is independent of what prompted the Interaction. Transition cannot judge another
Contract's predicate or change factual information.

### 4.2. Identity and Endpoint Relation

**Identity and Version**

The resolved Transition name supplies its authority-local coordinate within the Machine.

| Comparison                    | Equality requires                                                       |
|-------------------------------|-------------------------------------------------------------------------|
| Nominal Identity              | The same Machine authority and authority-local Transition coordinate.   |
| Definition Meaning            | Agreement on all four determinants in Section 4.1, including direction. |
| Versioned Definition Identity | The same Nominal Identity and exact Machine Version.                    |

The Machine declares one Version for its entire vocabulary and movement relation. A Transition has no
independent Version selection or history. Under a continuing Machine authority, adding, removing or renaming
a Transition or changing either endpoint requires a new Machine Version (ADR-0089 Section 4.2 and ADR-0053).

Consider `Submit` in `OrderMachine / Stable`, from `OrderState.Draft` to `OrderState.Submitted`. Each row
compares a separate alternative with that declaration. All other determinants remain fixed where possible.

| Change                                                                   | Nominal Identity | Definition Meaning | Versioned Definition Identity |
|--------------------------------------------------------------------------|------------------|--------------------|-------------------------------|
| Only another Transition changes in a new Version                         | Same             | Same               | Different                     |
| A new Version redirects `Submit` to `Closed`                             | Same             | Different          | Different                     |
| A new Version renames `Submit` to `Send`                                 | Different        | Different          | Different                     |
| Another Machine uses the same name and Enum Entries                      | Different        | Different          | Different                     |
| Only the Operation using `Submit` changes, with Machine Version retained | Same             | Same               | Same                          |

An exact reference to the earlier Version cannot designate the new one. A consumer may reuse a narrower
observation when its own equality and current validity requirements still hold (ADR-0075).

**Uniqueness within the Machine**

Each ordered source and target pair admits at most one Transition, including a pair that starts
at Intrinsic Origin.

| Declarations presented for judgment                              | Responsibility                                                                      |
|------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| Membership lists the same `Submit` twice                         | Machine rejects repeated membership.                                                |
| `Submit` and `Resubmit` both declare `Draft → Submitted`         | Machine rejects the duplicate directed relation. The two names remain distinct.     |
| Two declarations assign different targets to the same local name | Machine rejects the coordinate collision when both declarations are fully resolved. |
| A required reference cannot identify a unique declaration        | Resolution leaves the reference unresolved. The dependent judgment cannot enter.    |

Machine needs the complete relation to judge the first three cases. Section 6.2 preserves the
evidence for that comparison.

Only a use independently admitted by its owning law may omit a Transition reference. In that case
the Binding and complete relevant relation must identify one movement. Declaration order cannot resolve
ambiguity. Even a single outgoing edge cannot trigger a call, and a State observation cannot
redirect one (Section 5.3).

### 4.3. Movement Direction and Topology

**Direct movement**

The Machine may declare several first movements from `Unestablished`. Only an explicit origin movement
can establish the first State. No movement can target `Unestablished`. The Machine has no default initial
State (ADR-0089 Section 9.1 and ADR-0091 Section 5.4).

A source may have several targets, and several sources may lead to one target. Convergence requires no
joint arrival from the incoming paths. A State with no outgoing Transition is a sink. Several sinks may
exist, and reaching one implies neither Operation success nor the end of State-preserving work.

In Section 5.1, `Submit` followed by `Close` makes `Closed` reachable from `Draft`. Moving there
directly requires a separate declaration. Section 12.3 examines what changes if one is added.

**Where acyclicity applies**

The Contract Pipeline fixes logical positions and their forward dependencies. The State-Machine Axis
constrains movement at those positions. The Implementation Pipeline realizes both. The composed logical
progression must form a directed acyclic graph (DAG). A Transition cannot reopen an earlier stage, repeat
a pipeline position or cause a new Interaction to execute.

For one Application, consider three positions on a declared forward path. The pairs below describe the
analysis of that path. Each arrow assumes a declared Transition and a corresponding use.

```text
(A, Available) → (B, Occupied) → (C, Available)
```

The second `Available` occurs at a later position. Projecting away the positions produces an apparent
cycle. The progression above is lawful with respect to direction. At a single position the same sequence
returns to its starting point and is prohibited.

```text
(A, Available) → (A, Occupied) → (A, Available)
```

A self-transition at the same position is also prohibited. Observing or preserving a State across stages
creates no movement (Section 9.3). A new physical attempt, callback or execution counter supplies no
logical progress. A new Interaction alone proves neither forward progress nor a new Application.

**Scope of judgment and analysis**

Machine judges the complete relation. Composition checks uses against their declared positions
and dependencies because the State graph alone cannot reveal a cycle in the composed progression.
Sections 11.2–11.4 explain what this progression can establish about future movement and interference.

### 4.4. Movement and Operation

Operation declares the action (ADR-0088). Its implementation belongs to the user.
The Interaction Manifest relates Operation and Transition without subordinating either.
Several Operations may use the same Transition, and even an Operation returning `none`
may carry a movement obligation. A Transition cannot invoke an Operation. Completing an Operation
does not by itself establish a target.

### 4.5. Permission and Establishment

Selecting a Machine lets an Interaction request any declared member for the applicable Machine
Application. Permission qualifies only the requested target and grants no reservation or priority.
Sections 8.4–8.6 govern the judgments and joint obligations that must hold at establishment.

## 5. Authoring and Source Qualification

### 5.1. Declaration in the Machine DSL

Java and Kotlin authors use the same declaration-only Machine DSL. The host Enum supplies reusable State
Entries under ADR-0089 Section 6. The Machine explicitly selects its members. Each named row in
`transitions` declares one Transition and places it in that Machine's movement relation. The row needs no
separate host declaration or registration call.

The example continues `OrderMachine / Stable` from ADR-0089 Section 7.3. It illustrates the agreed
relations. ADR-0091 owns the exact grammar, including imports, Version notation and membership syntax.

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

The IDL selects the Machine once for the Interaction. The Operation need not repeat the graph,
list callable Transitions or commit to a branch. Another Machine may reuse `OrderState` unchanged
while giving its members distinct qualified Definitions.

### 5.2. Source Qualification

Resolve each State endpoint to one admitted Enum Entry under the declared Machine membership. A short
name such as `Draft` is sufficient only when that scope determines one Entry. An import can shorten a
reference without adding a member. The intrinsic source `Unestablished` requires no Enum Entry.
A target must resolve to a State. Source Qualification excludes `Unestablished` in that position.

The frontend must establish correspondence from source without executing user code. Computed endpoints,
ordinal lookup and runtime name lookup are inadmissible. A Transition accepts no body, guard, callback
or registration logic. Section 8.2 governs dependencies on other judgments.

Source qualification follows ADR-0079 and ADR-0089 Section 6. A missing or ambiguous endpoint cannot be
treated as origin or Explicit Absence. A complete declaration that violates a semantic rule remains
available to its owning judgment under Section 6.2.

### 5.3. Requests from Operation Realization

Kontrakt generates an ordinary host API for the bound Machine. A method names the movement directly.
For example, the following calls request `Submit` where the applicable Interaction admits that use.

```kotlin
val outcome = orderMachine.submit()
```

```java
var outcome = orderMachine.submit();
```

Here `orderMachine` gives access to the exact bound Application. The spelling `submit()` illustrates
the correspondence to `Submit` and adds no Contract identity. Section 11.1 covers host name collisions.

The author may choose a request in a business branch. The call supplies no State setter, duty to
synchronize or authority to decide Permission. Observation and condition tests follow ADR-0089
Section 5.4. Section 9.1 defines what the caller may rely on.

Machine access leaves the Operation's factual signature unchanged (ADR-0088 Sections 6–7).
ADR-0091 owns access and result representation. The example fixes no establishment point.

**Removal of Kontrakt.** The State Enum and retained generated access declarations must remain usable
as ordinary Java or Kotlin source without a Kontrakt runtime dependency. This includes the types exposed
in retained signatures. Removing Kontrakt leaves the DSL as a specification. An alternative implementation
must supply the behavior if the Operation is to run. Retaining a method signature alone preserves none
of the movement guarantees (ADR-0046 Section 14).

### 5.4. Explicit Requests across Implementation Boundaries

An Operation may pass access to a helper or service. Moving a call there preserves the request
and its authority while the Interaction, Application and Binding stay the same. Entering another
Interaction requires its own applicable Binding even when it selects the same Machine.

Each request needs an explicit call. Kontrakt cannot infer a Transition or obligation from a
helper's name, call graph, returned Fact or branch. A request cannot dispatch a callback to
choose a successor or invoke one implicitly.

The author chooses how many calls to make, including none, without a prior State read, prescribed
control structure or exhaustive branches. With no request there is no Movement Application to
judge. Independent obligations still apply. A prior observation cannot reserve a move or satisfy
the source requirement at establishment (Section 8.5).

### 5.5. From Interface Selection to a Request

Consider an order already in `Draft`. The customer submits a reference with the order number. The
Operation returns a receipt for the order. The following excerpts use the Machine in Section 5.1.
They show the relationship between declarations and omit independent Version declarations and
unrelated selections. Selecting `OrderMachine` makes `Submit` available to this Interaction.

**Interface selection**

```text
interface OrderContract {
    facts : invariants {
        OrderCommand : ValidOrderCommand
        OrderRecorded
    }

    operation submitOrder(command: OrderCommand): OrderRecorded {
        manifest {
            flow:
                input             OrderInput
                canonicalization  OrderCanonicalization
                admission         OrderAdmission
                lowering          OrderLowering
                publication       OrderPublication
                output            OrderOutput

            movement:
                machine           OrderMachine
        }
    }
}
```

**Input, Canonicalization and Admission**

The example assumes the selected Catalog admits the exact Unicode NFC law for the customer reference.
The spelling follows the Canonicalization authoring design. Admission checks the order number and
the reference presented to its judgment.

```kotlin
data class OrderInput(val number: Long, val reference: String)

class OrderCanonicalization private constructor(
    reference: UnicodeNfc
)

class OrderAdmission {
    fun validNumber(number: Long): Boolean = number > 0L
    fun hasReference(reference: String): Boolean = reference.isNotEmpty()
}
```

**Lowering, Facts and Invariant**

```text
lowering OrderLowering {
    number    -> command:OrderCommand.orderId
    reference -> command:OrderCommand.customerReference
}
```

```kotlin
data class OrderCommand(val orderId: Long, val customerReference: String)
data class OrderRecorded(val orderId: Long)

class ValidOrderCommand {
    fun preserved(command: OrderCommand): Boolean =
        command.orderId > 0L && command.customerReference.isNotEmpty()
}
```

**Publication and Output**

```text
publication OrderPublication {
    orderId -> number
}
```

```kotlin
data class OrderOutput(val number: Long)
```

**State and Machine**

The host supplies the reusable vocabulary from ADR-0089 Section 6.1.

```kotlin
package example.order.contract

enum class OrderState {
    Draft,
    Submitted,
    Closed
}
```

Section 5.1 binds these Entries to `OrderMachine`. Lowering supplies `command.orderId`, but that
mapping alone cannot identify the Machine Application.

**Generated interfaces and implementation**

The external caller supplies `OrderInput`. The author implements the second interface. Both signatures
follow from the same Interface declaration under ADR-0046 Section 12.

```kotlin
interface OrderContract {
    fun submitOrder(input: OrderInput): OrderOutput
}

interface OrderOperation {
    fun submitOrder(command: OrderCommand): OrderRecorded
}
```

Within `submitOrder`, the author can replace the direct call in Section 5.3 with the following call.

```kotlin
val outcome = requestSubmission(orderMachine)
```

The helper receives the same bound access. Its parameter is local to the implementation.

```kotlin
private fun requestSubmission(machine: OrderMachine) = machine.submit()
```

The excerpts stop at the request. If completion requires `Submitted` to have been established, the
implementation cannot satisfy that obligation by returning `OrderRecorded(command.orderId)`. Conversely,
successful movement alone supplies no receipt. Publication still requires the declared Operation result.

## 6. Resolved State Transition HIR

### 6.1. Resolved State Transition Definition Candidate

The Candidate preserves the four determinants in Section 4.1. The resolved Machine Version candidate
coordinate qualifies their identity. Version law supplies the authoritative Version Binding (Section 7).

Section 6.4 shows the Candidate references for the Machine in Section 5.1 (ADR-0089 Section 7.3).
Neither the actual condition nor Permission contributes to Definition Meaning.

The source determines the reusable requirement for a State Judgment in Section 8.2. Where a declared
use requires a further result, the HIR subject that owns the use preserves that requirement and its
declared applicability inputs. A particular Interaction's suppliers, actual results and Basis Bindings
do not enter the reusable Transition Candidate.

### 6.2. Candidate References and State Dependency

`StateTransitionDefinitionCandidateRef` identifies one exact current declaration under the resolved Machine
Authority, Version candidate coordinate and authority-local Transition name. An ordinary source and every
target refer directly to the corresponding `StateDefinitionCandidateRef` under the same Machine qualification.
Intrinsic Origin has no State Candidate. Each endpoint role has exactly one value. Neither
endpoint needs its own reference domain. A missing reference cannot express Origin or Explicit Absence.

```text
StateTransitionDefinitionCandidateRef
    Resolved Version Candidate Coordinate
        → exact Machine Authority / Version Identity
    Authority-Local Transition Coordinate
        → resolved Transition name within that Machine
```

A qualified spelling and a short name converge when they resolve to the same declaration in the same
scope. Import spelling, file position and acquisition order add no meaning. Declaration order gives no
priority. Source provenance remains available separately under ADR-0071.

Machine retains each membership occurrence and its attribution. Two names for one directed pair
remain distinct, while repeated selection of one Candidate preserves both selections of that
Candidate. If a local name collides, preserve every declaration that can be represented exactly,
even when a use cannot resolve. Never invent a reference for an ambiguous use.

A fully resolved but unlawful relation can satisfy the HIR Seal. ADR-0071 and ADR-0091 Sections
13.2 and 13.4–13.8 govern the shared Candidate and Seal boundaries.

### 6.3. Resolved State Transition HIR Candidate Protocol

The **State Transition Definition Candidate Projection** exposes the exact Candidate Reference, its
Machine Version candidate coordinate, the nominal movement and Machine scope, and both endpoints under
Section 6.2. It covers one declaration. Machine supplies membership coverage under ADR-0091 Section 13.

For `Submit`, the labels follow the Machine membership in ADR-0089 Section 7.3.

```text
State Transition Definition Candidate Projection
    StateTransitionDefinitionCandidateRef T2
    Nominal Movement
        → Submit
    Nominal Machine Scope
        → OrderMachine
    Resolved Version Candidate Coordinate
        → OrderMachine / Stable
    Source
        → StateDefinitionCandidateRef S1
    Target
        → StateDefinitionCandidateRef S2
```

| Comparison          | Required agreement                                                                              |
|---------------------|-------------------------------------------------------------------------------------------------|
| Candidate Reference | The same exact current Candidate in this reference domain.                                      |
| Candidate meaning   | All four resolved determinants, comparing Version qualification separately.                     |
| Complete Projection | The complete meaning, subject, Version qualification and exact direct reference correspondence. |

Changing another movement in a new Machine Version can preserve the meaning of `Submit` while
changing its reference and complete Projection (Section 4.2). Equal meaning cannot merge
references, Authorities, Versions or membership occurrences.

### 6.4. State Transition Candidate Endpoints Projection

This observation exposes one exact Transition Candidate and its complete source and target relations.
Equality preserves the qualified subject and the exact reference in each role, including the distinction
between Origin and a State source.

| Candidate       | Source           | Target |
|-----------------|------------------|--------|
| `T1` (`Create`) | Intrinsic Origin | `S1`   |
| `T2` (`Submit`) | `S1`             | `S2`   |
| `T3` (`Close`)  | `S2`             | `S3`   |

The same `S2` serves two roles without merging the edges. This observation alone cannot prove a complete
Definition, membership coverage, uniqueness of a path or reachability across the Machine. An omitted
observation supplies no evidence of absence.

### 6.5. HIR Seal and Legal Establishment Entry

Visibility requires completed Source Qualification, resolved identity and Version coordinates, valid
endpoint references and coherent observations for Sections 6.3–6.4. A missing target prevents that
Candidate from becoming visible. If `Closed` cannot resolve, `Submit` may still be visible when its own
meaning and references remain complete and trustworthy. This proves nothing about Machine closure.

Establishment must obtain the entire meaning in Section 6.3 through the legal HIR Protocol without
reopening source or reconstructing missing meaning from a Binding. A visible State Candidate cannot
satisfy the Established State Definition requirement in Section 7.2. ADR-0071 governs reference validity,
Seal, recovery and visibility across generations.

## 7. State Transition Definition Establishment

### 7.1. State Transition Definition Judgment and Result

Transition judges one complete visible Candidate under its exact Owning Authority. Entry requires
the Machine Version Binding matching the resolved qualification and Complete Basis under Section 7.2.
If either is missing, the prerequisite retains its own result. Transition cannot substitute a
different Version or State.

Lawful entry leaves no independent Definition violation under the current declaration law. The sole
result is one whole **Established State Transition Definition** (Section 7.3).

```text
complete visible State Transition Definition Candidate T2
+ Owning Authority                         OrderMachine
+ authoritative Machine Version Binding     OrderMachine / Stable
+ Complete Basis
    Source → EstablishedStateDefinitionRef D1 (Draft)
    Target → EstablishedStateDefinitionRef D2 (Submitted)
→ Established State Transition Definition for Submit (Section 7.3)
```

Unsupported source, ambiguous use or incomplete HIR prevents entry at the responsible compiler
boundary (Sections 5.2 and 6.5). Machine judges membership conflicts (Section 4.2). Composition
judges prohibited returns (Section 4.3).

This judgment requires no closed Machine, IDL selection or actual Application. Failure elsewhere
cannot revoke an independently established Definition. A consumer requiring the complete Machine
still needs evidence of closure (ADR-0063 Sections 6 and 10).

### 7.2. Definition-Time Required Basis and Applicability

Each judgment requires the distinct State Definitions named by its endpoints, identified by
Machine Authority, Version and authority-local State coordinate.

```text
requirement coordinate
    exact required State Definition

required meaning
    the designated Established State Definition
    under the applicable Machine Authority and Version

cardinality
    exactly one per distinct required State Definition

permitted absence
    no
```

`Create` requires only `Draft`. Origin creates no requirement. `Submit` requires `Draft` and `Submitted`.
Each endpoint keeps its role even when a Definition is shared. Each Transition judgment owns its requirements.

Only the designated Definition can supply each requirement. Its relation must be applicable,
current and coherent in the relevant World. No additional runtime context or arbitration is required (ADR-0063 Sections
7–8). ADR-0091 Section 14 governs Machine-wide coverage.

### 7.3. Established State Transition Definition Material

`EstablishedStateTransitionDefinitionRef` identifies a Transition by the exact Machine Authority,
Machine Version Binding and authority-local Transition coordinate. The Authority must be directly
recoverable and may be supplied by the Version Binding. Endpoints determine meaning without becoming
additional identity coordinates.

The example uses the State Definitions for `Draft` and `Submitted` from ADR-0089 Section 8.3.

```text
Established State Transition Definition
    EstablishedStateTransitionDefinitionRef    Submit under OrderMachine / Stable
    Owning Authority        OrderMachine
    Nominal Movement        Submit
    Nominal Machine Scope   OrderMachine
    Version Binding         OrderMachine / Stable
    Source                  EstablishedStateDefinitionRef D1
    Target                  EstablishedStateDefinitionRef D2
    Occurrence Basis Requirement Law under Section 8.2
```

Each State endpoint directly references the Established State Definition that satisfies its designation.
An origin source preserves Intrinsic Origin. These relations preserve State authority without copying
State meaning or duplicating Basis Bindings. No Candidate-to-Definition map is required.
The source and target roles already express direction.

The Definition remains independently intelligible without HIR. It needs no inverse membership list,
consumer list or reference to an already closed Machine. The common identity and conflict laws in
ADR-0063 Section 6 and ADR-0053 forbid competing meanings at one Versioned Definition coordinate.
Establishing the same lawful meaning more than once creates no additional movement authority.

### 7.4. Established State Transition Definition Semantic Protocol

The complete Projection includes the reference, all four determinants, Authority and Version
relations, the reusable requirement law and both direct endpoints. Section 4.2 governs meaning
equality. Full observation equality also requires the same authoritative Definition and agreement
on every exposed relation. ADR-0075 governs current validity.

## 8. Movement Application, Judgment and Establishment

### 8.1. Actual Movement Application

One explicit request begins one **Movement Application**. It identifies the requested Established State
Transition Definition, the Machine Application it concerns and the actual Interaction and Operation use
under the applicable Binding and logical boundary. A request can be identified before judgment entry.
It ends when that request can no longer establish a movement. It may establish its target at most once.

**Binding and Composition.** Machine owns the IDL selection (ADR-0089 Section 7.3). The generated call
identifies the declaration through the selected Machine's established membership. Transition adds no
IDL Binding Candidate, Established IDL Binding, dedicated Binding reference or Binding Projection.
The same Transition may serve distinct Interaction Bindings. Neither a shared Definition nor equal
Operation arguments identify a shared Machine Application (ADR-0091 Sections 6 and 8).

Composition checks the subject, position, dependencies and suppliers for compatibility and coverage.
It determines which obligations must establish together. Placement at one boundary does not repeat
the request at another.

| Situation                                                             | Application identity                                                             |
|-----------------------------------------------------------------------|----------------------------------------------------------------------------------|
| Two explicit requests, even at the same call site with equal results  | Two applications. Each retains its own outcome.                                  |
| Delegation to a helper without an additional request                  | The original use and attribution remain intact.                                  |
| A nested or re-entered Operation makes a fresh request                | A distinct application under the applicable Interaction and Binding.             |
| Internal retry, revalidation or lawful rejudgment of the same request | No new request. A new judgment retains its own entry conditions and attribution. |
| Reading or forwarding a prior result                                  | No new application.                                                              |

A physical retry cannot authorize replay of user code. Following restoration, continuation requires
evidence of the same request and the same applicable subject. Uncertainty proves neither continuation
nor a new request. No user-supplied identifier, persistent log or execution counter is required.

### 8.2. Required Basis Law

Each Movement Application instantiates its own requirements under the selection in Section 8.1.

**Source condition.** The Transition Definition determines the source. State alone consumes
`currentCondition` (ADR-0089 Section 8.6). Transition uses the resulting judgment through its owning
relation without a new user declaration or State Judgment Occurrence (ADR-0089 Section 10.3).

```text
requirement coordinate
    sourceConditionJudgment

required meaning
    the State Judgment result for the requested source condition
    of the same Machine Application at the applicable boundary

cardinality
    exactly one

permitted absence
    no
```

For `Create` the requirement concerns `Unestablished`. For `Submit` it concerns `Draft`. Both require
a State Judgment. The Definition of `Create` needs no source State Definition (Section 7.2).
A read-only State test cannot supply either judgment.

**Declared predecessor results.** The source judgment is the only result that Transition itself
requires under the current declaration law. A further requirement applies only where the producer
permits supply and an explicit use and its Composition establish the dependency (ADR-0091 Section 7.6).
The owning law must determine the required result and where it can be supplied.

```text
requirement coordinate
    each distinct declared predecessor requirement

instantiation
    only when the applicable movement relation requires that result

required meaning
    the designated producer's established result, preserving its semantic kind,
    subject, application correspondence, attribution and use boundary

cardinality
    as specified by the owning requirement

permitted absence
    as specified by the owning requirement
```

Selecting Admission, Invariant or Policy in the same Interaction creates no dependency by itself.
A branch cannot supply one. An existing declaration that fixes the relation needs no repetition.

A result required solely for joint establishment belongs to Section 8.6. Requiring that outcome as a
prerequisite of the very judgment needed to produce it would introduce a cycle. Operation Completion
and outward publication retain their own prerequisites (ADR-0088, ADR-0058 and ADR-0059).

### 8.3. Resolution, Binding and Applicability

Resolution obtains a source through its producer's protocol. Binding must still relate that source
to the application, and Applicability must qualify the Binding (ADR-0063 Section 7).

Definition, selection, application and World determine the source domain. Another application, a similar
Definition or an earlier observation without current qualification cannot substitute. No fallback Transition
or Machine is selected.

Complete Basis requires every instantiated requirement to be satisfied at its declared cardinality.
For the source judgment, the producer must establish the exact subject, required condition and boundary
for this request. Repeated reads of one result do not establish distinct results. Where two claims
leave uniqueness unproved, neither discovery order nor a preferred outcome can resolve the ambiguity.

Applicable Context includes only the relations determining this use. Missing required context prevents
an Applicability judgment. A proven shortfall makes the Binding inapplicable. Neither case supplies a
negative movement judgment. Applicability as evidence alone cannot satisfy a requirement for success.

CRI may prepare the declared correspondences and coverage evidence at compile time (ADR-0077 Section
14.7). Runtime results remain with their producers. No earlier lookup, matching State label or generic
success flag substitutes for the evidence required at use.

### 8.4. Independent Judgment

State and Transition judge the same proposed movement independently, including within an internal
Change Proposal (ADR-0069 Sections 16–17). Transition applies the declared edge without repeating
the source comparison or evaluating the business algorithm.

**Entry.** The request needs an established member, lawful use and Complete Basis (Sections 8.1–8.3).
State must supply `Satisfied`. A refusal cannot supply a required success, and an unavailable
required result prevents entry. Section 9.2 identifies the responsible authority in each case.

**Result.** Once entered, the Transition Judgment returns `Permitted` for the requested edge.
There is no independent Transition refusal. This judgment applies only to actual requests. Admission
may prevent the Operation from running, or the implementation may skip `submit()`.

| Request and evidence                                                              | Consequence                                                                 |
|-----------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| `Submit` from `Draft`, with no further result required                            | State returns `Satisfied`. Transition returns `Permitted`.                  |
| `Submit` from `Closed`                                                            | State returns `Refused`. No Transition refusal is added.                    |
| `Submit` with only an earlier observation of `Draft` and no current qualification | The required State result is unavailable. Permission cannot be established. |
| A permitted move whose independent joint obligation fails                         | The Permission retains its attribution. The joint change cannot establish.  |

At the active boundary, every independently reachable applicable judgment must complete despite
another refusal. Work that depends on unavailable or failed meaning cannot enter (ADR-0057
Section 4.3.3). Sharing, reordering and static discharge must preserve each result, its attribution
and its conditions of use (Section 12.1).

### 8.5. Judgment–Use Correspondence

Movement basis must remain applicable at establishment. Permission based on a prior source cannot justify
establishment against a different current condition without a lawful new application or valid reevaluation
under the governing law.

A physical conflict may invalidate attempted use without establishing refusal. Refusal requires lawful entry
into the owning judgment. A later failed attempt cannot rewrite an earlier successful judgment.

Preserve the exact subject and required observations through the joint boundary by any mechanism
that meets these guarantees.

### 8.6. Complete Movement Outcome and Target Establishment

Only the requested and permitted target may establish. No Operation result, callback or observed
value can authorize a different one. The first success consumes the exact Application's positive
origin condition. Each later success replaces the applicable source.

Every required result must concern the same proposal and remain applicable at establishment.
Movement and Fact change can occur independently. When Composition requires both to establish
together, only the complete joint change becomes visible (ADR-0089 Section 9.6 and ADR-0091 Section 9).
A private intermediate value cannot supply a later source judgment.

**Competing requests.** Two requests can obtain Permission from the same source. Once one replaces
that source, neither a duplicate request nor a competing branch can use the displaced establishment
to justify a second change. Even two requests naming the same target retain separate outcomes. Seeing
the target after the first success cannot establish success for the second request.

Revalidate the affected dependencies under ADR-0089 Section 9.5. A return to the same State at a later
position supplies no proof of uninterrupted continuity. Conversely, changing a required Fact can
invalidate joint use while the State stays the same. If the owning law admits a fresh judgment,
preserve its own Basis and result alongside any earlier result still required. Revalidation alone
cannot change an earlier `Satisfied` into `Refused`.

Neither Permission nor a physical race selects a winner. Unresolved competition supplies no evidence
of a particular outcome. Section 13 assigns responsibility for arbitration.

### 8.7. Occurrence Meaning and Attribution

One Movement Application produces exactly one **Established Movement Occurrence** if and only
if the whole request reliably completes with an outcome in Section 9.1. Neither an attempt nor
an intermediate judgment suffices.

**Identity.** `EstablishedMovementOccurrenceRef` identifies that completed application. Distinct
requests retain distinct references even when their Definitions, arguments and results agree.
Restoration under Section 8.1 and repeated delivery preserve the original identity.

**Material.** Each `EstablishedMovementOccurrence` preserves the following meaning.

| Relation    | Required meaning                                                                                                                                                         |
|-------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Request     | The exact Movement Application and its applied `EstablishedStateTransitionDefinitionRef`.                                                                                |
| Use         | Machine Application, Interaction and requesting Operation Application under the actual Binding.                                                                          |
| Composition | The logical position, applicable dependencies and establishment boundary, including the exact joint proposal where required.                                             |
| Grounds     | The determining Basis, applicable context and Basis Bindings at use, including the Version and World that qualify them.                                                  |
| Judgments   | The actual entries and results that determine completion, with their exact subjects and attribution. Preserve any material shortfall without inventing an absent result. |
| Completion  | One whole outcome and its corresponding attribution below.                                                                                                               |

Operation Application identity is available before Operation Completion. Requiring a completed
Operation Occurrence here would make the Operation wait on its own completion.

For `Established`, preserve the actual source and the one Target Establishment. The Occurrence and
that target relation identify this particular State establishment under ADR-0089 Section 10.3.
For `Unsuccessful`, preserve every independently established cause and its owning relation. The
declared target remains identifiable as requested. No Target Establishment belongs to this request.
A prior Permission can remain attributable in either case.

Suppose `submitOrder` in Section 5.5 requests `Submit` once. In this example the move establishes
independently of the receipt. The source judgment is `J1` from ADR-0089 Section 8.6.3.

```text
Established Movement Occurrence
    EstablishedMovementOccurrenceRef M1
    Movement Application
        → the Submit request from Operation Application O1 of submitOrder
    Applied EstablishedStateTransitionDefinitionRef
        → Submit under OrderMachine / Stable
    Use
        → Interaction I1, whose OrderMachine Binding supplies Application A1 in W1
    Composition
        → submission in O1, with no joint Fact obligation
    Determining Basis
        → sourceConditionJudgment bound to J1 for A1 at b1
        → J1 observed Established(D1) through B1 and returned Satisfied
    Transition Judgment
        → Permitted for this request
    Whole outcome
        → Established at b2 with the source Basis still applicable
    Target Establishment
        → M1 established Submitted (D2) for A1 at b2
```

The Canonical Contract World supplies Definitions and established selection relations. Actual
Occurrences reside outside it. Judgments, Permission, State establishment, request observation and
delivery need no further Occurrence families or references. Preserve their exact relations through
each required use, including observations before completion. This requires no event log, fixed
retention period or record per attempt.

## 9. Movement Results, Failure and Closure

### 9.1. Outcome Boundary

**Completed Movement Outcome.** `Established` means the request established its declared target
under Section 8.6. `Unsuccessful` means it conclusively ended without doing so.

**Request observation.** Each observation is immutable and concerns one request at one boundary.
Only `Completed` supplies an Occurrence. Section 10.5 covers failure to read an existing result.

| Observation     | What the consumer can conclude                                               |
|-----------------|------------------------------------------------------------------------------|
| `Completed`     | The request has one reliable whole outcome and the corresponding Occurrence. |
| `Pending`       | The request is awaiting an outstanding requirement under the applicable law. |
| `NotEntered`    | The request itself did not enter at this boundary.                           |
| `Indeterminate` | The request's disposition cannot be established reliably at this boundary.   |

A `Submit` request against `Closed` can finish `Completed(Unsuccessful)` when State refuses the
source requirement. The dependent Transition Judgment never entered. Reporting `NotEntered`
for the request would lose the failure and its attribution.

**Joint completion.** Suppose `Submit` must establish together with a returned Fact. Permission can
be available before the Operation supplies the candidate. At that boundary the request can be
`Pending`. The candidate lets the independent judgments proceed without first requiring successful
Operation Completion. A successful joint result establishes `Submitted` and the Fact together. A
conclusive integrity refusal leaves both unestablished by this proposal. Neither outcome rewrites
the earlier observation.

**Later calls.** A pending `Submit` cannot supply `Submitted` to `Close`. Each later request
needs its own entry and actual source. There is no implicit wait, projected State or automatic
successor. Uncertainty justifies neither reliance on a change nor a retry.

**Operation Completion.** A failed request prevents the same Operation Application from completing
successfully or initiating further ordinary movement requests. Catching the failure or returning a
value cannot clear it. Section 8.4 still requires independent judgments to complete. Section 10.3
specifies the evidence for success under ADR-0088. The obligations of Fact, Publication and Output
remain unchanged.

**Reliance and delivery.** A successful result identifies the actual source and target at
establishment. After `Close` succeeds, the result of `Submit` still identifies `Submitted` as
its target. The result cannot prove current State, nor can current State reconstruct the result.
On failure the target identifies only what was requested.

A delivery failure cannot undo a completed Movement. If the caller lacks reliable evidence, it
cannot infer either outcome from the missing reply. Redelivery preserves the original attribution.
ADR-0091 governs the host representation and which observations are available to the caller.

### 9.2. Failure Attribution and Non-entry

ADR-0057, ADR-0063 and ADR-0071 distinguish the following cases:

| Case                                                 | Semantic consequence                                                                           |
|------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Unresolved declaration or incomplete HIR             | No visible complete Candidate for the dependent judgment.                                      |
| Complete but unlawful membership or composition      | The responsible Machine or Composition judgment retains its own result.                        |
| Unlawful movement selection                          | Definition-time selection or Binding failure, not an actual movement refusal.                  |
| Required condition unavailable or inapplicable basis | No lawful entry into the dependent judgment.                                                   |
| Applicable condition with incompatible source        | State refuses the source requirement (ADR-0089 Section 8.6.5).                                 |
| Required predecessor success was refused             | The producer owns the refusal. The dependent Transition Judgment cannot enter.                 |
| Another applicable authority refuses                 | Its own result remains attributable to that authority. No partial joint establishment follows. |
| Realization cannot complete a permitted movement     | Realization failure; it is not evidence of a source mismatch.                                  |
| Outcome cannot be established reliably               | The request observation is `Indeterminate`. No completed outcome can be manufactured.          |

Compiler-owned unsuccessful results and recovery follow the common Result law, including unresolved ADR-0074
decisions. Authorized diagnostic evidence may describe the outcome but cannot establish it.

Failure leaves earlier independent establishments intact. Another request may independently have
changed the same Application, even to the target of the failed request.

### 9.3. No Movement and Preservation

Explicit movement absence introduces neither movement judgment nor target establishment. A separately admitted
condition requirement or observation may still apply. Neither case creates a self-transition.

A preservation requirement specifies the boundary through which the condition must hold. An Interaction
that performs no movement cannot by itself guarantee preservation against other Interactions. The guarantee
requires evidence covering the declared boundary (ADR-0089 Section 9.4).

### 9.4. Semantic Closure and Completion

A movement is closed for a given scope when no lawful continuation in that scope can establish it.
Temporary ineligibility is insufficient. In Section 4.3, departure from `Available` at A does not rule out
its establishment at C. A consumer relying on closure must establish that the relevant uses are excluded
throughout the remaining progression under the applicable Definition, Binding and Application.

Closure is distinct from Operation Completion under ADR-0088 and from the external meaning established by
Publication and Output. It also implies neither completion of outstanding execution nor the end of consumption
or safe reclamation. Realization may retire unnecessary work or coordination only when independently
justified.

## 10. Established Material and Legal Consumption

### 10.1. Established State Transition Definition and Protocol

The **Established State Transition Definition Projection** exposes one exact
`EstablishedStateTransitionDefinitionRef` and the complete meaning specified in Sections 7.3–7.4.
The Definition remains separately referenceable even in shared storage.

The **Established State Transition Endpoints Projection** exposes that Definition's exact reference
and both direct endpoint relations. Equality preserves all three, including Intrinsic Origin where
applicable. Consumers may rely on established endpoint legality. Neither Projection proves a path
beyond the edge, an actual condition or a judgment result (ADR-0091 Sections 15.1–15.4 and 16.1–16.3).

### 10.2. Movement Occurrence Observation

The read-only Protocol of ADR-0063 Section 11 makes five observations available. Each must be
complete for the question it answers. Consumers may follow direct relations without recursively
expanding the material of another authority.

| Projection                        | Availability and complete observation                                                                                                     |
|-----------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------|
| Established Movement Occurrence   | Once per completed application. Exposes the exact reference and all material in Section 8.7.                                              |
| Direct Established Relation       | Each established relation, preserving its source, role, direction, target and required multiplicity.                                      |
| Movement Occurrence Outcome       | Once per Occurrence. Exposes its reference and `Established` or `Unsuccessful`.                                                           |
| Movement Establishment            | Only for `Established`. Exposes the reference, applied Definition, Machine Application, actual source, target establishment and boundary. |
| Movement Unsuccessful Attribution | Only for `Unsuccessful`. Exposes the reference, requested Definition and complete attribution of the unsuccessful result.                 |

Equality requires the exact reference and all meaning exposed by the Projection. A reverse lookup
must reproduce the same direct relations under their owning laws. The success observation preserves
Intrinsic Origin or the required source establishment correspondence. Unsuccessful attribution
includes the relevant judgments, Failure relations and joint results without duplicating a Failure.
Neither outcome-specific Projection returns an empty success for the opposite outcome.

A consumer entitled to a judgment may observe its owning relation even before completion or when
the whole outcome is indeterminate. Compare the exact application, observed boundary and requested
result (Section 9.1).

### 10.3. Observation Sufficiency and Coverage

Operation and Composition determine the obligations for successful completion. The producer must
cover every request of the exact Operation Application through the completion boundary, including
requests without a completed Occurrence. Transition supplies the correspondence needed to verify
success for each. Reading one result twice cannot discharge two requests.

| Requests made                            | Completed Occurrences | Movement requirement for Operation success                                                 |
|------------------------------------------|-----------------------|--------------------------------------------------------------------------------------------|
| `Submit` succeeds                        | `M1`                  | Satisfied for that request.                                                                |
| `Submit` succeeds and `Close` is pending | `M1`                  | Outstanding.                                                                               |
| No request                               | None                  | Satisfied if coverage proves there were no requests and no independent obligation applies. |

Coverage requires neither enumeration of unused declarations nor prediction of branches. Independent
joint obligations still apply. No collection or counter is prescribed.

### 10.4. Historical Movement and Actual Paths

One successful Occurrence establishes one edge of actual history. To claim an uninterrupted path,
preserve the applicable Definition, Version, World and Application at each boundary. Establish lawful
continuity across any change. Each predecessor's actual target establishment must correspond to the
next source, with the required logical order and sufficient coverage to exclude omitted movements.

Consider four successful requests at permitted successive positions in one Application.

```text
M1    Draft       → Submitted
M2    Submitted   → Reviewing
M3    Reviewing   → Submitted
M4    Submitted   → Closed
```

The source of `M4` corresponds to the target of `M3`. Matching State names would also connect `M1`
to `M4` and lose the intervening visit. Observing only those two Movements proves their occurrence.
It cannot prove adjacency, a count for the interval or absence of other movements. A negative claim
requires coverage of its whole relevant domain or an equivalent valid proof.

The consumer deriving a path owns that conclusion. No history object, predecessor pointer, generic
graph traversal or permanent record is required. Current State follows ADR-0089 Section 10.2.

### 10.5. Validity, Coherence and Availability

An observation must be accurate at its historical boundary and qualified for the requested use.
Kontrakt must supply a coherent view of the required relations, including indivisible joint results.
A consumer need not reconcile incompatible views. Neither a global snapshot nor matching physical
generations are required. Relocation alone need not invalidate an observation. Restoration or a change
of World requires evidence of the applicable correspondence and trust under ADR-0075.

A missing representation may be recovered from equivalent lawful evidence. Non-retention, unavailable
backing, unsupported access, corruption and loss of trust establish no absence or request disposition.
In particular, failure to retrieve `M1` cannot turn its completed outcome into `Indeterminate`.
Without required evidence the dependent judgment cannot enter. Failure of compiler machinery to supply
a required observation follows ADR-0063 Section 11.6 and ADR-0074 (Proposed).

### 10.6. Consumption and Disclosure

State and Machine use the actual source and establishment relations. Operation may rely on its own
requests within the admitted access scope. Composition obtains the independent results needed for
joint establishment. Failure and Diagnostic consumers receive only the attribution their laws admit.
The compiler products in Sections 11–12 select the same observations under their own validity rules.

Reading a result grants no authority over another Application. An internal observation confers no
right to disclose Basis, failures or history through a host API, Publication or Output. ADR-0088
governs successful result supply and ADR-0058 governs outward publication.

## 11. Downstream Semantic Handoff

### 11.1. Generated Access and Realization Correspondence

Machine Establishment consumes individual Definitions and endpoints. Generation must map each movement
method to its exact member even when host names collide. Kontrakt checks that correspondence wherever it
can at compile time. Acquisition must preserve it through delegation, and the Binding and Machine
Application must still support the request at use (Section 5.4).

Execution Formation needs the request, its judgment dependencies and its establishment boundary.
Before lowering erases a required distinction, its consumer must use it or retain sufficient qualified
knowledge through an explicit product boundary (ADR-0075 Section 21). Backend shape cannot recover
lost Contract authority.

### 11.2. Analysis and Derived Movement Knowledge

Pair the logical position with the State condition to distinguish the two visits to `Available`
in Section 4.3. Refine the relation by Application, Binding or other context whenever combining
cases would change the answer. Analysis adds no authored State or Definition determinant.

| Question                                               | Sufficient grounds                                                                                            |
|--------------------------------------------------------|---------------------------------------------------------------------------------------------------------------|
| Is a direct movement declared?                         | The exact established edge. Absence requires coverage of the relevant Machine relation.                       |
| Is there a structural path?                            | A witness in the applicable relation. Exclusion requires coverage of all alternatives or an equivalent proof. |
| Must a path to a destination pass through a condition? | Establish reachability and exclude every applicable bypass from the specified start.                          |
| Did this path occur?                                   | The historical evidence of Section 10.4.                                                                      |
| Can a particular movement still establish?             | Apply the scope and continuation requirements of Section 9.4.                                                 |

A mandatory passage constrains paths that reach the destination. It cannot compel the implementation
to request the move. The analysis producer owns derived answers and their validity under ADR-0075.
No complete transitive closure or particular index is required.

### 11.3. Future Conditions, Stability and Movement Bounds

For a qualified position `x`, let `F(x)` include the current condition and conservatively cover all
conditions that can follow within the analyzed scope. Other obligations may narrow actual progress.
If every member satisfies a State predicate, that predicate remains true through the covered progress.
A predicate involving other information also needs proof for each additional determinant.

For example, after `Submit`, the Machine in Section 5.1 allows `Submitted` and `Closed` through
continued movement. Within that unchanged scope, a test excluding `Draft` stays true. The observation
cannot establish that `Submitted` remains current, that `Close` will run or that Budget remains.

For a sufficiently covered finite DAG, count one for each successful Movement and zero for each
State-preserving step. The maximum remaining count is zero at a sink. Elsewhere take the maximum,
over outgoing steps, of the step's count plus the successor's bound. This gives an upper bound
along a covered path. A step representing several movements must account for each of them.

From Origin, a path through `Available`, `Occupied`, `Available` and `Occupied` at four successive
positions can contain four successes with two State names. Such a bound may guide storage planning.
It gives no bound on requests, failures, retries, Operation calls, elapsed time or memory use.
Budget and Capacity retain their separate obligations.

### 11.4. Effects, Interference and Commutativity

Future effects require knowledge of possible Operations and qualified Realization effects. Examine
the subjects read or changed, shared obligations and joint boundaries. Two Machine Applications can
interfere through the same Fact or resource limit. A State-preserving action can still affect either.
Missing effect information cannot establish independence.

To exchange two actions, preserve the required order constraints and compare the results attributable
to each action. Equal final States and Facts can conceal different return values, intermediate
observations, failures, resource obligations or Publication results. Parallel execution requires
proven independence or lawful coordination and adequate realization guarantees. Neither analysis
chooses an undeclared winner.

## 12. Compiler-Derived Realization

### 12.1. Judgment Preservation and Static Discharge

A proof may discharge each computation separately for the exact domain and duration it covers.
Preserve the original judgment's entry, result and attribution even when no runtime comparison
remains. The following examples apply the same rule at different boundaries.

| Work that may be omitted                    | Required guarantee                                                               |
|---------------------------------------------|----------------------------------------------------------------------------------|
| Name lookup and endpoint validation         | Generated correspondence and the applicable established Definition remain exact. |
| Repeated membership checks                  | The selected relation remains valid through use.                                 |
| Source comparison or predecessor validation | The exact required condition or result and its applicability are proven.         |
| Rereading a condition                       | Validity and any required establishment continuity hold through the later use.   |
| Intermediate representation                 | Every required establishment and observation remains available.                  |
| Synchronization or revalidation             | Relevant interference is excluded or an equivalent guarantee holds.              |

When an optional proof fails, retain the lawful general path. A fact determined only at use requires
the corresponding actual judgment. Inability to realize a mandatory guarantee belongs to the
responsible compiler or realization boundary under Section 9.2.

### 12.2. Execution Formation and Observation Preservation

For consecutive `submit()` and `close()` calls, resolving both methods in advance does not justify
omitting the second source read. That requires proof that the first establishment still supplies
the second source at use (Section 9.1).

Fusion may eliminate the physical `Submitted` object while preserving the intermediate establishment,
all required judgments and each request's outcome. Speculation cannot introduce a request on an
untaken or blocked branch, suppress an independent judgment or expose a partial joint change.

### 12.3. Change Impact and Incremental Reuse

Adding a direct `Draft → Closed` edge in a new Version can preserve reachability and the longest
path while removing the need to pass through `Submitted`. The direct relation, shortest distance
and mandatory passage then change independently of reachability. Requalify each answer against
its own determinants and coverage. Preserve the direct declarations and each path's obligations.

A new competitor can invalidate uniqueness or independence without changing any old member.
Stability depends on all predicate inputs. A bound depends on positions and which steps count.
Effect analysis and specialized plans also depend on the Realization assumptions they used.
Reuse across Versions requires lawful correspondence to the new authority. Reusing computation
cannot transfer a historical judgment or Occurrence to a new request.

### 12.4. Independent Verification and Property-Based Testing

A verifier must be able to derive the expected result independently from the declarations, exact
use and applicable Basis. It may deliberately recompute knowledge shared by ordinary consumers (ADR-0075 Section 20).
Compare clean, reused, incremental, fused and parallel paths on the same
legal inputs and ordering determinants. Worker order, storage layout and cache hits confer no
authority.

| Case                                                  | Distinction the check must preserve                                      |
|-------------------------------------------------------|--------------------------------------------------------------------------|
| Successful sequence or fused execution                | Each source, intermediate establishment, target and request attribution. |
| Wrong source or missing Basis                         | State refusal versus judgment non-entry.                                 |
| Repeated call, internal retry or redelivery           | Separate requests versus repeated work or observation.                   |
| Same State in another Application or later visit      | Exact subject and establishment correspondence.                          |
| Stale Permission or competing requests                | Validity at use and exclusion of incompatible successes.                 |
| Joint refusal or uncertain outcome                    | No partial establishment or invented failure.                            |
| Corrupt backing, stale handle or wrong reference kind | No authority through a physical match.                                   |

Property-based testing may generate valid and deliberately ineligible sequences from lawful fixtures.
A generator's precondition cannot substitute for the judgment being tested or prescribe the business
branch. When shrinking a counterexample, preserve the failing property and its origin, including the
required request, Application, Binding, predecessor establishments and any determining order or race.
Removing `Create`, `Submit` and `Close` from a failing second `Submit` could replace a mismatch at
`Closed` with one at Origin. Recheck the failure after each reduction. Generator and proof mechanisms
remain separate designs.

## 13. Closure and Deferred Decisions

The following decisions remain with the authorities that govern use across the State-Machine Axis.

| Owner                                  | Required decision and guarantee                                                                                                                                                         |
|----------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| ADR-0091                               | Define Application creation, identity, sharing, lifetime and continuity through restoration. Each request must identify one applicable subject.                                         |
| ADR-0091 and Governance                | Qualify existing Applications, migration and new Applications across Versions and Worlds. A new Interaction alone proves no progress or continuity.                                     |
| ADR-0091 and the frontend              | Settle Machine DSL grammar, host names, generated access and delegation, observations, eligibility queries, branching support and result delivery. Preserve the exact requested member. |
| The supplying Contract and Composition | Admit any additional predecessor relation with exact supply and use boundaries under Section 8.2. No additional dependency is active by default.                                        |
| ADR-0091 and Composition               | Determine entry and result positions, continuation across Interactions, governed repetition and joint scope. Preserve acyclicity and prevent duplicate application.                     |
| ADR-0091 and ADR-0055                  | Determine contractual order, arbitration, unresolved competition and coordination of multiple Machines. Preserve independent subjects and results.                                      |

**Alignment before acceptance.** Align the movement and origin examples in `What Contract Is`
Sections 12.11–12.12 and ADR-0046–0047 with Machine selection and Section 4.3. ADR-0057 Section 4.5
must preserve the actual owning failure. ADR-0069 Sections 17–18 must distinguish judgment
dependencies from movement progression. Align Operation Completion in ADR-0088 and the Machine
protocols in ADR-0091 with Sections 8–10 and ADR-0089 Section 10.3.

This Draft leaves Accepted ADR-0050 in force. Coordinate its replacement across State, Transition
and Machine once the remaining application and coordination laws are settled.

## 14. Consequences

An Operation can request a move without implementing State management. Each completed request
remains attributable even when a later move replaces its target or the compiler eliminates an
intermediate representation.