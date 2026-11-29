# ADR-0069: Invariant Contract, Fact-Local Standing Integrity Law, Deterministic Judgment, and Establishment Gate

## Status

Accepted

## Date

2026-09-01

## Extracted From

ADR-0049: Flow Contract Processing — Fact, Invariant, Publication, and Output Presentation

## Related

- `../../../../the-most-important-thing/what-contract-is.md`
- ADR-0068: Fact Contract
- ADR-0067: Lowering Contract
- ADR-0063: Contract Establishment, Identity, Applicability, and Composition
- ADR-0050: State, State Transition, Explicit State Machine Manifest, and the State-Machine Axis
- ADR-0049: Core Fact Establishment, Change Proposal, Bound Fact Authority, and Outward Handoff
- ADR-0048: Inbound Airlock Composition, Boundary Refinement, and Core Entry

---

## 1. Context

Fact declares immutable information. Invariant declares the standing integrity law that the information must
satisfy to hold authority inside the Contract Core. The two Contracts remain independent.

Each Invariant Definition requires one exact Versioned Fact Definition (Section 5.2). The IDL selects its
application in the enclosing Core (Section 4). Each judgment concerns one complete canonical Fact,
regardless of its formation path. A Composite may be judged as a whole, and its actual Atomic constituents
receive their expressly selected unary laws under ADR-0068 Section 16.

Every lawfully established Fact satisfies the Invariants applicable to its establishment. Kontrakt must
preserve this guarantee for the same immutable information under the applicable authority and validity laws;
repeated validation is not required.

Invariant owns only Fact-local integrity. It does not own Admission or the obligations of an Operation,
including result formation and the algorithm that produces its result. Implementation-specific validation
does not constitute an Invariant Contract. Fact Sameness and the other Contract authorities retain their
independent responsibilities (Sections 11–12, 15 and 17).

---

## 2. Problem

Without an explicit Invariant Contract, standing Fact integrity can become dependent on
implementation-specific validation. It can also be confused with obligations that belong to other Contracts.

Invariant must be completely judgeable from one complete canonical Fact. Acquiring information outside that
subject would turn it into an implicit query and computation engine. This restriction does not limit
calculations over the subject's own structure, including its Atomic constituents and collections. Sections
10–15 define the observation and authority boundaries.

---

## 3. Decision Drivers

The enclosing interface selects the standing law through its Fact row in the IDL (Section 4). An Operation
cannot select, own, repeat or bypass it.

The author declares the Fact required by the judgment, not an execution context. Invariant grants no factual
meaning or authority to change the subject. Its independence from other Contracts follows Sections 10–12, 15
and 17.

The law must be total, deterministic and terminating, with its complete meaning refinable into
Kontrakt-owned material. Host execution is not Contract authority. Optimization must preserve the law, its
exact attribution, the deterministic outcome and the indivisible establishment boundary (Sections 14, 16 and
20).

---

## 4. Interface-Level Invariant Selection

Facts and Invariants share the enclosing interface's explicit Core scope under ADR-0046 Section 12 and ADR-0047
Sections 4.6 and 6. The `facts : invariants` block selects the complete Fact vocabulary and the applicable standing
laws (ADR-0068 Section 8).

```text
interface AccountService {
    facts : invariants {
        DepositOperationInput : PositiveDepositAmount
        DepositRecorded
        AccountOpened : ValidOpenedAccount
        Balance : NonNegativeBalance, ValidBalanceAccountId
        WithdrawalRecorded : PositiveWithdrawalAmount
        AccountClosed
    }

    operation deposit(...)
    operation withdraw(...)
    operation close(...)
}
```

Each row selects one exact Fact Definition. The optional colon and comma-separated list select its
Invariants; a row without a list selects none. The example shows all three cases: no Invariant, one
Invariant and several Invariants. Neither row nor list order determines judgment order. No separate Fact
vocabulary class or Invariant catalog is required or admitted.

An Invariant may be selected in several Interfaces, but only for the exact Versioned Fact Definition it
requires. Sharing an authoring block neither composes Definitions nor transfers authority. Invariant
selection remains outside Fact Binding meaning (ADR-0068 Section 19.4).

The IDL declares an association, not its legality. Each selection relates one exact Invariant Definition to
the exact Fact selection in the enclosing Interface (Section 19.5). The Fact must match the Definition
required by the Invariant. Composition judges the complete direct selection and, for a Composite, the
applicable constituent selections (Section 19.9).

Repeating the same exact Versioned Invariant for one Fact is unlawful. So is selecting it for a different
Fact Kind or Version. Independently identified Invariants with equal meaning are not duplicates; established
redundancy is diagnosed under Section 5.4.

Selection is explicit. Neither source resemblance nor host mechanisms can add an Invariant implicitly.
Resolution and judgment follow Section 19.9.

Every selected standing law applies whenever complete canonical candidate material of its exact Fact
Definition is eligible for authority in the applicable Core. For a Composite, the selected unary laws also
apply to actual Atomic constituents without independently establishing them (ADR-0068 Section 16).
Operations neither repeat these declarations in their manifests nor bypass them by omitting a slot.

---

## 5. One Flat Invariant Contract

### 5.1. Declaration and Judgment Composition

One selectable Java or Kotlin class declares one flat Invariant Contract (ADR-0065 Section 5.2). The author
may use a single Boolean method or several independent Boolean conditions. All independent conditions form
one conjunction and one judgment. Exact-target helpers, including Boolean and non-Boolean computations,
contribute only where called; they do not add independent conditions.

The model requires no privileged root method, annotation, marker interface or additional IDL method
selection. Resolved declarations and calls distinguish conditions from helpers; method names, visibility and
source order establish neither that distinction nor authority. Getter and setter members of the selected
class are not admitted. Closed constants and local values may contribute under Section 13.

A source file may contain several declarations. Reuse requires explicit selection of the same declaration,
not inheritance, overriding or virtual specialization. Independently selected Invariants remain separate
Contracts even when their computations can be shared.

The source supplies frontend evidence. Kontrakt does not instantiate the class as a validator or retain its
receiver or host execution mechanics as Contract authority.

### 5.2. Required Factual Observations

Each independent condition declares exactly one non-null parameter of the nominal Fact it judges. Every
independent condition in the Invariant must require the same exact Versioned Fact Definition. The parameter
requires the complete Fact; it does not bind an independent runtime object. Optional Fact parameters, direct
collection requirements such as `List<Account>`, structural field parameters and parameterless independent
conditions are not admitted.

The frontend resolves the parameter and its member observations under the common Type and SDK laws. A type
alias is admissible only if it resolves to the exact required Fact. A generic or otherwise unresolved type
cannot substitute for it.

The parameter name binds the subject within the condition. It identifies neither a factual coordinate nor
another participant. Source attribution is distinct from the law's meaning, so renaming that preserves
resolved meaning does not change the requirement (Section 19.1).

For example, `positive(account: Account)` and `active(value: Account)` can be independent conditions of one
Invariant. Both observe the same complete Account in one application.

The Factual Observation Requirement Law preserves every declared requirement and its relation to the
condition. Equal requirements may share backing, and several conditions may share observations, without
losing declaration multiplicity. Differing resolved requirements remain distinct for the owning judgment
rather than being replaced by an inferred common type or intersection. An independent condition cannot
introduce a second Fact parameter, even of the same Kind, or require a different Fact Definition.

Helpers do not declare additional factual requirements. They may receive several values, including
collections and Atomic constituents, through exact authored calls. All observations must originate in the
subject; derived values must follow the closed computation law of Section 13. This permits comparisons and
reductions within a Composite without making its constituents independent participants.

A legal application supplies the complete canonical material of the required Fact Definition. Neither a
matching name nor structural resemblance can substitute for it. Composition consumes the Fact producer's
semantic protocol without reconstructing its meaning inside Invariant (ADR-0068 Sections 19.5 and 19.11).

Observation compatibility must hold over the permitted domain (Section 19.9.3). Another independent
condition cannot supply an implicit guard (Section 5.3). Kontrakt must not supply missing information, infer
coordinate relations or convert or normalize the Fact implicitly to make judgment applicable (ADR-0068
Sections 5.1 and 6).

Even an unused Fact parameter remains a declared requirement. Section 5.4 governs its diagnostic;
eliminating a physical read or calculation does not erase its meaning.

The complete Fact requirement is distinct from the observations needed to compute the judgment. Nested reads
retain their resolved coordinate and constituent relations. Collection calculations preserve the relevant
membership, multiplicity, order and presence semantics under ADR-0068 Section 6 and the common Type and SDK
laws. Constituents do not become additional direct Fact coordinates, and neither the host carrier nor a
reference to the Core supplies another operand.

A narrower observation may suffice for computation or comparison, allowing shared reads and fine-grained
reuse when meaning and validity are preserved. It does not weaken the complete requirement or permit
incomplete candidates to enter judgment (Sections 10 and 16).

### 5.3. Independent Conditions and Authored Evaluation

The resolved Source operation determines evaluation within each condition. A short-circuit guard may
establish the domain of a later partial operation; eager conjunction does not establish the same dependency.
Independent conditions and independently selected Invariants supply no implicit guards to one another. Each
must satisfy the applicable completion law. Optimization follows Section 14.

### 5.4. Integrity Law Legality and Declaration Diagnostics

Successful Definition Establishment requires the complete integrity law to be satisfiable over its
observation domain. Section 19.3 governs the separate obligation for the combined selection. Neither
replaces totality, determinism or termination (Section 14).

#### 5.4.1. Definition-Local Satisfiability

Definition-local satisfiability requires at least one lawful complete value of the required Fact for which
the integrity judgment is true. The analysis must respect its nominal requirement, including unused
declarations and the constituent and collection relations of Section 5.2. Observations of the same value
cannot become independent variables, and a structurally similar Fact cannot substitute for the required
Definition.

The domain consists of all complete values permitted by the exact required Fact Definition, including its
constituent Definitions and resolved value laws. It excludes restrictions arising from selection, formation,
Operation reachability or observed values. Joint Satisfiability uses this same domain but judges a different
set of obligations (Section 19.3).

The compiler may establish existence through an independently verified admissible witness and complete
judgment, or another sound argument. A narrow analysis may omit unobserved coordinates only if it accounts
for lawful completion of the Fact. No actual Fact occurrence is required. Section 5.4.2 governs
approximations and inconclusive results.

#### 5.4.2. Analysis Conclusions and Legality

