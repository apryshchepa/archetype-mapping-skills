---
name: rules-archetype-mapper
description: Transform domain requirements into a Rule Archetype model (Arlow & Neustadt, ch. 12). Separates business rules from system artifacts, builds the factbase (RuleContext) of Propositions and Variables, expresses each Rule in Reverse Polish Notation, and designs ActivityRules, RuleSets and audited RuleOverrides. Produces implementable model with explicit concept mapping and unmapped concepts sections.
argument-hint: "[domain requirements or feature description]"
---

# Rules Archetype Mapper

Transform any domain where **decisions depend on the current state of the business** into an explicit, inspectable rules model. A rule is a constraint: it either states a fact about the business (`minimumAge = 18`) or conditionally triggers a business activity (`if customerAge >= minimumAge then sellPolicy()`).

The model follows formal logic: **Propositions** (statements with a truth value), **Variables** (symbols with values), **quantifiers** (comparisons producing Propositions), and **Boolean operators** (`AND`, `OR`, `XOR`, `NOT`). Rules are evaluated against a factbase — the **RuleContext** — like a lock (Rule) and a key (RuleContext).

**Output goal**: A complete, implementable model in which every business system rule is explicit, traceable to a business rule, changeable without code changes, evaluable against a well-defined set of facts, and breakable only through an audited override.

## When to Use

**Use this skill when:**
- The domain contains conditions that decide whether something is allowed, eligible, valid or should happen
- Business policies change more often than the code around them (eligibility, approvals, returns, underwriting, compliance)
- Rules must be visible to and reviewable by non-developers
- Exceptions to rules happen and must leave an audit trail (who broke the rule, why, who authorized it)
- Another archetype needs a policy computed "above" it — e.g., the accounting ledger's `negative_balance_policy`, or pricing **Eligibility** (which tariff applies)

**Output is useful for:**
- Domain modeling sessions before implementation
- Extracting rules buried in legacy code or in policy documents
- Designing a rules engine, decision service, or policy layer

## When NOT to Use — Fit Test

Before starting the mapping, apply this test. If the domain fails it, **stop and tell the user** that the rules archetype does not fit, and briefly explain why.

### The core question

> *"Can I ask 'given what we know right now, is condition C true for this case?' — and is the answer a Boolean built from named facts with AND / OR / XOR / NOT and comparisons?"*

If **yes** → rules archetype likely fits.
If the natural question is **"how much X does S have?"** → it's an accounting ledger. Use `accounting-archetype-mapper` instead.
If the natural question is **"how much does X cost for Y at time T?"** → it's a computed price. Use `pricing-archetype-mapper` instead.
If the natural question is **"what state is X in, and what can happen next?"** → it's a state machine. Do not map — but its *guard conditions* may be rules (see borderline cases).

### Signal table

| Signal in requirements | Likely archetype fit? |
|------------------------|-----------------------|
| "only if / unless / must be / cannot be / is eligible when" | ✅ Yes |
| "customer qualifies for X if A and (B or C)" | ✅ Yes |
| "if condition holds, automatically do Y" | ✅ Yes — ActivityRule |
| "all of the following conditions must be met" | ✅ Yes — RuleSet |
| "manager can approve an exception" / "override with justification" | ✅ Yes — RuleOverride |
| "policy changes frequently / business wants to change it without a release" | ✅ Yes |
| "the result is a number (price, score, amount, discount value)" | ❌ No — pricing / calculation. A rule may *gate* it, not compute it |
| "user earns / spends / transfers N units" | ❌ No — accounting archetype |
| "ticket moves from open → assigned → resolved" | ❌ No — state machine (guards may still be rules) |
| "rank / sort / choose the best candidate" | ❌ No — optimization or scoring, not Boolean logic |
| "score above 700 means approved" | ⚠️ Borderline — the score is computed elsewhere; the threshold comparison is a rule |

### Borderline cases — how to decide

- **Workflow guards**: A state machine decides *where* a process goes; a guard condition `[c1]` decides *whether* a transition may fire. If guards are numerous, changing, or business-owned → map only the guards as Rules and leave the state machine out of scope.
- **Scoring models**: Weighted sums and scores are calculations, not logic. If the requirements only use the score through thresholds ("score ≥ 700"), map the score as a Variable supplied by the application and the threshold as a Rule.
- **Constraints that are always true by construction** (e.g., "an order line belongs to exactly one order"): these are structural invariants of the data model — enforce them in the schema, not as Rules.
- **Rules that exist only because of an old system** ("orders above 999 items must be split because the field has 3 digits"): this is a system artifact, not a business rule. Flag it; do not automatically carry it over (see Step 1).

