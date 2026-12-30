# ADR-0056: Governance Contract, Policy-World Control, Whole-Machine Scope, and Selection Boundary

## Status

Proposed

## Date

2026-08-11

## Related

- `../../../../the-most-important-thing/what-contract-is.md`
- `../../../../todo/verification/kontrakt-verifier-implementation-plan.md`
- ADR-0063: Contract Establishment, Identity, Applicability, and Composition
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
- ADR-0041: Stable Metadata Identity, BLAKE3, HID, and Protocol-owned Interning
- ADR-0040: Deterministic Frozen Acquisition Pipeline, Explicit Readiness, and Memory-Disciplined Publication
- ADR-0039: Adapter-Neutral Metamodel Acquisition, Frozen Fact Image, and Backend-Handle Erasure
- `../../../../design/runtime/planner-budget-resolution-and-worker-lifecycle.md`

---

## 1. Context

A caller uses `order.cancel(input)` in both normal and emergency operation. The
Operation can stay the same while its Budget changes. Looking up the implementation
therefore cannot tell the caller which obligations apply.

Consider a second requirement. When an outage affects checkout, the business may need
to change how it handles both orders and payments. Each Interface can offer a valid
response on its own. The combination can still be wrong. For example, the order service
might accept work that the selected payment service cannot process.

**Governance determines which declared responses govern a particular use of the
machine.** It can make a single choice for several Interfaces when the user requires
them to operate together.

## 2. Problem

The earlier design limited each Governance decision to its enclosing Interface. That
worked for one Interface but could not express the checkout requirement. Using the call
graph instead would also put unrelated work under the same decision. A refund can use
the same payment service.

A useful declaration must answer three questions.

| Question                      | Checkout example                                                                 |
|-------------------------------|----------------------------------------------------------------------------------|
| What does the decision cover? | Orders and payments for checkout. Refunds have a separate use.                   |
| What distinguishes the cases? | The decision needs a qualified assessment of payment availability.               |
| What must hold together?      | Each governed checkout must use one permitted combination, even during a change. |

The last promise requires a way to identify the actual uses that belong together.
Naming the Interfaces alone cannot distinguish two customers' purchases.

## 3. Decision Drivers

**Declare each obligation once.** The author supplies the business requirement.
Kontrakt derives the consequences of that declaration. A second declaration of the same
dependency would introduce another place for the two to diverge.

**Keep the machine usable through change.** The caller should not have to read a mode
before calling the Interface. A change between those actions would leave the caller
using an obsolete answer.

**Separate the observations that matter.** A machine can be in the same State when
different responses are appropriate. Two controls can require the same response for
different reasons. The distinction matters when one reason ceases to apply.

**Allow implementations to change.** An obligation belongs here when replacing a
correct implementation must still preserve it and the existing Contracts leave it
undecided. Section 7 applies this test to assembly and execution.

## 4. Contract Decision

### 4.1. Governance Authority

Governance owns the decision to bind an arrangement of declared Policy Worlds to an
explicit Scope. Its law covers four responsibilities.

| Responsibility     | Governance meaning                                                                                            |
|--------------------|---------------------------------------------------------------------------------------------------------------|
| Scope              | Identify the domain of the decision and its relation to an actual use.                                        |
| Operating decision | Apply the Decision Law to the required evidence. Establish a complete Selection or `No Selection`.            |
| Coordination       | Preserve joint obligations. Resolve competing Decisions before establishing a Binding.                        |
| Change             | Establish which Binding succeeds an earlier one or ends its authority. Specify where the change takes effect. |

For a Policy-bearing Interface, Governance acts through the whole Policy World. For a
group, the user can state an obligation that no individual Interface can express.
Sections 4.14–4.15 give the rules for coordinating their Worlds. Section 9
distinguishes those rules from proposed controls on the use of a group.

### 4.2. Governance Is Its Own Decision Authority

Resolve the Governance Authority and its Version before using its law. Several
Governance Contracts may participate in a Whole Machine. Their positions must already
be fixed by the composition. A Governance Contract cannot select its own authority or
Version. Its decisions also cannot bind, replace or withdraw any Governance Contract,
including itself.

Arbitration operates on Decisions under one resolved authority. If two authorities both
claim the same position, their composition must be resolved before either can settle a
conflict there.

An operator can request maintenance. A qualified source can establish that the operator
may release a particular hold. Governance decides what that evidence permits under its
own law. The source remains responsible for the operator's qualification. Supplying
evidence confers no decision authority.

### 4.3. Decision Basis

The Decision Basis specifies **what Governance needs to know to choose a declared
response for this Scope**. Each requirement must identify an operating question that
can affect the choice. The source determines what its answer means and where it may
be used. A reference to an Interface grants no general access to its Pipeline.

**Operating information.** The following observations can answer different questions.
The law specifies which observations it requires. Each must qualify for the intended
use under ADR-0063 Sections 8 and 11. An unavailable required observation leaves
the Basis incomplete.

| Source        | Question it can answer                                                                                            |
|---------------|-------------------------------------------------------------------------------------------------------------------|
| State         | What condition holds for this Machine Application at the required boundary?                                       |
| Transition    | Which movement does this Definition describe? For an actual request, what did the owning judgments establish?     |
| State Machine | Which States and Transitions belong to this Machine? Which Application is being observed?                         |
| Policy        | Which responses does the Interface declare? For an actual use, which response applied under ADR-0054 Section 6.2? |
| Governance    | Which Binding is in effect? Has a previously established change taken effect for this use?                        |
| Failure       | Which Failure was established, and to which obligation and use was it attributed?                                 |
| Metric        | What did execution of the Interface cost, or how did it perform over a specified interval?                        |

An authorized operator's request can itself suffice to select a declared Policy when
the law allows that choice. A rule can also select a response from observations
alone. Neither form of selection may depend on the result it is about to establish.

**Runtime measurements.** The Metric subsystem supplies measurements of Interface
use. These include elapsed time and memory consumption measured for Budget (ADR-0051 Section 5.10) and current or peak
occupancy measured for Capacity (ADR-0052 Section 5.10). Governance obtains these values through Metric. It can
reuse a qualified reading without measuring the same work again. This introduces
no additional 1D Contract.