Satisfiability analysis has three relevant conclusions:

| Conclusion                   | Consequence                                                                            |
|------------------------------|----------------------------------------------------------------------------------------|
| Satisfiability established   | The satisfiability prerequisite is met; all other owning obligations still apply.      |
| Unsatisfiability established | The law is inadmissible and must produce a compilation error.                          |
| Neither established          | The prerequisite remains unmet; the Definition or application must not be established. |

An explicitly false law or a proved contradiction within or between conditions is inadmissible once
unsatisfiability is established. Failure to find a witness is not evidence of unsatisfiability.
Inconclusive, unsupported or interrupted analysis retains compiler attribution under ADR-0074 and ADR-0075;
it establishes neither a Contract violation nor a runtime refusal. Analysis supplies evidence to the owning
judgment, not Definition authority (Sections 19.7–19.9).

Analysis must preserve the resolved calculation and value meaning. For example, mathematical integers cannot
replace fixed-width arithmetic when overflow changes the result.

An approximation is admissible only if its conclusion is sound for the legal domain and judgment:

- Unsatisfiability of a sound over-approximation of satisfying assignments may establish actual unsatisfiability.
- A witness from a restricted domain may establish satisfiability if it is legal and its complete judgment is verified.

A model in an enlarged domain or failure to find a witness in a restricted search does not alone justify the
corresponding conclusion about the actual law.

#### 5.4.3. Declaration Diagnostics

Kontrakt must diagnose established semantic redundancy, subsumption, tautologies and other unnecessary or
ineffective declarations at compile time. These relations concern the exact judgment domain, not textual
resemblance:

- **Tautology:** a condition holds throughout the legal domain.
- **Subsumption:** satisfying one condition entails another.
- **Redundancy:** a condition adds no restriction to the conjunction.

An explicitly true law imposes no restriction. The compiler must explain this and guide removal or
correction. Unused declared observations must also be diagnosed without weakening Section 5.2.

These diagnostic relations need not be discovered exhaustively for Establishment. Failure to establish an
additional redundancy or tautology does not block an otherwise lawful Definition or application. An
established relation must still be diagnosed, and it does not authorize silent removal of a condition or
requirement.

For example, where `Amount.value` has the resolved `Int` meaning, the following independent conditions express the
same restriction:

```kotlin
class ValidAmount {

    fun belowOne(amount: Amount): Boolean =
        amount.value < 1

    fun nonPositive(amount: Amount): Boolean =
        amount.value <= 0
}
```

The diagnostic must explain the equivalence in this integer domain and guide review of the redundant
declaration. Similar source expressions do not establish the same conclusion in another domain. Analysis
must preserve the resolved value, arithmetic, evaluation and completion semantics (Sections 13–14).

Diagnostics must identify the relevant declarations, explain the established relation and its consequences,
and give useful guidance for correction. They include relevant source locations and the determining value
domain where applicable. The compiler must not infer the intended correction or silently remove a condition,
selection or independent authority. ADR-0060 and ADR-0061 govern diagnostic realization without prescribing
an analysis algorithm or format here.

#### 5.4.4. Analysis Realization and Reuse

Analysis techniques, evidence and resource limits are compiler-owned, not Definition determinants. Analysis
products may be retained under their own validity laws; the choice or availability of a solver does not
define Invariant meaning.

Analysis follows the compiler's determinism and result-attribution laws. A fixed configuration may use
reproducible work limits. Elapsed-time limits may interrupt work but cannot establish semantic conclusions.
Resource exhaustion and unsupported analysis retain compiler attribution; worker completion order cannot
determine Contract legality.

An owning judgment requires qualified justification for the actual resolved law and domain. The analysis and
verification owners supply it under ADR-0075; the encoding must preserve the meaning needed for the
conclusion.

A SAT witness must be admissible and its complete judgment verified. In joint analysis, a partial assignment
must also extend to a complete lawful Fact. An UNSAT conclusion requires a sound argument covering the
entire legal domain. A solver status, unsatisfiable core alone, unchecked assumption or unresolved proof
obligation is insufficient. Qualified verification methods may differ; no proof format or solver is
prescribed.

Reuse requires the exact determining meaning and applicable validity context. A retained witness may be
checked against a changed law and domain instead of repeating search, but previous validity alone proves
nothing about the change. UNSAT evidence and diagnostic conclusions also require current justification.
Assumptions and proof scope must survive reuse; an unchanged subset cannot validate an argument that depends
on changed material. The common product and preservation laws apply to clean, incremental and parallel
analysis.

Clean analysis may exhaust its resources where incremental analysis verifies a retained witness. This
difference in completion changes neither semantic truth nor the Establishment obligation. Neither path may
infer a negative conclusion from lack of evidence. Conflicting established conclusions for the same law and
domain indicate an analysis, interpretation or verification failure, not a choice to be made by scheduling.
The applicable compiler owner handles it under the common Result laws. The algorithm, evidence format and
persistence mechanism remain replaceable.

---

## 6. Example

A single Boolean condition may express the entire integrity law.

```kotlin
class NonNegativeBalance {

    fun preserved(balance: Balance): Boolean =
        balance.amountMinor >= 0L
}
```

This law is one of the two Invariants selected for `Balance` in Section 4. It observes `amountMinor` in each
complete candidate of the required Versioned Definition without acquiring additional information or
exercising formation or movement authority.

Coordinate ordering may be declared in either supported source language:

```kotlin
class ValidPeriod {

    fun preserved(period: ReservationPeriod): Boolean =
        period.startEpochMillis <= period.endEpochMillis
}
```

```java
public final class ValidPeriod {
    public boolean preserved(ReservationPeriod period) {
        return period.startEpochMillis() <= period.endEpochMillis();
    }
}
```

These are alternative source forms, not two selections of the same declaration. The Kotlin or Java class must resolve
exactly under the IDL selection and the applicable source profile.

```text
facts : invariants {
    ReservationPeriod : ValidPeriod
    MaintenancePeriod
}
```

Arithmetic coherence may compare explicit coordinates already present in one Fact:

```kotlin
class ValidAmountBreakdown {

    fun preserved(amount: AmountBreakdown): Boolean =
        amount.totalMinor == amount.principalMinor + amount.feeMinor
}
```

The arithmetic retains its exact qualified Source meaning; the example does not replace fixed-width arithmetic with
mathematical integer arithmetic.

Several independent conditions may contribute to the same law, including conditions that use exact-target helpers:

```kotlin
class ValidRange {

    fun ordered(range: MemoryRange): Boolean =
        range.min <= range.max

    fun nonNegative(value: MemoryRange): Boolean =
        isNonNegative(value.min)

    private fun isNonNegative(value: Long): Boolean =
        value >= 0L
}
```

The two independent conditions form one integrity judgment over the same MemoryRange. The helper contributes only
where called. The following selection shows the separate selection of another Invariant for that Fact:

```text
facts : invariants {
    MemoryRange : ValidRange, ValidAlignment
    IndexRange
}
```

Each application requires a legal association with the exact required Fact Definition and obtains all its observations
from one complete material of that Definition.

---

## 7. Intra-Fact Integrity Functions

Invariant judges the integrity of explicit factual material. Representative laws are:

- **Value-domain integrity:** confines a factual value to its declared domain or range.
- **Coordinate ordering:** relates explicit positions or bounds inside the same Fact.
- **Arithmetic coherence:** expresses an exact relation among factual quantities already contained by that Fact.
- **Coordinate compatibility:** requires individually admitted factual values to form an allowed combination.
- **Conditional presence and absence:** requires an explicit coordinate to be present or absent under another
  explicit factual condition.
- **Finite-alternative coherence:** keeps the selected alternative consistent with the explicit material carried by
  the same Fact.
- **Flag and bit compatibility:** constrains explicit factual flags or bits contained by that Fact.

These are examples, not an inventory of admitted values or operations. A law may also judge the
constituents, cardinality, order and relations of its subject's structured values, including the Atomic
constituents of a Composite. Section 13 governs the eligible source and calculation meanings. No such law
may acquire information outside the complete Fact.

---

## 8. No Redundant Fact Material for Invariant Convenience

Invariant preserves factual information that must exist. It does not justify adding a derived coordinate
merely to create a standing law. When one authoritative coordinate is sufficient, duplicating a calculable
value introduces unnecessary factual material and an unnecessary obligation.

---

## 9. Aggregate Meaning and Fact-Local Computation

Invariant may compare a Fact's declared aggregate or summary coordinates. It may also calculate a temporary
aggregate from a complete collection within that Fact under Section 13. The calculation establishes no new
factual coordinate.

For example, an explicitly declared total may be compared with a reduction of the Fact's own complete entries:

```kotlin
class ValidTotal {

    fun coherent(total: AmountTotal): Boolean =
        total.amounts.sum() == total.totalMinor
}
```

The example assumes completely interpreted, eligible Fact value meanings and qualified Source operations. It
judges coherence within the Fact, not the legality of its formation from external sources. Formation remains
with its owning law and replaceable realization.

A Composite may likewise compare the sum of its Account balances with a separate limit coordinate. A helper
may receive the collection, but the independent condition must require the Composite itself (Section 5.2).
No aggregation may acquire independent Facts or external or historical material.

```kotlin
data class Portfolio(
    val accounts: List<Account>,
    val totalLimit: Long,
)

class WithinLimit {
    fun preserved(portfolio: Portfolio): Boolean =
        total(portfolio.accounts) <= portfolio.totalLimit

    private fun total(accounts: List<Account>): Long =
        accounts.sumOf { it.balance }
}
```

Assume `Account` is an eligible Atomic Fact with a `Long` balance. The sum retains the qualified arithmetic meaning of
Section 13; the example neither grants additional SDK qualification nor introduces a wider arithmetic domain.

Independent Fact relations and aggregates belong to the Operation domain, not to a 1D Contract. Users
express them explicitly through Java or Kotlin declarations; the compiler interprets and analyzes them for
qualified verification and optimization. Detailed authoring, judgment and persistence boundaries remain
outside this ADR. This creates no Result Contract, and an ordinary calculation does not automatically
establish an obligation.

A declared scalar summary lowers as an ordinary canonical coordinate. Its aggregate meaning requires no
specialized IR node. Kontrakt must not synthesize factual material or a validator merely to expose
calculated values to Invariant (Section 8).

Without an independent factual declaration, calculated totals remain Operation Result Material, processing
material or implementation material according to their role.

---

## 10. Exactly One Fact

