# ADR-0054: Policy Contract, Explicit Operating Policies, Self-Contained Contract Worlds, and Interface Binding Boundary

## Status

Accepted

## Date

2026-08-11

## Related

- `../../../../the-most-important-thing/what-contract-is.md`
- `../../../../todo/verification/kontrakt-verifier-implementation-plan.md`
- ADR-0056: Governance Contract, Policy-World Control, Whole-Machine Coordination, and Selection Boundary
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

A caller submits an order through `order.submit(input)`. During normal operation the
machine may process the order immediately. Under load it may apply a tighter Admission
rule to the same action. During an outage it may need a different action altogether.

The last case depends on what `submit` promises. If the Interface permits a pending
outcome, a Policy can arrange for review and report that outcome. If the Interface
promises execution on success, recording a pending request cannot satisfy that promise.

---

## 2. Problem

If each caller reads the active mode and chooses a method, every caller has to
implement the same decision. The mode can also change between the read and the
call. The author needs one place to specify the response for all affected requests.

Duplicating the Interface gives one service several apparent authorities. Hiding
the response in runtime configuration leaves the compiler unable to verify it.
A Version identifies a revision of one authority. It cannot specify which revisions
of several Contracts belong together.

Earlier designs placed named Manifests in Governance. That tied a local decision
about the contents of one Interface to a control decision that may span several
Interfaces. The two decisions need separate owners.

---

## 3. Contract Decision

### 3.1. Policy Authority

**A Policy defines one named operating mode for one Interface.** It specifies which
Operation fulfills each external Interaction and which Contract bindings govern that
use. The complete arrangement is the Policy's **Contract World**.

Policy is an optional, independently versioned Contract Authority owned by the user.
Its authority covers the arrangement. Each Operation owns its declared action. Each
bound Contract retains its own law and judgment.

### 3.2. Policy Identity and Contract World

The author names a Policy within its Interface. `Payment.Normal` and `Inventory.Normal`
have distinct identities and no implied relation. Names convey neither ordering nor
compatibility. Even a Policy called `Default` has no priority or right to activation.

An Interface declares a finite, closed set of unique Policy identities. The compiler
must be able to distinguish every member. Runtime registration and configuration
cannot extend this set.

Policy replaces the former Governance-owned World Manifest. No separate declaration
stands between a Policy and its World. The Operation Manifest still groups the roles
for one use (Section 4.1).

### 3.3. Self-Contained Contract World

Each Policy must account for the **whole external Interface**. For every external
Interaction, it must identify exactly one Operation and the complete selection state
for that use. The applicable Interface-wide relations also belong to the completeness
check (Section 3.6).

The table shows which Operation handles each request in the two Worlds of
Section 4.1. The scope in each cell identifies where the action is declared.

| External request | `Order.Normal`        | `Order.Emergency`        |
|------------------|-----------------------|--------------------------|
| `submit`         | `Order.Normal.submit` | `Order.Emergency.submit` |
| `cancel`         | `Order.cancel`        | `Order.cancel`           |

Both Policies reference the same `cancel` declaration. Each must supply its own
bindings for that use. Sharing an explicitly selected Contract is legal wherever its
owner allows it. Inheritance, overrides and fallback between Policies are forbidden.

### 3.4. Interface without Policy

An Interface without named Policies has one static Contract World. Its Operation
Manifests supply the selections. Declaring one or more named Policies replaces that
form. No hidden base World supplies defaults.

The compiler fixes which form the Interface uses. Governance cannot switch between
the two forms or change the declared set at runtime.

### 3.5. Interface and Operation Boundary

**The external request stays stable across Policies.** The Interface owns the
callable surface. A Policy may change the action behind a request while preserving
the request's name, external signature and declared obligations. Adding or removing
a public method requires an Interface change.

| Form inside a Policy                                 | Meaning                                                                                |
|------------------------------------------------------|----------------------------------------------------------------------------------------|
| `cancel { … }`                                       | Use the Operation declared at Interface scope. Supply this Policy's selections for it. |
| `operation submit(command: Command): Recorded { … }` | Declare an Operation in this Policy's scope and supply its selections here.            |

A local declaration creates an independent action even if another Policy declares
the same signature. A reference preserves the original declaration and its Version.
The two forms can coexist for one request. For example, `Normal` may reference a
shared `submit` while `Emergency` declares its own `submit`. The local declaration
leaves the shared action unchanged.

For a local declaration, the semantic scope comprises the owning Interface and the
declaring Policy identity. For a shared declaration, the Interface alone supplies the
scope. Apply the signature rules of ADR-0088 Section 5.1 within that scope. Repeating
the same identity in one scope is still a duplicate. Changing a Policy Version alone
does not create a new Operation identity.

