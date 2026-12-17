# ADR-0090: State Transition Contract

## Status

Draft

## Date

2026-12-15

## Revision Boundary

Extracted from the 2026-12-14 Draft of ADR-0050. That Draft revises ADR-0050, Accepted on 2026-07-26, but has not
superseded it. This extraction is a Draft, not a transfer of Accepted authority. It does not by itself authorize moving
the Accepted ADR to the historical directory.

The split separates State, State Transition and Explicit State Machine Manifest authority. ADR-0089 now
governs State. This Draft records the agreed Transition identity, direction and authoring rules. References to
ADR-0091 identify responsibilities shared with the Manifest design. Its remaining proposals carry no independent
Accepted authority. OPEN marks decisions still requiring review.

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

State Transition declares a directed movement within an explicit Machine. State owns the condition, and the
Machine closes the declared relation. Operation owns the action; movement supplies neither its implementation
nor the authority to invoke it. The Contract allows Kontrakt to judge movement without giving the user an
executable state-management body.

## 2. Problem

A declared edge does not establish that its source is applicable or that its target has been reached.
Permission may cease to be usable before establishment, and several independently permitted movements may
compete. A correct target label is not enough to establish the correct subject, basis or result. The Contract
must distinguish the directed relation, permission and actual establishment.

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

The source specifies the condition required for movement. State judges whether the exact Application
satisfies that requirement (ADR-0089 Section 8.6). A declaration alone says nothing about the Application's
current condition, permission to move or actual arrival at the target.

Movement is declarative and independent of the Interaction's cause. A Transition has no executable body and
cannot perform an Operation, judge another Contract's predicate or change factual information itself.

### 4.2. Identity and Endpoint Relation

**Identity and Version**

The resolved Transition name supplies the authority-local coordinate within the Machine's Transition
declarations. Changes to the endpoints can change what the same named Transition permits.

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

One ordered source and target pair admits at most one Transition in the complete Machine relation. The
rule includes movements from Intrinsic Origin. Several Operations may use that one declaration (Section 4.4).

| Declarations presented for judgment                              | Responsibility                                                                      |
|------------------------------------------------------------------|-------------------------------------------------------------------------------------|
| Membership lists the same `Submit` twice                         | Machine rejects repeated membership.                                                |
| `Submit` and `Resubmit` both declare `Draft → Submitted`         | Machine rejects the duplicate directed relation. The two names remain distinct.     |
| Two declarations assign different targets to the same local name | Machine rejects the coordinate collision when both declarations are fully resolved. |
| A required reference cannot identify a unique declaration        | Resolution leaves the reference unresolved. The dependent judgment cannot enter.    |

The first three cases require evidence about declarations together. Individual Transition judgment does
not repeat the Machine's comparison. Section 6.2 preserves the evidence needed for that distinction.

Where an admitted use requires movement but omits the Transition reference, its Binding and the complete
relevant relation must determine the movement uniquely. A State observation cannot create a request or
replace a named request with a different edge. Declaration order never resolves ambiguity.

### 4.3. Movement Direction and Topology

**Direct movement**

The Machine may declare several first movements from `Unestablished`. Only an explicit origin movement
can establish the first State. No movement can target `Unestablished`. The Machine has no default initial
State (ADR-0089 Section 9.1 and ADR-0091 Section 5.4).

A source may have several targets, and several sources may lead to one target. Convergence requires no
joint arrival from the incoming paths. A State with no outgoing Transition is a sink. Several sinks may
exist, and reaching one implies neither Operation success nor the end of State-preserving work.

In the order example, `Submit` followed by `Close` makes `Closed` reachable from `Draft`. A single move
from `Draft` to `Closed` requires its own declaration. If a later Version adds that direct move, the set
of reachable States may stay the same while the permitted movements change. A compiler may share the
reachability analysis only to the extent it remains valid. It must preserve the direct declarations and
the independent obligations of each path.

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

Transition owns the directed endpoint law. Machine owns the complete relation. Composition checks the
uses against their declared positions and dependencies. The State graph alone cannot decide whether the
composed progression contains a cycle. A position used for this analysis adds no coordinate to a State or
Transition Definition and requires no new user State.

Acyclicity permits bounds on successful movements along a covered path. Counting distinct State names
alone is insufficient. Any proof that a condition remains true must cover the relevant future positions
and their possible conditions. Such a proof supplies no bound on retries or execution time and cannot
establish freedom from interference (Sections 8.5 and 9.4).