Each application judges exactly one complete Fact of its required Versioned Definition (Section 5.2). A
Composite's Atomic constituents and collections belong to that subject under ADR-0068; they are not
independent participants.

Independent conditions may not declare multiple Fact parameters or a direct collection of Facts, regardless
of its host representation. Qualified collection observations and helper parameters obtained from the
subject remain admissible. A lookup or indirect access cannot supply another independent Fact; constituent
material is not a live reference to an independently established Fact.

Shared coordinate names, types or values establish no implicit relation, lookup, existence obligation or
judgment scope. Kontrakt must not construct an implicit population or group from separately established
Facts for Invariant judgment, including by equal coordinates or graph traversal.

---

## 11. No Cross-Fact Standing Law

Invariant owns no standing law over independently established Facts. Cross-Fact comparison, aggregation and
other population, coexistence or historical integrity obligations remain outside its authority.

Section 9 places independent relations and aggregates in the Operation domain. It does not automatically
assign their obligations to another Contract. Their exact subject, scope and judgment ownership remain with
the applicable Operation and Composition design. Even an explicit cross-Fact relation is not an Invariant
standing law.

---

## 12. Fact Sameness and Coexistence Are Outside Invariant

Fact Sameness belongs to ADR-0068; Invariant neither restates nor rechecks it. Fact owns no declared
uniqueness or other restriction on coexistence of different Facts, and Invariant introduces none. Shared
values grant no supersession, replacement, currentness change or relationship between Facts.

The decisive test for an Invariant is:

```text
Can this law be judged completely from one complete canonical Fact,
including its own constituents, without acquiring information outside that subject?

yes:
    it may be an Invariant

no:
    it is not an Invariant
```

---

## 13. Admitted Source Expressions

Invariant is defined by its integrity law rather than Java or Kotlin spelling. It uses the ordinary
expressions and closed computations of ADR-0065 Sections 7–10 with lawful Fact observations in place of
Input observations. Sections 5, 10 and 15 impose its own boundary; the common laws supply calculation
meaning.

### 13.1. Common Interpretation

ADR-0079 governs resolution of the selected Source operation, and ADR-0084 supplies qualified
standard-library meaning. Value calculations follow ADR-0078 and ADR-0080–0082. The common expression laws
govern operator and control-flow evaluation; platform qualification and preservation follow ADR-0073.

Users write ordinary supported Java or Kotlin, including qualified standard-library calls. The frontend
preserves the exact Source-bound meaning, not a similar Kontrakt-defined operation. Invariant consumes
completed interpretation rather than owning another value or operation inventory. Source interpretation and
realization eligibility remain separate responsibilities.

### 13.2. Closed Judgment Computation

Closed computation follows ADR-0065 Sections 7.2–7.5. It may include finite control flow, exact-target
helpers and temporary calculations over structured values, including transformations, quantification and
reductions. A qualified lambda or method reference contributes through its exact invocation law without
escaping judgment or acquiring authority. A loop requires an established domain and completion; unproved
recursion or open-ended computation is unsupported under V1 coverage, not permanently prohibited source
syntax.

Fresh judgment-local state may be mutated under ADR-0065 Section 7.2, provided every relevant update is
resolved. It must neither mutate candidate, constituent or Definition material nor become shared or escape
judgment. Temporary value transformations do not establish formation or canonicalization authority or change
the information being judged.

Collection observations preserve the Fact-owned constituent meaning (ADR-0068 Sections 6.2–6.3). Host
representation must not invent order, membership or multiplicity distinctions. Temporary ordering and
reductions retain qualified Source semantics, including relevant tie behavior, evaluation and completion.
Side-effect freedom alone does not authorize reassociation or parallelization. Collection computation cannot
acquire another Fact.

### 13.3. Source Qualification

Qualification must resolve the exact callable and every relevant reachable behavior under ADR-0065 Sections
7.3 and 7.6, including implicit invocation and initialization effects. Compiling successfully or returning
`Boolean` is insufficient. Kontrakt does not execute user code or application initialization to discover
meaning. Closed constant initializers may contribute without executing the application; effectful
constructors and initializers are inadmissible even when unused. Pattern and regex operations follow the
same closure and finite-completion requirements (ADR-0065 Section 7.7).

The fully refined law supplies Invariant meaning. The common subsystems retain responsibility for qualifying
the source profile and callable.

---

## 14. Totality, Determinism, and Termination

Every Invariant declaration must be total, deterministic, and terminating over its legal observation domain. The
completion and deterministic evaluation rules of ADR-0065 Sections 7.5 and 10 apply to the integrity judgment.

A partial operation is admissible only with an established domain on every reaching path, an explicit
non-exceptional semantic result, or an exactly qualified authored handler that preserves the complete
judgment. Exceptional control retains its Source meaning; an unhandled exception is not an Invariant result.
Realization must preserve guards, mandatory evaluations and normal or abrupt completion. Independent
conditions provide no implicit guards (Section 5.3).

Numeric, text, temporal and ordering distinctions follow the resolved Source and semantic laws. Incidental
host behavior, including object identity and unspecified traversal order, cannot determine the Contract. If
a Source operation allows several outcomes, the common deterministic-refinement law requires a lawful
deterministic choice or indistinguishability under the complete judgment and mandatory observations. The
choice must not invent factual distinctions or acquire forbidden information.

Source is unsupported when its required semantics, closure or completion cannot be established. This is not
a runtime refusal. Finite computation need not have a fixed Definition-time step count; Budget, Capacity,
compiler safety and backend policy govern its resource limits.

Realization must preserve the law and exact factual observations under the applicable selection.
Optimization and reuse cannot substitute another candidate or World. Equal Boolean results alone are
insufficient: attribution and required Diagnostic Evidence must remain intact. Section 20 and the common
compiler verification laws govern transformations.

---

## 15. Forbidden Observation and Behavior

The judgment is closed over its declared observations and the eligible computation of Section 13. It must
not acquire information or exercise authority outside that boundary.

- **Operation or proposal material:** Operation Input or Result Material, implementation-local values, Change Proposal
  and candidate wrappers or overlays, including current/proposed pairs.
- **Other factual information:** independent Facts, live Fact references and hidden Fact contexts or populations. This
  does not exclude the subject's own constituents or lawful collection observations.
- **Other Contract authorities:** State, Transition, Policy, Budget, Capacity, Governance, Publication and Diagnostic
  material.
- **External information:** external data or services and ambient execution state, including time, randomness,
  environment and
  concurrency or transaction state.
- **Host mechanisms:** reflection, runtime discovery, proxy behavior, semantic object identity and unqualified host
  equality, hashing or ordering.
- **Changes to authoritative information:** Fact mutation (including through an alias), repair, authoritative
  normalization, replacement, removal, currentness change and State movement.
- **Unclosed behavior:** instance state, mutable globals, application initialization and behavior without established
  invocation, qualification or completion. Inheritance and override dispatch cannot supply authority. Open or escaping
  callbacks and closures, unproved recursion, open-ended work and unqualified exceptional control are forbidden.
- **Backend state:** internal processing or maintenance state, including evaluation plans.

Determinism in one backend does not make an implementation detail legal factual material. The closed local
computation of Section 13 does not acquire these observations or exercise these authorities. User logging,
metrics, tracing and event publication are external effects under ADR-0065 Section 8.

---

## 16. Change Proposal Judgment

The user does not declare or observe a Change Proposal.

Standing Invariant judgment applies at Core entry and result-side establishment. Lowering supplies complete
Fact Candidates, not Fact authority (ADR-0067 Section 17). When the complete Operation Contract causes
Kontrakt to form an internal Change Proposal, each proposed Fact is resolved independently by its declared
Kind and canonical factual material.

Kontrakt applies the Fact-owned judgments and every Invariant selected for the proposed Fact's exact
Versioned Definition (ADR-0068). For a Composite, this includes its own selected laws and the expressly
selected unary laws for every actual Atomic constituent (ADR-0068 Section 16).

Direct and constituent applications use the same law. Constituents are judged within the enclosing
candidate, not formed or established as separate Facts. Their selected unary laws apply even if the
Composite's own law does not read them. An empty collection contributes no constituent application.
Informational equality and multiplicity follow ADR-0068. Neither identical information nor shared factual
values alone justify refusal or remove an independent judgment.

Judgment and establishment must concern the same complete, stable information (ADR-0068 Section 5.1), even
during partial observation or parallel or asynchronous computation. Composition determines the indivisible
establishment boundary. Successful judgment alone grants neither Fact authority nor Operation participation.

Judgment–use correspondence preserves the exact application as well as the factual information. Equal
material in another candidate may allow shared computation but cannot transfer a judgment. This obligation
extends through shared backing and deferred physical materialization. Materialization may be deferred only
for information already determined, not to postpone its meaning until after judgment.

A proved violation in actual material required by compilation causes compilation failure under ADR-0068
Section 16 and the applicable Result law. Neither unresolved values nor inconclusive analysis establish such
a violation. Remaining lawful actual-value judgments must be realized.

The active boundary completes under ADR-0057 Section 4.3.3. One refusal does not suppress another
independently reachable judgment. Composition consumes each owning result and alone determines indivisible
establishment (ADR-0049). Success of integrity or movement grants no partial establishment. Results
established by other owners remain unchanged when the proposal fails. No new transaction or post-Crash
persistence guarantee is required.

New candidate establishment requires its own applicable judgments, irrespective of formation path or
equality with previously established information. Merely observing an Established Fact or using it in an
Operation creates no new application. Physical restoration is not new establishment when exact information,
authority and validity are preserved (ADR-0068 Section 5.3). Equal payload or backing identity alone is
insufficient. World and Governance retain selection and continuity authority; Invariant observes no ambient
Policy state.

```text
one complete internally formed Change Proposal
    -> each proposed Fact material
        -> resolved Fact kind and complete canonical factual material
        -> applicable Fact-owned judgments under ADR-0068
        -> every required direct and constituent Invariant application
            -> all preserved
                -> proposed Fact remains eligible for indivisible establishment
            -> any refused
                -> whole Change Proposal is refused
    -> every applicable State / Transition movement judgment
    -> only complete success permits indivisible establishment
```

The diagram expresses semantic dependencies, not physical execution order. Realization may fuse, reorder,
specialize or discharge computations only while preserving the law, proposal-level atomicity, refusal
attribution and deterministic outcome.

---

## 17. Relationship to State and Transition