Preserve the unit and validity of each reading and the boundary it covers.
For an aggregate such as mean response time, specify which uses count and the interval
covered. An estimate retains its uncertainty. A missing reading cannot count as zero.
This scope excludes per-object allocation traces and profiles of implementation layers.

**A measured amount and a Failure answer different questions.** In the replacement
example in ADR-0052 Section 5.10, a 100 MiB limit prevents a change that would
require 140 MiB. Metric reports an observed peak of only 60 MiB. Comparing that
peak with the limit would miss the stop. When the choice depends on a Budget or
Capacity violation, Governance uses the Failure established under ADR-0057. That
observation preserves the original attribution and cannot reopen the stopped Flow.

Diagnostic information can explain an outcome to an operator. It supplies no
Decision Basis. Version identifies the exact material involved under Section 4.19
and supplies no operating condition.

**Conditional requirements.** A qualified operating assessment can answer a question
that no single measurement settles.

For example, a law always requires a maintenance finding. It requires an assessment
of payment eligibility only when maintenance is inactive.

```text
requirement
    paymentEligibility

required meaning
    the established assessment for the payment service used by this checkout

cardinality
    exactly one

permitted absence
    no

when required
    when maintenance is inactive
```

During maintenance the payment requirement does not arise. Outside maintenance an
unavailable assessment leaves the Basis incomplete. An established finding of
ineligibility supplies an answer.

Composition connects each requirement to its source under ADR-0063 Section 8.
Governance neither chooses a producer nor repeats its judgment. A raw probe can show
that a connection opened. It cannot stand for an assessment that the service can settle
payments. Even an explicit result of `UnableToAssess` requires a source entitled to
make that finding.

**When a condition matters.** A declaration may give the same evidence different roles
at different boundaries.

| Boundary      | Example of the obligation                                                    |
|---------------|------------------------------------------------------------------------------|
| Entry         | Require a completed initial inspection before selecting production.          |
| Continued use | Require a valid cooling assessment for each later use covered by the rule.   |
| Return        | Require a recovery check for this outage before normal operation can resume. |

A check at entry supplies no continuing guarantee. If the decision relies on a
condition still holding at a later boundary, its validity must extend to that boundary
or be established again there. This applies to authority as well as equipment. An
approval for a replaced unit cannot qualify its successor merely because the address
stayed the same.

Evidence that arises later can support a later decision. It cannot change the reasoning
of an earlier one. Section 4.17 applies this rule to State and movement.

### 4.4. Decision Law

A Decision Law maps one complete, applicable Basis to exactly one Decision Outcome for
the governed application. Its relations must be explicit and finite. The compiler must
be able to lower them deterministically. Only the declared Basis can influence the
result. Arbitrary user algorithms are excluded. A hidden callback or a lookup of the
current runtime configuration would violate that boundary.

Consider one law for the `Order` Interface. Let `W1` denote `Order.Normal / N3` and
`W2` denote `Order.Emergency / E7` from ADR-0054. In this example the author chooses
the emergency response during maintenance. The Policy name alone implies no such rule.

| Maintenance                  | Payment eligibility             | Result      |
|------------------------------|---------------------------------|-------------|
| Active                       | Requirement does not arise      | Select `W2` |
| Inactive                     | Eligible                        | Select `W1` |
| Inactive                     | Ineligible                      | Select `W2` |
| Inactive                     | Required assessment unavailable | No Decision |
| Required finding unavailable | Requirement unresolved          | No Decision |

The last two rows show why judgment cannot proceed. The author does not need to write
rules for these cases. A law that validly judges a complete Basis and selects no
declared arrangement establishes the explicit outcome `No Selection`.

Several elements of one law can match the same Basis. Agreement yields one Decision
with attribution to every determining element. If those elements demand distinct
Outcomes, ambiguity prevents a Decision. The same applies if a Selection is illegal
or incomplete. Taking the first match cannot
repair either defect.

Independent applications of a law can each yield a valid Decision. Section 4.7 covers
conflicts between those Decisions. It cannot repair ambiguity within one judgment.

### 4.5. Governance Scope

Each Decision has one exact Scope under a resolved Governance Authority and Version.
The former restriction to one Interface is withdrawn.

| Source of the Scope | What Governance establishes                                                                                                       |
|---------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| An existing domain  | The explicit relation to that domain. Its owner retains identity and membership.                                                  |
| A new grouping      | One explicit coordinate when an indivisible obligation covers several established subjects and no prior authority owns the group. |

An existing domain can be an Interface, a Core or an entire Whole Machine. Other
domains qualify on the same terms. This rule needs no universal Scope Contract or fixed
set of Scope kinds.

**Membership and identity.** Maintenance and quality control can cover the same
equipment. Their Scopes remain distinct. A change in equipment condition belongs in the
Decision Basis. It does not silently redefine membership. Given the same established
domain and composition, membership for the same Scope and application must be complete
and deterministic. Unresolved membership leaves the required information incomplete. It
cannot be counted as exclusion.

**Participation.** A Scope identifies eligible subjects. The dependent use must
identify which applications participate and how long the obligation holds. If the
author distinguishes checkout from refund, the composition must supply that
distinction. A matching argument or a shared implementation supplies no evidence of
purpose.

A Flow can delimit a use where its contract establishes that relation. There is no
universal Flow or session lifetime for Governance. In particular, acquiring an
Interface through dependency injection does not fix a Binding for every later call.

### 4.6. Selection

A Selection is the complete arrangement carried by a Decision or a resolved Arbitration
Judgment. Each required Policy-bearing part occurs exactly once and identifies one
resolved Policy World Definition Reference.

```text
One part
    Payment      → Emergency / E7

Several parts
    Payment      → Emergency / E7
    Inventory    → Restricted / R3
    Shipping     → Emergency / E7
```

The order of entries has no meaning. Equality compares every part and its exact target.
The two `Emergency / E7` entries above belong to different Interfaces. Their matching
names and Versions imply no relationship.

Governance cannot split an Interface into independently activated Operations. If the
author needs normal submission with emergency cancellation, Policy must already provide
that complete response. Neither the compiler nor Governance may fill a gap from another
World or waive a selected obligation.

An Interface without a named Policy supplies no Governance selection target. It can
still supply lawful evidence. A grouping cannot manufacture a default Policy or
Version for it. See Section 9.2 for the separate question of restricting its use.