### 4.4. Movement and Operation

Operation declares an action (ADR-0088); Transition declares movement. The Interaction Manifest relates them
without making either an enclosing authority.

Several Operations may use the same declared movement under the applicable selection and control laws. A
Transition must not execute an Operation, nor does completing an Operation establish its target. Even an
Operation with result `none` may carry a movement obligation.

### 4.5. Permission and Establishment

Transition establishes the individual Definition. Machine establishes its membership in the closed
relation. An Interaction that selects the Machine can request any declared member for its applicable
Machine Application. For each request, State judges the required source condition. Transition consumes
that result and any other required predecessor results to decide whether the requested move is permitted.
Permission makes the declared target eligible for establishment. It grants no reservation or priority.

Only the complete declared outcome can establish the target, including every independently required judgment
and the applicable Composition (Section 8; ADR-0091 Section 9).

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

The IDL selects the Machine for the Interaction. The Operation need not repeat its graph, list callable
Transitions or declare a branch obligation. Selecting the Machine alone requires no call. Reusing
`OrderState` in another Machine leaves the host Enum intact and gives each Machine its own qualified
Definitions.

### 5.2. Source Qualification

Resolve each State endpoint to one admitted Enum Entry under the declared Machine membership. A short
name such as `Draft` is sufficient only when that scope determines one Entry. An import can shorten a
reference without adding a member. The intrinsic source `Unestablished` requires no Enum Entry.
A target must resolve to a State. Source Qualification excludes `Unestablished` in that position.

The frontend must establish correspondence from source without executing user code. Computed endpoints,
ordinal lookup and runtime name lookup are inadmissible. A Transition accepts no body, guard, callback
or registration logic. When movement depends on a judgment owned elsewhere, the declared use must
identify the required result under that Contract's law (Section 8.2).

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

Here `orderMachine` denotes access to the applicable Machine for the exact Application. The spelling
`submit()` illustrates the correspondence to `Submit`. Resolution must preserve the exact declaration
even when two host spellings would collide. The generated method name supplies no new Contract identity.

A business branch may choose which admitted request to make. The call gives the implementation no State
setter, synchronization duty or power to decide permission. The caller may rely only on the outcome
actually supplied. The example fixes neither its type nor the point of establishment (Section 8).
Observation and condition tests retain their separate meaning under ADR-0089 Section 5.4.

Machine access adds no parameter or result to the Operation's factual signature (ADR-0088 Sections 6–7).
The binding must identify the applicable subject without selecting an arbitrary Application. How the
implementation obtains that access remains open under ADR-0091.

**Removal of Kontrakt.** The State Enum and retained generated access declarations must remain usable
as ordinary Java or Kotlin source without a Kontrakt runtime dependency. This includes the types exposed
in retained signatures. Removing Kontrakt leaves the DSL as a specification. An alternative implementation
must supply the behavior if the Operation is to run. Retaining a method signature alone preserves none
of the movement guarantees (ADR-0046 Section 14).

### 5.4. Explicit Requests across Implementation Boundaries

The author chooses where to request a movement. An Operation may call the generated method directly or
pass access to the same Machine Application to a helper or service. Extracting the call into another
function preserves the request when the Interaction, Application and applicable Binding stay the same.
The function boundary creates no additional movement authority. Entry into another Interaction requires
the Binding applicable there, even when both Interactions select the same Machine.

Kontrakt must resolve the requested Transition from the generated method's correspondence to the
declaration. It must not infer a Transition or an obligation from a helper's name, the implementation's
call graph, a returned Fact or the branch taken. A request cannot dispatch a callback to choose the next
movement or implicitly invoke a successor. Each subsequent request in the implementation has its own
explicit call.

The author controls branching, delegation and the number of calls. No prior State read, particular
control structure or exhaustive branch coverage is required. If execution makes no request, there is no
Movement Application to judge. Any independent obligation at that boundary still applies. A prior
observation cannot reserve a movement or discharge the source requirement at establishment (Section 8.5).

Kontrakt checks the correspondence between each request and the declared member wherever it can
establish that correspondence at compile time. At use, the applicable Binding and Machine Application
must still support that request. Both checks preserve the same declaration. A failed request prevents
successful completion of the requesting Operation (Section 9.1).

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

The Machine DSL in Section 5.1 selects these Entries and declares `Submit : Draft -> Submitted`.
Only the Machine selection appears in the movement region above. Lowering supplies `command.orderId`.
That mapping alone cannot identify the applicable Machine Application.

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