Invariant judges one proposed Fact. It neither defines Fact changes nor verifies the Operation algorithm.
Comparing independent Facts and repairing refused information remain outside its authority.

State and Transition independently judge movement legality over the same internal Change Proposal. Neither authority
substitutes for the other. Only complete success under all required authorities permits establishment.

---

## 18. Cycles Are Not Invariant Violations

Structural Contract cycles are rejected by compiler validation before establishment, including recursive
composition and cyclic dependencies. A cyclic State Machine Manifest is rejected under its own movement law.
These are not Invariant violations.

Factual coordinates do not establish an implicit graph over separate Facts.

---

## 19. Definition-Time Law

Definition-time resolution follows ADR-0046 and ADR-0047. Source interpretation supplies the complete
integrity law and nominal requirement under Sections 5 and 13–15. The required Fact Definition belongs to
Invariant meaning; its IDL selection does not.

### 19.1. Definition Meaning and Semantic Equality

Two components determine the Invariant Definition meaning.

**Integrity Judgment Law**

Determines whether a candidate Fact satisfies the Invariant. The law preserves each independent condition
and its qualified computation, including closed constants, helper meaning and the operations that determine
the result. Evaluation and completion follow Sections 5.1, 5.3 and 13–14 rather than host invocation
mechanics. An established redundancy does not erase a declared condition (Section 5.4).

**Factual Observation Requirement Law**

Identifies the exact Versioned Fact required under Section 5.2, including its Authority, Version and
complete required factual meaning. Each declared requirement and its relation to the declaring condition
remain part of this determinant, even when the requirement does not affect the Boolean result.

Each determinant preserves its determining semantic basis under the owning law. Exact references may supply
completed producer-owned meaning; unresolved source or Type references cannot. Consulting another compiler
product creates no additional determinant.

The required Fact Definition and Version belong to the second determinant. The selecting Interface and IDL
association remain outside Definition meaning, as do source attribution, qualification and analysis
evidence, solver configuration and derived realizations. Required evidence remains available under its own
law.

Invariant owns Definition Meaning Equality. It requires equality of both complete determinants under their
owning laws. Common refinement may erase source-only names and declaration order where they do not determine
meaning. It must preserve meaningful authored evaluation and resolved observation bindings. Neither host
syntax nor IR representation prescribes semantic equality.

Equal Boolean results do not establish Definition Meaning Equality, even if equivalence is proved over the
entire domain. Two laws may impose the same restriction while differing in their declared conditions or
requirements. A sound optimization may share their computations without identifying their Definitions. A
fully resolved but unlawful declaration remains visible for its owning judgment, not repaired by refinement.

Definition Meaning Equality is distinct from reference and Version identity, application and result
equality, and current reuse validity. Interning and other physical sharing may accelerate these operations
but cannot establish the semantic relations in place of their owners.

### 19.2. Definition Identity and Version

ADR-0053 governs Authority continuity and Version. ADR-0063 governs Definition identity and references. Each
Invariant Authority owns one independently addressable Definition per Contract Version; the flat model
requires no additional Authority-Local Definition Coordinate.

```text
exact Invariant Contract Authority
+
exact Contract Version
    -> exact versioned Invariant Definition
```

Conditions, helpers and requirements own no independent Contract Versions. Candidates and Established
Definitions remain distinct under ADR-0063 and ADR-0071. Selecting the same required Fact in another
Interface does not change Definition identity; selection for another Fact is unlawful. Sections 19.5–19.6
and 19.11 define the corresponding protocols.

When Authority continues, a Contract-visible change to either determinant requires a new Invariant Version.
This includes a changed required Fact Authority or Version, even if the calculation is unchanged, and an
added explicit observation requirement, even if the result is unchanged. Merely adding a new Fact Version
does not change an Invariant that still requires the original Definition.

Source and realization changes need no new Version if canonical meaning is identical under ADR-0053.
Analysis evidence and strategy do not determine that meaning. Equal Definitions do not merge Authorities or
Versions; conflicts, renames and continuity follow ADR-0053 and ADR-0063.

### 19.3. Fact-Scoped Application and Joint Satisfiability

Composition judges the exact selected Fact association and its requirements. CRI prepares exact
producer-owned observations under ADR-0077 and Section 5.2 without selecting the law or judging
applicability or integrity. Kontrakt may derive stable Fact-kind and coordinate dependency indexes from
these selections and requirements. Those indexes have no Contract authority.

Joint Satisfiability concerns the entire integrity scope of one exact Fact selection. Over the domain of
Section 5.4.1, at least one complete value must lawfully supply every required observation and satisfy all
applicable laws.

For a Composite, the scope combines its directly selected laws with the unary laws selected for every exact
Atomic constituent Definition in the applicable vocabulary (ADR-0068 Section 16). Direct laws observe the
same complete Composite; constituent laws observe the complete Atomic material at each actual position.
These obligations must hold together. Pairwise checks, independent witnesses and arbitrary recombination of
constituent values cannot establish the joint law.

A permitted empty collection may supply a witness with no constituent applications. It does not remove the
Composite's own laws, required constituent Definition relations or the legality and completeness of
constituent selections. This holds even when no Invariant is directly selected for the Composite.

The complete scope cannot acquire authoritative application without established Joint Satisfiability.
Individual Definition SAT is insufficient. A proved joint contradiction makes the application inadmissible
and requires a compilation error even if every Definition is lawful in isolation.

For example, `amount > 0L` and `amount < 0L` may each be satisfiable over the same Fact domain, but their
joint selection is impossible. The two analyses concern distinct obligations.

Section 5.4 governs conclusions and diagnostics for the combined law. Established contradictions require
errors; established redundancy or subsumption requires explanation without silently deleting a selection.
Inconclusive analysis blocks application establishment but does not prove illegality. An incomplete
selection or requirement cannot supply an application result.

Joint analysis is separate from actual-candidate judgment (Section 16). Its evidence is a compiler product,
not Fact or Invariant Definition authority. Reuse requires the current factual domain, selected Definition
meanings and complete direct and constituent scope. Equal observed coordinates or a previously valid
individual witness cannot establish the changed joint law. A narrower observation may avoid unaffected
recomputation when its determinants remain valid; it does not replace complete applicability. Section 19.9
governs the owning Composition judgment.

### 19.4. Common HIR and Establishment Boundary

ADR-0071 governs Resolved HIR and Seal; ADR-0063 governs Establishment. Complete Candidates are not
established authority. Only established meaning may enter the Canonical Contract World under its owning law,
with legal consumption under ADR-0075. Host source mechanics must be erased before authority begins.

### 19.5. Typed Invariant HIR References and Selection

Invariant owns two Primary HIR Candidate kinds: the Definition Candidate and the IDL Binding Candidate. Their
reference domains under ADR-0071 are:

```text
InvariantDefinitionCandidateRef
InvariantIDLBindingCandidateRef
```

`InvariantDefinitionCandidateRef` identifies one exact current Definition Candidate. Its Authority and
resolved Version candidate coordinate follow Section 19.2. Equal meaning or shared backing does not identify
distinct Candidates. The common Resolution and Version laws govern conflicting identity claims.

`InvariantIDLBindingCandidateRef` designates one exact current Invariant selection occurrence. Each selection
expresses the following relation:

- The selecting `ContractInterfaceRef` and the Invariant role.
- The subject `FactIDLBindingCandidateRef`, identifying the Fact selection within that interface.
- The target `InvariantDefinitionCandidateRef`.

The subject is the exact Fact selection owned by Fact (ADR-0068 Section 19.3), not just its name or
Definition. Its owning Interface must match the selecting context; a similar Fact cannot repair a mismatched
reference. The Binding Candidate neither copies Definition meaning nor changes Fact Binding meaning. Context
recoverable through the subject need not be stored again.

Every selection occurrence remains distinct until judgment, including duplicates. The complete relation is
observed for one exact Fact Binding independently of list order. An unselected row expresses Explicit
Absence under Section 4; unresolved or unavailable selection does not. No third Primary Candidate is
introduced.

**Observation Requirement Selector**

The selector combines the exact `InvariantDefinitionCandidateRef` and the required
`FactDefinitionCandidateRef`. The latter is Fact-owned (ADR-0068 Section 19.3). Together they select the
complete requirement for that Fact within that Invariant, including all contributing declarations. They
cannot select another Fact or another Invariant's requirement. Direct member observations may use
`ResolvedFactCoordinateRef` under the applicable value laws.

A complete but unlawful Candidate may expose several required Facts. The selector preserves each distinction
without granting legality. Invariant owns the requirements, not Fact coordinates, and introduces no separate
Requirement, condition or helper Reference Domain. Source names, locations and physical ordinals do not
determine selector identity. Internal handles remain replaceable under ADR-0071.

### 19.6. Resolved Invariant HIR Candidate Protocol

Invariant specializes the read-only Resolved HIR Candidate Protocol of ADR-0071 using the reference domains in
Section 19.5 and the common and Fact-owned references that section identifies.

```text
Invariant Definition Candidate Projection
    exact InvariantDefinitionCandidateRef
    complete Invariant Definition Candidate meaning

Invariant IDL Binding Candidate Projection
    exact InvariantIDLBindingCandidateRef
    complete Invariant IDL Binding Candidate meaning

Fine-Grained Semantic Projections
    Invariant Factual Observation Requirement Surface Projection
    Invariant Selected Factual Observation Requirement Meaning Projection
    Invariant Selection Projection
```

**Invariant Definition Candidate Projection**

Exposes the Authority, resolved Version candidate coordinate and both complete determinants of Section 19.1.
Required interpretation and qualification evidence remains observable but distinct from Definition meaning.
Exact references may supply completed producer-owned meaning; unresolved references, source expressions and
later Type calculations cannot supply missing Candidate meaning.

The Integrity Judgment Law preserves independent conditions and their internal evaluation, including exact
helper computation, meaningful order, guards and partial-operation semantics (Sections 5.1, 5.3 and 13–14).
Erasing host invocation mechanics or sharing computation must preserve those relations. Conjoining
conditions cannot manufacture an implicit guard. Refinement may erase source-only differences under Section
19.1 but must retain declaration multiplicity and all relations that determine the law.

The Factual Observation Requirement Law preserves each declared requirement and its condition relation,
including unused requirements (Section 5.2). The relation identifies the condition within the resolved law;
it grants no separate Contract identity to the condition, method name or source order. Equal requirements
may share backing without losing multiplicity or condition relations.

**Invariant IDL Binding Candidate Projection**