Selection is a value. It has no independent Contract identity or Version. Selecting a
World creates no separate Selection occurrence. It takes effect only through the
governing relation in Section 4.8 and the actual use in Section 4.12.

### 4.7. Decision Arbitration

Arbitration resolves different responses required for the same governed application.
First determine where the Decisions overlap under Section 4.14. Section 4.15 determines
whether an indivisible obligation extends the resolution boundary.

Judge the **complete unordered set of competing Decision occurrences** at that
boundary. Keeping only the World names would lose the distinct reasons for the
conflict. Arbitration must not resolve pairs in turn. That can discard a contender that
changes the result when a third Decision participates.

| Result under one Arbitration Law   | Consequence                                                                    |
|------------------------------------|--------------------------------------------------------------------------------|
| One Resolved Selection             | It may support a Binding for the complete boundary.                            |
| Explicit `No Resolution`           | The judgment is established without supplying a Binding.                       |
| Incomplete conflict set            | No Arbitration Judgment is established.                                        |
| Distinct outcomes for the same set | Ambiguity prevents an Arbitration Judgment.                                    |
| Incomplete or illegal arrangement  | No part of the proposed result acquires authority. No judgment is established. |

A Resolved Selection may preserve a competing arrangement or choose another complete
arrangement already declared for the boundary. For example, two competing requests may
require a separately declared restricted response. The law must specify that response.
A priority between requests cannot discard a separate obligation that still applies.

When several law elements yield the same outcome, one Arbitration Judgment retains
attribution to all of them. Arrival order cannot select a winner. A manual request has
no inherent priority over an automatic one.

Suppose a Decision based on an authorized maintenance request selects `W2`. An
independent return Decision selects `W1` for the same use. A declared rule may keep
`W2` while that maintenance request is in force. If the law instead yields
`No Resolution`, neither contender supplies a Binding for that conflict.
Missing evidence
of the release cannot be treated as a finding that the hold ended.

### 4.8. Binding

A Governance Binding gives one complete Selection authority over one exact Scope.
Its immediate grounds depend on how that Selection was determined.

| Situation                                     | Required support                                                 |
|-----------------------------------------------|------------------------------------------------------------------|
| One determining Decision                      | That Decision and its complete Selection                         |
| Several Decisions agree for the same boundary | All determining Decisions, converging on one effective Selection |
| Different responses compete                   | One established Arbitration Judgment with a Resolved Selection   |

The complete response must be resolved before a Binding can be established. Once
established, a Binding is immutable. It records the governing relation without
switching a running application. Each dependent use establishes its own applicability.
There is no global mutable `current Binding` with authority over every use. A Binding
need not keep a mutable list of consumers.

### 4.9. Replacement

A Replacement relates two already established Bindings for the same Scope. It names one
predecessor and one successor. It does not establish either Binding. A later Binding
has no predecessor merely because it was loaded more recently.

```text
Replacement R
    predecessor    GBind1
    successor      GBind2
```

The successor may carry the same Selection. For example, an independent decision can
still require the emergency response after maintenance ends. The determining evidence
changes even when the selected World stays the same.

**One predecessor admits at most one successor or termination.** Suppose the complete
applicable law supports a replacement of `GBind1` by `GBind2` and a distinct
replacement by `GBind3` at the same boundary. Neither is established. The same rule
applies when a Replacement competes with a Withdrawal. Decision Arbitration cannot
settle a disagreement over succession.

Once a lawful result has established, no later proposal can reopen that predecessor.
The successor may in turn have its own successor. This preserves a single history
without giving the first worker to finish authority over it.

### 4.10. Withdrawal

Withdrawal explicitly ends the authority of one established Binding without a successor
in that judgment. The target remains part of the history. A later unrelated Binding
cannot turn the Withdrawal into a Replacement.

For an indivisible arrangement, Withdrawal covers the whole Binding. Removing one
member requires a separately lawful change. It cannot leave part of the original
Binding in force.

The loss of a registry entry or a process restart establishes no Withdrawal. The same
applies when a Policy becomes unavailable or a timer expires. Where a law needs an
explicit negative judgment about replacement or withdrawal, it must define that result.
Absence of an occurrence supplies neither a `No Replacement` nor a `No Withdrawal`
judgment.

### 4.11. Binding Transition and Active Binding Continuity

A Binding Transition fixes the boundary at which a previously established change
affects later uses. It does not select the successor. The change must already identify
a unique successor or an explicit termination.

| Trigger                             | Effect at the boundary                                            |
|-------------------------------------|-------------------------------------------------------------------|
| Replacement of `GBind1` by `GBind2` | Later applications may acquire `GBind2` under the applicable law. |
| Withdrawal of `GBind1`              | Later applications can no longer acquire `GBind1`.                |

At most one distinct boundary may establish per triggering occurrence. If the complete
law supports competing boundaries, none establishes. An established boundary cannot be
revised by a later proposal. A publication time or acknowledgment can record
implementation progress. Neither determines the Contract boundary.

**An application keeps the complete Binding it acquired for its governed lifetime.**
The following example traces the Policy relations from ADR-0054 Sections 5.3 and
6.2–6.3. The labels identify semantic uses. They impose no runtime handle format.

| Actual use of `order.cancel(input)`  | Binding  | World | Operation | Budget use | Capacity use |
|--------------------------------------|----------|-------|-----------|------------|--------------|
| A begins before the change           | `GBind1` | `W1`  | `D3`      | `U11`      | `U12`        |
| B begins after the change            | `GBind2` | `W2`  | `D3`      | `U25`      | `U26`        |
| A lawfully resumes on another worker | `GBind1` | `W1`  | `D3`      | `U11`      | `U12`        |

Here `D3` is the common `Order.cancel / C1`. The Budget changes from `CancelBudget` to
`EmergencyCancelBudget / B2`. The Capacity uses select the same Definition but remain
distinct uses. Reading `U25` on behalf of A would violate its Binding even if the final
return value happened to be identical.

If a later change restores `W1`, a new call C has its own application. Returning to
that World cannot make C the completion of A or revive a stopped use. Preserving A's
attribution does not grant permission to continue.

### 4.12. Validity, Singularity, and Complete Decision

The dependent Contract determines whether a particular application needs a Governance
Binding as Required Basis. A Scope has no universal `required` or `optional` flag. A
use with no such requirement can proceed without a Binding if its own obligations are
satisfied.