In Section 5.1, `Create` has the intrinsic source and targets State Candidate `S1`. The Transition
Candidate `T2` for `Submit` refers to `S1` as source and `S2` as target. `Close` uses `S2` as source and
`S3` as target (ADR-0089 Section 7.3). These references identify Candidates before Establishment.
Neither an actual condition nor permission contributes to Definition Meaning.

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

A qualified spelling and a short name converge when they resolve to the same declaration in the same
scope. Import spelling, file position and acquisition order add no meaning. Declaration order gives no
priority. Source provenance remains available separately under ADR-0071.

Preserve each resolved declaration, its attribution and every membership occurrence needed to expose
the conflicts in Section 4.2. Two resolved names with the same endpoints remain distinguishable. A
repeated selection of one Candidate retains both selections without inventing a second Definition.
Where a use remains ambiguous, no exact reference may be fabricated. A complete but unlawful relation
can satisfy the HIR Seal requirements. ADR-0071 and ADR-0091 Sections 13.2 and 13.4–13.8 govern the
shared Candidate and Seal boundaries. Machine retains membership multiplicity. A conflict at one local
name must remain visible wherever its declarations can be represented exactly, even when a use of that
name cannot resolve.

### 6.3. Resolved State Transition HIR Candidate Protocol

The **State Transition Definition Candidate Projection** exposes the exact Candidate Reference, its
Machine Version candidate coordinate, the nominal movement and Machine scope, and both endpoints under
Section 6.2. It covers one declaration. Machine supplies membership coverage under ADR-0091 Section 13.

| Comparison          | Required agreement                                                                              |
|---------------------|-------------------------------------------------------------------------------------------------|
| Candidate Reference | The same exact current Candidate in this reference domain.                                      |
| Candidate meaning   | All four resolved determinants, comparing Version qualification separately.                     |
| Complete Projection | The complete meaning, subject, Version qualification and exact direct reference correspondence. |

Equal meaning alone cannot merge references, Authorities, Versions or membership occurrences. In the
example in Section 4.2, changing only another movement in a new Machine Version can preserve the meaning
of `Submit` while changing its exact reference and complete Projection.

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

Transition judges one complete visible Candidate under its exact Owning Authority and the Version
Binding for the Machine identified in Section 6. The Binding must agree with the resolved qualification.
Transition cannot select another Version. Entry also requires Complete Basis under Section 7.2.

A successful judgment establishes one whole **Established State Transition Definition**. The declared
movement now has authoritative identity and direct relations to its declared endpoints. Under the
current declaration law, no independent Definition violation remains after lawful entry. There is no
separate State Transition Definition Refusal. Actual refusal has its own subject (Section 8.4).

| Case                                                                     | Responsibility                                                                                              |
|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Unsupported source, ambiguous use or incomplete HIR                      | Source Qualification, resolution or the responsible compiler boundary. The dependent judgment cannot enter. |
| Missing Version Binding or incomplete State Basis                        | The prerequisite retains its result. Transition cannot supply a substitute.                                 |
| Repeated membership, coordinate collision or duplicate directed relation | Machine judges the complete relation under Section 4.2.                                                     |
| Prohibited return to a logical position                                  | Composition checks placement and dependencies under Section 4.3.                                            |

Entry requires neither the closed Machine Definition nor an IDL selection or actual Application.
Independent Definitions can establish before Machine closure. Failure elsewhere cannot revoke their
meaning or make them sufficient for a consumer requiring the complete Machine (ADR-0063 Sections 6 and 10).

### 7.2. Definition-Time Required Basis and Applicability

Each distinct State Definition designated by the endpoints creates one requirement for this judgment.
The exact Machine Authority, Version and authority-local State coordinate distinguish the required
Definitions.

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

The legal source domain for each requirement contains only its designated Definition. Complete Basis
requires exactly one applicable source for each requirement across that domain. A different Machine,
another Version or a similar State cannot supply it. The exact relations must be current and coherent
in the applicable World. No additional runtime context or arbitration is required (ADR-0063 Sections 7–8).
Machine-wide coverage remains a separate obligation under ADR-0091 Section 14.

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

The complete Projection in Section 10.1 preserves the reference, all four determinants, the Authority
and Version relations, the reusable requirement law and the direct endpoint relations. Meaning equality
follows Section 4.2. Reference equality requires the same authoritative Definition. Full observation
equality also requires agreement on every exposed relation. Current validity follows ADR-0075 separately.

