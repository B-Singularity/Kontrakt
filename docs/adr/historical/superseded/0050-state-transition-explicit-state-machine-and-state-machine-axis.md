# ADR-0050: State, State Transition, Explicit State Machine Manifest, and the State-Machine Axis

## Status

Draft

## Date

2026-12-14

## Revision Boundary

This draft revises ADR-0050, Accepted on 2026-07-26. It does not supersede the Accepted document or any other Contract
until accepted. The earlier movement-selection and authoring restrictions are subjects of revision, not assumptions that
the new design must preserve.

The current design direction is to declare approved movements in a Machine, bind it through the IDL and use State
references at declared contractual positions. Kontrakt derives the required control from those relations. Java and
Kotlin are equal authoring targets; Enum Entries are the basic State carrier. Reusing a carrier across distinct Machines
is admitted under Machine-qualified State Identity (Section 5.2).

These directions have been agreed during design discussion. The remaining normative text is proposed law. OPEN
identifies unresolved decisions, particularly the meaning of a State use, the subject of an application and the detailed
binding and establishment laws.

## Related

- `../../../the-most-important-thing/what-contract-is.md`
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

The Draft17, Communication, Fullstack, Extreme, Production and Security architecture textbooks provide non-normative
research background. Their implementation alternatives are not part of this Contract.

---

## 1. Context

An explicit machine has three axes. Its Contract Pipeline owns the independent judgments and their results, while the
State-Machine Axis defines the conditions and movements that constrain the machine. Both are realized by the
Implementation Pipeline.

An Interface exposes the public reliance surface. Its Operations declare actions; the Interaction Manifest selects the
independent Contracts governing each action (ADR-0046 and ADR-0088). State, State Transition and Explicit State Machine
Manifest are independent one-dimensional Contract expressions, not user realization interfaces.

Movement may change which subsequent work is lawful without transferring its judgment authority. A State may also
constrain work that preserves the condition. Section 10 examines these uses independently. Kontrakt compiles the
declared relations across all three axes; the user need not prescribe the resulting execution structure.

## 2. Problem

Recording a condition is not establishing it. Another Contract's successful judgment may be required for movement, but
does not grant movement authority by itself. Treating either a mutable value or that judgment as State authority gives
implementation a second source of contractual meaning.

State must also contribute something beyond information already established elsewhere. For instance, `Admitted` adds no
machine condition if it merely repeats an Admission result. Its justification is a distinct constraint on lawful
continuation.

Concurrency exposes the difference between judgment and establishment: a permitted movement may lose its applicable
source before its target can establish. Separately successful judgments may also propose incompatible changes. Physical
completion order settles neither question.

A further risk arises when cooperating Operations use equally named States. Even an identical carrier may represent
different Machine authorities. An authorized movement for one application must not permit a change to another.

The Contract must identify the applicable subject, the required basis and the authority judging movement. Observation
and use of a condition remain distinct from its establishment.

## 3. Decision Drivers

Three principles govern this revision:

- **Explicit authority.** The closed condition and movement relation comes from declarations, not implementation
  behavior. Other Contracts retain their independent judgments.
- **Determinism.** Equal applicable semantic determinants must yield the same required contractual observation.
  Concurrency introduces no undeclared arbitration or ordering law.
- **Realization freedom.** The compiler may derive an implementation from established meaning. V1 and subsequent
  realizations must preserve that meaning without prescribing storage, observation or coordination mechanisms.

## 4. State-Machine Axis, Authority and Scope

### 4.1. Axis Meaning

The State-Machine Axis defines declared control conditions and approved movements. Once a Machine is bound through the
IDL, Kontrakt can use its relation to constrain the applicable Contract and Implementation Pipelines. Movement that the
declared relation does not authorize must not establish, whether its illegality is resolved at compile time or
determined at runtime.

State declares a condition; State Transition declares directed movement. Explicit State Machine Manifest closes their
participation in a named control surface without absorbing either authority. The design is not limited to direct
Transition selection by each Operation. Section 10 examines control and observation without movement.

Control follows explicit State uses and their admitted meaning. It does not confer authority over business computation
or another Contract's owning judgment. The independent continuation laws of the Contract Pipeline remain in force.

### 4.2. Authority and Selection Scope

State, State Transition and Explicit State Machine Manifest retain their distinct places in the 1D catalog. Membership
follows the declared Machine surface, not every Interface or Operation referencing a member.

Declaration, membership, selection and actual application are different relations. Selecting a Machine neither
establishes an actual application nor asserts its condition. Observing a condition grants no movement authority.

Cross-scope use requires a lawful relation to the selected meaning. The IDL and the admitted carrier determine the
resolution scope under ADR-0047; an identical name or host type does not extend it. Section 8 governs qualification of
State uses.

Composition judges the legality of combining Contract surfaces; this axis creates no implicit relation between
independent Cores (ADR-0055).

### 4.3. Independent Judgment Authority

ADR-0069 Section 17 requires independent State and Transition judgments. This draft proposes the following allocation:

- **State** judges the establishment condition required of the application at the declared boundary.
- **Transition** judges movement against that applicable condition and its declared directed relation.
- **Machine** closes the vocabulary and relation within which those judgments have meaning.

Section 13 specifies the judgment boundary. Separate authority and attribution do not require duplicate computation or
separate physical results. The need for independent Established Occurrences remains under review in Sections 13 and 20.

No Machine judgment replaces another Contract's owning judgment.

## 5. State Contract

### 5.1. State Meaning

State names a machine condition whose establishment has independent significance for lawful continuation. A declared
movement may distinguish conditions, but the necessity test is not restricted to outgoing movements. Section 10 examines
whether admitted control or observation independently justifies a State.

Removing a necessary State would lose a declared distinction on which lawful movement or an admitted condition-dependent
obligation relies. Merely renaming a Fact, judgment result or implementation phase does not justify a State.

This extension would authorize neither arbitrary predicates nor a separate permission table. The precise necessity test
remains OPEN, including whether lawful observation alone can justify distinct sinks (Section 25).

### 5.2. Identity and Membership

State identity is Machine-qualified. A State identifies one nominal condition within its Machine authority. Its carrier
declaration identifies the authored member, not a global contractual condition.

Distinct Machines may reuse the same Enum carrier or Entry. Each establishes its own State meaning. Sharing a carrier,
an Entry, a name or an identical movement relation does not identify their State Definitions. Conversely, several lawful
references to the same State Definition do not create new Definitions merely because different Operations use them.

Membership follows the complete declared relation in Section 7. The nominal Machine scope qualifies State candidates
before Machine Definition Establishment; no cyclic establishment prerequisite is introduced. Definition identity, the
IDL Binding through which it is used and the identity of an actual Machine application remain distinct (Sections 8 and
12).

This law does not require a new global identifier scheme. The exact identity determinants and reference representation
follow Sections 18 and 20. Version qualification follows Section 22.

### 5.3. State and Information

Fact expresses immutable information; State expresses a condition with independent control significance. State carries
no factual payload. Information explaining a movement remains with the Contract that owns it.

For example, `Open` and `Frozen` may distinguish lawful movements. The reason for freezing belongs to factual or policy
meaning, not to the State itself.

Host behavior establishes no State by itself. An Established Fact alone grants no movement authority.

### 5.4. State and Contract Results

A Contract result retains its own meaning even if it determines continuation. A pipeline position therefore introduces
no automatic State.

An independently declared condition may require another Contract's result as movement basis. Consumption follows that
producer's protocol without reinterpreting its judgment. Section 10 governs both directions of this relation.

### 5.5. State and Realization Conditions

Implementation lifecycle and pipeline progress may change while the contractual State remains established. Readiness or
suspension, for example, establishes no movement unless the declared obligations require and authorize one. This
distinction also applies to state machines used internally by the realization.

## 6. State Transition Contract

### 6.1. Movement Meaning

A Transition declares movement from one exact source establishment condition to one exact target State in the same
Machine. Its source is either `Unestablished` (Section 7.4) or an established declared State; its target is always a
declared State.

Movement is declarative and independent of the Interaction's cause. A Transition has no executable body and cannot
perform an Operation, judge another Contract's predicate or change factual information itself.

### 6.2. Identity and Endpoint Relation

Each Transition has a nominal identity, exactly one source and exactly one target within its Machine. Approved movements
are declared in the Machine surface. A State use need not repeat a Transition handle if the applicable movement can be
uniquely determined under its admitted binding law.

