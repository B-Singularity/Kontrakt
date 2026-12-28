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

**A Policy defines one named operating mode for one Interface.** Its **Contract World** is the complete arrangement of
actions and bindings
for that mode.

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

**Each Policy must cover the entire Interface with exactly one response
per external request name.** A response identifies the Operation that
fulfills the Interaction and the complete Contract arrangement for that use.

The table shows which Operation handles each request in the two Worlds of
Section 4.1. The scope in each cell identifies where the action is declared.

| External request | `Order.Normal`        | `Order.Emergency`        |
|------------------|-----------------------|--------------------------|
| `submit`         | `Order.Normal.submit` | `Order.Emergency.submit` |
| `cancel`         | `Order.cancel`        | `Order.cancel`           |

Sharing an Operation does not require the same flow. Each role's owner
determines which targets the two uses may share.

A Policy can be checked against its Interface without consulting another
Policy. Policies cannot inherit or override responses. A missing entry stays
missing even when the Interface provides a complete flow for that name.

### 3.4. Interface without Policy

An Interface without named Policies has one static Contract World. Its Operation
Manifests provide the responses directly. The same coverage requirement applies.
This form creates no Policy Authority or Version. Once the author declares named
Policies, no static World remains to supply defaults.

The compiler fixes whether the Interface is static or has named Policies.
Governance cannot switch between these forms or change the declared set
at runtime.

### 3.5. Interface and Operation Boundary

The Interface owns the callable surface. Across Policies, a request keeps its external
name and signature. Each response must also honor the promised outcomes and effects (Section 1). Adding or removing a
public method requires an Interface change.

**Choose one form per request in each Policy.** The three forms below
show how an author can handle the same external request.

| Policy entry                                                          | Operation                            | Complete flow                                |
|-----------------------------------------------------------------------|--------------------------------------|----------------------------------------------|
| `use cancel`                                                          | Shared `Order.cancel`                | Use the flow declared with `Order.cancel`.   |
| `cancel { … }`                                                        | Shared `Order.cancel`                | Supply the entire flow in this Policy.       |
| `operation cancel(commands: BulkCancelCommand): CancelRecorded { … }` | Independent Operation in this Policy | Supply the entire flow for the local action. |

A second entry for the same name conflicts even if the entries select
identical targets or declare different signatures. This also rules out
repeated references and a reference paired with a local declaration.
Neither overloading nor a more precise designation permits a second response.

A local `cancel` leaves the shared declaration intact and must still
fulfill the same external request.

A shared Operation belongs to the Interface. A local Operation belongs to that Interface
and the declaring Policy identity. Apply ADR-0088 Section 5.1 within the declaration scope.
Repeating an Operation identity in that scope is a duplicate. Changing only the Policy Version
preserves Operation identity.

A different action may also need a different result. Suppose a `Review` Policy declares
`operation submit(command: ReviewCommand): ReviewRecorded`. Its Lowering must form
`ReviewCommand` from the admitted input. Its result path must convey the review outcome
through `SubmitOutput` under the promise in Section 1. The caller still uses
`order.submit(input)`.

### 3.6. Contract Binding

Policy determines which selections belong to each response. It takes the resolved
relations from IDL. Binding determines whether a selection is legal at its use.
Composition checks whether the choices work together for that response.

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

For `capture`, `Offline` could select `OfflineCaptureInput` and
`OfflineCaptureOutput` where `Normal` selects `NormalCaptureInput` and
`NormalCaptureOutput`. These choices leave the internal Operation signature
intact. They are legal only if both paths preserve the same external
`capture` signature and fulfill the promises in Section 3.5.

**Direct selections.** Apply each role's cardinality rule to the individual `flow`
(Section 4.2.2). Omission is legal only where the role permits it, as Canonicalization
does under ADR-0066 Section 4.2.
Budget and Capacity each require exactly one choice. Write `budget none` or
`capacity none` to select absence. A missing choice or a repeated choice violates
that requirement even when the targets agree (ADR-0051 and ADR-0052, Section 5.5 of each).

**Standing laws.** Use the Interface's `facts : invariants` associations directly.
The standing laws of a Fact apply wherever a flow forms it. For example,
`Command` remains subject to `ValidOrder` without a separate Invariant slot in the
Policy (ADR-0068 Section 8 and ADR-0069 Section 4).
If Capacity targets that Invariant through the Fact, Composition must verify the
path in this World. A path available only in another Policy cannot justify the use (ADR-0052 Section 5.9).

**Machine use.** Where an Interaction selects a Machine, preserve the selection of
the whole Machine and the resolved correspondence of each State or Transition use
to its member. The Policy neither redeclares the members nor grants permission to
move (ADR-0091 Sections 6 and 7.4).

### 3.7. Policy Is Not an Operation-Level Judgment Slot

Policy introduces no runtime `Permit` or `Refuse` judgment. There is no separate
Policy occurrence that examines the situation or chooses a response inside an
Operation's pipeline.

A condition that changes the admissibility of an input belongs to Admission. A
condition that selects a different World belongs to Governance. A choice with no
effect on Contract meaning remains an implementation decision.

A routing preference that changes a contractual obligation needs an explicit
owner. If no existing Contract owns it, introducing that authority requires
a separate decision. A Policy name alone gives a heuristic no such force.

### 3.8. Policy Version

Each Policy declares exactly one opaque Version. Within a Policy Authority, that
Version identifies one immutable Definition. No further local coordinate is needed.
A change to either determinant in Section 3.9 requires a new Policy Version.
A new Version may retain the same meaning.

Suppose `Payment.Normal / N3` selects `NormalCaptureBudget / B1`. Publishing `B2`
leaves `N3` unchanged. Selecting `B2` requires a new Policy Version, for example `N4`.
Replacing a shared action with a local declaration also requires a new
Policy Version, even if the host signatures match.

Suppose only the Budget selection in the shared flow of Section 4.1
changes. `Normal` needs a new Version because `use cancel` selects that
flow. The change leaves `Emergency` intact. Both Policies still depend on
the shared Operation at its declared Version.