## 8. Movement Application, Judgment and Establishment

### 8.1. Actual Movement Application

One explicit request begins one **Movement Application**. It identifies the requested Established State
Transition Definition, the Machine Application it concerns and the actual Interaction and Operation use
under the applicable Binding and logical boundary. A request can be identified before judgment entry.
It ends when that request can no longer establish a movement. It may establish its target at most once.
An unknown outcome gives no evidence that a second attempt is safe.

**Binding and Composition.** Machine owns the IDL selection (ADR-0089 Section 7.3). The generated call
identifies the declaration through the selected Machine's established membership. Transition adds no
IDL Binding Candidate, Established IDL Binding, dedicated Binding reference or Binding Projection.
The same Transition may serve distinct Interaction Bindings. Neither a shared Definition nor equal
Operation arguments identify a shared Machine Application (ADR-0091 Sections 6 and 8).

Composition relates the use to its subject, position, declared dependencies and suppliers. It checks
their compatibility and coverage and determines which obligations must establish together. Transition
alone decides Permission. Placement at one boundary does not repeat the request at another.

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

This draft proposes an independent logical Movement Occurrence when its owning judgment enters and produces an
established result. Sections 8.4 and 8.7 address its relation to State judgments. The determining basis and
outcome must remain attributable to the application, without requiring per-attempt records or history.

### 8.2. Required Basis Law

The Transition Definition determines which source condition State must judge. A particular use may
also require results under another Contract's declared law. Each Movement Application instantiates
its own requirements. The applied Definition, established membership and qualified Machine access
identify the use under Section 8.1. They require no additional movement selection.

**Source condition.** State alone consumes `currentCondition` and judges the source under ADR-0089
Section 8.6. Transition consumes that judgment's result through its owning relation. This requires
no separate State Judgment Occurrence or new user declaration (ADR-0089 Section 10.3).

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

**Declared predecessor results.** A use that depends on another result must identify that result
through an admitted Contract relation (Section 5.2 and ADR-0091 Section 7.6). The declaring law fixes
which results may supply the requirement and which of those results permit the requested movement.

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

Only the declared dependency creates this requirement. Selecting Admission, Invariant or Policy in the
same Interaction creates no such dependency by itself. A branch in user code cannot supply one either.
When the existing declarations determine the relation, the author need not repeat it.

A result required solely for joint establishment belongs to Section 8.6. Requiring that outcome as a
prerequisite of the very judgment needed to produce it would introduce a cycle. Operation Completion
and outward publication retain their own prerequisites (ADR-0088, ADR-0058 and ADR-0059).

### 8.3. Resolution, Binding and Applicability

Resolution obtains a source through its producer's protocol. Binding relates it to the dependent application;
Applicability qualifies that binding (ADR-0063 Section 7). Finding a source does not establish Binding;
reference possession alone does not establish Applicability.

Definition, selection, application and World determine the source domain. Another application, a similar
Definition or an earlier observation without current qualification cannot substitute. No fallback Transition
or Machine is selected.

Complete Basis requires every instantiated requirement to be satisfied at its declared cardinality.
For the source judgment, the producer must establish the exact subject, required condition and boundary
for this request. Repeated reads of one result do not establish distinct results. Where two claims
leave uniqueness unproved, neither discovery order nor a preferred outcome can resolve the ambiguity.

Applicable Context includes only the relations determining this use. Missing required context prevents
an Applicability judgment. A proven shortfall makes the Binding inapplicable. Neither case supplies a
negative movement judgment. A result can be applicable as evidence even when its meaning does not
permit the requested movement.

CRI may prepare the declared correspondences and coverage evidence at compile time (ADR-0077 Section
14.7). Runtime results remain with their producers. No earlier lookup, matching State label or generic
success flag substitutes for the evidence required at use.

### 8.4. Independent Judgment

State answers whether the required source condition holds. Transition answers whether the requested
move is permitted given the applicable results. They retain separate authority over the same proposed
movement, including when it participates in an internal Change Proposal (ADR-0069 Sections 16–17).
Transition neither repeats the source comparison nor evaluates the business algorithm.

**Entry.** Entry requires the established member, a lawful use and Complete Basis under Sections 8.1–8.3.
A State result of `Refused` belongs to State. It cannot supply the
source satisfaction needed for Permission and creates no second refusal. An unavailable required result
prevents dependent entry. A producer's failure remains governed by its own law and ADR-0057.
If a use requires a successful predecessor result, a refusal cannot supply that success. The refusal
remains with the producer. Transition does not issue a second refusal for the missing success.