### If the domain does not fit

Output:

```
## Archetype Fit Assessment: ❌ Does Not Fit

The rules archetype models Boolean constraints evaluated against a factbase of
Propositions and Variables. This domain is a [accounting ledger / price calculation /
state machine / scoring model / ...] because:

- [specific reason from the requirements]
- The natural question is "[...]" not "given what we know now, is condition C true?"
```

Do NOT suggest alternative patterns. Stop here.

---

## Mapping Workflow

### Step 0: Get Requirements

- If provided as argument, use it directly
- If not provided, scan the recent conversation for domain context. If found, use that.
- Only if no argument AND no context in session, ask:
  > "Describe the domain — which decisions does the business make, what conditions do they depend on, and what should happen when the conditions are met?"

---

### Step 1: Build the Business Rule Inventory

Extract every rule from the requirements as a plain-language statement, then classify it.

**Detection signals:**
- Conditional language: *if, only if, unless, when, provided that, must, cannot, may, eligible, qualifies*
- Thresholds and limits: *at least, no more than, within N days, before, after*
- Policy nouns: *policy, eligibility, criteria, requirement, restriction, exception*
- Triggers: *automatically, then, as soon as, notify, flag, block*

**Classify each rule on three axes:**

| Axis | Values | Meaning |
|------|--------|---------|
| Rule kind | **Information** / **Invariant** / **Activity** | Information = a fact about a case (`customerAge = 17`). Invariant = a fact about the business that changes rarely (`minimumAge = 18`). Activity = `if … then activity()` |
| Business scope | **Structural** / **Operational** | Structural rules constrain how the business is organized; operational rules constrain how it operates. Usually only operational rules become business system rules |
| Origin | **Business rule** / **System artifact** | Is this a real constraint on the business, or a limitation inherited from an existing software system? |

**System artifacts are a key risk.** Organizations often can't tell real business rules from rules that exist only because a legacy system imposed them — and then the systems end up constraining the whole business. For each rule whose origin is unclear, flag it as `⚠️ possible system artifact` and ask in Step 2 whether it should be carried over.

**Output:** Numbered inventory `BR-1 … BR-n`, each with statement, source (requirement sentence or policy document), and classification.

---

### Step 2: Ask Clarifying Questions

Before continuing, identify gaps between the requirements and rules archetype capabilities. Ask about **two categories** of questions in a single `AskUserQuestion` call (up to 4 questions per call; split into multiple calls if more needed).

#### Category A — Standard rules decisions

Ask only about those **not clearly addressed** in the requirements. Frame them as **design choices**:

- **Rule location**: Where should these rules live — hard-coded in source, as database triggers, or as explicit rules managed by a rules engine? (Trade-offs in Step 9.)
- **Overrides**: Can any of these rules be broken in exceptional cases? Which ones? Who may raise an override, and who must authorize it (nobody / one approver / an ordered chain)?
- **Missing facts**: When a fact needed by a rule is unknown at evaluation time, should evaluation fail (error), or should the case be treated as not satisfying the rule? (The archetype itself assumes *no* default value for a missing Proposition or Variable.)
- **Explanation**: Is a single yes/no enough, or must the system report *which* rule failed (e.g., to tell the customer why they were rejected)?
- **Activity triggering**: When a rule evaluates to true, should the activity run automatically (ActivityRule), or does the application decide what to do with the result?

#### Category B — Gap-triggered questions

Scan the requirements for **anything the rules archetype supports or exposes but the requirements do not mention**. For each gap, ask whether it is wanted. Reason freely; examples:

- **Possible system artifacts**: Rule BR-x looks like it comes from an existing system's limitation — keep it, drop it, or confirm with the business?
- **Exclusive alternatives**: Two conditions where exactly one may hold (XOR) — is that intended, or is plain OR fine?
- **Invariant ownership**: Who may change invariants such as thresholds, windows and limits, and must changes take effect immediately?
- **Rule history**: Must past decisions be reproducible with the rules that were active at the time? (Not part of the archetype — see Unmapped Concepts.)
- **Override scope**: Does an override apply to a single case only, or to every evaluation of that RuleSet until revoked?
- **Boundaries**: Inclusive or exclusive at thresholds ("within 30 days" — is day 30 included)?
- **Units and types**: Are compared values in the same unit/currency/timezone?