Where the requirement exists, count only Bindings applicable to **that application**.
The number retained for the Scope is irrelevant.

| Applicable Bindings | Consequence                                                                              |
|---------------------|------------------------------------------------------------------------------------------|
| None                | The required Basis is incomplete. The dependent application cannot establish.            |
| Exactly one         | The requirement for a single governing authority is satisfied.                           |
| More than one       | Ambiguous, even if every Binding carries the same Selection. Their histories can differ. |

One selectable World still needs a Decision when the use requires a Binding. If
verification can establish that a definition can never select a lawful World for a
required use, the definition is invalid. A valid law can still yield `No Selection` for
one complete Basis.

**When a new use has no new Binding**

| Observation                                       | No earlier Binding                                  | An earlier Binding exists                                       |
|---------------------------------------------------|-----------------------------------------------------|-----------------------------------------------------------------|
| Required evidence is missing                      | No Decision supplies a Binding.                     | No change follows from the missing evidence.                    |
| `No Selection`                                    | A Decision exists without a selected response.      | That Decision neither renews nor withdraws the earlier Binding. |
| `No Resolution`                                   | Arbitration supplies no governing response.         | The earlier Binding cannot serve as an implicit tie-breaker.    |
| An established Binding does not apply to this use | Establishment elsewhere supplies no authority here. | Mere retention cannot authorize this use.                       |

For each later use, check the earlier Binding under its own applicability law. None of
these cases creates a fallback or an empty Binding. An explicit Withdrawal has the
separate effect in Sections 4.10–4.11. Section 6 covers Failure attribution.

### 4.13. Exact Attribution

Each row below represents a distinct kind of Governance-owned Established Occurrence
Material. Preserve the direct relations that explain the occurrence under its resolved
Governance Authority and Version.

| Occurrence           | Direct determinants and result                                                                                                    |
|----------------------|-----------------------------------------------------------------------------------------------------------------------------------|
| Decision             | The Decision Law and governed application. Preserve the complete applicable Basis, the Outcome and every determining law element. |
| Arbitration Judgment | The Arbitration Law and resolution boundary. Preserve the complete competing set, the Outcome and every determining law element.  |
| Binding              | The Scope and complete effective Selection, linked to the immediate grounds in Section 4.8.                                       |
| Replacement          | The predecessor and successor Bindings in their respective roles.                                                                 |
| Withdrawal           | The target Binding and its termination without a successor.                                                                       |
| Binding Transition   | The triggering Replacement or Withdrawal and the precise boundary it establishes.                                                 |

After arbitration, the direct ground of the Binding is the judgment that resolved the
conflict. That judgment accounts for the contenders. Copying the entire history into
the Binding is unnecessary. The consumer owns the relation from an actual use to its
applicable Binding under ADR-0063 Section 7.6.

Recomputing the same established occurrence after a cache miss does not create another
occurrence. Conversely, two independent Decisions can have equal Outcomes. A later
diagnostic must be able to distinguish them without reconstructing their grounds from
the active configuration or a log.

### 4.14. Scope Independence, Direct Governance Overlap, and Cross-Scope Coherence

Scopes are independent unless an explicit obligation relates them. Containment gives no
precedence. Sharing a member creates neither a new intersection Scope nor an obligation
to propagate a response.

**Direct Governance Overlap** exists when otherwise applicable Decisions cover the same
exact governed application. For partially overlapping Scopes, compare what each
Decision requires of the shared application. Equality of complete Selections remains
the separate question in Section 4.6.

Suppose the Scopes cover `{Order, Payment}` and `{Payment, Settlement}`.

| Relationship at Payment                | Consequence                                                              |
|----------------------------------------|--------------------------------------------------------------------------|
| Different actual uses                  | Shared Interface membership alone creates no direct overlap.             |
| Same use and same required World       | Preserve both grounds. Agreement alone requires no Arbitration Judgment. |
| Same use and different required Worlds | Resolve the conflict before a Binding can govern that use.               |

Agreement at Payment does not establish a common Binding for the two groups. Each
complete obligation must still hold. If two distinct Bindings would apply to the same
required use, Section 4.12 prevents application even when the responses agree. The
compiler must not invent a combined Scope to repair the declaration.

**Cross-Scope coherence** concerns what may be used together even when the uses are
disjoint. For example, a downstream process may require a particular combination of
published results. The authority that owns that larger composition must declare the
requirement. Its rejection of a combination is not an Arbitration Judgment. No
compatibility rule follows from shared State or physical coexistence.

### 4.15. Indivisible Governance Meaning Across Several Parts

**Allowed combinations.** The author may specify allowed configurations by giving the
complete set or by declaring constraints on the choices. Both forms determine which
arrangements are legal. The Decision Law still chooses between legal alternatives.

Suppose the author permits exactly these two arrangements for Commerce. The symbols
stand for fixed Policy Definition References.

| Arrangement | Payment             | Inventory             |
|-------------|---------------------|-----------------------|
| Ordinary    | `Payment.Normal`    | `Inventory.Normal`    |
| Emergency   | `Payment.Emergency` | `Inventory.Emergency` |

The author need not restate that each mixed pair is forbidden. The compiler can derive
both exclusions from the exhaustive declaration. Examples alone do not establish that a
list is exhaustive.

A constraint can also apply to several parts at once. If at least one of three
inspection services must retain its production response, any two may select
maintenance. Checking every pair still admits the forbidden combination of three
maintenance responses. Preserve the whole requirement regardless of how the compiler
represents it.

**One joint decision.** Where the user requires one indivisible choice, declare one
encompassing Scope. One Decision must cover every required part in one Selection. Its
Binding and any later change preserve that same unit. No application may observe a
mixture of old and new parts.

A constraint on combinations alone does not force simultaneous change. If the author
also permits emergency payment with normal inventory, a change through that
intermediate arrangement can respect the constraint. An independent obligation to
switch both together would still prohibit that intermediate observation.

**Conflict boundary.** Start with the shared application in Section 4.14. If an
indivisible arrangement covers it, arbitration must preserve that entire arrangement.
Where several such obligations meet, the declared authority must cover a complete
lawful resolution. Without that authority, no joint result can establish. The compiler
cannot choose a member in isolation or silently enlarge the boundary. A missing joint
authority is a composition defect. It cannot yield the explicit outcome `No Resolution`.