The earlier ADR prohibits distinct handles for the same endpoints. Whether that restriction is necessary in the revised
model remains OPEN (Section 25). A State-only use must not leave the required movement ambiguous. Declaration order
carries no priority.

Endpoint equality does not establish general Definition or reference equality. Candidate observations retain distinct
handles and their relations even when the declarations violate this rule.

### 6.3. Movement Direction and Topology

The earlier V1 profile permits branching but prohibits self-transitions and cycles within one application. This
restriction is under review. The proposed origin law does not permit movement back to `Unestablished`.

State-preserving work is not represented as a self-transition. A new governed application, if admitted, is not
regression of the previous one. Repeated work and topology are therefore separate questions (Section 10).

Admission of cyclic or self-directed movement in the revised profile remains OPEN. Reachability assumptions must stay
within the profile that justifies them and preserve its observation and occurrence laws.

### 6.4. Movement and Operation

Operation declares an action (ADR-0088); Transition declares movement. The Interaction Manifest relates them without
making either an enclosing authority.

Several Operations may use the same declared movement under the applicable selection and control laws. A Transition must
not execute an Operation, nor does completing an Operation establish its target. Even an Operation with result `none`
may carry a movement obligation.

### 6.5. Permission and Establishment

Definition legality establishes membership in the movement relation. Application judgment determines permission from the
applicable condition. Neither establishes the target.

Only the complete declared outcome can establish the target, including every independently required judgment and the
applicable Composition (Sections 13–14).

## 7. Explicit State Machine Manifest

### 7.1. Machine Meaning

The Explicit State Machine Manifest defines one named, closed movement surface through its State and Transition
membership. Members retain their own meaning. Neither an enclosing implementation object nor the number of participating
Operations determines this authority.

The declared relation may support a derived realization; it specifies no workflow, call sequence or Operation permission
matrix.

### 7.2. Vocabulary and Relation Closure

A Machine declares a finite, flat State vocabulary and Transition relation. Each direct declaration may participate only
once in its role. Every selected Transition endpoint belongs to the vocabulary except the intrinsic origin source.

Lexical containment alone grants no membership. A reusable carrier acquires membership in each Machine through its own
declared relation. A foreign State Definition cannot substitute for a member merely because both refer to the same
carrier Entry.

A completely resolved empty relation differs from incomplete acquisition. The existing carrier syntactically admits an
empty membership section. Whether an empty State vocabulary or a Machine with no usable movement is lawful remains OPEN.
No inferred origin or State repairs it.

### 7.3. Nominal Coordinates and Multiplicity

The proposed flat carrier retains two membership roles, `states` and `transitions` (Section 17). Coordinates designate
declarations; their spelling and order introduce no additional member identity.

Legal membership is set-like, but Candidate meaning preserves every declared occurrence before judgment. Repeated
selection, ambiguity and collision cannot be silently merged into a lawful relation. Independently identified
Definitions remain distinct even when their representations can be shared (Section 18).

### 7.4. Origin Condition

`Unestablished` is Kontrakt's intrinsic condition before the first State establishment of an application. It is a
positively established origin, not a user-defined State or absence of a value.

First establishment requires an approved movement from `Unestablished`. There is no default initial State. If several
first movements are declared, the applicable State use and governing law must determine the movement without ambiguity.
An ordinary Transition cannot establish the first State.

The origin cannot be a target or be re-entered by movement. Section 12 distinguishes it from unavailable or damaged
observations.

### 7.5. Sink and Closure

A sink has no outgoing Transition in the complete declared relation; it requires no separate terminal-State declaration.
This topology does not establish Operation success or completion. Nor does it settle other obligations or imply that
resources or prior observations are no longer in use (Section 16).

### 7.6. Independent Machine Surfaces

Each Machine surface has an independent identity and closed relation. Common names or backing do not imply a shared
current condition.

Distinct Machine surfaces may reuse a carrier under Section 5.2. The cardinality of Machine bindings and their joint use
within an Interface or Interaction remain OPEN. Realization cannot invent a product state space; any later multi-surface
law must preserve the separate authorities and define the exact scope of joint obligations.

## 8. Interface, Operation and Interaction Composition

### 8.1. Definition and Selection

Under ADR-0046, ADR-0047 and ADR-0088, an Interface exposes Operations and the Interaction Manifest selects their
governing Contracts. These selections do not determine Operation Definition meaning unless its owning law expressly
provides otherwise.

Machine registration is an explicit IDL binding. State-Machine requirements apply alongside the independent 1D
selections. A State use within that bound scope may identify the required condition without repeating the Machine or
Transition reference when its meaning is unambiguous.

A short State reference must resolve through the admitted declaration and binding relations. It is not a global search
by name, type or availability. If multiple distinct qualified meanings remain, the reference must be made unambiguous
before lawful use. An unbound or unauthorized carrier supplies no State authority.

An Interface-level Machine relation does not grant every Interaction movement participation. Section 8.3 distinguishes
the binding from application sharing. Exact IDL syntax, scope inheritance and selection cardinality remain OPEN.

### 8.2. Movement, Observation and Absence

A State reference is a name for declared meaning; it does not itself say whether a condition is required, observed or to
be established. The admitted use position and its Contract law must determine that obligation. Requiring the user to
repeat information already fixed by the IDL and Machine is unnecessary.

The following distinctions guide the revised use model. They are not new 1D roles or a chosen API grammar.

| Use                   | Meaning under consideration                                                                            |
|-----------------------|--------------------------------------------------------------------------------------------------------|
| Condition requirement | A declared boundary requires an established condition, with no implied movement.                       |
| Movement              | A declared boundary requires a lawful change to a specified State under the approved Machine relation. |
| Observation           | An admitted consumer obtains State meaning without acquiring movement authority.                       |
| Explicit absence      | No State-Machine relation of the specified role applies.                                               |

A movement cannot be inferred from observation or from a State's name. No Transition reference need be authored at a use
position if the complete declared relation and applicable context determine it. When they do not, Kontrakt must not
invent an arbitration rule. Whether a particular use requires a source restriction, and how that restriction is
expressed, remain OPEN.

Missing material and failed resolution do not express Explicit Absence. The earlier Transition-selection-only model is
not the baseline for resolving these decisions.

### 8.3. Selection Cardinality and Correspondence

Reference resolution preserves the scope of each declared use. Complete coverage of the relevant binding domain is
required before claiming a unique qualified meaning. Distinct bindings cannot be collapsed merely because they select
the same Machine Definition or reuse its carrier. Resolution may converge only where the owning laws establish the same
reference and applicable meaning.

Cooperating Operations may use one Machine Definition without using the same binding or application. Conversely,
different Operation identities do not necessarily imply separate applications. Shared control requires lawful
application correspondence (Section 12); matching State names and carrier references cannot establish it. The relation
introduces no implicit cross-flow wait or order under ADR-0055.

Exact cardinalities, qualification of multiple conditions and the form of application sharing remain OPEN. Selecting a
Machine does not select all its States or grant all movement and observation rights. A reference outside the admitted
scope cannot be repaired through a broader lookup.

### 8.4. Composition Boundary

Composition judges the relation among established Definitions and their selections. It may require independent results
at an indivisible boundary but cannot create movement or alter endpoints.

The Interaction Manifest identifies obligations and their semantic dependencies. State use and movement placement follow
declared contractual positions and admitted relations rather than host call order. No new pipeline or total execution
order is implied.

## 9. Relationship to the Contract Pipeline

### 9.1. Inbound Boundary

The inbound order is Input, selected Canonicalization, Admission and Lowering. Input owns presentation, Canonicalization
its representative, Admission its continuation judgment, and Lowering the complete candidate set for the Operation
(ADR-0067). Their successful results establish no State by themselves.

Before lawful Core entry, the complete candidate set and applicable Fact, standing Invariant and movement obligations
must satisfy their respective laws (ADR-0067 Section 17). Movement is not an Input or Lowering conversion and cannot
reverse the one-way pipeline or reopen presentation as Core information.

### 9.2. Core and Result-Side Boundary

Fact owns information and Invariant its standing integrity. When movement concerns the same Change Proposal, the
independent judgments and indivisibility of ADR-0069 Sections 16–17 apply.

The Operation receives ordinary parameter values through lawful supply relations, not State-Machine realization
authority. Its declared result is the sole Operation-owned contractual result surface (ADR-0088 Section 7).

Successful Operation Completion requires applicable result-side movement obligations. Entry-side and result-side
obligations must be distinguished by their declared boundary; neither permits the compiler to apply one selection twice.
Boundary selection, including whether one Interaction may declare both, remains OPEN.