A different action may need different internal types. Suppose a `Review` Policy
declares `operation submit(command: ReviewCommand): ReviewRecorded`. Its Lowering
must form `ReviewCommand` from the admitted input. Its result path must convey
the review outcome through `SubmitOutput` under the promise in Section 1.
Changing the internal types leaves the call `order.submit(input)` intact.

### 3.6. Contract Binding

Policies may select different Definitions for any role where its owning law allows
the difference. Section 3.5 still applies to the resulting Interaction.

For example, `Payment` can share `authorize` and `capture` across three Policies. The
table shows the two resource selections in each `flow`.

| Policy      | Interaction | Budget                     | Capacity                     |
|-------------|-------------|----------------------------|------------------------------|
| `Normal`    | `authorize` | `NormalAuthorizeBudget`    | `NormalAuthorizeCapacity`    |
| `Normal`    | `capture`   | `NormalCaptureBudget`      | `NormalCaptureCapacity`      |
| `Emergency` | `authorize` | `EmergencyAuthorizeBudget` | `EmergencyAuthorizeCapacity` |
| `Emergency` | `capture`   | `EmergencyCaptureBudget`   | `EmergencyCaptureCapacity`   |
| `Offline`   | `authorize` | `OfflineAuthorizeBudget`   | `OfflineAuthorizeCapacity`   |
| `Offline`   | `capture`   | `OfflineCaptureBudget`     | `none`                       |

The `Offline` Policy could also select `OfflineCaptureInput` and `OfflineCaptureOutput`
where `Normal` selects `NormalCaptureInput` and `NormalCaptureOutput`. Those choices
leave the shared `capture` Operation signature intact.

**Flow resources.** Each entry declares exactly one Budget choice and one Capacity
choice. Either can explicitly select absence with `budget none` or `capacity none`.
Reject a missing or repeated choice, even if the repeated targets agree (ADR-0051
and ADR-0052, Section 5.5 of each). Other roles retain their own cardinality and
absence rules. An optional role may be omitted only where its law permits omission.

**Standing laws.** Follow the Interface's `facts : invariants` associations.
A local Operation remains subject to the standing laws of the Facts it forms (ADR-0068 Section 8 and ADR-0069 Section
4). For example, a Capacity target can
refer to an Invariant reached through a Fact. Composition must check that target
on the paths admitted in this World. A path available only in another Policy cannot
justify the use (ADR-0052 Section 5.9).

**Machine use.** Preserve the Interaction's explicit selection of the whole Machine
and the correspondence of each use to its members. Selecting a World grants no
movement permission (ADR-0091 Sections 6 and 7.4).

### 3.7. Policy Is Not an Operation-Level Judgment Slot

Policy introduces no runtime `Permit` or `Refuse` judgment. There is no separate
Policy occurrence that examines the situation or chooses a response inside an
Operation's pipeline.

A condition that changes the admissibility of an input belongs to Admission. A
condition that selects a different World belongs to Governance. A choice with no
effect on Contract meaning remains an implementation decision.

### 3.8. Policy Version

Each Policy declares exactly one Version. Any change to the arrangement in
Section 3.9 requires a new Policy Version. Resolution takes each target's Version
from its own declaration. Policy cannot infer, rank or rewrite these Versions (ADR-0053 Sections 3.3–3.4 and 5.1).

Suppose `Payment.Normal / N3` selects `NormalCaptureBudget / B1`. Publishing `B2`
leaves `N3` unchanged. Selecting `B2` changes the arrangement and requires a new
Policy Version, for example `N4`. Replacing a shared action with a local declaration
also changes the arrangement, even if their host signatures match.

A Policy revision does not by itself revise `Payment.Emergency / E7` or any referenced
Contract. An Operation retains its own revision history under ADR-0088 Section 5.6.

### 3.9. Contract World

The complete World must be recoverable from canonical Contract material. For a named
World, preserve the following distinctions.

| Observation | What it identifies                                                                                                                                              |
|-------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Ownership   | The exact Interface and its local Policy Authority.                                                                                                             |
| Revision    | The exact Version of that Policy.                                                                                                                               |
| Responses   | The correspondence from each external Interaction to its exact Operation Definition.                                                                            |
| Obligations | The selection at each applicable subject and role, including required qualifiers and explicit absences. Preserve the exact Version of each selected Definition. |

A list of targets loses meaning. Exchanging the Budgets of `authorize` and `capture`
changes the World even though the set of targets is unchanged. Conversely, identical
arrangements do not merge two Policy identities.