**State Transition Judgment.** Given a satisfied source and the applicable predecessor results, apply
the declared movement relation to this request. Only Transition owns the following results.

| Result      | Meaning                                                                                               |
|-------------|-------------------------------------------------------------------------------------------------------|
| `Permitted` | The applicable results allow this declared move. Only its named target is eligible for establishment. |
| `Refused`   | An applicable result falls outside the outcomes for which the declared relation permits this move.    |

For example, suppose an admitted relation accepts two ordinary outcomes of one prior judgment as
evidence, but permits a particular movement only for the first. The second supplies complete evidence
and Transition refuses that movement. If the producer supplies no required result, Transition cannot
make that decision. If no such restriction is declared, Transition cannot invent one. This example
introduces no result type, guard or user-authored branch requirement.

| Request and evidence                                                              | Consequence                                                                 |
|-----------------------------------------------------------------------------------|-----------------------------------------------------------------------------|
| `Submit` from `Draft`, with no further result required                            | State returns `Satisfied`. Transition returns `Permitted`.                  |
| `Submit` from `Closed`                                                            | State returns `Refused`. No Transition refusal is added.                    |
| `Submit` with only an earlier observation of `Draft` and no current qualification | The required State result is unavailable. Permission cannot be established. |
| A permitted move whose independent joint obligation fails                         | The Permission retains its attribution. The joint change cannot establish.  |

All applicable, independently reachable judgments at the active boundary must complete even after another refusal.
Work that requires unavailable or failed meaning cannot enter (ADR-0057 Section 4.3.3). This law
specifies semantic dependencies without prescribing physical execution order. Static discharge, shared
computation and reordering must preserve each result, its attribution and its conditions of use.

### 8.5. Judgment–Use Correspondence

Movement basis must remain applicable at establishment. Permission based on a prior source cannot justify
establishment against a different current condition without a lawful new application or valid reevaluation
under the governing law.

A physical conflict may invalidate attempted use without establishing refusal. Refusal requires lawful entry
into the owning judgment. A later failed attempt cannot rewrite an earlier successful judgment.

Realization must preserve the exact subject and required observations through the joint boundary; the
mechanism is replaceable.

### 8.6. Complete Movement Outcome and Target Establishment

Movement establishes only when every result required at its boundary concerns the same proposal and
remains applicable there. Composition determines joint obligations and consumes their independent results.
Permission alone cannot establish a State, a Fact or another Contract's success. Movement and factual
change need not accompany one another (ADR-0089 Section 9.6).

Only the declared target of the requested and permitted Transition may establish. An Operation result,
callback or observed value cannot independently authorize a different target. An origin movement establishes
the first State; other movements replace the established source condition.

Where Composition requires joint establishment, target visibility must preserve the indivisibility of ADR-0091
Section 9.

### 8.7. Occurrence Meaning and Attribution

The proposed Established Movement Occurrence identifies the application, Versioned Definition, determining
basis and outcome. Its basis retains the relevant source and independent result relations. Success identifies
the established target; refusal records its owning negative meaning without establishing a target.

Non-entry creates no synthetic Occurrence. Inconclusive execution or loss of trust cannot manufacture success
or refusal. An earlier judgment may retain its own result even when the movement outcome is indeterminate.

Whole movement outcome differs from intermediate Permission. Whether any independently observable
Occurrence material is needed beyond the relations in ADR-0089 Section 10.3 remains OPEN, including
identity and reference requirements (ADR-0091 Section 15). No retention duration or physical event log
is required.

## 9. Movement Results, Failure and Closure

### 9.1. Outcome Boundary

Success establishes the declared target (Section 8.6). Source-mismatch refusal means that a lawful observation
does not satisfy the source requirement; it establishes no replacement condition.

A failed movement request blocks successful completion of the requesting Operation. A return value
cannot discharge it. Where successful movement is required, Permission alone or an uncertain outcome
cannot prove completion. ADR-0088 governs Operation Completion and ADR-0057 governs Failure. The
Transition law assigns no additional role to Fact, Publication or Output.

**What a caller may rely on.** Any outcome supplied for a request is immutable and attributable to that
request. If it reports successful establishment, its source and target describe the movement that took
place. A later movement cannot change that result. For example, after `Close` succeeds, the result of
`Submit` still identifies `Submitted` as its target. It cannot establish that the order is still there.
A declared target may be identified on failure only as the requested target. A caller cannot recover
the outcome of an earlier request by reading the current State.