### 9.3. Outward Boundary

Publication owns outward authority and Output the Outward Result. Neither is authorized merely by observing a State or
establishing movement. Publication refusal alone does not reverse an established movement or independent Core result.

Any outward State claim requires admission under the Publication and Output laws. Internal observation (Section 10)
grants no public State representation.

### 9.4. Budget, Capacity, Policy and Governance

Movement permission neither establishes Budget availability, Capacity admission nor Policy permission; their success
likewise grants no movement authority. Any required joint establishment preserves each owner (Section 14).

Version and Governance govern World qualification and application continuity (Section 22). Policy defines the operating
World and Governance determines its application. They provide a separate route for adapting the applicable contractual
control without adding an implicit exception to the bound Machine. State observation selects neither an operating mode
nor a World by itself. Any admitted dependency preserves both authorities.

### 9.5. Independent Continuation

Continuation requires satisfaction of every obligation at the declared boundary. One successful result cannot substitute
for another. Under ADR-0057 Section 4.3.3, an initial refusal must not suppress another independently reachable judgment
at the active boundary.

This defines required results, not execution sequence. A generic continuation Boolean cannot replace owning judgments.

## 10. State Observation and Contractual Control

### 10.1. Contract Results as Movement Basis

Movement may consume another Contract's established result when the owning laws admit the relation. The requirement
identifies its meaning, application correspondence and boundary. A generic success assertion is insufficient if it loses
the required subject, result meaning or attribution.

Consumption follows ADR-0063 and ADR-0075 rather than repeating or reinterpreting the producer's judgment. Dependency
must be declared, not inferred from execution order.

### 10.2. Established State as Required Basis

This proposal admits an established condition as a semantic source for a Contract that explicitly requires it.
Observation grants no Transition or authority to replace the current condition.

The consumer must identify the application and required condition, then obtain an observation applicable to its judgment
and valid for its use. A State Definition asserts no actual establishment.

Each consumer retains its judgment law. Fact-local Invariant cannot acquire an external State dependency (ADR-0069);
Admission retains its Input-owned observation law unless its ADR expressly admits another relation. This proposal
creates no general State-query capability.

### 10.3. State-Preserving Control

A State-preserving action could require an independent condition. Repeated partial fulfillment, for example, could
require `Active` without establishing another State each time. Fact and Invariant still own the information and
integrity.

This illustrates condition-dependent control without a movement, not an implicit Operation permission matrix or
self-transition. Observation alone must not be mistaken for such a control requirement. Its use position, consuming
authority, validity boundary and outcome when the condition is unsatisfied remain OPEN. Until admitted by an owning law,
the example is not an executable V1 Contract.

### 10.4. Control Relation and Applicability

Only an explicitly admitted requirement can make continuation depend on a condition. It must distinguish the required
condition from the actual one and the consumer's observation from producer establishment.

Applicability under ADR-0063 qualifies a bound source for use; it does not decide movement. A valid observation of the
wrong State may support refusal rather than non-entry. Section 12 governs unavailable observations.

An inferred implementation marker cannot satisfy the requirement. An established condition alone does not make
independent Contracts applicable.

### 10.5. Dependencies and No Hidden Workflow Authority

Semantic prerequisites must be explicit and distinguished from implementation dependencies. Observation or movement
permits no Contract to invoke another Contract, select a new Interaction or repeat a pipeline position.

Judgment requires Complete Basis. ADR-0063 Section 8.7 prohibits satisfying cyclic establishment prerequisites through
provisional authority, independently of whether the Machine topology admits cycles.

## 11. Relationship to the Implementation Pipeline

### 11.1. Realization Boundary

State, Transition and Machine are declarative. User-supplied Operation realization follows ADR-0046, ADR-0047 and
ADR-0088; no user implementation authority is granted or required for the three State-Machine Contracts.

The Implementation Pipeline realizes the obligations of both semantic axes. Kontrakt can relate declared State uses to
approved movements across the compiled Interface and its pipelines. A proven illegal movement may be rejected before
execution; when legality depends on actual conditions, the realization must preserve the required judgment and
establishment boundary. Failure to prove a movement lawful at compile time is not itself a refusal.

Knowledge of the declared flow does not imply knowledge of every future observation or external effect. Kontrakt cannot
infer permission from ordinary control flow, invent missing movements or execute intervening business Operations merely
to reach a State.

### 11.2. Preservation Across Execution and Communication

Logical dependencies need not become separate execution stages or communication events. Realization may fuse or separate
work if required observations, judgments and correspondence remain valid at contractual use.

Physical availability is not established applicability. Notifications do not establish State, nor does a missing
notification establish absence of movement. The required observation, not its transmission, is contractual.

### 11.3. Effect and Completion Boundary

Movement and Composition govern the authority and information the machine may establish. They imply no general
external-effect atomicity. Realization must not claim an indivisible result it cannot support.

Physical retry must preserve the exact application and every required observable effect. Failed State establishment does
not authorize repeating a non-repeatable external effect; the owning Contract and realization law govern such effects.

---

## 12. Machine Application and Current Condition

### 12.1. Application Identity

A Machine Definition governs the declared vocabulary and relation. A Machine application is the exact subject governed
by that Definition; several applications may share a Definition without sharing a condition.

This draft proposes an independent semantic application identity that distinguishes continuation from a new application.
Equal State labels, carrier references, Machine Definitions or IDL Bindings alone cannot identify the same actual
subject. Equal Fact material or Operation arguments are also insufficient unless an admitted subject law establishes
correspondence.

The same application may be relevant to multiple Operations only through a lawful relation. Distinct applications must
not share current-condition authority merely because their backing or definitions can be shared. Subject declaration,
creation, scope and identity across governed changes remain OPEN. No user identifier, object identity or storage key is
prescribed.

### 12.2. Current Establishment Condition

At an applicable boundary, one exact application has one of two mutually exclusive establishment conditions:

```text
Unestablished

Established(State)
```

The State belongs to the applicable Machine Definition; origin follows Section 7.4. A lawful observation identifies
exactly one condition. Unavailability creates no third State.

Successful movement replaces the current condition without altering its Definition or invalidating earlier truthful
historical observations. Current authority and historical attribution are distinct.

### 12.3. Observation and Use

Current observation identifies the exact application under its applicable Definition and World. It supplies the
condition with the guarantee required by its consumer. An identically named historical condition does not establish
currentness.

Judgment must concern that same application. Any dependent use must preserve judgment–use correspondence through its
required boundary (Section 13.5), without prescribing a physical representation.

### 12.4. Availability and Trust

The consuming law must preserve the following distinctions where relevant:

| Case                             | Meaning                                                         |
|----------------------------------|-----------------------------------------------------------------|
| `Unestablished`                  | Positive origin condition of an exact application.              |
| `Established(State)`             | A lawfully established condition of that application.           |
| No applicable relation           | The selected role introduces no condition requirement.          |
| Unavailable observation          | The required condition cannot lawfully be obtained.             |
| Invalid or untrusted observation | The material cannot justify the required authority or validity. |

Unavailable and untrusted observations prevent lawful consumption. Neither means origin, a default State or
source-mismatch refusal. Treatment follows the owning Failure and Result laws.

### 12.5. Continuity and Restoration

Continuation preserves application identity, applicable meaning and authoritative condition. Restoration may reproduce a
previously established condition without another movement only when these guarantees are established.

Equal payload, retained history or a similar Definition cannot prove continuity. Incomplete or untrusted material cannot
establish a condition. This creates no durability guarantee; Version and World follow Section 22.

## 13. Movement Application, Judgment and Establishment

### 13.1. Actual Movement Application

A movement application concerns the exact Interaction, the applicable Machine application, the approved movement
determined under the binding law and the declared boundary. A new lawful application differs from physical reevaluation;
equal resulting conditions do not identify occurrences.

This draft proposes an independent logical Movement Occurrence when its owning judgment enters and produces an
established result. Sections 13.4 and 13.7 address its relation to State judgments. The determining basis and outcome
must remain attributable to the application, without requiring per-attempt records or history.

### 13.2. Required Basis Law

An actual movement requires the authoritative control relation and applicable condition of its Machine application.
Additional independent results are required only under an admitted relation. No implicit alternative source is allowed.

These proposed requirements express logical meaning, not IDL grammar or a physical schema. Definition-time selection
must already be established (Section 19).