A chain of overlaps between A and B and between B and C supplies no authority to
arbitrate over A, B and C together. A decision outside the resolution boundary remains
untouched.

### 4.16. Separation from Policy and Other 1D Contracts

The author defines each distinct operating response in Policy. Governance selects
the complete World that applies and can require a response to remain available in a
permitted configuration. The selected Policy must already cover the request under
the Interface's promise. An Interface without named Policies keeps its single static
World under ADR-0054 Section 3.4.

For example, an exchange may restrict new submissions while preserving cancellation.
The selected World must define a lawful response to `submit` as well as `cancel`.
Governance cannot delete a method or return an invented result. The name `Emergency` in
Section 4.4 promises no particular restriction.

| Requirement                                     | Boundary for Governance                                                                                              |
|-------------------------------------------------|----------------------------------------------------------------------------------------------------------------------|
| Change which World applies                      | Select the complete World under ADR-0054 Section 3.10.                                                               |
| Decide whether a particular input may proceed   | Leave that judgment to the selected Admission. A missing Binding cannot count as input refusal.                      |
| Enforce a resource limit                        | Budget and Capacity enforce their own limits. Governance cannot impose a second limit or redistribute the allowance. |
| Preserve a function during restricted operation | Check that the arrangement retains the required response. Selection alone guarantees neither resources nor success.  |
| Use material produced under an earlier World    | Let the currently applicable Contracts judge it. Require its provenance explicitly if that history matters.          |

A World change performs no implicit migration or reconciliation. Where a wider resource
limit is needed, the owning law must identify the participants and accounting boundary.
Interface membership cannot create shared consumption (ADR-0051 and ADR-0052, Section 8
of each).

### 4.17. Separation from the State-Machine Axis

**State describes the condition of a particular Machine Application. Policy names a
response.** For an overheated unit, the selected response can depend on whether cooling
is available. Another condition may call for the same restricted response. Reading the
Binding cannot establish which condition held.

An Operation implementation can branch on State and request a Transition directly
through its Machine. It needs no Governance rule to do so. If a Policy choice also
depends on that State, each consumer must be entitled to the observation for its own
use. Governance cannot choose the branch or issue a movement request on the
implementation's behalf.

For example, a recovery decision may require a particular unit to be idle and its
inspection to have succeeded. Both observations must qualify for the intended unit
at the required boundary.

| What the decision needs                                                  | Evidence that answers the question                                                                                                                                            |
|--------------------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Does this Machine declare a particular move from `Recovering` to `Idle`? | Match the exact Transition's membership to its directed endpoints (ADR-0091 Section 16.3 and ADR-0090 Section 10.1). This establishes no permission for a particular request. |
| Is this Application currently in `Idle`?                                 | A qualified observation for that Application at the required boundary (ADR-0089 Sections 10.2 and 10.7).                                                                      |
| Did it arrive there from `Recovering`?                                   | The established movement and its target for this visit. Permission alone cannot distinguish it from a return from `Preparing` (ADR-0091 Section 15.3).                        |
| Was the requested Transition permitted?                                  | Use the Transition judgment for this request. Permission alone cannot establish arrival (ADR-0090 Sections 8.4 and 10.2).                                                     |
| Did State refuse the request because the source State differed?          | Use the State judgment. There is no separate Transition refusal (ADR-0090 Section 8.4).                                                                                       |
| Did the requested movement end unsuccessfully?                           | Use the `Unsuccessful` outcome and its attribution under ADR-0090 Section 10.2. Neither non-entry nor an indeterminate outcome establishes it.                                |

Use the permitted observation of the established source material. A successful State
test need not create a new Fact or occurrence. An unavailable observation cannot supply
a negative test result.

An observation alone triggers no change. Governance applies its Decision Law to
select a response. A Binding change cannot establish a State or grant movement
permission. Where both laws admit the dependency, a later movement may rely on an
established Governance result. The movement still proceeds under its own judgments
without a second Governance veto.

Under ADR-0091 Section 8, two Flows selecting the same Machine still have different
Applications. Their shared order number cannot establish a common current State. A
retained movement can support a lawful historical question without extending the
Application's lifetime. Section 9.3 records the open question of an operating condition
shared across Flows.

### 4.18. Governance Is Not an Operation-Level Judgment Slot

The former model in which Governance returned a general `Permit` or `Refuse` at every
Operation is withdrawn. Governance judgments occur at the boundaries specified above.
An application that requires a Binding can fail to establish before any Operation runs.

A new control over Interface use needs its own declared effect and a lawful way to
expose that effect. It cannot be introduced by inserting a hidden `canContinue` check
into every Pipeline.

### 4.19. Governance Version

One Governance Version fixes the complete meaning of the definition.

| Part of the definition | What the Version fixes                                                   |
|------------------------|--------------------------------------------------------------------------|
| Decision               | Required Basis and the law that determines the response                  |
| Scope                  | The governed coordinates and their declared relations                    |
| Selection              | Exact Policy targets and the constraints on complete arrangements        |
| Arbitration            | The law for resolving competing Decisions                                |
| Change                 | Each declared law for succession, termination and the boundary of effect |

Suppose `Governance / G2` targets `Payment.Normal / N4` and `Payment.Emergency / E7`.
Publishing `N5` or `E8` cannot retarget `G2`. Selecting `N5` in place of `N4` changes
the definition and requires a new Governance Version. Reusing `G2` for that change is a
Version conflict and must fail compilation.

A change to the meaning of a selected World requires the corresponding Policy revision
under ADR-0054. Selecting the revised target and replacing a live Binding are separate
decisions. A new Version alone cannot change the applicability already established for
a use.

Independently attributable coordinates belong to the enclosing Governance Version.
Neither a law element nor an occurrence gains a separate Contract Version. Equal local
content under `G2` and `G3` retains distinct versioned identity. Any compatibility
claim requires an explicit owning law.

## 5. Frontend and Resolution

### 5.1. Policy World References

Resolve each authored Policy symbol to one exact Policy Authority and Version. A
frontend may allow omission of a repeated Version token where another declaration fixes
the target unambiguously.

A floating target such as `latest`, `current` or a Version range is illegal. A
preferred deployment or the nearest declaration cannot break a tie. An implementation
class or registry entry cannot identify a Policy.