Exposes one exact selection occurrence and its complete meaning under Section 19.5. Equality preserves its
context, role, Fact association and target. A change confined to target meaning need not change the
association if the references and their correspondence remain valid. Equal target meanings cannot merge
separate selections.

**Invariant Factual Observation Requirement Surface Projection**

Exposes the full set of required `FactDefinitionCandidateRef` targets for one
`InvariantDefinitionCandidateRef`. A lawful Definition has one target, but a completely resolved unlawful
declaration may have several. The projection preserves the actual surface rather than normalizing it.
Equality concerns the exact subject and complete target set, not source-only names or order. Repeated
requirements do not enlarge the set; the Selected Meaning Projection and complete Definition retain their
multiplicity and condition relations.

An unlawful but complete surface differs from incomplete or unavailable material. This projection does not
establish legality.

**Invariant Selected Factual Observation Requirement Meaning Projection**

Exposes all declared requirements for the Fact selected under Section 19.5, including their multiplicity and
condition relations (Section 5.2). An inferred common type cannot replace differing requirements. Nested
constituent, presence and collection observations follow the common value laws. Calculation relations belong
to the Integrity Judgment Law unless they determine the requirement itself.

Equality preserves the exact Definition–Fact correspondence, complete declared requirement meaning and every
contributing declaration relation, not source-only names or order. A change to the judgment body alone need
not change requirement meaning if its determining relations remain intact. A narrow observation cannot
establish complete requirement coverage.

**Invariant Selection Projection**

Exposes every `InvariantIDLBindingCandidateRef` at the Invariant role for one exact
`FactIDLBindingCandidateRef`. The Binding Candidate Projection supplies each association and target.
Equality preserves the exact subject, role and full relation, including multiplicity but not list order.
Duplicates remain observable until judgment (Section 19.9.1); incomplete selection is neither absence nor a
complete smaller selection.

Consumers can obtain the entire vocabulary and its Fact-scoped selections through their owning protocols. No
separate interface-wide Invariant selection projection is required.

The following example uses the two `Balance` selections in Section 4. `D` and `D2` designate the resolved
Invariant Candidates for `NonNegativeBalance` and `ValidBalanceAccountId`; `F_D` designates the exact
`FactDefinitionCandidateRef` for Balance. `V1` and `FV1` illustrate Invariant and Fact Versions. The
Definition and requirement observations focus on `D`, whose judgment observes the signed 64-bit
`amountMinor` coordinate. The selection observation includes both bindings. These are logical observations,
not an IR vocabulary or storage layout.

```text
Invariant Definition Candidate Projection
    InvariantDefinitionCandidateRef D
    Authority NonNegativeBalance
    resolved Version candidate coordinate V1
    Integrity Judgment Law
        Balance.amountMinor >= 0L
    Factual Observation Requirement Law
        F_D (Balance at FV1)
        complete required Fact meaning
        relation to the declaring condition

Invariant Factual Observation Requirement Surface Projection
    Definition D
    required Fact F_D

Invariant Selected Factual Observation Requirement Meaning Projection
    Definition D
    required Fact F_D
    complete declared Balance requirement
    relation to the declaring condition

Invariant IDL Binding Candidate Projection
    InvariantIDLBindingCandidateRef B
    selecting ContractInterfaceRef I (AccountService)
    role invariants
    subject FactIDLBindingCandidateRef F (Balance selection)
    target InvariantDefinitionCandidateRef D

Invariant IDL Binding Candidate Projection
    InvariantIDLBindingCandidateRef B2
    selecting ContractInterfaceRef I (AccountService)
    role invariants
    subject FactIDLBindingCandidateRef F (Balance selection)
    target InvariantDefinitionCandidateRef D2 (ValidBalanceAccountId)

Invariant Selection Projection
    subject F
    role invariants
    B
    B2
```

Complete observations retain the required evidence even where the example omits its detail. They supply
neither compatibility nor satisfiability conclusions, which belong to separate judgments or analysis
products. The protocol requires no isolated condition, helper, Integrity Judgment Law or Requirement-to-Fact
mapping projection. A new observation requires a legal consumer demand under the common Protocol law.

**Observation Equality, Reuse and Visibility**

Each projection has its own completeness and equality scope. Complete Candidate observations include the
required evidence they expose, whose equality differs from Definition Meaning Equality. Cross-generation
comparison requires exact subject correspondence and current reference validity. Projection equality alone
does not authorize reuse.

Complete requirement coverage requires the whole declared meaning, every needed declaration relation and the
offered Fact meaning. Previously observed material alone cannot establish unchanged coverage. Likewise,
current validity of known Binding references cannot establish an unchanged complete Fact-scoped selection.

A narrow observation may avoid recomputation when another part of the Definition changes, provided current
Version, selection and validity obligations are preserved. Physical storage and Query granularity are
replaceable. ADR-0071 governs reference lifetime, coherent visibility, required extensions, Protocol
evolution and representation preservation. Unknown required extensions or stale references cannot denote
completeness or absence. This protocol creates no authority or new global equality or persistence law.

### 19.7. Invariant HIR Seal and Establishment Handoff

The Seal certifies completed interpretation and representation integrity, not satisfaction of Invariant law. A
Definition Candidate may become Visible HIR only when:

- Its exact Authority and resolved Version candidate coordinate are known.
- Both complete determinants are resolved and preserve the meaning required by Sections 5, 13–15 and 19.1.
- The responsible source interpretation and qualification producers have supplied their required legal results.
- Required references are exact and valid, and all required Protocol observations are complete in a coherent generation.

Qualification remains with its owning producers. An unresolved callable or unestablished required
eligibility or completion prevents lawful formation. Erasing a forbidden initializer cannot manufacture
qualification. A fully interpreted, qualified law with a proved contradiction remains a Candidate for the
owning judgment: satisfiability is not a Seal condition.

A Binding Candidate must resolve the complete occurrence of Section 19.5, with its exact context, role,
subject and target legally referenceable. Definition Establishment is not required for Seal. Seal decides
neither selection legality, Observation Compatibility, Joint Satisfiability nor authoritative Binding.

The complete Selection Projection requires every selection of the exact Fact Binding to be resolved and
legally observable, including duplicates. Under ADR-0071, an unrelated completion failure need not hide
independent sealed Candidates. If a required selection is incomplete, other completed Candidates may remain
independently visible, but the selection as a whole cannot be exposed as complete or consumed for Joint
Satisfiability.

Definition, Binding and Selection are logical completeness scopes, not additional Candidate kinds or
mandatory Seal stages. The common HIR laws govern recovery material, failed publication and mixed
generations. An earlier generation cannot silently replace the current complete result.

Definition Establishment requires legal HIR observations, the authoritative Version prerequisite (ADR-0063
and ADR-0053) and Complete Basis (Section 19.8). Seal does not establish that Basis. The complete Definition
Projection or equivalent producer-defined fine-grained observations must supply all required meaning and
evidence for entry and judgment. Establishment cannot reconstruct missing interpretation from source, the
Type Subsystem or host representation.

A failed prerequisite retains its owning result. Non-entry into Seal creates no Seal rejection; an actual
Seal rejection belongs to HIR. Neither is Invariant Definition Refusal (Section 19.8).

The independent conformance seam of ADR-0071 Section 19.1 applies. Clean, optimized and reused formation
must preserve requirement multiplicity, condition relations, complete Fact-scoped selection and its
distinction from absence. Non-semantic source changes and relocation cannot alter these observations.
Incomplete, stale or conflicting material cannot become visible by representation alone.

### 19.8. Invariant Definition Establishment Judgment and Result

The Invariant Definition Judgment applies its own law to one complete resolved Candidate. It requires the
exact Established Fact Definition specified below, not an IDL Binding, complete Interface selection or
actual Fact Candidate. Independence from selection authorizes neither acquisition of unselected source nor
runtime value authority.

Each contributing judgment remains with its owner. Under ADR-0075, Invariant consumes declaration
resolution, Type interpretation, SDK and Source Qualification, Seal and Version results without repeating or
re-establishing them. It judges its own obligations under Sections 5 and 13–15, including the flat law,
factual requirements and completion obligations assigned to it. Legal consumption transfers no authority and
requires no second qualification or verification. Analysis producers remain responsible for their
conclusions.

Successful Definition Establishment requires Definition-local Satisfiability (Section 5.4). The owning
judgment consumes a qualified conclusion for the exact law and domain. SAT must not be an entry
prerequisite, which would prevent judgment of a proved contradiction. Analysis may be prepared earlier,
evaluated on demand or reused when valid. Its placement does not change ownership, and SAT alone does not
establish the Definition.

The two Invariant-owned Definition results are:

```text
complete resolved Candidate
+ Complete Basis
+ satisfaction of the Invariant Definition law
    -> Established Invariant Definition

complete resolved Candidate
+ Complete Basis
+ established violation of the Invariant Definition law
    -> Invariant Definition Refusal
```

Both results require legal entry. Inconclusive required analysis blocks success but establishes no
Definition Refusal; it does not erase another independently established violation in a lawfully entered
judgment. Failed prerequisites prevent entry where required and retain their owning attribution. Source
interpretation, qualification, Seal and Version failures are not Invariant Refusals. Interrupted or
indeterminate computation cannot manufacture authority (ADR-0063 Section 4.7.2 and ADR-0074).

The entire Definition is the minimum successful establishment unit. Conditions may be analyzed separately,
but no subset acquires authority. Failure creates no partial Definition and revokes neither independently
established Definitions nor authoritative Version bindings.

ADR-0063 Sections 6.9 and 10.8 distinguish Establishment, legal visibility and durable Version-history
publication. Later Composition or World failure does not undo a Definition established in this compilation.
Material retained from unsuccessful work is not current authority merely because it remains stored. No
physical transaction or rollback mechanism is prescribed.

**Definition-Time Required Basis and Applicability**

The nominal requirement determines one exact Established Fact Definition. Required Basis is instantiated
once per dependent Definition judgment, not once per condition, under ADR-0063 Section 8:

```text
requirement coordinate
    requiredFactDefinition

required meaning
    the exact Established Fact Definition designated by the nominal Fact requirement
    with its exact Authority, Version and complete resolved meaning

cardinality
    exactly one

permitted absence
    no
```