Resolution takes each target's Version from its own declaration. Policy cannot infer
or rewrite a target Version. Versions carry no rank (ADR-0053 Sections 3.3–3.4
and 5.1). A revision of `Payment.Normal` does not revise `Payment.Emergency / E7`
or any referenced Contract. Each Operation retains its own history under ADR-0088
Section 5.6.

Clearing the compiler cache leaves the Version history intact. A clean build
must still detect a different arrangement submitted under the same Policy
Version. A failed build cannot reserve that Version or change the published
history (ADR-0053 Sections 4.1–4.3).

### 3.9. Policy Definition Meaning and Contract World

Two relations determine the meaning of a named World. Both must be recoverable from
canonical Contract material.

**Declared Response Correspondence** associates each external Interaction with its
exact Operation Definition, including the declaration scope and Operation Version.
Even identical signatures in two local scopes therefore give distinct responses.

**Applicable Contract Arrangement** records what governs each response. For every
applicable role, preserve the selection at its exact subject with the qualifiers
that determine its use. Record the exact versioned Definition or the lawful absence
at that position. Include a shared or indirect relation only where it determines
the meaning of that use. Replacing a selected Capacity with `capacity none` changes
this relation.

Exchanging the Budgets of `authorize` and `capture` changes the arrangement
while leaving the set of targets intact. Conversely, distinct Policies can
have equal meaning when both relations agree.

The spelling `use cancel` contributes no additional meaning. Writing out
the flow in `cancel { … }` requires no new Policy Version when both
relations remain identical (Section 3.8).

| Question                                     | Deciding evidence                                                                                |
|----------------------------------------------|--------------------------------------------------------------------------------------------------|
| Which Policy is this?                        | The owning Interface and the Policy name within it identify the nominal Authority.               |
| Which revision is this?                      | That Authority and its own Version give the Versioned Definition Identity.                       |
| Which established result does this use cite? | The exact Established Definition Reference for that result.                                      |
| May the result be used now?                  | Its qualification for the current use. A historical reference alone cannot answer this question. |

A prerequisite can require a new check without changing either determinant. For
example, a change to a shared Invariant requires a Policy revision only where it
changes the applicable arrangement. Merely appearing in the same Interface does
not make the Invariant a determinant of every Policy. Changes to activation or
implementation alone leave the declared meaning intact.

The Canonical Contract World of ADR-0063 Section 10.1 makes established meanings
available to the compiler. Storing two Definitions together cannot make either a
member of a Policy.

### 3.10. Separation from Governance

Governance owns the open questions of which World applies to a governed
scope and when that choice takes effect. Coordination across Interfaces and
arbitration between changes remain with proposed ADR-0056. Individual Policies
can be verified independently of the switching mechanism.

A declaration alone never activates a Policy. Governance can select a declared
World only as a whole and cannot edit it. Combining the `submit` entry from `Normal`
with the `cancel` entry from `Emergency` for the same Interface would require the
author to declare that combination as a complete Policy.

---

## 4. Frontend and Resolution

### 4.1. IDL Placement

Declare a reusable flow with its Operation at Interface scope. In a named
Policy, select that flow with `use` or supply a complete flow in the
entry. The `flow` block is the Operation Manifest. No extra `manifest`
wrapper or separate `interaction` declaration is needed.

In the following `.kontrakt` example, `Normal` selects the shared flow
with `use cancel`. `Emergency` keeps the same action but needs a different
Budget. Each Policy declares its own `submit`.

The Version syntax is illustrative. For brevity, the example omits the
separate Version declarations required for each Operation by ADR-0088
Section 5.6.

```text
interface Order {

    facts : invariants {
        Command : ValidOrder
        Recorded
        CancelCommand
        CancelRecorded
    }

    operation cancel(command: CancelCommand): CancelRecorded {
        flow:
            input       CancelInput
            admission   CancelAdmission
            lowering    CancelLowering
            budget      CancelBudget
            capacity    CancelCapacity
            publication CancelPublication
            output      CancelOutput
    }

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

        use cancel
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

**Independent action.** In a separate example, a `Bulk` Policy accepts
the same external `CancelInput`. Its Lowering must be able to form
`BulkCancelCommand` from the admitted input. The Interface must declare
that Fact. The excerpt shows only the entry for `cancel` inside `Bulk`.

```text
operation cancel(commands: BulkCancelCommand): CancelRecorded {
    flow:
        input       CancelInput
        admission   CancelAdmission
        lowering    BulkCancelLowering
        budget      BulkCancelBudget
        capacity    BulkCancelCapacity
        publication CancelPublication
        output      CancelOutput
}
```

**File placement.** A frontend that separates a Policy into its own file must preserve
the same closed membership and owning Interface. An explicit listing in `Order` and a
corresponding `policy Emergency for Order` declaration can express this relation.
Discovering a file cannot register a Policy. Section 7 leaves the file grammar open.

### 4.2. Resolved Policy HIR

#### 4.2.1. Resolved Policy Definition Candidate

A `PolicyDefinitionCandidateRef` identifies one exact current Candidate. The
Candidate exposes the two determinants in Section 3.9 through the resolved
references supplied by their owners (ADR-0071 Sections 4.13–4.16 and 8.9).

```text
Resolved Policy Definition Candidate
    Policy Authority
    Resolved Version Candidate Coordinate
    Policy Definition Meaning
        Declared Response Correspondence
            External Interaction and declaration scope for each response
            OperationDefinitionCandidateRef for each unambiguous action
        Applicable Contract Arrangement
            IDL Binding Candidate references for each selected role at its use
            Lawful absences at their exact subjects and roles
            Applicable shared relations through their resolved references
```

IDL supplies the selections at each use, including those reached through
`use`. Policy consumes the resolved references. It never reopens the
shared declaration to reconstruct missing bindings.

A local Operation takes its scope from the declared Policy Authority. That scope must
agree with the enclosing Candidate. Resolution can therefore identify the action before
the complete World exists. The resolved Version coordinate supplies no authoritative
Version Binding.

#### 4.2.2. Two complete Candidates

The labels below denote exact current references for Section 4.1. A target name
abbreviates its resolved Definition Candidate at its declared Version. The labels
carry no ordering or storage requirement.

```text
External Interactions
    R1    Order.submit(input: SubmitInput): SubmitOutput
    R2    Order.cancel(input: CancelInput): CancelOutput