### 5.2. No Governance-Owned World Declaration

The frontend must reject a Governance declaration that supplies the contents of a
World. For example, placing `EmergencyCancelBudget` inside a Governance alternative for
`Order.cancel` would let that alternative change the response without a Policy
revision.

This trace follows the emergency response from Section 4.11. It uses the local labels
in ADR-0054 Sections 4–6.

```text
Policy resolution
    Order.Emergency / E7
    cancel Budget binding candidate    B25

Established Policy response
    World                             W2
    request                           Order.cancel
    Operation                         D3
    Budget use                        U25

Governance decision for Order
    selected World                    W2
    resulting Governance Binding      GBind2

Actual use after the change
    Interaction                       F17
    applicable Governance Binding     GBind2
    applied response                  W2, Order.cancel, D3
```

In this example `F17` is use B. The compiler can follow the established response to
`U25` without using the candidate `B25` as live authority. If Admission refuses the
input after this application, attribution to `W2` remains even though no Operation
Occurrence follows.

### 5.3. Scope Is Not Source Containment

Resolve the explicit domain relation or grouping in Section 4.5. Nesting a declaration
in an Interface may aid reading but cannot supply the relation. The same restriction
rules out an implicit Scope derived from the call stack or deployment topology.

A request payload cannot create Scope membership. Any distinction it supplies must
already have a declared meaning for the use.

The compiler may compute expanded membership and an index of overlaps. A user need not
author edges for relationships already entailed by a complete arrangement. Conversely,
observing that two services always run together does not authorize a new coordination
rule.

### 5.4. Canonical Governance Material

Use one flat semantic domain per Governance Authority and Version. Make independently
distinguishable subjects addressable within that domain. A Decision Law and its
individual determining elements need different coordinates. The same applies to
Arbitration. Each required Basis entry needs a stable coordinate for its own role.

Coordinates must remain stable within the Version. Source lines and declaration
positions cannot serve as those coordinates. A separate coordinate for a change law is
warranted only if its final meaning requires independent reference or attribution.

| Material                | Comparison required of a consumer                                                                                        |
|-------------------------|--------------------------------------------------------------------------------------------------------------------------|
| Complete Decision Basis | Preserve the applicable requirements and their qualified evidence. Equal payloads alone do not establish the same Basis. |
| Selection               | Compare the full part-to-World relation in Section 4.6.                                                                  |
| Decision Outcome        | Distinguish `No Selection` from each complete Selection.                                                                 |
| Arbitration input       | Compare the resolution boundary and complete unordered set of exact Decision occurrences.                                |
| Arbitration Outcome     | Distinguish `No Resolution` from each Resolved Selection.                                                                |

These values have no independent Contract authority. The Canonical Contract World
preserves the occurrence relations in Section 4.13. Definition and Occurrence
References retain the meanings in ADR-0063. No separate category of canonical reference
is needed. A physical index can preserve a relation without embedding the referenced
material. No Contract object has to own a list of its producers or consumers.

**Before establishment.** Preserve repeated entries and conflicting candidates until
the owning judgment has enough information to judge them. In particular, overwriting
one duplicate part with another can turn an illegal Selection into an apparently valid
one. The HIR Seal cannot make competing targets legal (ADR-0071 Section 4.8).

**After establishment.** A consumer must be able to distinguish equal values from
distinct occurrences. The compiler may share immutable representation across Versions.
Neither a shared handle nor a matching fingerprint establishes semantic identity or
current applicability.

### 5.5. Establishment Dependencies

Once Composition resolves the semantic connections, an implicit source of authority or
a cycle in establishment must fail compilation. This includes indirect cycles. For
example, a Decision cannot require the outcome of the very `submit` whose governing
World that Decision must establish. An earlier completed assessment can qualify for a
later decision if its use remains lawful.

Governance uses a flat manifest. Contract inheritance and recursive composition are
illegal. Following a chain of callbacks or invoking higher-order Contracts cannot
discover missing meaning. Computing a fixed point does not make a circular dependency
valid.

A dependency graph derived for verification can be rebuilt without changing a single
declaration. CRI may prepare a qualified compiler observation under ADR-0077 Section
14.5. It cannot choose the applicable World. The same limit applies to graphs used to
plan execution or invalidate analysis.

## 6. Verification Boundary

Verify each claim at the point where the required information exists. The checks below
specify what a consumer must distinguish. They do not prescribe passes or require
static knowledge of future occurrences.

| Boundary    | Required distinction                                                                                       |
|-------------|------------------------------------------------------------------------------------------------------------|
| Definition  | An impossible required configuration differs from a valid decision that sometimes makes no selection.      |
| Composition | Unknown membership differs from an established exclusion. Resolve the scope of every required observation. |
| Decision    | Missing evidence prevents judgment. Evidence of an adverse condition may permit a complete response.       |
| Arbitration | A missing contender leaves the input incomplete. An established `No Resolution` requires a complete input. |
| Binding     | Agreement among Decisions can support one Binding. Two applicable Bindings still violate singularity.      |
| Change      | Validate the predecessor relation independently of the later boundary of effect.                           |
| Actual use  | Check the response and its use-specific relations even when the underlying Operation is shared.            |

**Failure attribution.** An absent required Binding prevents the dependent application
from establishing. It supplies no Failure result by itself. The owning Failure law
determines whether that condition triggers a Failure. If a required realization has
entered and fails to complete after Governance has established the emergency response,
ADR-0057 Section 4.6 assigns a Realization Failure. The decision remains intact.

Diagnostic consumers must distinguish a judgment that did not enter from one that
reached an explicit outcome. They may use the direct relations in Section 4.13 only
within the source's disclosure rules. Access to a decision does not grant access to
every underlying record.

## 7. Contract and Implementation Boundary

**The user defines what the assembled machine owes.** Kontrakt provides the Interface
and verifies the selected obligations. The application chooses how to call the
Interfaces and owns any external effects it performs. Governance gives those calls no
implicit workflow.

| Change                                                                | Required treatment                                                                                                                      |
|-----------------------------------------------------------------------|-----------------------------------------------------------------------------------------------------------------------------------------|
| Replace an implementation while preserving every promised observation | Handle implementation selection and admission through realization, including DI (ADR-0063 Appendix A.17).                               |
| Change a promised inspection accuracy                                 | Establish a response that meets the Interface promise before Governance can select it. Registration priority cannot change the promise. |
| Require two independently qualified inspection paths                  | Declare what independence means and obtain evidence for it. Two instances alone prove no independence.                                  |
| Change how a response reaches a caller                                | Preserve the applicable Binding and every required observation across the new implementation.                                           |