Basis Resolution obtains the exact `EstablishedFactDefinitionRef` through the Fact-owned protocol. Binding
establishes its required relation to the judgment. A Candidate Reference or different Fact Kind or Version
cannot satisfy it. Applicable Basis requires legal consumption for this use under ADR-0063 Sections 7–8,
without additional Applicable Context. Complete Basis requires that one Applicable Basis. Separate
Definition Applicability and arbitration remain `NOT-APPLICABLE`.

An unestablished, unavailable or inapplicable required Definition prevents dependent judgment entry; the
failed prerequisite retains its result. A completed unlawful nominal declaration cannot be repaired by
arbitrarily selecting a Fact. Its violation belongs to the responsible qualification or owning judgment
under the common entry laws. Missing Basis is not Invariant Refusal.

Interpretation and analysis dependencies alone do not create Contract Required Basis. The common Version
prerequisite is not an additional Invariant-owned Basis Requirement (ADR-0053 and ADR-0063). Fact Definition
Establishment depends on neither selection nor actual Invariant results, so the new Basis introduces no
Definition cycle. Section 19.9 governs the separate application judgment.

### 19.9. Fact-Scoped Composition, Required Basis and Applicability

#### 19.9.1. Selection Legality and Composition Ownership

Interface-scoped Composition owns standing application. Fact and Invariant retain their respective factual
and integrity meanings; CRI prepares legal observations without owning selection or judgment (ADR-0077).

Composition judges the entire integrity scope of one exact Fact Binding, not one Invariant or every Fact of
the Interface. For a Composite, that scope includes direct and constituent selections under Section 19.3.
Their respective Fact Bindings retain ownership; inclusion does not copy constituent selections into the
Composite's direct selection. Individual or pairwise SAT cannot establish the joint law. Interface-wide
Composition and World publication remain separate.

Selection legality consumes the complete HIR relation of Sections 19.5–19.7. Repeating the same exact
Versioned Invariant for the Fact violates selection law regardless of spelling or reference encoding. The
violation may be established before Definition Establishment without deleting duplicates from HIR. Equal
meanings of independently identified Definitions are not duplicates; redundancy follows Section 5.4. The
selected Fact must be the exact required Definition (Section 4), not a structurally compatible Kind or
Version. Successful selection legality grants neither standing application nor a new Definition.

#### 19.9.2. Higher-Scope Required Basis and Entry

When the complete scope contains direct or constituent laws, Composition requires the exact Established Fact
Definition and the Established Invariant Definitions for the scope. These are the dependent Composition's
requirements under ADR-0063 Section 8, separate from Definition-time Basis (Section 19.8). HIR selections
are the relations being judged, not another Required Basis.

```text
requirement coordinate
    selectedFactDefinition

required meaning
    one Established Fact Definition targeted by the exact Fact Binding

cardinality
    exactly one

permitted absence
    no
```

For each exact Invariant selection in that scope, whether direct or a constituent selection required through the
Composite's established constituent relations:

```text
requirement coordinate
    selectedInvariantDefinition (for that exact selection)

required meaning
    one Established Invariant Definition targeted by that selection

cardinality
    exactly one

permitted absence
    no
```

Within the dependent Composition, the requirement coordinate and applicable selection identify each required
relation. Two Compositions may consume the same Definition without identifying those relations. No global
identifier or record family is required.

For a Composite, its Established Atomic Definition relations supply constituent meaning (ADR-0068 Section
19.8). Composition consumes them and the complete constituent selections without a new Basis for each
possible or actual constituent position. A shared selection remains one relation; the actual applications
remain distinct.

Invariant-specific Composition Basis is absent only if the complete direct and constituent scope contains no
Invariant. That absence must be established. The Fact vocabulary and its other Composition obligations still
apply.

**Basis Resolution and Binding**

Each selection fixes the legal source domain by its target Authority and Version. Resolution obtains that
Established Definition through its producer-owned protocol; a Candidate, another Version, a similar
Definition or an older result without current validity cannot substitute. Finding the source is not Binding.
Binding establishes the exact required relation. There is no alternative selection or arbitration. CRI may
prepare observations under ADR-0077 but cannot establish application or repair a failed Binding by
substitution.

**Applicable Basis and Complete Basis**

Applicability under ADR-0063 Section 7 establishes whether the lawfully bound Definition may be consumed for
the exact dependent Composition. It requires no additional Applicable Context or ambient machine
information. The owning selection and governing World remain binding; current generation and reuse follow
common validity laws. Observation Compatibility belongs to Composition, not Applicability.

Composition entry requires a complete legal selection and Complete Basis:

- An Applicable Basis for the exact Fact Definition and one for each required Invariant selection.
- Legal availability of the complete direct and constituent selection scopes and required established constituent
  relations.

Missing, unavailable, unestablished or inapplicable sources prevent entry. Incomplete selection is
insufficient. A possible empty Composite does not legalize an unlawful constituent selection; its owning
failure remains attributed to that selection. Selection legality may be judged independently before these
prerequisites are available. Complete Basis does not require a separate physical record.

#### 19.9.3. Observation Compatibility and Joint Satisfiability

Composition consumes each selected Invariant's complete nominal requirements and the corresponding
Fact-owned offered meaning through their Established Protocols. The subject must be the exact required
Definition, including the exact Atomic Definition for a constituent law (Section 5.2).

Compatibility follows the common Type, Value and Composition laws. Exact correspondence and qualified
producer results supply its justification where sufficient. Composition consumes the producers' judgments
without repeating them; no second solver run is required if those results establish compatibility.
Consumption neither reinterprets values nor transfers authority. Observations must preserve factual
information; an implicit conversion or guard from another condition cannot repair an incompatible or missing
requirement.

Compatibility must hold for every complete value permitted by the selected Fact Definition, before the
standing law restricts candidate establishment. Joint Satisfiability requires at least one such value
satisfying the entire selection (Section 19.3). A witness cannot replace universal compatibility or silently
narrow the domain.

Totality and definedness remain separate obligations (Section 14). Neither a satisfying witness nor exact
nominal correspondence establishes them. For example, a non-null witness cannot justify unguarded use of a
nullable coordinate throughout the domain.

Successful Composition requires compatibility and established Joint Satisfiability. Analysis may occur
earlier, but only conclusions valid for the current Established Definitions and complete direct and
constituent scope support authority. Incompatibility and proved joint contradiction belong to Composition,
not Basis Applicability or independent Definition judgments.

#### 19.9.4. Application Establishment and Result Boundary

Standing application becomes authoritative only after the complete Fact-scoped Composition succeeds.
Selection legality, compatibility or partial verification may be established or reused beforehand without
granting that authority. Success preserves each exact application and the independent identity of the
selected Definitions. For a Composite, it also preserves established constituent relations and complete
constituent selection coverage without merging the two scopes. No Composite Invariant Definition, additional
Version or new Authority is introduced.

Selection violations belong to the selection judgment. Failed Basis prerequisites retain their attribution
and prevent dependent entry. A lawfully entered Composition establishes its own violation for incompatible
observations or proved Joint UNSAT. Inconclusive required analysis prevents establishment without proving
illegality.

Failed Composition cannot publish partial standing application as complete, and it does not affect
independently established Definitions. Common Result and World laws govern result form and publication;
Sections 19.10–19.12 govern observations. The common Interface-owned reference and protocol remain with
Composition (Section 22).

Actual judgment consumes the complete canonical subject and the established standing application (Section
16). The subject may be a standalone candidate or an actual Atomic constituent under ADR-0068 Section 16. It
is judgment input, not an Established Fact needed as prior Basis.

The nominal requirement introduces no independent runtime Occurrence Basis Requirement Law,
formation-path-specific Lowering or Operation Basis, or additional runtime Applicable Context. Current World
and exact relation validity remain required. No new runtime Basis resolution or repeated Composition check
per candidate is needed. Section 21 and the Occurrence boundary of Section 19.10 govern result consumption,
including constituent judgments.

#### 19.9.5. Analysis Preservation and Reuse

Selection legality, requirement correspondence, compatibility and joint analysis have distinct observation
scopes. Unchanged requirements may allow compatibility computation to be reused despite a changed Integrity
Judgment Law. Joint analysis depends on the entire direct and constituent selection and exact factual
domain, including unobserved coordinates or relations needed for a complete lawful witness. Equal read
coordinates alone cannot establish continued satisfiability.

If the domain and retained laws are unchanged, removing a condition may preserve a SAT witness; adding one
requires checking the new obligation. A verified contradiction may survive an added condition; removing one
requires evidence that the remaining law still entails the contradiction. Domain or meaning changes require
current validity.

Incremental solver state and evidence reuse remain compiler-owned (Section 5.4.4). Retained assertions,
stale context or worker completion order grant no authority. Shared analysis or calculation does not merge
application relations.

Static specialization and direct coordinate access are permitted without mandatory runtime lookup, separate
analysis records or a prescribed solver. Reuse still requires exact current observations, attribution and
preservation.

### 19.10. Established Invariant Definition Material

Successful Definition Establishment produces one complete Established Invariant Definition:

**Identity**

Identifies the Definition through `EstablishedInvariantDefinitionRef` under its Owning Invariant Authority
Binding and Version Binding.

**Meaning**

Preserves both complete determinants of Section 19.1 and their required direct established relations. Other
meanings remain producer-owned and may be observed through exact references. Establishment adds no
constraint, IDL association or actual judgment. The required Versioned Fact already belongs to the declared
meaning.

Invariant owns one Established reference domain:

```text
EstablishedInvariantDefinitionRef
```

One Authority owns one independently addressable Definition per Version (Section 19.2), without an
Authority-Local Definition Coordinate. The Owning Authority Binding is directly recoverable, not inferred
from the enclosing Interface, source or physical containment. Identity conflicts and Version history follow
ADR-0063 Section 6 and ADR-0053.

The Established Definition preserves the nominal requirement and its direct relation to the exact
`EstablishedFactDefinitionRef` supplied by Section 19.8. Fact retains ownership of its meaning. This adds no
determinant, Reference Domain or authority. The selector combines `EstablishedInvariantDefinitionRef` and
that Fact reference (Section 19.11). Conditions and helpers have no independent Established references; the
complete law exposes their meaning and declaration relations.

The Established Reference becomes observable only after coherent establishment of the complete Definition
and required identity relations. Candidate references cannot be promoted or retyped. Distinct Candidates may
correspond to the same Established identity and meaning through lawful Establishment or currently qualified
reuse. Established meaning must remain interpretable without originating HIR or source. Shared immutable
backing, relocation and reclamation are permitted under common observation and validity laws; sharing
transfers no authority.

