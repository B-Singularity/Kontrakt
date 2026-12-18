# ADR-0090: State Transition Contract

## Status

Draft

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

Only a use independently admitted by its owning law may omit a Transition reference. In that case
the Binding and complete relevant relation must identify one movement. Declaration order cannot resolve
ambiguity. Even a single outgoing edge creates no request in Operation Realization. The author chooses
whether to call the generated method (Section 5.3). A State observation cannot redirect that call.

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
separate State Transition Definition Refusal. State owns source refusal (Section 8.4).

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

The exact request remains identifiable before any judgment enters. Its completion determines whether
there is an Established Movement Occurrence (Section 8.7). Section 9.1 governs what a caller may rely on
while the request is outstanding.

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
negative movement judgment. Applicability as evidence alone cannot satisfy a requirement for success.

CRI may prepare the declared correspondences and coverage evidence at compile time (ADR-0077 Section
14.7). Runtime results remain with their producers. No earlier lookup, matching State label or generic
success flag substitutes for the evidence required at use.

### 8.4. Independent Judgment

State answers whether the required source condition holds. Transition answers whether the requested
move is permitted given the applicable results. They retain separate authority over the same proposed
movement, including when it participates in an internal Change Proposal (ADR-0069 Sections 16–17).
Transition neither repeats the source comparison nor evaluates the business algorithm.

**Entry.** Entry requires the established member, a lawful use and Complete Basis under Sections 8.1–8.3.
The source judgment must supply `Satisfied`. If State returns `Refused`, the dependent Transition
Judgment does not enter. State retains the refusal. Likewise, when an admitted dependency requires
another producer's success, its refusal cannot supply that success. An unavailable required result
also prevents entry. Each producer retains its own failure under ADR-0057.

**State Transition Judgment.** Once the source judgment has returned `Satisfied` and all other
entry requirements hold, Transition applies the exact declared edge to the request. Its sole result
is `Permitted`. Only the named target is eligible for establishment. The current law gives Transition
no independent refusal condition. A missing prerequisite leaves this judgment unentered.

For example, Admission may prevent an Operation from running at all. If the Operation runs, an
implementation branch may still skip `submit()`. Neither case creates a failed `Submit` request.
The following cases concern requests that the author actually made.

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

A first movement consumes the positive origin condition of the exact Application. Each later success
replaces the applicable source at the establishment boundary. Only the complete establishment makes
the target authoritative. A private intermediate value cannot supply a later source judgment.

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

A Movement Application has at most one **Established Movement Occurrence**. It has exactly one
when the whole request has reliably completed with either outcome in Section 9.1. The request can
complete unsuccessfully even when its dependent Transition Judgment never entered. A judgment or an
attempt alone cannot create this Occurrence.

**Identity.** `EstablishedMovementOccurrenceRef` identifies the completed application. Distinct
requests retain distinct references even when their Definitions, arguments and results agree.
Restoring or delivering the same completed result cannot multiply its identity. Restoration
requires the correspondence in Section 8.1. Losing that correspondence grants no authority to replay.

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

The reference and all occurrence-owned meaning determine full observation equality. The Occurrence
resides outside the Canonical Contract World. The World supplies the applicable Definitions and
established selection relations. Actual judgments, Permission, State establishment, request observation
and delivery need no additional Occurrence families or references. Their exact relations must remain
available through each required use, including judgments observable before completion. No event log,
fixed retention duration or record per attempt is required.

## 9. Movement Results, Failure and Closure

### 9.1. Outcome Boundary

**Completed Movement Outcome.** `Established` means the request established its declared target
under Section 8.6. `Unsuccessful` means the request conclusively ended without establishing that
target. A source mismatch can establish the latter through State's refusal. Another request may
independently reach the same target.

A request observation concerns one exact request at one boundary. Its meaning is immutable.

| Observation     | What the consumer can conclude                                               |
|-----------------|------------------------------------------------------------------------------|
| `Completed`     | The request has one reliable whole outcome and the corresponding Occurrence. |
| `Pending`       | The request is awaiting an outstanding requirement under the applicable law. |
| `NotEntered`    | The request itself did not enter at this boundary.                           |
| `Indeterminate` | The request's disposition cannot be established reliably at this boundary.   |

Only `Completed` supplies an Occurrence through this observation. The other observations create none.
A dependent judgment can remain unentered after the request itself has begun. A failed
read of an existing result is governed by Section 10.5.

For example, an actual ~Submit~ request against ~Closed~ may finish ~Completed(Unsuccessful)~
because State refused its source requirement. The Transition Judgment never entered. Reporting ~NotEntered~ for the
request would erase both the failed request and its attribution.