Collect answers before proceeding. If the user cannot answer, document the assumption made in **Implementation Notes**.

#### Handling "it depends / both / varies by situation" answers

Always include **"To zależy / It depends"** as an explicit option in every `AskUserQuestion` call — do not rely on the automatic "Other" fallback. Place it as the last option in each question. If the user selects it, the variability is itself a rule:

- If the variation depends on **facts about the case** (customer tier, product category, channel) → model it as an additional Proposition/Variable in the factbase and branch inside the Rule with `AND`/`OR`, or split into separate Rules
- If the variation depends on **who is asking or on discretionary judgement** → model it as a **RuleOverride**, not as Rule logic
- If the variation depends on **a value that differs per segment** (30 vs 90 days) → model each value as a separate invariant Variable in the factbase, never as a literal inside the Rule

---

### Step 3: Map Domain Concepts to Rules Archetypes

For each significant noun and verb in the requirements, produce an explicit mapping table:

```
| Domain Concept       | Rules Archetype | Notes |
|----------------------|-----------------|-------|
| [domain noun/verb]   | Rule / ActivityRule / RuleSet / RuleContext / Proposition / Variable / DateVariable / Operator / RuleOverride / PartySignature | [why] |
```

**Archetype reference:**

| Archetype | Represents |
|-----------|-----------|
| `RuleElement` | Abstract element of a Rule or RuleContext; has a `name` and `getType()` |
| `Proposition` | A named statement with a Boolean `value`; supports `and`, `or`, `xor`, `not` |
| `Variable` | A named symbol with a value; quantifiers (`equalTo`, `greaterThan`, …) return a Proposition; both sides must have the same type |
| `DateVariable` | A Variable holding a date/time; compares chronologically |
| `Operator` | One of `AND`, `OR`, `XOR`, `NOT`, `EQUALTO`, `NOTEQUALTO`, `GREATERTHAN`, `LESSTHAN`, `GREATERTHANOREQUALTO`, `LESSTHANOREQUALTO` |
| `RuleContext` | The factbase: named Propositions and Variables **with values**, never Operators |
| `Rule` | A named sequence of RuleElements in RPN; Propositions/Variables carry **names only, no values** |
| `ActivityRule` | A Rule that calls `activity()` automatically when it evaluates to true |
| `RuleSet` | A set of Rules (no duplicates) evaluated as the logical AND of all of them; can hold RuleOverrides |
| `RuleOverride` | Forces a named Rule in a RuleSet to true/false, recording `why`, `when`, `raisedBy`, `authorizedBy` |
| `PartySignature` | Who raised or authorized an override (party archetype) |

After the table, list any domain concepts that **could not be mapped**:

```
## Unmapped Concepts

The following domain concepts have no clear rules archetype equivalent:
- [concept] — [reason it doesn't fit / decision needed]
```

This section must be present even if empty (`None identified`). Typical unmapped concepts: computed values (prices, scores, amounts), rule versioning/history, priority or conflict resolution between rules, rule-to-rule chaining, actor permissions on who may *edit* rules.

---

### Step 4: Design the Factbase (RuleContext)

List every fact any Rule needs. The RuleContext holds Propositions and Variables **with values** — and only those (no Operators).

**Naming convention:**
- Propositions: a readable predicate in camelCase — `customerIsPremium`, `itemIsElectronics`, `accountIsOverdrawn`
- Variables: the quantity or attribute — `customerAge`, `daysSinceDelivery`, `carryOnBaggageWeightKg` (put the unit in the name when ambiguous)
- Invariants: name the policy, not the value — `minimumAge`, `standardReturnWindowDays` (never `eighteen` or `thirtyDays`)

**For each fact, define:**
- **Kind**: Proposition / Variable / DateVariable / custom Variable type
- **Value type**: Boolean, number, date/time, money, text — and its unit/currency/timezone
- **Volatility**: per-case fact (changes every evaluation) or invariant (policy-level constant)
- **Source**: persistent store, user input, derived by the application, or policy configuration. The application assembles the RuleContext, typically mixing stored data with data the user entered.

**Variable types:** The archetype explicitly allows extending `Variable` with your own types (as `DateVariable` does). Introduce a typed Variable — e.g., `MoneyVariable`, `QuantityVariable` — whenever comparison semantics differ from plain numbers (currency, units, timezones). Quantifiers between Variables of different types are **not allowed**.