Standing application belongs to Interface-scoped Composition (Section 19.9.4). The Definition need not
retain its consumers or reverse relations to selecting Interfaces. No separate Composite Invariant
Definition or Invariant-owned Established Binding family is introduced.

**Occurrence Boundary**

Each actual application is a distinct semantic judgment under ADR-0063 Sections 4.5–4.6 and Section 21.
Consumers obtain the owning result through the applicable processing and establishment relations. No current
consumer requires an independently addressable Occurrence authority material. Established Invariant
Occurrence Material, `EstablishedInvariantOccurrenceRef`, its Projection and independent reference protocol
are `NOT-APPLICABLE`; no independent Occurrence history is required. The actual application, judgment and
attribution remain mandatory.

Results must remain available throughout their applicable processing lifetime for Fact Establishment,
Failure and other authorized consumers (Section 21). This requires neither an Occurrence object nor a
particular storage, transfer or retention mechanism. The rule applies to every constituent judgment,
including repeated equal material. The enclosing candidate and exact constituent relation supply attribution
without a new Occurrence Material or Reference.

### 19.11. Established Invariant Semantic Protocol

Invariant specializes the read-only Established Semantic Protocol of ADR-0063 Section 11 using the reference domain
of Section 19.10:

```text
Established Invariant Definition Projection
Direct Established Relation Projection

Fine-Grained Established Invariant Projections
    Established Invariant Factual Observation Requirement Surface Projection
    Established Invariant Selected Factual Observation Requirement Meaning Projection
```

**Established Invariant Definition Projection**

Exposes the exact `EstablishedInvariantDefinitionRef` and complete Definition of Section 19.10: Authority,
Version, both determinants and required direct relations. Consumers obtain judgment meaning without
reinterpreting HIR, source or Host Binding. Compiler analysis, test and execution products remain with their
owners, not Definition determinants.

**Established Invariant Factual Observation Requirement Surface Projection**

Exposes the one exact required `EstablishedFactDefinitionRef` for an `EstablishedInvariantDefinitionRef`.
Equality preserves the subject and required target. A complete Established surface cannot be empty or
contain multiple Facts; unavailable meaning is distinct from completeness. The Selected Meaning Projection
and complete Definition retain declaration multiplicity and condition relations.

**Established Invariant Selected Factual Observation Requirement Meaning Projection**

Exposes the full declared requirements, including multiplicity and relations to conditions. Sections 5.2 and
19.6 distinguish these requirements from narrower computational observations. An inferred common type cannot
replace differing requirements.

The selector combines the exact `EstablishedInvariantDefinitionRef` and its required
`EstablishedFactDefinitionRef`. Equality preserves their correspondence, requirement meaning and every
declaration relation under Section 19.1. A narrow observation cannot establish absence of unobserved
requirements.

**Direct Established Relation Projection**

Under ADR-0063 Section 11.4, this projection exposes the source, relation and target of a direct established
Definition relation, including the required Fact Definition. It creates no inferred relation, reverse
ownership or transitive graph. Fact-scoped application remains Interface- and Composition-owned. The HIR
Binding and Selection Projections of Section 19.6 are not Established Invariant Projections.

The example follows `NonNegativeBalance` after lawful Definition Establishment under Section 19.8. `V1`
identifies its Version Binding, `FV1` the required Fact Version, `E` its exact Established Invariant
Reference and `F_E` the exact Established Balance Definition. It shows logical observations rather than an
encoding or instruction vocabulary. It does not purport to describe the other selected Balance Invariant.

```text
Invariant Definition Establishment
    complete sealed NonNegativeBalance Candidate D
    authoritative Version Binding V1
    Complete Basis
        requiredFactDefinition -> F_E (Balance at FV1)
    legal Invariant Definition meaning
        -> Established Invariant Definition

Established Invariant Definition Projection
    EstablishedInvariantDefinitionRef E
    Owning Invariant Authority Binding NonNegativeBalance
    Version Binding V1
    Integrity Judgment Law
        Balance.amountMinor >= 0L
    Factual Observation Requirement Law
        F_E (Balance at FV1)
        complete required Fact meaning
        relation to the declaring condition

Direct Established Relation Projection
    source E
    relation required Fact Definition
    target F_E

Established Invariant Factual Observation Requirement Surface Projection
    Definition E
    required Fact F_E

Established Invariant Selected Factual Observation Requirement Meaning Projection
    Definition E
    required Fact F_E
    complete declared Balance requirement
    relation to the declaring condition
```

These observations preserve the declaration's established meaning. They neither establish application to
`Balance` nor create factual information or execution authority. Required direct relations remain available
even where not illustrated.

**Observation Equality and Reuse**

Complete projection equality preserves all exposed identity and meaning. Required nominal meaning and
narrower computation meaning have their own equality: two Versioned Definitions may have equal requirements
without equal projections or authoritative references. Narrow calculations may be reused when currently
valid. Rebinding their result to a current application requires its own legal correspondence.

Complete coverage requires the whole requirement surface and all required meanings. Validity of previously
known requirements cannot establish an unchanged surface. ADR-0063 Sections 11.5–11.7 and ADR-0075 govern
coherence, availability and consumption. Narrow omissions, invalid references and unavailable backing do not
establish absence. Projection observations may share physical backing or use bulk access; they prescribe no
separate allocations, runtime calls, hashing or Query nodes.

**Standing Application Observation**

A consumer obtains standing application through the Interface-scoped Composition of Section 19.9.4. Its
owning protocol must supply:

- The exact authoritative selecting context and selected Fact with its Established Definition.
- Every applicable Invariant relation to its Established Definition.
- For a Composite, its exact established constituent relations and complete applicable constituent selections,
  distinguished from the direct scope.

These are obligations of the owning protocol, not new Invariant-owned Projections or references.

Execution Formation and any consumer claiming complete coverage require the current complete scope. An
individual relation is insufficient; newly selected laws cannot be omitted because previously observed ones
remain valid. Established absence of all direct and constituent laws differs from partial, failed or
unavailable Composition. An empty direct selection or lookup does not establish absence of the complete
scope. No artificial always-true Invariant or Established Material represents absence. The common protocol
form remains outside this ADR (Section 22).

### 19.12. Canonical Contract World Placement

The Canonical Contract World exposes complete Established Invariant Definitions through Section 19.11 (ADR-0063 Section
10). Identity, meaning and required direct relations must be coherent. Applications remain
observable under their Interface and Composition owners. HIR Candidates, actual Fact Candidates, judgment
results and occurrence-specific information do not belong to the Definition-world substrate. Provenance and
compiler products retain their adjacent ownership.

Visibility grants no new authority. The compiler's World differs from the Policy-owned Contract World;
co-location establishes neither Policy membership nor application. Assembly, linking and representation
changes preserve existing meaning and authority. World generation, physical location and aggregate identity
determine neither Definition nor actual application identity.

Independent Definitions may become visible before unrelated Composition work when the consumer's closure is
coherent (ADR-0063 Section 10.7). Partial World coverage can be lawful; partial Definition or standing
application meaning cannot. A consumer requiring complete application must not enter with incomplete
coverage. World formation or observation failure retains compiler attribution without undoing independent
Definition Establishment. Previous backing may be consumed only within its valid scope or after current
qualification, never as a substitute for failed World publication. Physical storage, linking and reclamation
remain replaceable.

---

## 20. Compiler-Derived Realization

Kontrakt may derive optimized judgment from canonical Invariant material, specializing selection and
computation for the exact Fact and required coordinates. It may share observations and statically discharge
judgments under Section 20.1.

The same meaning may support generated valid, boundary and violating fixtures, property-based testing and
shrinking guidance, as well as refusal and diagnostic attribution. These compiler-derived products and
backend realizations are not additional authored Invariants.

Invariant neither requires nor authorizes independent Fact population processing. Fact-local calculation may
use derived realization under Sections 9 and 13 without acquiring authority. Machinery for Fact storage or
Sameness retains its separate role and cannot enlarge Invariant meaning.

### 20.1. Judgment Preservation and Static Discharge

Execution must preserve the Contract-observable meaning of the qualified law, not just its final Boolean. A
transformation must retain legal evaluation and completion, declared requirements and mandatory
observations, and the result and attribution of every independent judgment. It need not reproduce every
physical operation or execution trace.

A guard establishes the domain of a partial operation only on the paths it covers (Sections 5.3 and 14).
Speculative, reordered or vectorized computation cannot introduce exceptions, invalid operations or changed
numeric meaning outside the qualified law. Within an Invariant, computation may be omitted only when the
complete judgment and required observations are established without it. This does not excuse incomplete
qualification, erase a requirement or suppress mandatory evidence. Separate applications retain the
completion obligation of Section 21 even when sharing a kernel.

Definition-local and Joint SAT establish existence, not universal validity. Static discharge requires sound
justification for the exact application over its applicable candidate domain. A proved Composite law does
not automatically discharge constituent laws, or vice versa; a sound implication over the exact domain may
justify discharge. Qualified formation or realization knowledge can support the proof without tying the
Definition to a particular Lowering or Operation. Removing runtime comparison must preserve the obligation
and exact result.

Grouped or shared computation, including fusion, vectorization, rewriting, compaction and aggregate
realization, must preserve the exact application–result correspondence. This includes complete direct and
constituent coverage, semantic multiplicity, authored numeric meaning, guards and completion for every
judgment.

An inactive lane may not introduce an inadmissible operation or additional judgment. Masking the result is
insufficient if the computation itself is illegal. Physical order and lane placement cannot determine
Failure membership or attribution. Platform and backend laws govern the eligible realization.

### 20.2. Current Validity, Reuse and Security

The computations of Sections 5.4, 19.6, 19.9 and 19.11 depend on different observations. Definition
analysis, compatibility, joint analysis and execution specialization may share eligible computation without
sharing authority or application identity.

Consumers of complete coverage must retain current closure of the required surface, including direct and
constituent selections, not just known members. Changing a constituent law selection may invalidate
Composite joint analysis and execution coverage even if previous Definitions and calculations remain valid.
Reusing proofs, witnesses or discharge requires current justification and the assumptions that make omitted
changes irrelevant. Common compiler Result and preservation laws govern reuse.

Physical sharing, indexing and relocation must preserve exact references and current validity. An address,
ordinal or digest match cannot substitute for exact meaning or authority; collisions cannot merge distinct
meanings. Qualified direct access may avoid repeated validation within its valid scope. Stale handles,
corrupted backing and poisoned caches cannot supply authority. Cache keys, hashing, storage and Query
granularity remain replaceable.