Operation Definition Candidates
    O1    Order.Normal.submit(command: Command): Recorded / S1
    O2    Order.Emergency.submit(command: Command): Recorded / S2
    O3    Order.cancel(command: CancelCommand): CancelRecorded / C1

Order relations
    F1    Command           I1    ValidOrder associated with F1
    F2    Recorded
    F3    CancelCommand
    F4    CancelRecorded

P1    Order.Normal / N3
    R1    O1    B01–B07    F1 with I1, F2
    R2    O3    B08–B14    F3, F4

P2    Order.Emergency / E7
    R1    O2    B15–B21    F1 with I1, F2
    R2    O3    B22–B28    F3, F4
```

Each response row pairs an action with its flow selections and the applicable Interface
relations. `F1` and `I1` denote separate IDL selections. The association between
them stays with `Order`. Neither Policy selects a Machine in this example.

**Bindings for `submit`**

| Role             | `P1` · `R1` · `O1`          | `P2` · `R1` · `O2`           |
|------------------|-----------------------------|------------------------------|
| Input            | `B01` → `SubmitInput`       | `B15` → `SubmitInput`        |
| Canonicalization | Explicit Absence            | Explicit Absence             |
| Admission        | `B02` → `NormalAdmission`   | `B16` → `EmergencyAdmission` |
| Lowering         | `B03` → `SubmitLowering`    | `B17` → `SubmitLowering`     |
| Budget           | `B04` → `NormalBudget`      | `B18` → `EmergencyBudget`    |
| Capacity         | `B05` → `NormalCapacity`    | `B19` → `EmergencyCapacity`  |
| Publication      | `B06` → `SubmitPublication` | `B20` → `SubmitPublication`  |
| Output           | `B07` → `SubmitOutput`      | `B21` → `SubmitOutput`       |

**Bindings for `cancel`**

`P1` obtains `B08–B14` through `use cancel`. The complete flow written
in `Emergency` supplies `B22–B28` for `P2`. Both select `O3`.

| Role             | `P1` · `R2` · `O3`          | `P2` · `R2` · `O3`                   |
|------------------|-----------------------------|--------------------------------------|
| Input            | `B08` → `CancelInput`       | `B22` → `CancelInput`                |
| Canonicalization | Explicit Absence            | Explicit Absence                     |
| Admission        | `B09` → `CancelAdmission`   | `B23` → `CancelAdmission`            |
| Lowering         | `B10` → `CancelLowering`    | `B24` → `CancelLowering`             |
| Budget           | `B11` → `CancelBudget`      | `B25` → `EmergencyCancelBudget / B2` |
| Capacity         | `B12` → `CancelCapacity`    | `B26` → `CancelCapacity`             |
| Publication      | `B13` → `CancelPublication` | `B27` → `CancelPublication`          |
| Output           | `B14` → `CancelOutput`      | `B28` → `CancelOutput`               |

Each label from `B01` through `B28` identifies one IDL Binding Candidate with the
qualifiers required for that use. Both `B03` and `B17` select `SubmitLowering`.
Each must qualify its target against the `command` parameter of the correct Operation (ADR-0088 Section 6.3). Even `B08`
and `B22` remain distinct occurrences despite
sharing both `O3` and `CancelInput`.

The Canonicalization rows record permitted omission in a fully observed flow.
They introduce no Binding Candidate.

#### 4.2.3. Resolved Policy HIR Candidate Protocol

**Policy Definition Candidate Projection**

Establishment reads the exact Candidate Reference and the complete Candidate in
Section 4.2.1. The same observation supports whole-Definition comparisons and
diagnostics. It preserves all resolved conflicts.

```text
PolicyDefinitionCandidateRef           P2
Policy Authority                       Order.Emergency
Resolved Version Candidate Coordinate  Order.Emergency / E7
Declared Response Correspondence       Both P2 rows in Section 4.2.2
Applicable Contract Arrangement        All selections and absences for those rows
                                       with their exact Interface relations
```

**Policy Candidate Response Correspondence Projection**

To check coverage, Policy reads the entire declared response relation for one
Candidate. It includes the scope and exact Operation of each resolved response.
Preserve extra entries and multiplicity even when the targets agree. Compare this
observation with the required Interface domain supplied separately by IDL (Section 4.3).

```text
P2    Order.Emergency / E7
    R1    O2
    R2    O3
```

Changing only the Budget target leaves this correspondence intact. An answer
about coverage cannot establish the legality of the new Budget.

**Policy Candidate Response Arrangement Projection**

For a uniquely identified response, expose its correspondence and the complete
arrangement at that use. Contract Relation Infrastructure (CRI) can use this
observation to prepare the relations required by Binding and Composition.

```text
P2    R2    O3
    Flow selections       B22–B28 with their role qualifiers
    Canonicalization      Explicit Absence
    Interface relations   F3, F4