**What Kontrakt handles internally.** A backend may memoize a Decision or pin a
representation for the lifetime of a use. The compiler can share resolution and
lowering machinery with other Contracts without turning Governance into another
Contract Pipeline. These choices require no new user parameters. An author need not
supply a lock, generation number or storage handle in an Input or Fact. The same
applies to Operation signatures and Output.

**What a backend must prove.** A successful Contract judgment identifies the required
response. The backend must separately determine whether it can deliver that response
faithfully. It cannot weaken a condition to fit local resources. If `W2` applies and a
node lacks the Budget for `U25`, the node cannot borrow `U11` or interpret the gap as
`budget none`. The missing relation prevents the affected step. Section 6 governs any
resulting failure claim.

## 8. Relationship to Whole Machine and Concurrency

An explicit cooperation can be the governed application of a Scope. That relation
promises only the declared coordination. Under ADR-0055 Section 3.4 it creates no
implicit wait between Pipelines. It cannot turn separately admitted Flows into stages
of one mutable Flow. Coordinating Policy choices neither starts the participating
Flows nor determines their execution order. A joint choice alone requires no parallel
execution and supplies no authority to merge results.

For example, a customer submits an order and later makes a payment. A shared
configuration at the two call sites establishes neither a common purchase nor a joint
business outcome. If the user requires the same decision throughout one purchase, the
composition must identify the participating uses and the boundary of that purchase.
Publishing an order result does not transfer the original Binding to a later Flow.

**Concurrent changes.** Consider the three inspection services from Section 4.15. A and
B are available for production. C is already in maintenance. Two independent requests
each propose taking one of A and B out of production. Each would leave one service
available if judged alone. Accepting both would violate the declared minimum.

The change must preserve the required combination at the boundary where it takes
effect. An earlier check suffices only if its grounds still hold there. The requests
affect different parts, yet they can violate one obligation together. The declaration
concerns selected responses. A promise about actual equipment availability would need
additional qualified evidence.

### 8.1. Backend World-Replacement Problem

A correctness baseline can defer new applications at the affected boundary until
earlier uses finish. The backend then realizes the Binding Transition and opens the
boundary to later work. This strategy is valid where the declared obligations allow the
pause.

The target is a multi-version implementation that can switch without a global pause.
Earlier uses may retain their prior image while new ones acquire the successor.
Physical generations may even mix internally if each application observes one complete
Binding and every declared cross-application constraint still holds.

| Candidate mechanism                            | What remains to be shown                                                                                           |
|------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Immutable images prepared before publication   | Every required part is available at the promised boundary. Independent publication cannot expose a partial change. |
| MVCC-style pinning                             | The pinned view covers the whole governed application.                                                             |
| RCU-style reclamation                          | Earlier readers can finish safely. A grace period alone supplies no coherent multi-part view.                      |
| Incremental rebuilding with structural sharing | All affected observations remain valid, including evidence that no additional member or contender exists.          |

Neither distributed execution nor a particular controller architecture is required. A
local backend can implement a change without a transaction manager. The backend may
replace its synchronization strategy. A successful atomic write can publish an already
determined change but cannot choose a legal successor. An implementation publication
revision is independent of a Contract Version.

Old storage may be reclaimed only when it is no longer needed for faithful realization.
The semantic boundary for new uses alone does not prove this. Retaining old storage
also confers no right to start new work with it.

## 9. Contract and Implementation Decisions

### 9.1. Decisions Made Here

Use the following test when a new feature is proposed for a group. First describe an
observable violation that would still be possible if each member satisfied its own
Contract. Identify the actual uses to which the new obligation would apply. If an
existing authority already settles the question, consume its result.

| Requirement                                                                      | Disposition                                                                      |
|----------------------------------------------------------------------------------|----------------------------------------------------------------------------------|
| Keep the selected order and payment responses consistent for a declared purchase | Govern the complete arrangement under Section 4.15.                              |
| Preserve cancellation while restricting submission                               | Select a Policy with that response under Section 4.16.                           |
| Keep a particular worker or use a particular lock                                | Leave the mechanism to realization when all required observations are preserved. |
| Prevent new work across several Interfaces independently of their Policy choices | A distinct effect on new use needs the additional law considered below.          |

### 9.2. Controls on a Group of Interfaces

**Proposed extensions.** The following requirements describe the effects that would
justify additional controls. They do not introduce a new judgment slot or make the
controls mandatory. Their authoring surface and, where indicated, their owning Contract
remain open.

**Suspension and resumption**

A declaration would need to identify which new uses it excludes and what the caller can
lawfully observe. A handle acquired before suspension must offer no bypass for a later
use within the restriction. The public result must be defined before this control can
apply to a static Interface or any other Interface lacking a suitable response.

| Claim                      | Evidence required before making it                                                           |
|----------------------------|----------------------------------------------------------------------------------------------|
| New use is suspended       | The restriction is effective at the named acquisition boundary for the entire claimed Scope. |
| Earlier work has drained   | All earlier uses covered by that obligation have ended.                                      |
| Interruption was requested | The request was issued for the intended work. This does not establish termination.           |
| Interruption completed     | Each required participant has established completion at a boundary it controls.              |

Unless application at each required site is established, the machine cannot claim
complete suspension. A local stop cannot cancel an already committed external effect.

**Independent reasons to restrict use.** Suppose both a maintenance hold and a payment
fault exclude new purchases. Releasing the maintenance hold must leave the fault
restriction in force. A delayed release for a previous maintenance period must not
clear a later hold. The two obligations are compatible. Choosing a winner between them
would be an error. Clearing the last reason can permit a return check. It does not
supply a required inspection or approval.

**Controlled change.** A business may freeze changes during settlement or require a
qualified replacement before retiring the last usable path. A trial on one declared
subset cannot authorize a wider rollout without the required evidence. How to express
these obligations remains open.

**Other candidates**