```text
requirement coordinate
    movementBinding

required meaning
    the Established Binding identifying the qualified Machine, the
    declared State use and the applicable Interaction boundary

cardinality
    exactly one for the particular movement obligation

permitted absence
    no
```

```text
requirement coordinate
    currentCondition

required meaning
    one authoritative current establishment condition of the exact
    Machine application required by movementBinding

cardinality
    exactly one

permitted absence
    no
```

`Unestablished` may satisfy `currentCondition` positively; it is not permitted absence. If admitted, a non-movement
condition or observation requirement has its own basis law. It is not a missing `movementBinding`.

Each admitted predecessor requirement must specify its semantic kind, required result, source correspondence,
cardinality and permitted absence. Results needed only for completion belong at that boundary, not in a circular
prerequisite of a judgment on which their establishment depends.

The precise State-use law, approved movement determination, overall cardinality and additional requirement catalog
remain OPEN. There is no generic `result` wrapper.

### 13.3. Resolution, Binding and Applicability

Resolution obtains a source through its producer's protocol. Binding relates it to the dependent application;
Applicability qualifies that binding (ADR-0063 Section 7). Finding a source does not establish Binding; reference
possession alone does not establish Applicability.

Definition, selection, application and World determine the source domain. Another application, a similar Definition or
an earlier observation without current qualification cannot substitute. No fallback Transition or Machine is selected.

Complete Basis requires applicable bindings for every instantiated requirement at its specified cardinality. Missing,
unavailable or inapplicable sources prevent entry; an applicable observation of a different State may support a negative
judgment. Applicable Context includes only the material determining consumption, not ambient implementation state.

### 13.4. Independent Judgment

Under Section 4.3, State judges the establishment condition required at the boundary; Transition judges movement from
that condition against its declared relation. Membership and endpoint legality must already be established. Runtime
judgment cannot repair an unlawful Definition or selection.

An ordinary movement requires its exact source State; first establishment requires the intrinsic origin. Mismatch
belongs to the State-Machine refusal law, not Admission or Invariant. Allocation of negative results and their
independently observable vocabulary remain OPEN, subject to the independent judgments required by ADR-0069 Section 17.

Permission identifies the declared target as eligible for establishment. It establishes neither a new condition nor
authority over another Contract's material.

### 13.5. Judgment–Use Correspondence

Movement basis must remain applicable at establishment. Permission based on a prior source cannot justify establishment
against a different current condition without a lawful new application or valid reevaluation under the governing law.

A physical conflict may invalidate attempted use without establishing refusal. Refusal requires lawful entry into the
owning judgment. A later failed attempt cannot rewrite an earlier successful judgment.

Realization must preserve the exact subject and required observations through the joint boundary; the mechanism is
replaceable.

### 13.6. Complete Movement Outcome and Target Establishment

Movement establishes only when the complete outcome required at its boundary is satisfied, including independent
Composition results and lawful correspondence to the source condition.

Only the target of the approved movement determined under the binding law may establish. An Operation result, callback
or observed value cannot independently authorize a different target. An origin movement establishes the first State;
other movements replace the established source condition.

Where Composition requires joint establishment, target visibility must preserve the indivisibility of Section 14.

### 13.7. Occurrence Meaning and Attribution

The proposed Established Movement Occurrence identifies the application, Versioned Definition, determining basis and
outcome. Its basis retains the relevant source and independent result relations. Success identifies the established
target; refusal records its owning negative meaning without establishing a target.

Non-entry creates no synthetic Occurrence. Inconclusive execution or loss of trust cannot manufacture success or
refusal. An earlier judgment may retain its own result even when the movement outcome is indeterminate.

Whole movement outcome differs from intermediate permission. Independent State or Transition Occurrences, their result
vocabulary and identity remain OPEN (Section 20). No retention duration or physical event log is required.

## 14. Joint Establishment and Independent Obligations

### 14.1. Scope of Joint Establishment

Composition defines which changes must establish together. State and Transition judge movement over the same internal
Change Proposal as applicable Fact and Invariant judgments (ADR-0069 Sections 16–17). Each retains its subject and
authority; the proposal creates no authored or observable Contract surface.

Neither movement nor Fact change inherently requires the other. When Composition requires both, they form one
indivisible obligation. Other independently owned changes may participate only under their own Contract and admitted
Composition.

### 14.2. Indivisibility and Observation

A joint obligation succeeds in its entirety. Every required judgment must concern the same complete proposal and
applicable basis; partial success authorizes no separate constituent establishment at that boundary.

For example, if `Active` to `Closed` requires a complete result Fact, integrity refusal prevents establishing `Closed`;
movement failure likewise prevents partial establishment of that Fact. A consumer requiring the joint result must
observe a coherent combination. The example imposes no Fact change on unrelated closing movements.

### 14.3. Earlier Results and Later Obligations

Indivisibility applies only to the declared boundary. Earlier independent results retain their authority and cannot be
turned into candidates or refusals by later failure.

Outward formation and delivery do not join the movement obligation merely because they follow it. A stronger obligation
requires explicit law from the responsible Contracts. No general transaction or post-crash persistence guarantee is
introduced.

## 15. Contract Concurrency and Interference

### 15.1. Contractual Concurrency

Concurrent executions interfere contractually when their obligations constrain one another's lawful observation or
establishment. Physical contention alone does not create that relation (ADR-0055).

Interference follows semantic subjects and required relations, not State labels or Machine identities. Shared Fact or
resource obligations may constrain otherwise independent surfaces when the owning laws admit the relation.

### 15.2. Competing Movements

Two movement applications may observe the same source and independently obtain permission. This does not authorize both
target changes. Each successful establishment requires the condition and joint obligations applicable at its own
boundary.

If `Fill` and `Cancel` lead from `Active` to different targets, establishment of one prevents permission based solely on
the prior `Active` condition from justifying the other on the same Machine application. Neither movement gains priority
from this restriction.

### 15.3. Contractual Ordering and Arbitration

Required ordering must have an explicit contractual basis and scope. A partial order suffices when it preserves all
required relations; independent observations need no global ordering.

When competing outcomes differ observably, no undeclared authority may select a winner. Physical arrival or completion
order is not itself a priority rule. The owning Contract or Composition must determine lawful arbitration or admit an
equivalence relation covering those observations.

Arbitration authority, determining order and unresolved competition remain OPEN. No universal priority is implied, and
an undetermined conflict cannot be presented as having a contractually determined winner.

### 15.4. Coherent Observation Under Interference

Several individually valid observations may be incompatible. A consumer must obtain a combination lawful for its exact
application, preserving the applicable source and complete required results under the declared joint establishment
relations.

Historical truth does not ensure current applicability. A later observation cannot retroactively authorize an earlier
unlawful use. Coherence covers the requested meaning, not unrelated material globally.

### 15.5. Independent Work and Semantic Equivalence

Equal governing Definitions, World, complete basis and admitted ordering determinants must yield the same required
contract-visible outcome. Independent work may be rearranged if its observations and attribution are preserved.

The compiler may prove independence from established relations and qualified realization knowledge. Failure to prove
conflict is not proof of independence; topology alone cannot determine the effects of State-preserving actions or
outstanding work.

### 15.6. Cross-Machine and Whole-Machine Composition

ADR-0055 governs explicit Whole-Machine Composition and external interaction boundaries; this ADR creates no direct
relation between independent Contract Pipelines.

Several Machine surfaces within a Core remain OPEN (Section 7.6). Any later coordinated-change law must identify the
participating applications and independent obligations before requiring joint establishment or order. Relating surfaces
neither creates a product vocabulary nor transfers movement authority.

## 16. Movement Results, Failure and Closure

### 16.1. Outcome Boundary

Success establishes the declared target (Section 13.6). Source-mismatch refusal means that a lawful observation does not
satisfy the source requirement; it establishes no replacement condition.

Whole movement outcome differs from permission. Separate State and Transition result vocabulary and attribution remain
OPEN. Another Contract's unsuccessful application is not movement refusal.

### 16.2. Failure Attribution and Non-entry

ADR-0057, ADR-0063 and ADR-0071 distinguish the following cases:

| Case                                                 | Semantic consequence                                                          |
|------------------------------------------------------|-------------------------------------------------------------------------------|
| Unresolved declaration or incomplete HIR             | No visible complete Candidate for the dependent judgment.                     |
| Complete but unlawful Definition                     | Refusal by the responsible Definition or Composition judgment.                |
| Unlawful movement selection                          | Definition-time selection or Binding failure, not an actual movement refusal. |
| Required condition unavailable or inapplicable basis | No lawful entry into the dependent judgment.                                  |
| Applicable condition with incompatible source        | State-Machine-owned negative judgment under its law.                          |
| Another applicable authority refuses                 | That authority's own result; no partial joint establishment.                  |
| Realization cannot complete a permitted movement     | Realization failure; it is not evidence of a source mismatch.                 |
| Outcome cannot be established reliably               | Indeterminate outcome; no manufactured success or refusal.                    |

Compiler-owned unsuccessful results and recovery follow the common Result law, including unresolved ADR-0074 decisions.
Authorized diagnostic evidence may describe the outcome but cannot establish it.

Active-boundary completion follows ADR-0057. Later failure preserves earlier independent results. An unsuccessful joint
proposal creates no condition of its own; other lawful movements may independently have changed the application.

### 16.3. No Movement and Preservation

Explicit movement absence introduces neither movement judgment nor target establishment. A separately admitted condition
requirement or observation may still apply. Neither case creates a self-transition.

No successful movement in one Interaction does not prove that other Interactions left the condition unchanged. Such a
claim requires observation of that broader scope.

### 16.4. Semantic Closure and Completion

Semantic closure means that a declared movement or class of movements is no longer legal under the established relation
and condition. In the fixed acyclic profile, a movement that cannot be reached again cannot succeed later in that same
application.

Closure is distinct from Operation Completion under ADR-0088 and from the external meaning established by Publication
and Output. It also implies neither completion of outstanding execution nor the end of consumption or safe reclamation.
Realization may retire unnecessary work or coordination only when independently justified.

---

## 17. Authoring and Source Qualification

### 17.1. Source Boundary

Admitted declarative source supplies State, Transition and Machine meaning. Role grant follows ADR-0046, ADR-0047,
ADR-0071 and platform law through explicit selection and membership, not host shape.

Acquisition preserves the complete declared meaning in a coherent interpretation. Provenance identifies its evidence
without granting movement authority. Incomplete recovery, ambiguity and unsupported constructs cannot supply missing
meaning.

### 17.2. Java and Kotlin State Carriers

Both Java and Kotlin must have a natural authoring API with equivalent Contract meaning. Enum Entries are the basic
carrier for State. Separate host classes are not required for individual conditions.

For example, the following declarations express the same kind of closed vocabulary:

```kotlin
package example.order.contract

enum class OrderState {
    Draft,
    Submitted,
    Closed,
}
```

```java
package example.order.contract;

public enum OrderState {
    Draft,
    Submitted,
    Closed
}
```

Neither declaration establishes a State. The Machine's explicit membership and IDL role grant qualify each Entry under
Section 5.2. The same carrier may be selected by distinct Machines; their State identities remain separate. Host Enum
identity, ordinal and declaration order supply no movement authority.

A proposed Machine surface retains explicit vocabulary and movement membership. Endpoints refer to resolved State
Entries or the intrinsic origin source. The following example denotes the intended relation, not a new Java, Kotlin or
IDL grammar:

```text
State vocabulary
    OrderState.Draft
    OrderState.Submitted
    OrderState.Closed

approved movements
    Unestablished -> OrderState.Draft
    OrderState.Draft -> OrderState.Submitted
    OrderState.Submitted -> OrderState.Closed
```

The exact Java and Kotlin Transition and Machine carriers remain OPEN. Neither language may require a less expressive
contract or a workaround based on executable registration. The frontend interprets selected declarations under ADR-0079
and the owning 1D law; it need not instantiate Enums or execute user code to recover their meaning. ADR-0085's internal
type architecture remains Draft.

State remains payload-free. A State carrier must not introduce user-defined behavior or hidden initialization as part of
the Contract. The exact restrictions on host members and source expressions, and the SDK representation of
`Unestablished`, require review with both authoring APIs. The origin is not an ordinary State Entry (Section 7.4).

### 17.3. Resolved Meaning and Provenance

Resolution identifies nominal declarations, membership occurrences and endpoints under their applicable Authority and
Version candidate coordinates. Resolving an Enum Entry identifies its source declaration; the Machine-qualified State
Candidate also requires the admitted membership relation. An unqualified host reference cannot substitute for that
Candidate. An unresolved target is not explicit absence. Collisions that prevent unique resolution remain governed by
the common HIR law.

Acquisition order, non-determining declaration spelling and incidental implementation details such as host ordinals or
allocation history must not determine movement meaning. File layout carries no movement meaning. Admitted presentations
may converge only under Section 18's identity, qualification and equality laws.

### 17.4. No Authored Realization

This declarative surface admits no user movement body, guard, dispatcher, callback or independent executable predicate.
It introduces no expression-evaluation sublanguage. An evaluated result supplied by another Contract retains that
Contract's expression, totality, determinism and termination law.

## 18. Resolved HIR and Candidate Semantic Protocol

### 18.1. Resolved Definition Candidates

Under ADR-0071, each of the three authorities exposes a complete Definition Candidate without established authority. The
proposed determinants describe logical meaning rather than physical records.

**State Definition Meaning**

Identifies a nominal, payload-free condition qualified by its declared Machine scope, not an actual current condition.
Two Machines using the same carrier Entry yield distinct State Candidates. At resolution time the scope is a nominal
relation and requires no Established Machine Definition. Necessity is judged over the complete applicable movement and
admitted observation relations (Section 19.1).

**Transition Definition Meaning**

Identifies the nominal movement and declared scope. Its source denotes the intrinsic origin or one State Candidate; its
target denotes one State Candidate. Actual conditions and permission are not Definition determinants.

**Machine Definition Meaning**

Identifies the nominal Machine and complete declared membership. Every occurrence retains its role and resolved
declaration. Transition Candidates supply endpoint meaning without requiring duplicate determinants.

The complete relation supplies the basis for legality judgment, not legality itself. Version follows ADR-0053 and common
candidate coordinates follow ADR-0071. Member Version granularity remains OPEN (Section 22); a physical Generation
supplies no Version.

### 18.2. Typed Candidate References

The proposed logical reference domains are:

```text
StateDefinitionCandidateRef
StateTransitionDefinitionCandidateRef
StateMachineDefinitionCandidateRef
```

Each reference identifies the exact current candidate of its semantic kind, with its resolved Identity and Version.
Selection uses the common IDL Binding Candidate reference. A direct member or endpoint observation identifies its owning
candidate and role; the two fixed endpoints need no independent coordinate reference domain.

A nominal Machine scope may need to be referenced before its complete Candidate is resolved. These references are
distinct but must preserve the same nominal identity; representation remains Design. This relation implies no cyclic
authority establishment.

Reference-kind safety applies even with shared encoding. Candidate references cannot satisfy Established Definition or
actual application requirements.

### 18.3. IDL Binding Candidates

A Binding Candidate records the declared use rather than modifying Definition meaning. It preserves:

- The selecting scope and semantic subject, including Interaction and Operation correspondence where applicable.
- The selection role and declared occurrence.
- The exact resolved Machine and member Candidate references with applicable Version coordinates.
- Any admitted qualifier determining the use boundary or subject relation.

For a State use, the member reference identifies the Machine-qualified condition, not a globally identified carrier
Entry. If an approved movement is expressly selected, the Binding identifies that Transition; if it is determined from a
State use, the Binding must preserve the determinants required by that law. No actual condition or permission is
established by HIR.

The precise role and qualifier vocabulary, cardinalities and source restriction law remain OPEN. Explicit absence means
non-selection of the applicable role, not a failed resolution. A complete binding-domain observation must justify any
claim to a unique meaning under Section 8.

### 18.4. Information Retention and Cardinality

HIR retains every resolved membership and selection occurrence, including multiplicity and completed collisions. Thus
distinct resolved Transitions with identical endpoints remain available for legality judgment. A complete unlawful
interpretation is not incomplete merely because it violates the Contract.

Ambiguity cannot produce an invented reference. ADR-0071 allows visibility of complete unlawful meaning only when
representable without inventing unresolved references; otherwise its unsuccessful formation boundary applies.

Each endpoint coordinate is singular. Membership covers the entire declared domain, even when empty. Acquisition and
host parameter order may be retained as provenance but do not determine movement meaning in the flat profile.

### 18.5. Semantic Equality and Convergence

Identity and equality follow ADR-0063 and ADR-0071. Each comparison preserves the complete meaning of its subject:

- State: nominal condition and Machine authority scope, including the qualified declaration correspondence.
- Transition: nominal identity, scope and directed endpoint relation.
- Machine: vocabulary and movement relation, including member identities and meaning.
- Binding: selecting subject, role, target correspondence and meaning-determining qualifiers.

Candidate equality preserves declared multiplicity and completed conflicts. Legal set equality cannot erase an unlawful
declaration. Equivalent content does not merge nominal Definitions or distinct Versioned Definitions. A shared carrier
Entry does not merge State Candidates belonging to different Machines.

Observation equality includes exposed reference correspondence. Different admitted source carriers converge only when
their determinants, role grants and authoritative identity agree. Non-determining source evidence may remain with its
producer. Carrier erasure and content equality alone establish no current validity.

### 18.6. Resolved HIR Candidate Protocol

ADR-0071's read-only protocol supplies complete Definition and Binding Candidate projections. Definition projections
expose the reference, resolved Identity and Version coordinates, and determinants in Section 18.1. Binding projections
expose Section 18.3's complete relation. Equality follows Section 18.5.

The fine-grained observations are:

| Projection                              | Complete observation                                                                                        |
|-----------------------------------------|-------------------------------------------------------------------------------------------------------------|
| State Candidate Identity and Scope      | Exact State candidate and its nominal Machine authority relation.                                           |
| Transition Candidate Endpoints          | Exact Transition candidate, source condition and target State candidate correspondence.                     |
| Machine Candidate State Membership      | Whole declared State membership, including multiplicity and completed collisions.                           |
| Machine Candidate Transition Membership | Whole declared Transition membership with its exact declaration correspondence.                             |
| Selected Member Meaning                 | One unambiguously resolved member of the exact owning relation and its complete required meaning.           |
| Interaction State-Machine Selection     | Complete declared relation for the selected role, with target correspondence or expressly declared absence. |

Equality preserves the projection's subject, exposed relation and completeness. One member does not establish membership
coverage; endpoint observation alone does not establish lawful membership.

These projections grant neither movement permission nor actual condition authority. Derived analysis is not a Candidate
determinant (Section 21.7). CRI may prepare compiler-time relations (ADR-0077 Section 14.7), not establish selection
legality or interpret current State.

### 18.7. HIR Seal and Visibility

Seal requires complete resolved meaning and referenceable direct relations for the observation unit. It preserves source
interpretation and judgment correspondence. An unlawful endpoint membership or prohibited cycle may be fully resolved
and therefore is not inherently a Seal failure.

Complete Machine membership visibility requires coherent coverage of the declared domain. Recovery or incomplete
relations cannot be published as complete; a partial projection is lawful only within its defined scope.

Seal establishes neither Definition legality nor Binding. Seal failure belongs to the compiler under ADR-0071, with no
synthetic owning refusal for a judgment that could not enter.

### 18.8. Handoff and Protocol Evolution

Definition Establishment consumes visible HIR and Section 19's independent prerequisites. It must not reconstruct
omitted meaning from source, host objects or compiler-private knowledge. Resolved meaning and required determinants
remain traceable to the outcome.

ADR-0071 and ADR-0075 govern retention, lifetime, visibility and subsequent consumption. Candidates cannot replace
authoritative observations. Compatible protocol extensions may add qualified observations without changing Definition
meaning; unknown required meaning cannot be ignored or treated as absence.

## 19. Definition Establishment and Composition

### 19.1. Judgment Inventory

Each authority establishes its own Definition under ADR-0063, using resolved meaning rather than actual movement.
Success preserves the complete legal candidate meaning and applicable Authority and Version.

The proposed judgment allocation is:

| Judgment                | Owner and subject                                                      | Judgment law                                                                                            |
|-------------------------|------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------|
| State Definition        | State; exact resolved condition candidate                              | Admitted nominal condition, its scope and payload-free declared meaning (Section 5).                    |
| Transition Definition   | State Transition; exact resolved movement candidate                    | Admitted source and target meaning, nominal movement identity and endpoint law (Section 6).             |
| Machine Definition      | Explicit State Machine Manifest; complete resolved membership relation | Exact membership, closure, endpoint correspondence and topology under the admitted profile (Section 7). |
| Interaction selection   | IDL/Composition; exact complete selection relation                     | Explicit role, cardinality, exact target correspondence and boundary qualification (Section 8).         |
| Interaction Composition | Applicable Composition; established selected Definitions               | Compatibility and complete application requirements under Sections 8–10 and 13–15.                      |

State necessity is relational. The isolated State judgment establishes the admitted declaration; the Machine or
applicable Composition judges necessity under Section 5.1 over the complete relation. Which of these higher-scope
judgments owns the question if observation is admitted remains OPEN. State establishment therefore does not require the
full Machine authority that depends on it.

### 19.2. Definition-Time Basis Requirements

The proposed basis arrangement distinguishes nominal Machine scope from an Established Machine Definition. State
Establishment consumes its complete visible Candidate under Authority and Version law. It requires no actual condition,
movement Occurrence or Established Machine Definition merely to establish the declaration.

For each State endpoint of a Transition Definition:

```text
requirement coordinate
    sourceStateDefinition (when the source is a State)
    targetStateDefinition (for the target)

required meaning
    the exact Established State Definition corresponding to that endpoint

cardinality
    exactly one for each applicable endpoint requirement

permitted absence
    no
```

An origin source does not instantiate a State Definition requirement; this is not permitted absence. The target always
requires its State Definition. Endpoint and scope correspondence survive physical reuse.

For each Machine membership occurrence, after lawful membership selection:

```text
requirement coordinate
    memberDefinition (for that exact membership occurrence)

required meaning
    the exact Established State or State Transition Definition
    targeted by that membership role

cardinality
    exactly one for each applicable member requirement

permitted absence
    no
```

The complete domain determines all member requirements; a fully resolved empty role instantiates none. Machine legality
follows Section 7.2. Reusing one Established Definition for distinct legal uses does not merge their basis relations.

For the proposed State-use Binding and its dependent Composition, the requirements depend on the admitted role:

```text
requirement coordinate
    selectedMachineDefinition
    selectedStateDefinition (for a State use)
    selectedTransitionDefinition (if expressly selected)
    selectedOperationDefinition (for an Operation-bound use)

required meaning
    the exact Established Definition corresponding to each
    applicable selected role

cardinality
    exactly one for each applicable role

permitted absence
    no
```

Operation Definition is required by an Operation-bound selection, not by Machine Definition. A Transition not expressly
selected is determined under the admitted movement law; the corresponding Definition and membership must still be
authoritative before movement judgment. If Binding precedes full Composition under its owning law, those judgments
remain distinct. A Composition-only prerequisite cannot become a Machine prerequisite. The final Binding decomposition
remains OPEN pending the role and qualifier decisions.

### 19.3. Resolution, Applicability and Complete Basis

The source domain follows each requirement's exact resolved designation, Authority, semantic kind and Version.
Resolution must obtain the Established Definition, not merely its Candidate. Binding and Applicability follow ADR-0063
Sections 7–8.

Complete Basis requires the entire relevant membership or selection domain. Failure to observe another candidate does
not prove closure. Declaration fixes each target; no similar Definition or alternate Version can substitute. Unresolved
or ambiguous required targets prevent entry.

Scope, Version and World qualify consumption. No actual runtime condition is a Definition-time prerequisite. Reuse
follows Section 23.

### 19.4. Semantic Prerequisite Order

The proposed dependencies establish nominal State Definitions before Transition Definitions, then the closed Machine.
Selection legality may consume complete HIR before Definition Establishment; authoritative Binding and Composition
require the relevant Established Definitions.

These are semantic prerequisites, not compiler Pass order. Coherent nominal resolution may include mutual references
without circular established authority. ADR-0063 Section 8.7 forbids provisional Definitions from satisfying cyclic
establishment prerequisites. Movement topology is governed separately by Section 6.3.

### 19.5. Legality and Composition

Judgment retains the interpreted declaration even when rejecting it. Machine legality requires unique membership and
endpoint correspondence under its complete relation and admitted topology profile (Sections 6–7). No inferred movement
repairs a missing relation.

Composition requires a State or Transition use to belong to the qualified Machine and judges its declared subject and
boundary correspondence, not the Operation algorithm. A binding cannot authorize movement in another Machine that reuses
its carrier. If observation is admitted, its complete requirements must be compatible with the offered observations
under the owning laws. One satisfying example cannot prove general compatibility.