```

A consumer tracing just the Budget follows `B25` through the IDL Binding Candidate
Projection. That selection identifies `EmergencyCancelBudget / B2`. The Budget
Protocol supplies the target meaning. Equality of that selection alone cannot establish
equality of the two Worlds.

These read-only observations give Governance no World to activate and the backend
no authority to execute it. Consumers may follow the producer's existing references
directly. No additional Policy record or per-role API is required (ADR-0071 Section 8.9 and ADR-0077 Section 6).

#### 4.2.4. Equality and reuse

| Comparison          | Required agreement                                                                                                                    |
|---------------------|---------------------------------------------------------------------------------------------------------------------------------------|
| Candidate Reference | Both references designate the same exact current Policy Candidate.                                                                    |
| Candidate meaning   | Both determinants agree at every use, including multiplicity and resolved conflicts. Compare Policy Authority and Version separately. |
| Complete Projection | The same subject has the same Authority and Version. Its meaning and exact direct references agree.                                   |
| Narrow Projection   | Both observations concern the same qualified scope and agree on every relation they expose.                                           |

Source order and diagnostic locations do not determine Candidate meaning.
Keep the origin of each selection available for diagnostics even when
`use cancel` and a written flow yield equal meaning.

A reference value alone cannot prove equality across compiler generations.
Combine narrow observations only when they cover the question in full and
belong to one coherent view (ADR-0071 Sections 9 and 13). Section 5.5
governs reuse.

#### 4.2.5. Seal and incomplete observations

Preserve every fully resolved occurrence until judgment, including conflicting
selections of the same target. HIR can seal that evidence when the observation is
complete and meets its own requirements. The cases below vary one condition at a time.

| Observation                                                                      | What Policy can consume                                                                                                                             |
|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------|
| `use cancel` resolves the Operation but its declaration has no flow              | IDL cannot resolve the requested flow. The affected Policy Candidate cannot seal.                                                                   |
| The shared flow resolves all its references but omits the required Budget choice | Preserve the omission for the cardinality check in Section 3.6. It does not select `budget none`.                                                   |
| Both `use cancel` and `cancel { … }` resolve in one Policy                       | The sealed correspondence retains both occurrences and their attribution. No unique arrangement exists for that name. Policy rejects the duplicate. |
| The complete declaration contains no `cancel` entry                              | A closed domain proves zero responses for `R2`. The required Interface domain determines whether that is a violation.                               |
| `capacity none` in `Offline.capture`                                             | Explicit Absence for that use. There is no Capacity Binding Candidate.                                                                              |
| Delete that line                                                                 | A complete read exposes a missing required choice. The omission cannot count as `none`.                                                             |
| Two fully resolved choices of the same Capacity                                  | Preserve both occurrences for judgment. Neither acquires priority.                                                                                  |
| Replace `EmergencyCancelBudget` with `UnknownBudget`                             | No Binding Candidate resolves for that use. The Policy Candidate cannot seal. Substituting `CancelBudget` is forbidden.                             |
| Only part of the declaration is available                                        | Unread entries remain unknown. A partial view cannot prove absence or completeness.                                                                 |

A declaration collision can prevent a unique reference even when both declarations
are fully understood. Retain their meaning and attribution without inventing a target.

A narrow read must never expose a partial Candidate or a recovery placeholder.
A consumer that cannot interpret a required qualifier must not treat it as absent (ADR-0071 Section 8.9.2).
Independently sealed subjects remain available.

If resolution fails before the seal check starts, report the original failure.
An entered seal check that fails produces a compiler result owned by HIR (ADR-0071 Section 4.8). Neither case creates a
Policy refusal.

#### 4.2.6. From Candidate to established selection

Only the owning judgments can establish the referenced Definitions. The following
excerpt traces `B25` after those judgments succeed. `C1` and `B2` identify the
declared revisions of the action and its Budget respectively.

```text
Established Policy Definition
    Policy                         Order.Emergency / E7
    Interaction                    Order.cancel
    Operation Definition           Order.cancel(command: CancelCommand): CancelRecorded / C1
    Budget selection               Order.Emergency / cancel / budget
    Budget Definition              EmergencyCancelBudget / B2