The Policy World is the declared meaning. The Canonical Contract World of ADR-0063
Section 10.1 makes established meanings available to the compiler. Storing two
Definitions together cannot make either a member of a Policy.

### 3.10. Separation from Governance

Governance determines which declared World applies to a governed scope. It can
coordinate several Interfaces by selecting a complete arrangement of their Worlds.
Governance owns both the conditions for a change and the arbitration of competing
changes (proposed ADR-0056 Sections 4.3–4.8).

A declaration alone never activates a Policy. Governance can select a declared
World only as a whole and cannot edit it. Combining the `submit` entry from `Normal`
with the `cancel` entry from `Emergency` for the same Interface would require the
author to declare that combination as a complete Policy.

---

## 4. Frontend and Resolution

### 4.1. IDL Placement

In the named form, write the selection for each request directly in its Policy
entry. The entry carries the Operation Manifest. It needs no extra `manifest` wrapper
or separate `interaction` declaration.

The following `.kontrakt` example shows both requests from Section 3.3. The Version
syntax is illustrative. For brevity, the example leaves out the separate Version
declarations required for each Operation by ADR-0088 Section 5.6.

```text
interface Order {

    facts : invariants {
        Command : ValidOrder
        Recorded
        CancelCommand
        CancelRecorded
    }

    operation cancel(command: CancelCommand): CancelRecorded

    policy Normal {
        version N3

        operation submit(command: Command): Recorded {
            flow:
                input       SubmitInput
                admission   NormalAdmission
                lowering    SubmitLowering
                budget      NormalBudget
                capacity    NormalCapacity
                publication SubmitPublication
                output      SubmitOutput
        }

        cancel {
            flow:
                input       CancelInput
                admission   CancelAdmission
                lowering    CancelLowering
                budget      CancelBudget
                capacity    CancelCapacity
                publication CancelPublication
                output      CancelOutput
        }
    }

    policy Emergency {
        version E7

        operation submit(command: Command): Recorded {
            flow:
                input       SubmitInput
                admission   EmergencyAdmission
                lowering    SubmitLowering
                budget      EmergencyBudget
                capacity    EmergencyCapacity
                publication SubmitPublication
                output      SubmitOutput
        }

        cancel {
            flow:
                input       CancelInput
                admission   CancelAdmission
                lowering    CancelLowering
                budget      EmergencyCancelBudget
                capacity    CancelCapacity
                publication CancelPublication
                output      CancelOutput
        }
    }
}
```

Both `submit` entries select `SubmitLowering`. Each Binding must qualify its target
against the `command` parameter of the correct Operation (ADR-0088 Section 6.3).

**File placement.** A frontend that separates a Policy into its own file must preserve
the same closed membership and owning Interface. An explicit listing in `Order` and a
corresponding `policy Emergency for Order` declaration can express this relation.
Discovering a file cannot register a Policy. Section 7 leaves the file grammar open.

### 4.2. Canonical Policy Material

Resolved HIR must preserve the arrangement in Section 3.9, including the declaration
scope and exact Operation Candidate Reference for each response. Each selected role
retains its own Binding Candidate, even when two selections refer to the same target (ADR-0071 Sections 4.13 and 8.9).

The excerpt follows the Budget selection for `cancel` in `Order.Emergency`.
The labels stand for exact references at each stage.

```text
Resolved Policy Definition Candidate
    Policy                         Order.Emergency / E7
    Interaction                    Order.cancel
    Operation Candidate            Order.cancel(command: CancelCommand): CancelRecorded / C1
    Budget Binding Candidate       Order.Emergency / cancel / budget
    Budget target Candidate        EmergencyCancelBudget / B2

Established Policy Definition
    Policy                         Order.Emergency / E7
    Interaction                    Order.cancel
    Operation Definition           Order.cancel(command: CancelCommand): CancelRecorded / C1
    Budget selection               Order.Emergency / cancel / budget
    Budget Definition              EmergencyCancelBudget / B2
```

Here `C1` and `B2` identify the declared revisions. The HIR seal confirms the
references are resolved. Only the owning judgments can establish the referenced
Definitions. A consumer comparing the Budget alone can use this narrow observation.
Agreement on that Budget cannot establish equality of the complete Worlds.

Before judgment, retain every resolved occurrence, including conflicting selections
of the same target. An unresolved symbol prevents a complete observation of the
affected unit. A resolved duplicate supplies evidence of a conflict. Neither case
represents Explicit Absence.

### 4.3. Binding Resolution