Composition establishes lawful application obligations, not actual permission or State. Observation-control
compatibility and boundary-specific requirements remain OPEN.

### 19.6. Establishment Result and Handoff

Each lawfully entered Definition judgment produces its owning result. Success establishes Section 20's complete
Definition Material; refusal retains candidate and judgment attribution. Missing prerequisites prevent entry, while
unsuccessful compiler computation follows the common Result law.

One successful Definition does not establish the entire Machine or Interaction Composition. The World exposes lawful
Definitions and Bindings at their required visibility boundary. Established material preserves consumed meaning; neither
source evidence nor derived analysis substitutes for missing determinants.

---

## 20. Established Material, Identity and World Placement

### 20.1. Material Classification

The proposed classification distinguishes independent Definitions from actual application material without requiring
separate physical records:

| Material                                  | Proposed semantic role                                                                     |
|-------------------------------------------|--------------------------------------------------------------------------------------------|
| Established State Definition              | The exact nominal condition and its Authority and Version relation.                        |
| Established State Transition Definition   | The exact directed movement with established endpoint correspondence.                      |
| Established Machine Definition            | The complete lawful vocabulary and movement relation.                                      |
| Established IDL Binding                   | The exact authoritative selection and its admitted qualifiers.                             |
| Machine application and current condition | Authority-specific actual material identifying the applicable established condition.       |
| Established Movement Occurrence           | The actual movement application, determining basis and established outcome (Section 13.7). |

State and Transition Definitions remain separately referenceable when sharing backing with the Machine. Membership need
not duplicate Definition meaning. A current State does not inherently require a separate Occurrence.

Current-condition authority differs from historical movement attribution. Independent occurrence families for State
judgment, Transition permission and whole movement outcome remain OPEN. Relation-only observations may suffice when
independent identity or result authority is unnecessary.

### 20.2. Established Definition Meaning and Identity

Established Definitions preserve Section 18.1's determinants and the establishing Authority. Owning Authority Binding
and Version Binding follow ADR-0063 Section 6 and ADR-0053.

State retains its Machine-qualified nominal scope and established declaration correspondence; Transition retains its
endpoints through Established State Definition references or intrinsic origin. Machine retains complete authoritative
membership through Established member references. Binding preserves the selected Definition identities and selection
correspondence.

Runtime values cannot reconstruct established meaning. Content equality, exact Definition reference equality and
application identity remain distinct, including across Versions.

### 20.3. Reference Domains

The proposed Established Definition reference domains are:

```text
StateDefinitionRef
StateTransitionDefinitionRef
StateMachineDefinitionRef
```

IDL selection uses the common Established Binding reference. Actual applications and movements require exact
referenceability (ADR-0063 Section 6.5). `StateMachineApplicationRef` and `StateMovementOccurrenceRef` are proposed
names; their existence and identity determinants remain OPEN (Sections 12–13 and 25).

Current-condition observation needs no separate reference domain if the application and its established relation provide
the required identity, currentness and correspondence. A member or endpoint can be observed through its Definition
without another independent Definition.

No reference encoding is prescribed. Candidate and Established references remain distinct semantic kinds regardless of
encoding.

### 20.4. Canonical Contract World

Under ADR-0063 Section 10, the Canonical Contract World contains established Definitions and authoritative IDL Bindings.
Their protocols preserve lawful membership, movement and selection; the World does not absorb their authority. Actual
conditions are not Definition determinants.

Actual applications and movement results are outside Definition membership, retaining the World and Version relations
that determine meaning or applicability. Backing may be shared without erasing this distinction.

A complete World observation cannot mix incompatible Definitions or Bindings. Actual conditions require their own
applicable observation. World visibility does not prove application availability, and condition unavailability alone
does not erase a Definition.

## 21. Established Semantic Protocol and Legal Consumption

### 21.1. Protocol Boundary

The Established Semantic Protocol exposes owner-established meaning under ADR-0063 Section 11 and ADR-0075. Each
observation identifies its exact subject and provides the required completeness and validity guarantee. Implementation
internals and source evidence confer no authority.

Kontrakt-controlled mediation obtains and qualifies the observation. The producer owns its meaning; consumers gain no
right to manage or reconstruct private material. Logical mediation requires no separate transport mechanism.

### 21.2. Established Definition and Binding Projections

Complete Definition projections expose the exact reference, Authority and Version with Section 20.2's determinants.
Equality preserves the complete observation, including member or endpoint correspondence.

A Binding projection exposes the selecting scope and subject, role, target Definitions and admitted qualifiers; equality
covers that relation. A State use retains its Machine-qualified correspondence even when a carrier is shared. Binding
neither asserts actual application nor grants movement permission. Explicit absence remains distinct from
unavailability.

### 21.3. Direct and Fine-Grained Definition Observations

The proposed definition observations are:

| Projection                              | Complete observation                                                                                                                                 | Scope of equality                                             |
|-----------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------|
| Established State Condition             | Exact State Definition and its declared nominal scope.                                                                                               | The exact reference and condition meaning.                    |
| Established Transition Endpoints        | Exact Transition Definition, source condition and target Definition.                                                                                 | The exact directed relation and its reference correspondence. |
| Established Machine State Vocabulary    | The complete authoritative State membership.                                                                                                         | The exact Machine and entire membership relation.             |
| Established Machine Transition Relation | The complete authoritative Transition membership and available direct endpoint relations.                                                            | The exact Machine and complete exposed relation.              |
| Established Selected Member             | One exact member and required meaning under its authoritative membership.                                                                            | The member correspondence and complete exposed meaning.       |
| Established State-Machine Use           | The qualified Machine and referenced State or Transition, selecting subject and admitted use relation, or explicit absence under the applicable law. | The complete selected-role observation.                       |

One selected member establishes no coverage of the others. A complete relation includes the entire declared domain
without exposing storage order when it is non-semantic. Consumers rely on established endpoint legality rather than
judging it again. The observation-selection projection depends on Section 10's admission decision.

### 21.4. Actual Condition and Movement Observations

These proposed projections depend on the application and occurrence decisions in Sections 12–13 and 20.

**Machine Application Observation**

Identifies the exact application and its applicable Machine Definition relation, not its entire history or
implementation.

**Current Establishment Condition Observation**

Exposes one authoritative condition for the application, qualified to the required use. It distinguishes positive origin
from an established State. Equality preserves application, authority and condition correspondence, not merely a label.
It does not prove validity for a new judgment.

**Established Movement Occurrence Projection**

Exposes the exact occurrence reference, Versioned Definitions, determining basis and established outcome. Success
preserves source-to-target correspondence; refusal preserves the owning negative judgment. Equality covers the complete
occurrence and attribution. A physical attempt is not an occurrence.

Historical movement cannot substitute for current condition without valid producer-owned correspondence. Separate State
or Transition judgment projections are required only when the owning outcome law establishes independently observable
material. Their catalog and reference domains remain OPEN.

### 21.5. Coherence, Coverage and Availability

For a complete vocabulary or relation, the producer must establish coverage of the requested domain, including the
absence of additional members. A selected-member observation supplies only its qualified meaning. Consumers cannot
amplify either guarantee.

Multiple observations must be compatible under the applicable law; a shared numeric Generation or State spelling does
not establish coherence. Joint actual observations follow Sections 14–15.

Availability follows ADR-0063 Section 11.6. Non-retention or non-materialization does not by itself establish semantic
absence. Unavailable required meaning prevents dependent consumption; untrusted material cannot serve as an origin or
successful negative query.

### 21.6. Consumer Authority and Disclosure

Consumers may rely on the complete meaning they are entitled to observe. Observation transfers no establishment
authority and permits neither reconstruction of undeclared movements nor permission inferred from implementation.

Possessing a reference does not authorize public disclosure. Publication, Output and Diagnostic Evidence govern their
respective outward presentations; internal State, selection and failure material require the owning disclosure law.

### 21.7. Derived Knowledge Boundary

The declared relation supports derived knowledge about future movement. It is not another State or Machine Definition
and remains qualified to its determinants.

Topology, for instance, supports reachability but does not establish future Operation effects or concurrent
independence. Those analyses also require applicable realization and other Contract knowledge.

Derived products follow their own producer protocols. They may discharge an obligation only when its guarantee is proven
under Section 24, without replacing owning authority. No specific analysis or index is required in Machine Definition
material.

## 22. Version and Governed Application Boundary

### 22.1. Definition Identity and Version