```

### 4.3. Binding Resolution and Interface Coverage

**Shared references.** IDL resolves both `use cancel` and `cancel { … }`
in the owning Interface. Exactly one shared Operation named `cancel` must
exist there. A Policy-local declaration cannot satisfy either reference.
A second shared declaration makes both references ambiguous, even if
only one has a flow. Neither Lowering nor declaration order can break
the tie. Section 7 records the exception to ADR-0088.

**Flow source.** For `use cancel`, IDL follows the flow declared with
the shared Operation. The entry accepts no local changes. For
`cancel { … }`, IDL takes the flow solely from the Policy entry.
A bare shared signature suffices for this form. Section 3.6 governs
any omitted role.

In a grouped entry such as `use cancel, query, refund`, resolve each name
separately and preserve every occurrence for the check in Section 3.5.

**Contract targets.** At compile time, IDL resolves each selected symbol to one
exact authority at its declared Version. An unavailable target fails resolution.
Neither a similar name nor a newer Version can substitute for it. Runtime discovery
cannot complete the selection.

**Coverage.** IDL supplies the closed set of currently required Interactions separately
from the declared responses in each World. Policy compares the two for the same Interface.
Successful lookups in one World cannot define the required set. Neither the first
Policy nor the intersection of all Worlds defines the API.

Compare the complete name sets and count the responses for each name.
An unexpected name or any count other than one for a required name
invalidates the World.

For each unique match, IDL supplies the external signature determined by the
boundary selections. Policy relies on the owning judgments to verify that the
response fulfills the same Interaction, including the obligations in Section 3.5.

If every Policy drops `cancel`, a current requirement for `R2` still exposes the
omission. If the current Interface also drops `R2`, only comparison with an earlier
Interface can establish that a public method was removed.

An explicit Admission refusal requires a declared response whose Contract permits
that refusal. A pending outcome requires the promise in Section 1. Neither case
excuses a missing entry.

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
for `EmergencySubmit`.

The caller uses `order.cancel(input)` in every case. Both references to
`Order.cancel` in the main example use one generated `Cancel` interface.
The separate `Bulk` example would add `BulkCancel` with the method
`cancel(commands: BulkCancelCommand): CancelRecorded`. Review implementation
bindings whenever the declaration scope changes, even if the signature
stays the same.

The generated API must support the calls and implementations promised for
each target language. A JVM method can exist even when Java source cannot
declare it under the required name. Check the promised source surface as
well as the emitted signatures. Identical descriptors in separate interfaces
are legal in the example above.

If distinct declarations require the same type name in one generated package, the
compiler must report the collision and withhold that product. For example, a shared
`normalSubmit` and a local `Normal.submit` both yield `NormalSubmit`. Generation
cannot silently merge the declarations or choose one by source order. Their
established identities survive a generation failure (ADR-0088 Section 10).
The same boundary applies when the backend cannot preserve a required
distinction after type erasure.

---

## 5. Establishment and Verification

### 5.1. Establishing a complete World

Verify every declared Policy, including those that no current deployment selects.

| Responsibility | What the compiler must verify                                                                                                                          |
|----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------|
| Policy         | Compare this revision's responses with the independent Interface domain (Sections 3.3 and 4.3).                                                        |
| Binding        | Each selection is lawful at its use. An absence must be allowed for that role.                                                                         |
| Composition    | The selected Operation can receive its required material. The declared paths fulfill the external obligations, including indirect uses in Section 3.6. |
| Generation     | Public methods and implementation types preserve the established correspondence in Section 4.4.                                                        |

Policy relies on the existing judgments for each binding and its use. It adds no
second compatibility judgment.

Publish a Policy Definition only when its complete arrangement is established.
If one entry lacks a prerequisite, retain conflicts that can already be judged
independently. A judgment that could not enter produces no refusal. Independently
established Definitions retain their status (ADR-0063 Sections 4.7 and 10).

### 5.2. Policy Definition Judgment

**Establish one complete Policy at a time.** The judgment takes the sealed
Candidate in Section 4.2.3 and the required Interface domain in Section 4.3.
It checks coverage against that domain and establishes the two relations in
Section 3.9 from the results supplied by their owners.

#### 5.2.1. Required Basis

The Candidate tells Policy which references to follow. Each positive selection
requires evidence for the exact use that selected it. The same established target
can satisfy several references.

| Question                                  | Required evidence                                                                                                                                    |
|-------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| Which revision is being established?      | One owning Interface and Policy identity with one valid Version Binding for that Authority.                                                          |
| Which action fulfills a request?          | Exactly one Established Operation Definition for the unique response, in the scope identified by IDL.                                                |
| What governs that action?                 | For each selected binding, one exact Established target and the owning judgment that qualifies it at that position. Preserve the role's cardinality. |
| What was omitted?                         | For each permitted absence, the complete observation that establishes the omission and the law allowing it. No target is required there.             |
| Which other relations determine this use? | Every applicable Interface association and indirect correspondence required by Section 3.6. Each must have a qualified source.                       |

For `B08` and `B22`, one Established Input Definition supplies `CancelInput`.
Qualify `B08` for `Normal` even though it comes from the shared flow.
Qualify `B22` separately for `Emergency`. Likewise, the shared Lowering
selected by `B03` and `B17` must supply a parameter of two different
Operations. Counting distinct targets would miss these obligations.

#### 5.2.2. Independent establishment and Composition

The declaration scope of `Order.Emergency.submit` is available before the
World is complete. ADR-0088 can establish the Operation using that scope and
its own prerequisites. Requiring the completed World to identify the Operation
would make each result depend on the other.

Composition checks the proposed paths using their resolved selections and
the requisite established targets. Policy consumes those checks where they
determine its arrangement. Neither a successful path nor a set of independently
established targets can establish coverage for the whole Interface.

Suppose `EmergencyCapacity` names a valid target that no lawful path of
`Emergency.submit` can reach. Its Definition can stand while Composition rejects
that use. `Emergency / E7` cannot establish. The local Operation keeps its
Definition and `Normal / N3` can still establish on its own evidence.

If the target Definition is unavailable, a check that requires it cannot enter.
A duplicate `cancel` visible in the sealed correspondence can still be reported.
Section 4.2.5 governs failures that prevent sealing in the first place.

### 5.3. Established Policy Definition

The following two Definitions complete the example in Section 4.2.2.
Each label in this section denotes an established subject or relation.
Target names abbreviate exact references at their declared Versions.
The two Interaction designations retain the external signatures of `R1` and `R2`.

```text
Established Policy Definition
    EstablishedPolicyDefinitionRef    W1
    Owning Authority Binding          Order.Normal
    Version Binding                   Order.Normal / N3
    Policy Definition Meaning
        Declared Response Correspondence
            Order.submit    D1    Order.Normal.submit / S1
            Order.cancel    D3    Order.cancel / C1
        Applicable Contract Arrangement
            Order.submit    U01–U07    Command with ValidOrder, Recorded
            Order.cancel    U08–U14    CancelCommand, CancelRecorded

Established Policy Definition
    EstablishedPolicyDefinitionRef    W2
    Owning Authority Binding          Order.Emergency
    Version Binding                   Order.Emergency / E7
    Policy Definition Meaning
        Declared Response Correspondence
            Order.submit    D2    Order.Emergency.submit / S2
            Order.cancel    D3    Order.cancel / C1
        Applicable Contract Arrangement
            Order.submit    U15–U21    Command with ValidOrder, Recorded
            Order.cancel    U22–U28    CancelCommand, CancelRecorded
```

The table completes both arrangements. Each `U` label identifies the selection
at the indicated World, Interaction and role. The labels require no independent
reference domain. All four flows lawfully omit Canonicalization.

| Role        | W1 · submit · D1      | W1 · cancel · D3      | W2 · submit · D2       | W2 · cancel · D3               |
|-------------|-----------------------|-----------------------|------------------------|--------------------------------|
| Input       | U01 SubmitInput       | U08 CancelInput       | U15 SubmitInput        | U22 CancelInput                |
| Admission   | U02 NormalAdmission   | U09 CancelAdmission   | U16 EmergencyAdmission | U23 CancelAdmission            |
| Lowering    | U03 SubmitLowering    | U10 CancelLowering    | U17 SubmitLowering     | U24 CancelLowering             |
| Budget      | U04 NormalBudget      | U11 CancelBudget      | U18 EmergencyBudget    | U25 EmergencyCancelBudget / B2 |
| Capacity    | U05 NormalCapacity    | U12 CancelCapacity    | U19 EmergencyCapacity  | U26 CancelCapacity             |
| Publication | U06 SubmitPublication | U13 CancelPublication | U20 SubmitPublication  | U27 CancelPublication          |
| Output      | U07 SubmitOutput      | U14 CancelOutput      | U21 SubmitOutput       | U28 CancelOutput               |

The shared flow gives `W1` the selection `U11` through `B11`. The trace
from `B25` in Section 4.2.6 ends at `U25` in `W2`. A consumer can follow
either relation to its Budget Definition without consulting HIR. `D3` remains
independently addressable in the Canonical Contract World (ADR-0063 Section 10).

### 5.4. Established Semantic Protocol

**Choose the smallest observation that answers the question completely.**
The Established Policy Definition Projection exposes all of Section 5.3 for
one exact Definition. A consumer comparing the meaning of two Policies uses
Section 3.9. A consumer identifying a particular revision also needs the
Authority and Version.

| Observation                            | What a consumer can establish from it                                                                                        | Limit                                                                                      |
|----------------------------------------|------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------|
| Complete response correspondence       | Generation can enumerate all declared actions and their scopes for this World.                                               | Coverage still requires the independent Interface domain.                                  |
| Arrangement for one response           | Composition can identify all selections and lawful absences for that response, including its applicable Interface relations. | Other responses remain unobserved.                                                         |
| Direct Established Relation Projection | CRI or analysis can follow one qualified relation to its exact target.                                                       | The target owner supplies its meaning. Reachability alone cannot prove a direct selection. |

For example, a backend preparing the cancellation path can read the following
direct relation and obtain the allowance through the Budget Protocol.

```text
Direct Established Relation Projection
    Source             W2
    Interaction        Order.cancel
    Operation          D3
    Role               Budget
    Selection          U25
    Target             EmergencyCancelBudget / B2