**Literal values belong here.** Every constant that appears in a business rule (18, 30 days, 1000 PLN, 5 kg) becomes an invariant Variable in the factbase. Rules reference it by name. This is what makes rules changeable without touching rule structure.

**Derived facts:** If a fact is computed from others (e.g., `daysSinceDelivery` from today and the delivery date), the application computes it while assembling the context. Keep derivations simple and policy-free; if a derivation itself encodes policy, it should be a Rule or an invariant instead.

---

### Step 5: Define Rules (Infix → RPN)

For each operational business rule from the inventory, define a `Rule`.

**For each Rule, specify:**
1. `name` — what the rule asserts when true (`suitableForUpgrade`, `withinReturnWindow`)
2. Business source — the `BR-x` it implements
3. Infix expression — readable form with parentheses
4. RPN expression — the form the archetype stores (no parentheses, no precedence)
5. Element list — the ordered `RuleElement`s with their types

**Converting to RPN:** write operands in order, place each operator immediately after its operands. Example from the book:

```
Infix: passengerIsEconomy AND (passengerIsGoldCardHolder OR passengerIsSilverCardHolder)
       AND (passengerCarryOnBaggageWeightKg LESSTHANOREQUALTO carryOnBaggageAllowanceKg)
       AND passengerDressIsSmart

RPN:   passengerIsEconomy passengerIsGoldCardHolder passengerIsSilverCardHolder OR AND
       passengerCarryOnBaggageWeightKg carryOnBaggageAllowanceKg LESSTHANOREQUALTO AND
       passengerDressIsSmart AND
```

**Verify every RPN expression with a stack walk:**
- Proposition / Variable → push (depth +1)
- Binary operator → needs depth ≥ 2; pops right-hand side first, then left-hand side; pushes result (depth −1)
- `NOT` → needs depth ≥ 1; pops one, pushes one (depth unchanged)
- Quantifiers (`EQUALTO` … `LESSTHANOREQUALTO`) must receive two Variables **of the same type** and push a Proposition
- Boolean operators (`AND`, `OR`, `XOR`, `NOT`) must receive Propositions
- Final depth must be exactly **1**, and the result must be a Proposition

**Rules contain names only.** No values, no literals. Every Proposition/Variable name in a Rule must exist in the factbase from Step 4.

---

### Step 6: Define ActivityRules

For every rule of kind **Activity** (`if … then …`), decide whether it is an `ActivityRule` or a plain Rule whose result the application acts on.

**ActivityRule** = a Rule subclass whose `evaluate()` calls the abstract `activity()` *only* when the rule evaluates to true. `activity()` typically performs a business activity, raises a business event, or generates a new Rule.