**Shared Operations.** Resolve `cancel { … }` only against declarations at Interface
scope. The short form requires exactly one declaration of that name. Reject it if
there are zero or multiple matches. A local declaration in another Policy cannot
satisfy the reference.

For overloads, require the full Operation designation from ADR-0088 Section 5.1
in a reference context distinct from a new declaration. It must include the ordered
named parameters with their types and the declared result or `none`. Adding an
overload must never redirect an existing use. Section 7 covers the syntax and the
limited exception for unambiguous Policy entries.

**External correspondence.** Each entry contributes its Operation name and the
external surface determined by its boundary selections. Check the complete set of
requests across all Worlds. The IDL must identify the same external Interaction
unambiguously in each World. A name alone cannot prove that match.

Reject an extra, missing or duplicate response. In particular, a reference and a
local declaration for the same request conflict. Never repair a mismatch by keeping
only the methods common to all Worlds or by treating the first Policy as the
definition of the public API.

**Contract targets.** Resolve each selected source symbol at compile time to one exact
authority and its Version. Reject an unavailable target under the normal resolution
rules. A nearby name, a newer Version or an implementation found at runtime cannot
supply it.

### 4.4. Generated Operation API

Generate one realization interface per distinct Operation declaration. Its simple
name follows the declaration scope, independent of the number of uses.

| Declaration scope | Naming rule                                            | Example                                      |
|-------------------|--------------------------------------------------------|----------------------------------------------|
| Interface         | Capitalized Operation name                             | `Order.cancel` becomes `Cancel`              |
| Policy            | Policy name followed by the capitalized Operation name | `Order.Normal.submit` becomes `NormalSubmit` |

The generator appends no `Operation` suffix. Separate generated packages distinguish
owning Interfaces. The implementation method retains its declared name and internal
signature. Section 4.1 produces the following Kotlin interfaces.

**External interface implemented by Kontrakt**

```kotlin
interface Order {
    fun submit(input: SubmitInput): SubmitOutput
    fun cancel(input: CancelInput): CancelOutput
}
```

**Operation interfaces implemented by the user**

```kotlin
interface NormalSubmit {
    fun submit(command: Command): Recorded
}

interface EmergencySubmit {
    fun submit(command: Command): Recorded
}

interface Cancel {
    fun cancel(command: CancelCommand): CancelRecorded
}
```

On `order.submit(input)`, Kontrakt uses the governing World's Operation binding to
deliver the formed `Command` to the correct implementation. The caller supplies no
Policy argument. Equal method signatures do not qualify a `NormalSubmit` implementation
for `EmergencySubmit`. Both `cancel` entries use the same `Cancel` interface.

If distinct declarations require the same type name in one generated package, the
compiler must report the collision and withhold that product. For example, a shared
`normalSubmit` and a local `Normal.submit` both yield `NormalSubmit`. Generation
cannot silently merge the declarations or choose one by source order. Their
established identities survive a generation failure (ADR-0088 Section 10).

---

## 5. Verification

### 5.1. Establishing a complete World

Verify every declared Policy, including those that no current deployment selects.

| Responsibility | What the compiler must verify                                                                                                                                             |
|----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Policy         | Every required Interaction has a unique response under the exact Policy revision.                                                                                         |
| Binding        | Each role selects a lawful target for that use or records an allowed absence.                                                                                             |
| Composition    | The selected Operation can receive its required material and satisfy the external obligations through the declared relations, including the indirect uses in Section 3.6. |
| Generation     | The public methods and implementation types preserve the established correspondence in Section 4.4.                                                                       |

Policy relies on the existing judgments for each binding and its use. It adds no
second compatibility judgment.

Publish a Policy Definition only when its complete arrangement is established.
If one entry lacks a prerequisite, retain conflicts that can already be judged
independently. A judgment that could not enter produces no refusal. Independently
established Definitions retain their status (ADR-0063 Sections 4.7 and 10).

### 5.2. Conformance cases