**Joint completion.** Suppose `Submit` must establish together with a returned Fact. Permission can
be available before the Operation supplies the candidate. At that boundary the request can be
`Pending`. The candidate lets the independent judgments proceed without first requiring successful
Operation Completion. A successful joint result establishes `Submitted` and the Fact together. A
conclusive integrity refusal leaves both unestablished by this proposal. Neither outcome rewrites
the earlier observation.

**Later calls.** A later request requires its own entry and actual source. A pending `Submit` cannot
supply `Submitted` to `Close`. The call creates no implicit wait, projected State or automatic
successor. Uncertainty authorizes neither reliance on a change nor a retry. Once a request fails,
the same Operation Application cannot initiate further ordinary movement requests. Independent work
already required at the active boundary still completes under ADR-0057. Catching the failure or
returning a value cannot clear it. Earlier independent establishments stand.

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

Equality requires agreement on the exact reference and all meaning exposed by that Projection.
For a direct relation, compare the exact source, relation and target under the owning law. A reverse
lookup must reproduce the same relations. Judgment attribution follows its owning relation even
where the judgment has no separate reference.

The success observation preserves Intrinsic Origin where applicable and the particular source
establishment wherever required. Unsuccessful attribution includes the relevant judgments, Failure
relations and results of joint processing. It creates no duplicate Failure. Neither outcome-specific
observation supplies an empty success for the opposite outcome.

Before completion, use the request and boundary in Section 9.1. A consumer entitled to a judgment
may observe it through the actual judgment relation even if the whole outcome is indeterminate.
Comparing these observations requires the exact application, observed boundary and requested result.

### 10.3. Observation Sufficiency and Coverage

Operation and Composition determine which obligations must be complete. Transition supplies the
correspondence from each actual request to its outcome. A consumer checking successful completion
must cover all requests of the exact Operation Application through the completion boundary and
establish success for each. Reading one result twice cannot discharge two requests.

| Requests made                            | Completed Occurrences | Movement requirement for Operation success                                                 |
|------------------------------------------|-----------------------|--------------------------------------------------------------------------------------------|
| `Submit` succeeds                        | `M1`                  | Satisfied for that request.                                                                |
| `Submit` succeeds and `Close` is pending | `M1`                  | Outstanding.                                                                               |
| No request                               | None                  | Satisfied if coverage proves there were no requests and no independent obligation applies. |

Identical lists of completed Occurrences can therefore justify different conclusions. The producer
must establish coverage of requests, including those without completed material. The consumer need
not enumerate unused declarations or predict implementation branches. Independently declared joint
obligations still apply. This guarantee prescribes no collection or counter.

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

Machine Establishment uses the individual Definitions and endpoints to judge the complete relation.
Generation must preserve the correspondence between each admitted method and its exact member.
A host naming collision cannot merge declarations. Acquisition of Operation Realization must preserve
that correspondence through delegation and qualify the actual Binding at use (Section 5.4).

Execution Formation needs the request, its judgment dependencies and its establishment boundary.
Before lowering erases a required distinction, its consumer must use it or retain sufficient qualified
knowledge through an explicit product boundary (ADR-0075 Section 21). Backend shape cannot recover
lost Contract authority.

### 11.2. Analysis and Derived Movement Knowledge

Analyze progression at the logical positions defined by Composition. A pair of logical position and
State condition can distinguish the two visits to `Available` in Section 4.3. Refine the relation by
Application, Binding or other context whenever collapsing them would change the answer. These are
analysis coordinates. They add no authored State or Definition determinant.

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

Consider consecutive explicit calls to `submit()` and `close()`. Generation may resolve both methods
in advance. Omitting the second source read additionally requires proof that the successful first
establishment still supplies the second source at use. A pending first request gives no such proof.

Fusion may eliminate a physical `Submitted` object while preserving both actual judgments, the
intermediate establishment and each request's outcome. If the first request fails, the second
ordinary request remains blocked. Speculation cannot introduce a request on an untaken branch,
suppress an independent judgment or expose a partial joint change.

### 12.3. Change Impact and Incremental Reuse

Adding a direct `Draft → Closed` edge in a new Version can preserve reachability and the longest
path while removing the need to pass through `Submitted`. The direct relation, shortest distance
and mandatory passage then change independently of reachability. Requalify each answer against
its own determinants and coverage.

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

Transition defines the individual edge and the result of an explicit request. The following decisions
still affect the legal use of that result across the State-Machine Axis.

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

An approved movement has precise endpoints without containing business computation. Actual movement still
requires the applicable condition, independent judgments and complete establishment. A physical attempt, a
permission and an established movement are not interchangeable. Section 13 records the outstanding
cross-contract decisions and the scope of the coordinated revision.