**For each ActivityRule, specify:**
- The condition (as a Rule: infix + RPN, verified as in Step 5)
- The `activity()` — what it does, expressed as a call to an application service or an emitted event (the activity's logic lives outside the rule)
- Idempotency — what happens if the same context is evaluated twice
- Failure handling — what happens if the activity fails after the rule evaluated to true

ActivityRule is a convenience. If the triggered action needs data the rule doesn't have, or depends on the result of a whole RuleSet, prefer a plain `if/then` in the application.

---

### Step 7: Group Rules into RuleSets

A `RuleSet` evaluates to true **if and only if every Rule in it evaluates to true** (logical AND). No duplicate Rules.

**Detection signals:**
- "All of the following must be met"
- A decision that combines several independent business rules (eligibility, approval, validation)
- Rules that need to be overridable — overrides are attached at the RuleSet level

**For each RuleSet, specify:**
- Name and the decision it answers (`returnEligibility`, `loanApproval`)
- Member Rules
- RuleOverrides it may carry (Step 8)

If a decision needs OR across rules ("eligible if rule A **or** rule B"), it is not a RuleSet — combine them into a single Rule with `OR`, or let the application evaluate two RuleSets.

---

### Step 8: Design RuleOverrides

Sometimes a rule must be broken — e.g., an important customer asks for a price they are not entitled to. A `RuleOverride` breaks a Rule in a RuleSet **in a structured way, leaving a clear audit trail**.

**RuleOverride attributes:**
- `ruleName` — the Rule being overridden (must belong to the RuleSet)
- `override` — the forced value (`true` or `false`)
- `why` — mandatory justification
- `when` — timestamp
- `raisedBy` — one `PartySignature` (who requested the override)
- `authorizedBy` — zero or more `PartySignature`s, **ordered** (approval chain)

**For each overridable Rule, specify:**
- Direction allowed: force to `true` (grant an exception) and/or force to `false` (block despite rules passing)
- Who may raise it (role)
- Authorization required: none / one approver role / ordered chain of roles
- Scope: attached to a **RuleContext** (this case only) or to the **RuleSet** (all evaluations until removed)
- Non-overridable Rules — list them explicitly (regulatory, safety, legal)

---

### Step 9: Define Evaluation & Location

**Where do the rules live?**

| Location | Advantages | Disadvantages |
|----------|-----------|---------------|
| Source code | Best performance | Very hard and expensive to change; not reusable across applications; inflexible |
| Database triggers | More accessible to change; more flexible | Coupled to data; not reusable across data sets; not all rules can be expressed |
| Explicit rules in a rules engine | Easy and cheap to change; explicit and reviewable; separate from code and data; very flexible | Performance depends on the engine |

The archetype targets the third option. Document the chosen location and why.

**Evaluation flow** (who does what):
1. **Application** gets the Rule / RuleSet (from a store)
2. **Application** assembles the RuleContext (stored data + user input + invariants)
3. **Rule** evaluates: walks its elements left to right; for each Proposition/Variable looks up the value by name in the RuleContext and pushes it; for each Operator pops operands, applies, pushes the result
4. **Rule** returns the top of the stack as the result Proposition
5. **RuleSet** ANDs all Rule results, substituting the `override` value for any overridden Rule
6. **Application** processes the result (or the ActivityRule runs its activity)

**Define:**
- Missing-fact policy (from Step 2): error vs treat as not satisfied
- Result reporting: overall Proposition only, or per-Rule results for explanation
- Evaluation logging: whether each evaluation (context snapshot + result + overrides applied) is stored for audit

---

### Step 9.5: Decision Sanity Check

**Before producing the final output**, enumerate every concrete decision embedded in the draft model and verify each one has a source:
- **(R)** — explicitly stated in the requirements
- **(A)** — asked and answered in Step 2
- **(X)** — neither: assumed silently

**Decision checklist:**

| Decision area | Example decisions to check |
|---------------|---------------------------|
| Rule origin | Is every carried-over rule a real business rule, not a system artifact? |
| Operator choice | AND vs OR vs XOR — is "or" inclusive or exclusive? |
| Boundaries | `<` vs `<=` at every threshold; is day N inside the window? |
| Invariant values | Every literal moved to the factbase? Who owns its value? |
| Types and units | Same type on both sides of every quantifier? Same unit/currency/timezone? |
| Missing facts | Error or "not satisfied"? |
| Activity triggering | ActivityRule or application `if/then`? Idempotent? |
| RuleSet membership | Does each decision really require *all* rules (AND)? |
| Overridability | Which rules can be overridden? In which direction? |
| Override authorization | Who raises? Who authorizes? Ordered chain? |
| Override scope | Single case (RuleContext) or global (RuleSet)? |
| Explanation | Overall result only, or per-rule results? |
| Rule location | Source code / DB triggers / rules engine? |
| Rule history | Must past decisions be reproducible? |

**For every (X) decision found:**
1. If the decision has low impact (purely technical, easily changed): mark as explicit assumption in Implementation Notes.
2. If the decision affects business behavior (boundaries, operator semantics, overridability, missing-fact behavior): **stop and ask** using `AskUserQuestion` before delivering the model.

---

## Output Format

```markdown
# Rules Archetype Model: [Domain Name]

## Rule Domain
[Which decisions the business makes; fit justification]

## Concept Mapping

| Domain Concept | Rules Archetype | Notes |
|----------------|-----------------|-------|
| ...            | ...             | ...   |

## Unmapped Concepts
[List or "None identified"]

## Business Rule Inventory

| ID | Business Rule | Source | Kind | Scope | Origin |
|----|---------------|--------|------|-------|--------|
| BR-1 | [plain-language statement] | [requirement / policy doc] | Information / Invariant / Activity | Structural / Operational | Business rule / ⚠️ System artifact |

## Factbase (RuleContext)

| Element | Kind | Value Type / Unit | Volatility | Source | Example |
|---------|------|-------------------|------------|--------|---------|
| [name] | Proposition / Variable / DateVariable / [custom] | [type, unit] | Per-case / Invariant | [store / input / derived / config] | [value] |

## Rules

### [ruleName]
**Implements**: BR-x
**Infix**: `[expression]`
**RPN**: `[expression]`

| # | Element | Type |
|---|---------|------|
| 1 | [name] | Proposition / Variable / Operator |

**Stack walk**: [depth after each element, ending at 1]

[Repeat for each rule]

## Activity Rules

| ActivityRule | Condition (RPN) | activity() | Idempotency | On failure |
|--------------|-----------------|-----------|-------------|------------|
| [name] | [rpn] | [service call / event] | [rule] | [rule] |

## Rule Sets

| RuleSet | Decision | Member Rules | Overridable Rules |
|---------|----------|--------------|-------------------|
| [name] | [question it answers] | [rules] | [rules or "none"] |

## Rule Overrides

| Rule | Direction | Raised By | Authorized By (ordered) | Scope | why required |
|------|-----------|-----------|------------------------|-------|--------------|
| [ruleName] | → true / → false | [role] | [role chain or "none"] | RuleContext / RuleSet | Yes |

**Non-overridable rules**: [list]

## Evaluation & Location
- **Location**: [source code / DB triggers / rules engine] — [reason]
- **Context assembly**: [who builds the RuleContext, from which sources]
- **Missing facts**: [error / treated as not satisfied]
- **Result reporting**: [overall only / per-rule]
- **Evaluation log**: [stored? what?]

## Implementation Notes
[Key decisions, assumptions made for unanswered clarifying questions, boundaries, edge cases]
```

---

## Common Patterns & Pitfalls

### Pattern: Literals Live in the Context, Not in the Rule

`customerAge >= 18` hard-codes policy into rule structure. The archetype splits it into an invariant fact (`minimumAge = 18`) and a rule (`customerAge minimumAge GREATERTHANOREQUALTO`). Changing the minimum age is then a data change, segments can have different invariants, and the rule stays a pure statement of logic.

### Pattern: Rules Decide, They Don't Compute

A Rule always evaluates to a Proposition — true or false. Prices, discounts, scores and amounts are not rules; they are calculations (`pricing-archetype-mapper`) or ledger values (`accounting-archetype-mapper`). Rules can **gate** a calculation ("discount applies only if…") or **select** among options (one Rule per option), and they can consume computed values as Variables.

### Pattern: The Rules Archetype Is Where "Policy Above the Engine" Lives

The other archetypes push conditional logic outward: the accounting ledger accepts a `negative_balance_policy` computed by someone else; the pricing engine leaves tariff **Eligibility** to the application layer. The rules archetype is a natural home for that logic:

```
Rules:    evaluate(customerMayOverdraft, ctx)        → Proposition
Ledger:   negative_balance_policy = result ? allow : block

Rules:    evaluate(eligibleForPremiumTariff, ctx)    → Proposition
Pricing:  calculate(result ? premium-root : standard-root, Parameters)
```

### Pattern: Exceptions Are Overrides, Not Edits

When a customer gets something they are not entitled to, do not weaken the rule, add a special-case Proposition (`customerIsJohnSmith`), or bypass evaluation in code. Record a `RuleOverride` with `why`, `when`, `raisedBy` and `authorizedBy`. The rule stays true to the policy; the exception is visible and auditable.

### Pattern: Separate Real Business Rules from System Artifacts

Legacy systems leak their limitations into "business rules" ("max 99 lines per order", "names up to 30 characters"). Carrying them into a new rules model makes the system constrain the business again. Every rule in the inventory should trace to a business source; rules that trace only to an old system are flagged and confirmed before being modeled.

### Pitfall: Comparing Values of Different Types

The archetype forbids quantifiers between Variables of different types. Watch for:
- **Strings compared as numbers** — if values are stored as strings, `"10" < "9"` lexicographically. Every Variable must have a declared value type with proper comparison semantics.
- **Units and currencies** — `weightKg` vs `allowanceLb`, `PLN` vs `EUR`. Normalize while assembling the context, or introduce a typed Variable that refuses mixed comparisons.
- **Dates and timezones** — use `DateVariable` and a single timezone convention.

### Pitfall: Silently Defaulting Missing Facts

The archetype assumes no value for a missing Proposition or Variable. Treating missing facts as `false` silently turns `NOT itemIsDamaged` into `true` when damage was never checked. Make the missing-fact policy an explicit decision.

### Pitfall: RuleSet Is AND-Only

A RuleSet has no OR, no priorities and no conflict resolution. If the requirements say "the first matching rule wins" or "rule A takes precedence over rule B", that is outside the archetype — list it in Unmapped Concepts and resolve it in the application.

---

## Quality Checks

Before returning the model, verify:

- [ ] Every Rule traces to a `BR-x` in the inventory, and every operational business rule is implemented by a Rule, ActivityRule or invariant
- [ ] Possible system artifacts are flagged and their fate is confirmed or documented
- [ ] Every Proposition/Variable name used in a Rule exists in the factbase
- [ ] The factbase contains no Operators; Rules contain no values or literals
- [ ] Every RPN expression passes the stack walk (final depth 1, result is a Proposition)
- [ ] Every quantifier compares two Variables of the same type and unit
- [ ] Every ActivityRule names its `activity()` and keeps the activity logic outside the rule
- [ ] Every RuleSet's AND semantics matches the business decision
- [ ] Every overridden `ruleName` belongs to the RuleSet it is attached to; raise/authorize roles and scope are defined
- [ ] Non-overridable rules are listed explicitly
- [ ] Missing-fact policy and rule location are documented
- [ ] Concept mapping table is present and complete
- [ ] Unmapped concepts section is present (even if empty)
- [ ] All clarifying question answers (or assumptions) are reflected in the model

---

## Example

**Input:** "A customer can return a product within 30 days of delivery, or within 90 days if they are a premium member. The item must be unused. Opened electronics cannot be returned. A store manager can approve an exception to the return window. Returns of items worth more than 1000 PLN must be automatically flagged for the fraud team."

**Output:**

```markdown
# Rules Archetype Model: Product Returns

## Rule Domain
Decides whether a return request is accepted, and automatically flags high-value returns.
Fits: every decision is a Boolean over named facts about the request ("is this return
eligible?"), with thresholds, AND/OR/NOT logic, an audited exception and a triggered activity.

## Concept Mapping

| Domain Concept | Rules Archetype | Notes |
|----------------|-----------------|-------|
| Return request (the case) | RuleContext | Assembled by the returns service per request |
| 30 / 90 day windows | Variable (invariant) | `standardReturnWindowDays`, `premiumReturnWindowDays` |
| Days since delivery | Variable (per-case, derived) | Computed from delivery date and request date |
| Premium member | Proposition | `customerIsPremium` |
| Unused item | Proposition | `itemIsUnused` |
| Electronics / opened | Propositions | `itemIsElectronics`, `packagingIsOpened` |
| Return window condition | Rule | `withinReturnWindow` |
| "Opened electronics cannot be returned" | Rule with NOT | `notOpenedElectronics` |
| Return eligibility | RuleSet | AND of the three rules |
| Manager exception | RuleOverride + PartySignature | On `withinReturnWindow` only |
| Flag for fraud team | ActivityRule | `flagHighValueReturn` |
| 1000 PLN threshold | MoneyVariable (invariant) | `highValueReturnThreshold` |

## Unmapped Concepts
- Refund issuance — a business activity executed by the application after `returnEligibility`
  evaluates to true; not an ActivityRule because it depends on a whole RuleSet result.

## Business Rule Inventory

| ID | Business Rule | Source | Kind | Scope | Origin |
|----|---------------|--------|------|-------|--------|
| BR-1 | Return allowed within 30 days of delivery | Requirements | Activity (gate) | Operational | Business rule |
| BR-2 | Premium members: within 90 days | Requirements | Activity (gate) | Operational | Business rule |
| BR-3 | Item must be unused | Requirements | Activity (gate) | Operational | Business rule |
| BR-4 | Opened electronics cannot be returned | Requirements | Activity (gate) | Operational | Business rule |
| BR-5 | Manager may approve an exception to the window | Requirements | Override policy | Operational | Business rule |
| BR-6 | Returns over 1000 PLN are flagged for fraud team | Requirements | Activity | Operational | Business rule |
| BR-7 | Standard window = 30 days, premium = 90 days, threshold = 1000 PLN | Requirements | Invariant | Operational | Business rule |

## Factbase (RuleContext)

| Element | Kind | Value Type / Unit | Volatility | Source | Example |
|---------|------|-------------------|------------|--------|---------|
| `daysSinceDelivery` | Variable | Integer, days | Per-case | Derived: request date − delivery date | 42 |
| `standardReturnWindowDays` | Variable | Integer, days | Invariant | Policy config | 30 |
| `premiumReturnWindowDays` | Variable | Integer, days | Invariant | Policy config | 90 |
| `customerIsPremium` | Proposition | Boolean | Per-case | Customer store | true |
| `itemIsUnused` | Proposition | Boolean | Per-case | Return form (customer declaration) | true |
| `itemIsElectronics` | Proposition | Boolean | Per-case | Product catalog | false |
| `packagingIsOpened` | Proposition | Boolean | Per-case | Return form | true |
| `itemPrice` | MoneyVariable | Money, PLN | Per-case | Order store | 1299.00 PLN |
| `highValueReturnThreshold` | MoneyVariable | Money, PLN | Invariant | Policy config | 1000.00 PLN |

## Rules

### withinReturnWindow
**Implements**: BR-1, BR-2
**Infix**: `(daysSinceDelivery LESSTHANOREQUALTO standardReturnWindowDays) OR (customerIsPremium AND (daysSinceDelivery LESSTHANOREQUALTO premiumReturnWindowDays))`
**RPN**: `daysSinceDelivery standardReturnWindowDays LESSTHANOREQUALTO customerIsPremium daysSinceDelivery premiumReturnWindowDays LESSTHANOREQUALTO AND OR`

| # | Element | Type |
|---|---------|------|
| 1 | daysSinceDelivery | Variable |
| 2 | standardReturnWindowDays | Variable |
| 3 | LESSTHANOREQUALTO | Operator |
| 4 | customerIsPremium | Proposition |
| 5 | daysSinceDelivery | Variable |
| 6 | premiumReturnWindowDays | Variable |
| 7 | LESSTHANOREQUALTO | Operator |
| 8 | AND | Operator |
| 9 | OR | Operator |

**Stack walk**: 1 → 2 → 1 → 2 → 3 → 4 → 3 → 2 → 1 ✅

### itemIsUnusedRule
**Implements**: BR-3
**Infix**: `itemIsUnused`
**RPN**: `itemIsUnused`
**Stack walk**: 1 ✅

### notOpenedElectronics
**Implements**: BR-4
**Infix**: `NOT (itemIsElectronics AND packagingIsOpened)`
**RPN**: `itemIsElectronics packagingIsOpened AND NOT`
**Stack walk**: 1 → 2 → 1 → 1 ✅

## Activity Rules

| ActivityRule | Condition (RPN) | activity() | Idempotency | On failure |
|--------------|-----------------|-----------|-------------|------------|
| `flagHighValueReturn` | `itemPrice highValueReturnThreshold GREATERTHAN` | Emit `HighValueReturnFlagged(returnId)` to fraud team queue | Event keyed by `returnId`; duplicates ignored | Retry; return processing is not blocked |

## Rule Sets

| RuleSet | Decision | Member Rules | Overridable Rules |
|---------|----------|--------------|-------------------|
| `returnEligibility` | Is this return accepted? | withinReturnWindow, itemIsUnusedRule, notOpenedElectronics | withinReturnWindow |

## Rule Overrides

| Rule | Direction | Raised By | Authorized By (ordered) | Scope | why required |
|------|-----------|-----------|------------------------|-------|--------------|
| withinReturnWindow | → true | Customer service agent | Store manager | RuleContext (this return only) | Yes |

**Non-overridable rules**: itemIsUnusedRule, notOpenedElectronics

## Evaluation & Location
- **Location**: Rules engine — return windows and thresholds change with commercial policy
- **Context assembly**: Returns service builds the context from customer, order and catalog stores plus the return form
- **Missing facts**: Evaluation error; the request goes to manual review
- **Result reporting**: Per-rule results, so the customer is told which condition failed
- **Evaluation log**: Context snapshot, per-rule results and applied overrides stored with the return

## Implementation Notes
- Boundary: "within 30 days" is inclusive — day 30 is allowed (`LESSTHANOREQUALTO`)
- `itemPrice` and `highValueReturnThreshold` are MoneyVariables; comparing different currencies is rejected
- `flagHighValueReturn` runs independently of eligibility — rejected high-value returns are flagged too
- Refund is issued by the application after `returnEligibility` is true (not an ActivityRule)
- Assumption: override scope is a single return (RuleContext), never the whole RuleSet
- Assumption: rule history (reproducing past decisions after a policy change) is covered by the
  evaluation log, not by versioning rules
```