| Candidate         | Additional question the Scope cannot answer                                                                                                        |
|-------------------|----------------------------------------------------------------------------------------------------------------------------------------------------|
| Transaction       | Which effects participate in one outcome, and where can each participant actually make it final? A joint Policy choice commits no external effect. |
| Retry             | Which attempts belong to the same work? A new Flow alone proves neither safe repetition nor entitlement to a renewed allowance.                    |
| Failure isolation | Which other uses must remain independent of this failure? A dependency graph alone cannot set the boundary.                                        |
| Circuit breaker   | Which failures contribute to one restriction? Define the permitted trial and the evidence for reopening.                                           |

The ownership of these effects is unresolved. A control that operates without choosing
Policy would require explicit alignment with *What Contract Is* Section 12.2. No shared
time budget is introduced here.

### 9.3. Operating State across Flows

An equipment fault can outlive the inspection that detected it. The decision may use a
qualified assessment from the authority that tracks the equipment. That is sufficient
when Governance only needs evidence about the equipment.

A different requirement arises if Kontrakt must itself enforce which movements remain
legal across several Flows. Before extending Machine Application beyond ADR-0091
Section 8, the Whole Machine review must address the following questions with the
State-Machine Contracts.

- Which operating subject persists when an individual Flow ends?
- Which uses can observe or request a movement for that subject?
- How do concurrent requests establish a single authoritative condition?
- What evidence preserves continuity across restart or a change of World?

This ADR creates no shared Machine Application. A reusable control may need internal
state to implement a promise. Expose a movement as a Contract obligation only when
users can rely on the restriction it places on subsequent action.

### 9.4. Deferred Design and Alignment

| Owner                    | Remaining decision                                                                                                                                                                                                                         |
|--------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Whole Machine (ADR-0055) | Identify which uses participate across Cores and what information may cross their boundaries. Resolve obligations at points where work proceeds in parallel or results come together. Include the case in Section 9.3.                     |
| Governance and IDL       | Specify the flat `.kontrakt` form of Scope and Policy references. Include existing domains and new multi-part groups.                                                                                                                      |
| Governance frontend      | Define Basis declarations and the finite languages for decision and arbitration. Specify how complete arrangements and their constraints are written.                                                                                      |
| Governance frontend      | Define Binding and the forms for Replacement and Withdrawal. Specify the Binding Transition law and how its boundary is expressed.                                                                                                         |
| Governance and Policy    | Decide whether a build may explicitly fix a named Policy without dynamic Governance (ADR-0054 Section 7).                                                                                                                                  |
| HIR and Establishment    | Specify the complete Candidate and its observable protocol. Set the Seal boundary and the handoff to the owning judgments.                                                                                                                 |
| Canonical representation | Define lowering and byte encoding for each semantic relation, including unordered arrangements and the boundary of effect. Decide compact representations of Definition and Occurrence targets.                                            |
| Verification             | Specify the checking architecture and independent verification procedures.                                                                                                                                                                 |
| Failure and Diagnostics  | Map missing evidence and unestablished occurrences to appropriate diagnostics. Specify Failure triggers and codes for the outcomes in Sections 4.4 and 4.7–4.12. Define what the user can learn when the required grounds are unavailable. |
| Public control API       | Expose the agreed functions without requiring users to manage implementation handles. Resolve how restrictions are reported to callers.                                                                                                    |
| Backend                  | Compare existing frozen images and identity mechanisms with the candidates in Section 8.1. Resolve distributed preparation and safe coexistence before choosing a reclamation protocol.                                                    |
| V2 compiler              | Select the physical storage and query forms for incremental reuse. Preserve the distinctions in Section 5.4.                                                                                                                               |

After acceptance, reconcile earlier passages in *What Contract Is* and related ADRs
that treat Governance as an ordinary refusal authority, place World declarations in
Governance or derive Scope from an enclosing Interface.

## 10. Determinism and Verification Boundary

For the same resolved definition and exact application, the same complete applicable
evidence must produce the same result and attribution. Hold the relevant composition
fixed when comparing membership or overlap. For arbitration, keep the entire conflict
set and resolution boundary fixed. Neither synchronization order nor message arrival
can decide which result governs. For two competing requests, exercise both arrival
orders.

Use the following cases to compare an independent full calculation with a cached or
parallel one. Keep the declared history fixed. Vary the order of discovery and
completion. Compare the intermediate judgments as well as the final response. The full
V1 calculation must be independent of the index or cache under test.

| Case                                                                              | Required observation                                                                                                           |
|-----------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------------------|
| Two matching rules, same result                                                   | One Decision retains both law elements in either presentation order.                                                           |
| Two independent Decisions, same Selection                                         | Retain both occurrences. Where they govern the same boundary, establish one effective Binding.                                 |
| A previously absent contender becomes applicable                                  | Revalidate completeness before reusing the earlier Arbitration result. Equal winning responses do not prove equal attribution. |
| Three inspection services, two concurrent changes                                 | The resulting arrangement cannot violate the minimum in Section 8 even when each worker validated a different part.            |
| Two competing successors for one predecessor                                      | Neither may be established when both are supported at the same boundary. Reversing completion order cannot choose one.         |
| Two proposed boundaries for one established Withdrawal                            | Neither Binding Transition may be established. The Withdrawal itself remains established.                                      |
| A delayed change names an already superseded Binding                              | It cannot displace the established successor, even after a return to the original World.                                       |
| An observation belongs to another Machine Application                             | The matching State name cannot satisfy the required observation.                                                               |
| The Machine declares the requested Transition, but State refuses the source       | Preserve the membership and the State refusal. Neither establishes arrival or a separate Transition refusal.                   |
| Two replacements have the same observed peak, but only one incurs a Capacity Stop | The peak alone cannot distinguish them. A rule requiring the resulting Failure must use its exact attribution.                 |
| Only the diagnostic rendering changes                                             | With the same established evidence, the Policy choice stays the same.                                                          |
| A worker resumes the earlier cancellation in Section 4.11                         | It must still observe `U11`. A read of `U25` is a violation even if both public results agree.                                 |
| A local image lacks a required relation after deployment                          | Preserve the decision and report only the failure or missing evidence the owning law establishes.                              |

For V2 reuse, validate the dependencies that supported both positive and negative
answers under ADR-0075 Sections 8–9. A membership change can invalidate a prior
exclusion. For example, adding a payment role and a rule for that role in the same
revision creates a match absent from both old lookups. Reuse must account for their
combined effect.