### 9.2. Failure Attribution and Non-entry

ADR-0057, ADR-0063 and ADR-0071 distinguish the following cases:

| Case                                                          | Semantic consequence                                                                           |
|---------------------------------------------------------------|------------------------------------------------------------------------------------------------|
| Unresolved declaration or incomplete HIR                      | No visible complete Candidate for the dependent judgment.                                      |
| Complete but unlawful membership or composition               | The responsible Machine or Composition judgment retains its own result.                        |
| Unlawful movement selection                                   | Definition-time selection or Binding failure, not an actual movement refusal.                  |
| Required condition unavailable or inapplicable basis          | No lawful entry into the dependent judgment.                                                   |
| Applicable condition with incompatible source                 | State refuses the source requirement (ADR-0089 Section 8.6.5).                                 |
| Applicable predecessor result excludes the requested movement | Transition returns `Refused` under Section 8.4.                                                |
| Another applicable authority refuses                          | Its own result remains attributable to that authority. No partial joint establishment follows. |
| Realization cannot complete a permitted movement              | Realization failure; it is not evidence of a source mismatch.                                  |
| Outcome cannot be established reliably                        | Indeterminate outcome; no manufactured success or refusal.                                     |

Compiler-owned unsuccessful results and recovery follow the common Result law, including unresolved ADR-0074
decisions. Authorized diagnostic evidence may describe the outcome but cannot establish it.

Active-boundary completion follows ADR-0057. Later failure preserves earlier independent results. An
unsuccessful joint proposal creates no condition of its own; other lawful movements may independently have
changed the application.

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

The **Established State Transition Definition Projection** exposes one
`EstablishedStateTransitionDefinitionRef` and the complete meaning in Sections 7.3–7.4.
The **Established State Transition Endpoints Projection** exposes the exact Definition and both
direct endpoint relations, including Intrinsic Origin where applicable. Equality covers the full
relation exposed by each observation. Consumers rely on established endpoint legality without
judging it again. Neither observation supplies an actual State, a judgment result or evidence of
a path beyond that edge.

The Definition is separately referenceable even when storage is shared. Neither its observation nor an actual
permission establishes a target. Common material, World and protocol laws follow ADR-0091 Sections 15.1, 15.2,
15.3, 15.4, 16.1, 16.2 and 16.3.

### 10.2. Movement Occurrence Observation

These proposed projections depend on the application and occurrence decisions in ADR-0089 Section 9; ADR-0091
Sections 8 and 15; Section 8.

Exposes the exact occurrence reference, Versioned Definitions, determining basis and established outcome.
Success preserves source-to-target correspondence; refusal preserves the owning negative judgment. Equality
covers the complete occurrence and attribution. A physical attempt is not an occurrence.

Historical movement cannot substitute for current condition without valid producer-owned correspondence.
Separate State or Transition judgment projections are required only when the owning outcome law establishes
independently observable material. Their catalog and reference domains remain OPEN.

## 11. Open Decisions

| Subject                        | Decision still required                                                                                                                                                                           |
|--------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Declared predecessor relations | Verify which existing use declarations can express each permitted result and its supply boundary. Do not infer missing relations from user branches.                                              |
| Request handling               | Settle outcome availability, later calls after failure or uncertainty, and guarantees at delivery and outward reliance.                                                                           |
| Establishment and outcomes     | Complete the establishment, revalidation and concurrency laws. Settle whole Movement outcome vocabulary, Occurrence identity, historical attribution and remaining observations in Sections 8–10. |
| Machine authoring and access   | ADR-0091 must settle the DSL grammar, host naming and access to the exact Application. The request outcome and its availability depend on the movement result law.                                |
| Machine API                    | ADR-0091 owns the host access surface, including any support for current-condition observations, eligibility queries and branching, together with Application lifetime and sharing.               |
| Composition and continuity     | Specify how declared positions and dependencies establish the scope of the cycle check across Interactions. Define continuation, governed repetition and new Applications under ADR-0091.         |
| Coordination                   | Arbitration and cross-Machine composition remain open under ADR-0091 Section 20.                                                                                                                  |

## 12. Consequences

An approved movement has precise endpoints without containing business computation. Actual movement still
requires the applicable condition, independent judgments and complete establishment. A physical attempt, a
permission and an established movement are not interchangeable. Acceptance still requires the remaining
establishment, Occurrence and coordination decisions in Section 11.