Judgment–use correspondence (Section 16) must survive representation changes, publication and reclamation.
Equal inputs may justify shared computation but cannot transfer attribution. Results remain available for
their legal consumption lifetime (Section 21). Representation and reuse must preserve trust-boundary
isolation; equal meaning grants no cross-scope sharing permission. Internal observations, including timing
or cache information, acquire no automatic outward or diagnostic authority. Disclosure follows the owning
Publication and diagnostic laws.

Resource safety differs from semantic comparison. Compiler-owned counts, ranges and sizes, including
allocation and offset arithmetic, must preserve exact quantities without silent overflow or truncation. This
includes constituent application counts and compressed Failure multiplicities. User arithmetic's wrapping
semantics do not govern those internal quantities.

If the quantity cannot be represented or processed lawfully, the resource failure retains its owning
attribution. Compiler analysis and verification follow their resource governance. Runtime Budget and
Capacity retain their accounting and Result laws; optimization may change physical costs but not those
obligations. Resource failure, incomplete analysis and interrupted realization cannot manufacture Invariant
success or refusal. Common security and platform owners govern protection and qualified execution; Invariant
consumes their results without re-establishing them.

### 20.3. Compiler Conformance and Independent Verification

Conformance extends across the entire realization of Invariant. The applicable verification owners must be able to
check preservation at the following seams:

- Source interpretation and qualification: the exact value domain, computation, evaluation and completion obligations
  of Sections 5 and 13–15.
- Resolved HIR and its protocol: complete determinants, declaration relations, Selection multiplicity, reference
  validity, Seal and visibility under Sections 19.1–19.7.
- Definition Establishment and Composition: exact Version, owned results, exact Fact Definition Basis, universal
  compatibility, complete direct and constituent scope and qualified satisfiability evidence under Sections 19.8–19.9.
- Established material, protocol and World: complete observations, identity, authority and application closure under
  Sections 19.10–19.12.
- Execution Formation, optimization and backend: every applicable reachable judgment, actual application attribution,
  Failure membership, constituent multiplicity and judgment–use correspondence under Sections 16 and 20–21.

Verification must support comparison with the deterministic clean path and independent checking against the
Contract (ADR-0071 and ADR-0075). Agreement between defective implementations is insufficient. Verification
creates no Invariant or Fact authority, and independent checking does not require duplicate computation at
every governed execution. Comparison distinguishes inconclusive or interrupted computation from established
semantic results (Section 5.4.4).

Analysis encodings, evidence and transformation conclusions require qualified verification for the claimed
scope. A checked witness or sound proof must concern the actual legal domain. Incomplete proofs and bounded
tests do not establish unrestricted conclusions. Local, incremental or grouped verification may prove
preservation when its scope and surrounding relations justify the complete claim. Verification at one IR
seam does not validate unchecked later transformations. The emitted executable must realize the qualified
meaning; host structural verification alone is insufficient.

Conformance must include negative cases across all seams. It must detect missing requirements or omitted
newly selected laws, wrong-kind or stale references and partial publication. Corrupted or misbound evidence,
guard violations, omitted independent judgments and attribution loss during packed or parallel evaluation
also require coverage. Collision handling, resource failure and isolation obligations apply equally to clean
and optimized paths. Compiler and runtime failure, absence, non-entry and Contract refusal retain their
meanings and owners.

Verification must exercise exact Versioned Fact requirements, lawful empty collections, constituent-only
scopes, equal material at distinct positions and admitted unordered multiplicity. It must distinguish
complete success from empty partial results, preserve independent judgments despite other refusals and
detect count or range overflow.

Where used, clean and incremental reuse, static discharge, scalar and batched or vectorized computation,
fusion and compressed representation must preserve the same observable judgments and attribution.
Property-based tests and generated fixtures may exercise these cases but do not replace proof of
unrestricted claims.

Semantic correctness, security and performance are distinct verification concerns. A correct result alone
proves neither resource safety, isolation nor efficiency. Compiler Design owns verification strategy,
implementation and performance measurement. V1 and V2 may use different algorithms and representations while
preserving Contract meaning, current validity and security obligations.

---

## 21. Result and Attribution

Each application produces one standing-law judgment over one complete subject Fact, attributable to the
exact Invariant and application. A directly selected law applies once to the complete candidate; each
selected unary law applies once per actual Atomic constituent occurrence under ADR-0068 Section 16.
Conditions and helpers do not own separate judgments. Host declaration and invocation mechanics acquire no
runtime authority.

### 21.1. Integrity Judgment Results

A lawfully completed application establishes one of two results:

| Result    | Meaning                                                                                          |
|-----------|--------------------------------------------------------------------------------------------------|
| Preserved | The complete integrity law holds for the exact candidate under the applicable standing relation. |
| Refused   | The complete candidate exists but that applicable integrity law does not hold.                   |

`Preserved` grants neither Fact authority nor Operation participation. `Refused` grants no authority to
change the candidate or judge another Contract. Unmet prerequisites, unresolved meaning or indeterminate
realization establish neither result simply by preventing judgment (ADR-0063 and ADR-0074). Where no law
applies, no judgment occurs; no synthetic success is created.

### 21.2. Completion and Exact Attribution

Every applicable, independently reachable judgment must complete within the active boundary (ADR-0057
Section 4.3.3). One refusal cannot suppress a judgment that does not require the failed meaning. Conditions
within one Invariant form one judgment, not separate Contract results. Section 20.1 governs computation
elimination.

Each result retains the exact Versioned Invariant, standing application relation, candidate attribution and
processing boundary. Formation and Composition supply the distinguishing relation; no new Fact identity,
global Occurrence ID or independent Result schema is introduced. Shared or statically discharged computation
does not change result ownership. Equal information cannot collapse independent applications, and physical
re-execution cannot create another application.

A constituent judgment is distinguished by the enclosing candidate and its exact semantic constituent
relation. The resolved structure supplies attribution, such as an ordered position, exact member or
association key and role. The rule includes direct coordinates and applicable nested product or alternative
relations. Physical order, storage slots and discovery order introduce no semantic position.

For an admitted unordered collection with indistinguishable repetitions, the result preserves the exact
member meaning and logical application multiplicity. It neither invents order nor reduces repetitions to one
application. An absent constituent contributes none.

Shared computation for repetitions requires exact relevant factual meaning or sound proof of equivalent
judgment. Membership equality alone is insufficient. Physical compression may retain the result and exact
multiplicity without a record for every repetition; the number of semantic Failures is unchanged (Section
21.3).

A packed or sparse representation may omit separate successful result records. An empty refusal
representation establishes complete success only after all required judgments in its exact scope are
established as successful. Complete coverage accounts for every application as Preserved or Refused with
exact multiplicity and attribution, not just matching totals. Non-entry, unperformed work, interrupted or
uncertain computation cannot count as success. Discovery and worker completion order cannot determine
Failure membership or attribution under the canonical processing and accounting laws.

### 21.3. Failure and Legal Consumption

Each exact `Refused` judgment establishes one semantic Failure (ADR-0057 Section 4.3.2). Several false
conditions within one Invariant still yield one Failure; independent refused applications yield distinct
Failures. A refused constituent prevents establishment of the enclosing candidate without creating a second
Fact refusal or automatic Composition wrapper Failure for that judgment. Another owner's independently
judged violation retains its result. Non-entry creates no Invariant Failure. Realization failures and
interruptions keep their own attribution rather than becoming false judgments.

Results must remain legally available for establishment, Failure processing and other authorized consumers.
Another refusal cannot reclassify a successful judgment. Reclaiming an unestablished candidate's backing
must preserve the result meaning still needed by those consumers. Valid handoff requires neither independent
Occurrence Material nor indefinite retention. ADR-0057 Sections 4.3.4–4.3.7 govern finality, availability,
boundary completion and Crash.

Failure consumes the source-established meaning under its source, context and boundary laws. Diagnostic
Evidence, Retention and Publication independently govern additional observations, their lifetime and
disclosure. A condition, helper or failed diagnostic computation creates no additional Invariant Failure.
Diagnostics must not describe an unobserved condition as failed or reinterpret an earlier result using an
unrelated later Definition. The diagnostic law determines whether further observations, such as all
violating collection members, are required. Discovery order cannot establish undeclared semantic order or
Failure priority.

The exact result and its legal handoff require neither a specific result container nor independent durable history.

Invariant refusal is distinct from other Contracts' results and realization failures. Their owning laws
retain their attribution.

---

## 22. Open in This Section

Final Java and Kotlin spelling and detailed expression qualification may evolve. The authoring boundary is
fixed: one flat Contract, one complete judgment and one exact Versioned Fact Definition required by all
independent conditions. Each application observes one complete Fact, including its own constituents where
applicable. IDL selection and ADR-0068 Section 16 govern application. Source declarations grant no runtime
calling authority.

Sections 5 and 19–21 define Invariant's nominal requirement, satisfiability, HIR and Established Protocols,
Required Basis, application and results. The common Interface-owned Established Application reference and
protocol, remaining Composition realization and Result and diagnostic specifications remain with their
respective owners. Concrete SDK qualification, algorithms, proof formats, physical representation, backend
realization and implementation-level QA follow their owning laws and designs. No additional Material family
or Version API is decided here.

Future syntax must preserve the observation, authority and closed computation boundaries of Sections 5 and
10–15 unless a new Contract decision changes them.

The former many-to-many extension is withdrawn. Explicit relations and aggregates between independent Facts
remain in the Operation domain (Sections 9 and 11); their authoring and compiler analysis do not extend
Invariant authority. The corresponding subject-set and cross-Fact wording in older ADR-0068 Sections 8, 16
and 19 requires reconciliation; the separately revised Fact ADR addresses that change. This does not reopen
constituent integrity.

---

## 23. Consequences

Invariant provides a narrow standing integrity authority rather than a general validator framework. Each
Definition requires one exact Versioned Fact Definition. The selected law applies under the applicable Core
Binding to every required standalone or constituent application.

Users express the law in supported Java or Kotlin; the compiler owns refinement and realization. The
one-Fact boundary prevents implicit Core queries while preserving structured-value and aggregate calculation
within the subject. State and Transition retain independent movement authority.

Closed computation permits static discharge, specialization, generated tests and direct diagnostic
attribution. Composite integrity also permits grouped calculation and incremental reuse while preserving
complete coverage, constituent multiplicity and Failure attribution.