Version is an explicit authority coordinate (ADR-0053), not a physical revision or automatic conversion. The applicable
Versioned Definition and Binding determine application meaning; equal names or endpoints in another Version cannot
authorize substitution.

Whether member Definitions have independent Version histories or a single Machine Version relation remains OPEN. Either
law must preserve authoritative identities and complete relations. A changed Interaction selection need not change
Machine Definition unless it changes a Definition determinant.

### 22.2. World Qualification

The applicable World qualifies Definitions and Bindings explicitly wherever required. Actual condition currentness
differs from the current validity of compiler-produced World observations.

Publishing a new World establishes neither a Transition nor the end or transfer of earlier applications. Version and
Governance must authorize any continuity or migration.

### 22.3. Existing Applications and World Change

If concurrent Worlds are admitted, each application retains its qualified meaning. A shared actual subject or resource
obligation may still create interference across Worlds.

Governance (ADR-0056, Proposed) and the owning Contracts govern new application admission, continued consumption and
transfer. This ADR selects no replacement policy. Application identity and migration cannot follow merely from
implementation retention.

## 23. Current Validity, Reuse and Semantic Preservation

### 23.1. Equality and Validity

Reference equality, complete Definition equality and narrow observation equality provide different guarantees. Reuse
requires current validity for the requested observation under ADR-0075, including relevant determinants and lawful
reference correspondence.

Historical results need no new judgment merely for lawful observation. A new movement requires its own applicable
authority; equal data or earlier permission cannot authorize a different application or condition.

### 23.2. Membership and Coverage Changes

Reuse of a complete relation requires current domain coverage. Adding an outgoing Transition may leave a member
observation valid while invalidating a claim to complete coverage, even if every previous member is unchanged.

A changed selection may likewise affect application without altering the selected Definition. Adding another eligible
binding can invalidate a previously unique State resolution even if the selected carrier and its Entries are unchanged.
Consumers must preserve the direct relation and any negative or complete-coverage guarantee they require.

### 23.3. Reuse of Derived Knowledge

A producer must establish current validity of derived knowledge for the requested meaning. Unchanged topology does not
justify reusing a proof that also depends on a changed Operation effect.

Dependency and projection scope determine the required observation. Physical grouping introduces no semantic dependency;
optimization cannot conceal a required determinant.

### 23.4. Protocol and Representation Freedom

Representation and evaluation changes do not constitute movement or new Definition. Protocol evolution permits different
realizations of the same observation, but unsupported required meaning cannot be omitted for apparent compatibility.

V2 may retain or derive only needed material when meaning, coverage and current validity are established. Full
recomputation and incremental realization of the same application and determinants must preserve the same required
observation. No caching or dependency algorithm is prescribed.

## 24. Contract–Implementation Separation and Conformance

### 24.1. Replaceable Realization

Kontrakt may derive any realization from established State-Machine and other applicable Contract meaning, eliminating
unnecessary work and intermediate representations when observations are preserved. Logical authority separation requires
neither physical indirection nor materialization of every relation. No particular interpreter, concurrency model,
storage or communication mechanism is contractual.

### 24.2. Preservation of Judgment and Establishment

Proof or reuse may discharge computation only by establishing the same guarantee for the exact application. Lack of
proof is not evidence of violation; proof for one application does not authorize another. Discharge preserves judgment
meaning and attribution without removing required occurrences or inventing results.

Optimization must preserve complete establishment, current-condition correspondence and applicable Composition. Removing
an observation or changing joint scope is lawful only if every required observation survives. Final-value equality alone
cannot preserve required intermediate judgments or attribution.

### 24.3. Concurrency, Communication and Security

Concurrent realization preserves Section 15's observation and establishment laws. Physical reordering cannot determine a
different winner without admitted ordering authority. Stale, corrupted or unauthorized material cannot become
authoritative through optimization.

Authority isolation applies across source resolution, Binding, actual application and observation. A State from a
different Machine or application cannot discharge a requirement merely because its value or representation agrees. Reuse
must also preserve the resolution domain (Section 23.2). Public or implementation-provided Enum values are not evidence
of actual State establishment.

Consumption needs no separate transfer, but its required subject, guarantee and coherence remain. Physical ownership,
publication and lifetime must support them; implementation choices are outside this ADR.

Resource exhaustion, unavailable observation and indeterminate realization remain distinct from Contract refusal.
Security and resource obligations follow their common laws; no new durability or external-effect atomicity is implied.

### 24.4. Independent Conformance

Conformance must be judged independently of the chosen realization. Generated code, optimized execution and retained
analysis cannot certify themselves. Verification compares the established Definitions and Bindings, application and
basis, owning results and required observations.

It must distinguish unlawful declaration from non-entry, refusal from physical failure, and partial result from complete
establishment. It must preserve authority under stale observations, competition, repeated attempts and incompatible
Worlds. Conformance must include same-name States, shared carriers with distinct Machine authority, multiple bindings
and wrong-application substitution. A correct final State label is insufficient if the required subject or judgment
attribution is wrong. Test generation, proof mechanisms and scheduling belong to separate designs.

## 25. Open Decisions

The following questions require decisions before acceptance. Agreed Machine-qualified State Identity and the basic Enum
carrier are not open choices; their detailed binding, identity and source laws still require completion. The proposed
laws do not supersede the existing Accepted ADR-0050.

| Question                         | Scope requiring decision                                                                                                                                                                                                                                 |
|----------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| State necessity                  | Whether admitted observation and condition-dependent continuation can justify a State independently of outgoing movement, including distinct sink conditions (Section 5.1).                                                                              |
| Movement identity and topology   | Whether endpoint uniqueness, no self-transition and acyclic movement remain semantic restrictions or profile restrictions; how repetition and correction relate to new governed applications (Sections 6–7).                                             |
| Machine closure                  | Legality of empty or unusable movement surfaces; admission and Composition of several Machine surfaces (Section 7).                                                                                                                                      |
| Identity and scope qualification | Exact Machine-qualified State determinants; binding roles, reference disambiguation, and the distinction between shared Definitions, Bindings and applications (Sections 5, 8, 12 and 18–20). Carrier reuse across Machines is agreed.                   |
| State use and selection          | Meaning of a State reference at each admitted position, required or established condition, preservation and observation; precise IDL qualification, source restriction and movement determination; cardinality and boundary composition (Sections 8–10). |
| Application subject and identity | Exact authored subject relation, positive creation/origin law, continuity, new application versus repeat application, and relation to World and Version (Sections 12 and 22).                                                                            |
| Required Basis                   | Exact declared predecessor-result requirements, their legal boundaries and the observation-control requirements admitted by each owning consumer (Sections 10 and 13).                                                                                   |
| Independent judgment allocation  | Distinct State and Transition judgment laws and result attribution, including origin and observation-only cases (Sections 4.3 and 13.4).                                                                                                                 |
| Movement result and occurrence   | Exact established outcome vocabulary, permission versus establishment material, separate occurrence existence and references, historical attribution and authoritative current condition projection (Sections 13, 16, 20–21).                            |
| Contractual arbitration          | Exact lawful ordering determinants, ownership of conflict resolution and outcome of unresolved competition; cross-surface coordination (Sections 14–15).                                                                                                 |
| Authoring and Definition closure | Equivalent Java and Kotlin Transition and Machine APIs, State carrier qualification, role grant, Definition/Basis arrangement and State necessity judgment ownership (Sections 17–19).                                                                   |
| Version and Governance           | Version granularity, governed continuity or migration, existing application law and compatibility of different Worlds (Section 22).                                                                                                                      |
| Outward meaning                  | Whether and how Publication or another explicitly authorized consumer can observe actual State, and exact public failure presentation under the owning law (Sections 9, 16 and 21).                                                                      |

Unchosen implementation mechanisms are not open Contract decisions. The unresolved meanings above affect legality or
required observations and prevent this draft from passing the 1D closure gate.

## 26. Consequences

The three State-Machine Contracts retain independent declarative authority. Explicit relations connect them to the other
axes; implementation progress supplies no control authority. Machine-qualified identity permits carrier reuse without
sharing State authority. The proposed condition and observation laws would let an established State constrain or inform
other work without movement, subject to the applicable owning law.

Definition, Binding, actual judgment and target establishment remain distinct. The proposed protocols preserve their
meaning without dictating realization. Joint establishment preserves each independent authority.

This revision proposes contractual constraints on concurrency, not an arbitration policy or implementation. Replacing
realization must preserve required observations, movement authority and attribution. Section 25 remains open until
explicitly decided.