```

Equality of a restricted observation preserves its exact subject and every
distinction it exposes. A reverse lookup must reproduce the same relations
within its declared scope. A traversal that visits `D3` once must still return
both uses when asked which Policies reference it. ADR-0063 Sections 11.4–11.6
govern derived analyses and incomplete observations.

### 5.5. Concurrent establishment and reuse

**The evidence must justify the result at establishment and publication.**
Independent workers may check different entries. Before publishing a complete
Definition, confirm that their results cover the same qualified Candidate
and required Interface domain. Recheck any premise that may have changed
since the worker read it, including the qualification of each selected use.
Repeated computation cannot create a second authority. A late worker cannot
overwrite a newer result merely because it finished last.

**Coverage.** Reuse requires current evidence for every observation the
answer depends on, including any claim of absence (ADR-0075 Sections 13–17).
Recheck a claim if the set it covers may have changed, even when the
previous lookup never visited the new member.

| Change                                                        | What must be checked again                                                         |
|---------------------------------------------------------------|------------------------------------------------------------------------------------|
| IDL adds a required request.                                  | Coverage of the Interface. Earlier responses can remain individually valid.        |
| A second shared `cancel` appears.                             | Uniqueness in the full eligible scope, even if the first declaration still exists. |
| A lookup that previously found nothing gains a new candidate. | The evidence for absence across the entire lookup scope.                           |

A failed lookup proves absence only with complete coverage. An unrelated
change need not invalidate a narrower observation whose
coverage still holds.

A change can affect both a response and its target. Include new matches between
the two changes even when neither matches an old entry. If a reverse index
cannot establish complete coverage, consult the authoritative relations or
recompute the affected result. Missing index entries alone prove nothing.

**Dependencies after an edit.** Replacing `use cancel` with an equivalent
written flow changes which edits affect that response. Track the written
selections in place of the shared flow. Both forms still depend on the
shared Operation.

Suppose a later revision replaces one Budget with another offering the
same allowance. A consumer of the Applicable Contract Arrangement must
observe the new target immediately. A calculation that uses only the
amount may keep its value after validation.
It must still track the replacement so that a later change reaches it.

An untrusted or incomplete cache entry cannot establish coverage. If the
original inputs still suffice, the compiler can recover the answer from
them. If it cannot complete the check, preserve that limitation. Resource
exhaustion during verification proves neither a missing response nor a
Contract refusal (ADR-0075 Section 19 and ADR-0077 Section 13.4).

### 5.6. Conformance cases

**Use an independent full calculation as the reference.** Start with the
same declarations and authoritative Version history. Obtain the required
Interface domain and the sealed responses from their producers. The
reference check must be able to bypass the cached answer and the index
whose coverage it tests (ADR-0075 Sections 20–22 and ADR-0077 Section 10.3).

Replay the cases below and in Sections 4.2.4–4.2.5 independently through
every supported reuse path. Vary worker count and completion order. Compare
each result where the required distinctions are still observable.

| Boundary         | Compare                                                                                                                                                           |
|------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Sealed Candidate | Match each response to its scope. Preserve duplicate counts and distinguish a lawful absence from an incomplete observation.                                      |
| Establishment    | Follow each selection to its qualified target. Check which judgments could enter and which independent results survived a failure.                                |
| Actual use       | Check what each participant could observe and which use each result belongs to. Where several orders are legal, check the obligations of the order that occurred. |

For the example in Sections 4.2.2 and 5.3, compare all four responses.
Trace the 28 positive selections individually and verify the permitted
omission of Canonicalization in each flow. The labels may change across
builds. The correspondence must survive.

**Declaration and generation cases**

| Case                                                                                   | Required result                                                                                                     |
|----------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------|
| Remove `use cancel` from `Normal` or remove the `cancel` block from `Emergency`.       | In either case, reject the incomplete Policy. Neither the shared flow nor the other Policy covers its missing `R2`. |
| Remove the shared flow but keep its signature.                                         | Resolution of `use cancel` fails in `Normal`. The `Emergency` block can still resolve independently.                |
| In a separate two-Policy example, both `Normal` and `Maintenance` select `use cancel`. | Keep one Operation Definition. A reverse lookup must find both uses. Qualify each use independently.                |
| Omit the Budget from the `Emergency` block.                                            | Report the missing choice. The shared `CancelBudget` cannot supply it.                                              |
| Repeat `cancel` in a grouped `use` or pair `use cancel` with a local declaration.      | Preserve both entries for the duplicate check.                                                                      |
| Add a second `cancel` with identical bindings or a different command type.             | Both variants produce the duplicate in Section 4.2.5.                                                               |
| Add a shared overload of `cancel` that only one Lowering can supply.                   | Reject the ambiguous shared reference.                                                                              |
| Fill a missing selection from the first Policy or a runtime registry.                  | Reject the undeclared dependency even if the target would otherwise be legal.                                       |
| Keep the two local `submit` signatures identical.                                      | Preserve two Operation identities and one external method.                                                          |
| Select an internal result the declared Publication cannot consume.                     | Composition cannot establish that result path.                                                                      |
| Confirm execution of an order only queued for review.                                  | The response breaks the promise even if the return type matches.                                                    |
| Change the public return type only in `Emergency`.                                     | Reject the inconsistent Interface surface.                                                                          |
| Exchange the two distinct `Payment.Normal` Budgets under the same Policy Version.      | Report a Version conflict even though the target set is unchanged.                                                  |
| Use `B08` as evidence for `B22` because both select `CancelInput` for `O3`.            | Reject the substitution. The selecting Policies differ.                                                             |
| Replace `use cancel` with a local declaration of the same signature.                   | Recheck the new Operation and its implementation binding. Other references still use the shared declaration.        |
| Generate `NormalSubmit` for two declarations in one package.                           | Withhold the conflicting product. Preserve the established Definitions.                                             |
| Substitute an implementation qualified only for the other `submit`.                    | The implementation cannot serve the selected Operation on signature evidence alone.                                 |

**Reuse and concurrent publication**

| Case                                                                                                             | Required result                                                                                                               |
|------------------------------------------------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------|
| Reorder files or change worker completion order.                                                                 | Equal resolved meaning preserves the World and every target correspondence.                                                   |
| In the `Maintenance` example, write out the same flow in `Normal`. Then change only the shared Budget selection. | The first edit needs no new Version. The second changes the arrangement only in `Maintenance`, which now needs a new Version. |
| Add a shared overload after a worker checked uniqueness.                                                         | The old success cannot certify the revised lookup.                                                                            |
| Replace a Budget with an equal allowance, then change the replacement in a later revision.                       | A consumer that reused the amount must observe the later change.                                                              |
| Drop the cache before repeating the Version conflict above.                                                      | The same conflict remains visible.                                                                                            |
| Add a response and its target in the same revision.                                                              | Compare the incremental result with an independent full resolution, including new matches and any conflicts.                  |
| Interrupt a reader between two projections of the same use.                                                      | Check the combinations in Section 6.3 and the attribution of each result, even if the returned values agree.                  |
| Resume a cancelled compiler task after its replacement has published.                                            | Its late result cannot replace the current result. Independently valid evidence retains its original attribution.             |

**Interference and lifetime cases**

| Case                                                                  | Required result                                                                                       |
|-----------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------|
| Race two replacements with a withdrawal. Repeat a completion.         | Only the governing decision can justify a change. A failed attempt exposes no partial response.       |
| Deliver `W2` without the target of `U25`.                             | The affected path cannot proceed on `U11` or treat the Budget as absent.                              |
| Reverse the arrival of two independent `cancel` calls. Stop one Flow. | Arrival cannot assign the cost of shared work. Check the remaining Flow against its own dependencies. |
| Reverse two accesses that reach the same final State.                 | Check the intermediate read and the attribution of each success under the applicable order.           |
| Return to `W1` and deliver an earlier completion after slot reuse.    | Preserve the original use. A repeated release cannot discharge the new holder's responsibility.       |

Test corrupt retained material separately from invalid declarations. Swap
a Budget reference for a Capacity reference with the same local number.
Repeat with a stale handle and a truncated record. None can supply the
required target. Exercise excessive counts and depth. Check size and range
arithmetic before allocation or traversal. A failed repair cannot replace the
last complete publication. Its current eligibility still requires
the check in Section 5.5.

---

## 6. Contract and Implementation Boundary

### 6.1. Realizing the selected World

The backend may specialize a path for each Policy or share canonical material
across Worlds. It may precompute indices and replace names with compact references
after the targets are fixed. Storage and distribution remain implementation choices.

For a given Policy revision, the same resolved arrangement must always
produce the same canonical World. A change of backend or traversal order
must preserve every correspondence in Section 3.9.

For example, the two `cancel` paths can share the same implementation. Caching
the entire path under `Cancel` alone would lose the choice between `CancelBudget`
and `EmergencyCancelBudget`. Apply Section 5.5 to the exact observations
that determine the specialized path.

Preserve the selected Operation through the actual call (ADR-0088 Section
10.2). A service registry can locate an already qualified implementation.
Its contents cannot change the selection. The implementation author remains
responsible for the procedure inside the Operation body.

### 6.2. Observing the applied Policy

**A Definition describes an available response. An actual use identifies which
response applied.** For a named Policy, the execution of the Interaction must
preserve the link from that use to the exact Policy Definition and response.
Policy specifies what must be identifiable. The applicable Interaction and
Composition relations supply the execution context.

```text
Applied Policy Observation
    Actual Interaction use       F17, Order.cancel
    Applied Policy Definition    W2
    Applicable response          W2, Order.cancel, D3