| Case                                                                        | Required result                                                                                             |
|-----------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------|
| Remove the `cancel` entry from `Emergency` but keep its shared declaration. | Reject the incomplete Policy.                                                                               |
| Add a second `cancel` entry using the same bindings.                        | Reject the duplicate. Retain both occurrences for judgment.                                                 |
| Overload `cancel` at Interface scope.                                       | Reject the ambiguous short reference. The selected Lowering cannot choose the overload.                     |
| Fill a missing selection from the first Policy or a runtime registry.       | Reject the undeclared dependency, even if the chosen target would otherwise be legal.                       |
| Replace `EmergencyCancelBudget` with a missing symbol.                      | Resolution cannot supply a Budget. The compiler cannot borrow `CancelBudget`.                               |
| Write `capacity none` in `Offline.capture`.                                 | Record Explicit Absence. Deleting the line instead leaves the selection incomplete.                         |
| Keep the two local `submit` signatures identical.                           | Preserve two Operation identities and one external method.                                                  |
| Select a new internal result that the declared Publication cannot consume.  | The affected Composition cannot establish that result path.                                                 |
| Return an execution confirmation for an order only queued for review.       | The response violates the external promise even if the return type matches.                                 |
| Change the public return type only in `Emergency`.                          | Reject the inconsistent Interface surface.                                                                  |
| Exchange two distinct Budget targets under an unchanged Policy Version.     | Detect the changed correspondence even though the target set is unchanged. Apply the Version conflict rule. |
| Reorder source files or change the order in which workers finish.           | The same resolved meaning yields the same World and target correspondence.                                  |

---

## 6. Contract and Implementation Boundary

### 6.1. Realizing the selected World

The backend may specialize a path for each Policy or share canonical material
across Worlds. It may precompute indices and replace names with compact references
after the targets are fixed. Storage and distribution remain implementation choices.

The same Policy Authority, Version and resolved arrangement must always produce the
same canonical World. Changing the backend or its traversal order must preserve
every correspondence in Section 3.9.

For example, the two `cancel` paths can share the same implementation. Caching
the entire path under `Cancel` alone would lose the choice between `CancelBudget`
and `EmergencyCancelBudget`. A reusable result must cover the exact observations
on which it depends and remain valid for the current use.

A service registry can locate an implementation already qualified for the selected
Operation. Its runtime contents confer no Contract authority. The procedure inside
the Operation body remains the implementation author's responsibility.

### 6.2. Changes during use

Each governed use requires one coherent correspondence. If the governing World
changes between two reads, the backend must never pair `Order.Normal.submit` with
`EmergencyAdmission`. An earlier result retains its original attribution.

In particular, a change cannot revise an active Budget allowance or replace the Use
already fixed for a Capacity Application (ADR-0051 and ADR-0052, Section 5.9 of each).
Other uses follow their own lifetime rules. Governance determines when another
World takes effect.

Shared storage must preserve the observed meaning for existing readers. A failed
replacement must expose no partial World. Test that a late result from an earlier
revision cannot replace a current binding. Check incremental reuse against a fresh
resolution of the same declarations.

---

## 7. Deferred Decisions

| Owner                        | Remaining work                                                                                                              |
|------------------------------|-----------------------------------------------------------------------------------------------------------------------------|
| IDL frontend                 | Finalize `.kontrakt` grammar and file placement, including overloaded references and the representation of the static form. |
| Frontend and Governance      | Decide whether a build may fix one named Policy without dynamic Governance. Any such selection must be explicit.            |
| Governance                   | Define the control API and how a declared World takes effect at runtime.                                                    |
| Whole Machine and Governance | Resolve cross-Interface composition and coordination. Specify how concurrent and distributed changes take effect.           |
| Diagnostics                  | Specify reporting for unavailable material and invalid Policy World establishment.                                          |

**Cross-ADR alignment.** ADR-0046 Section 6 and ADR-0088 Section 5.1 currently give
the Interface as the Operation scope. They need to reflect Section 3.5. ADR-0088
also requires full independent designations even for unique names. Section 4.3
introduces a narrow exception for a Policy entry referencing a shared declaration.
All other independent references still require a full designation. Align the IDL
examples in ADR-0046 and ADR-0047 with the placement and generated names in Section 4.

Earlier passages in `What Is Contract` and the pipeline ADRs still describe an
Operation-level Policy judgment. They require reconciliation with Section 3.7.
Governance remains a separate proposal. Its control API must preserve the ownership
boundary in Section 3.10.

---

## 8. Consequences

### Positive

A new mode can change how the machine fulfills an existing request without forcing
callers to branch. An author can reuse an action when only its obligations vary and
provide a separate implementation when the action itself changes. Reviewing one
Policy reveals the response for the whole Interface.

### Negative

A complete World can repeat bindings across many entries. Sharing backend storage
does not remove that authoring cost. Moving a shared action into a Policy changes
its declaration scope and generated type. Existing implementation bindings then
need review even if the method signature is unchanged.

A routing preference with contractual effect needs an owner for that obligation.
If no existing Contract owns it, a new authority requires an explicit decision.
A Policy name alone cannot make an implementation heuristic contractual.

### Neutral

Changing an activation mechanism alone leaves the declared Worlds intact. Work on
deterministic concurrent switching can proceed independently of the verification
of individual Contracts.