```

Here `F17` labels one actual passage through the Interaction. The response
identifies `U25` through Section 5.3. Another passage can use the same response.
Conversely, `D3` alone cannot distinguish `W1` from `W2`, even when both
implementations return the same value.

If Admission rejects the input under `W2`, the use remains attributable to
`W2`. No Operation Occurrence exists for that path (ADR-0088 Section 9).
If processing never reached an actual use, an available Definition supplies
no evidence of application. Section 3.4 requires no synthetic Policy reference
for a static World.

The link requires no separate Policy Application Reference or runtime
object. Section 3.7 rules out an independent Policy Occurrence, so there
is no corresponding material or Projection. Each Contract records only
the context that determines its own result (ADR-0063 Section 7.6).

### 6.3. Concurrent reads and changes during use

**All selections consumed together for the same use must agree with its
applied response.** Suppose A begins under `W1` and pauses. B later enters under
`W2`. If A resumes the same use, its remaining reads must preserve the original
correspondence, including reads delegated to another worker.

| Request  | A under W1              | B under W2                 | Invalid combination for A    |
|----------|-------------------------|----------------------------|------------------------------|
| `submit` | D1 with NormalAdmission | D2 with EmergencyAdmission | D1 with EmergencyAdmission   |
| `cancel` | D3 with U11             | D3 with U25                | D3 with U25 attributed to W1 |

Reading each field atomically can still produce either invalid combination.
The same risk arises if an unchanged root points to a table that a writer
modifies in place.

**Returning to an earlier World.** After B enters under `W2`, a new call C
enters under `W1`. Both A and C can cite `Normal / N3`. If A lawfully
completes later, its result belongs to A. Returning to `W1` cannot revive
a stopped use or establish C's completion.

**Competing changes.** Governance determines when a replacement takes
effect. A reader may rely on it only for a use it governs and only with
a coherent view of the required selections. Finishing first or retrying
a request cannot settle a race with another replacement or withdrawal.
A failed attempt exposes no partial World. A withdrawal selects no fallback.

An earlier response remains usable only where it still applies. Retaining
it grants no permission to continue. If a required relation is unavailable,
the reader cannot substitute the latest World or infer a lawful absence.

During a partial deployment, a reader may know that `W2` applies yet lack
the Budget required by `U25`. It cannot borrow `U11` or infer `budget none`.
The dependent step lacks its required basis. This supplies no Admission
decision. Local availability says nothing about progress on another Core.

Each owner defines how long its obligations persist. No single Flow lifetime
applies to every selection.

| Existing use | What a World change must preserve                                                                                                                                                                     |
|--------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Budget       | The active allowance and original Use. Required cleanup remains attributable to the original Flow (ADR-0051 Sections 4.3 and 5.9).                                                                    |
| Capacity     | The Application's limits and subject correspondence while occupancy responsibility remains (ADR-0052 Sections 4.4.2 and 5.9).                                                                         |
| Machine      | The exact Definition and condition of the existing Application. A pending movement retains its original Transition and still requires its own grounds at establishment (ADR-0091 Sections 17.3–17.4). |

### 6.4. Sharing and safe access

**Shared work.** Two Worlds may share immutable Definitions and generated
code. Sharing alone creates no interference. Even when both calls use
`D3`, each entered Operation needs its own grounds for completion. A
calculation may serve both calls only if each use permits reuse.

| Shared resource | What the two `cancel` paths must preserve                                                                                                                                                                                                          |
|-----------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Budget          | Keep independently incurred work with its producer. Charge the consumer for its additional work. If indivisible work has no independent owner, choose a plan with lawful attribution or reject that realization (ADR-0051 Sections 4.7.2 and 4.8). |
| Capacity        | `U12` and `U26` select the same Definition. Each Flow still answers for the storage it holds under its own limits (ADR-0052 Sections 4.1–4.4).                                                                                                     |

A Budget Stop or Capacity Stop affects its own Flow. If the other Flow
needed a result that never established, it cannot proceed on that
basis. Preserve results already established independently. Obligations
extend to another Core only through an explicit Contract relation (ADR-0055 Section 3.4).

**Interference.** Two Flows selecting the same Machine have separate
Applications. Within one Application, reading `Active` before a `Cancel`
movement can yield a different observation from reading after it, even
though both orders end in the same State (ADR-0091 Sections 8.1 and 10).

When accesses affect what a participant may observe or establish,
preserve the order and joint obligations required by the resource owner
and Composition. Check a common limit across its full declared scope.
Every pair may fit while all simultaneous users together exceed it.

**Safe access.** Protect the storage reached through the required Projection
before dereferencing it and throughout each permitted access. This includes
shared tables and reads delegated to a suspended worker. A later consistency
check cannot repair an unsafe read. Readers may combine physical generations
only when the observation remains coherent (ADR-0063 Section 11.6).

Removing a World from lookup or requesting cancellation does not prove
that readers have finished. Before returning storage for reuse, ensure that
no outstanding access can still reach the old contents and that the owner's
release conditions hold. Validate what a reused index designates. A delayed
release applies only to the original holding (ADR-0052 Section 4.4.2).
Reclaiming storage leaves earlier results and their attribution intact.

A stalled reader can delay reclamation. Safe access alone gives no bound
on retained memory or completion time. The backend may resolve links in
advance and retain only the data needed for the use. Neither a copy of the
entire World per Flow nor a fresh lookup at every step is required (ADR-0063 Section 11.11).

---

## 7. Deferred Decisions

| Owner                        | Remaining work                                                                                                    |
|------------------------------|-------------------------------------------------------------------------------------------------------------------|
| IDL frontend                 | Finalize `.kontrakt` grammar and file placement, including the static form.                                       |
| IDL frontend                 | Specify how to expose the required Interface domain and attribute shared or indirect relations to affected uses.  |
| Frontend and Governance      | Decide whether a build may fix one named Policy without dynamic Governance. Any such selection must be explicit.  |
| Governance                   | Define the control API and how a declared World takes effect at runtime.                                          |
| Whole Machine and Governance | Resolve cross-Interface composition and coordination. Specify how concurrent and distributed changes take effect. |
| Compiler Result              | Recheck how incomplete judgments and loss of trust are reported when ADR-0074 is settled.                         |
| Operation Realization        | Decide whether one class may directly implement several generated Operation interfaces.                           |
| Diagnostics                  | Specify reporting for unavailable material and invalid Policy World establishment.                                |

**Cross-ADR alignment.** ADR-0046 Section 6 and ADR-0088 Section 5.1 currently give
the Interface as the Operation scope. They need to reflect Section 3.5. ADR-0088
also requires full independent designations even for unique names. Section 4.3
allows both `use cancel` and `cancel { … }` to name a unique shared declaration.
All other independent references still require a full designation.

Align the Interface binding rules and examples in ADR-0046 and ADR-0047
with the flow choices in Section 4.1 and the generated names in Section 4.4.

Earlier passages in `What Is Contract` and the pipeline ADRs still describe an
Operation-level Policy judgment. They require reconciliation with Section 3.7.
Reconcile the former World Manifest in proposed ADR-0056 with the ownership
boundary in Section 3.10.