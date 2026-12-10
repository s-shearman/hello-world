# Workforce Cost, Capacity and Payroll Tax Model — Schema Proposal

**Status:** for review. No application code written yet.
**Date:** 10 December 2026
**Financial year modelled:** FY2026-27 (1 July 2026 – 30 June 2027)

> **Disclaimer.** Outputs of the application described here are indicative only and
> require review by a registered tax agent. This model informs a conversation with
> your accountant; it does not replace it.

---

## 1. Your four answers, and what they settle

| Question | Your answer | Consequence for the build |
|---|---|---|
| Where it runs | Local SPA, file-based | React + TypeScript, no server, no auth. Scenario state saves to a JSON file you load and send. |
| Legal entities | One entity, four states | Entity/group layer still modelled in full, but populated with a single-member group. Grouping code paths exist and are tested; they just sit idle. |
| Efficiency basis | Judgement + rework/callback data | Manual ratings are the source of truth. Evidence fields (quoted vs actual hours, rework, callbacks) sit *beside* each rating, not driving it. No derivation engine. |
| Hours sold | CSV import + typed contract | One documented line schema that manual entry, CSV import and the future demand app all satisfy. No HTTP endpoint. |

### Why local SPA is the right call here

Your calculation problem is small (hundreds of people, not millions of rows) and
the hard part is rule correctness, not concurrency. A local SPA gets you to a
working number in a fraction of the time, and the thing you actually want to
share — "here is our WA position under scenario B" — travels fine as a file.

The structural hedge: **the calculation engine is a pure TypeScript library with
no DOM and no I/O**, sitting behind a repository interface. If this later needs to
be multi-user, the engine lifts into a Node service unchanged and only the
persistence adapter is rewritten. You are not buying a dead end.

---

## 2. What I verified, and the one gap

I sourced rule *shapes* and figures from the revenue offices directly rather than
from memory. Every value in the config file will carry its source URL, the page's
own "last updated" date, and the date I retrieved it.

| Jurisdiction | Primary source read | Page last updated | Confidence |
|---|---|---|---|
| NSW | revenue.nsw.gov.au — thresholds and rates, grouping, contractors, employment agencies | 1 Jul 2026 / 1 Jun 2026 / 3 Jun 2026 / 18 Sep 2026 | **High.** FY2026-27 stated explicitly by name. |
| VIC | sro.vic.gov.au — current rates, surcharges, threshold and phase-out, contractors, grouping, employment agencies, regional employers | 29 Sep – 22 Oct 2026 | **Medium.** Figures labelled "from 1 July 2025" and not restated for 2026-27. Page body came back as extracted summary rather than verbatim text. |
| WA | wa.gov.au — about payroll tax, employer guide (calculation, grouping, contractor payments) | 14 Apr 2026 / 2 Jun 2026 / 14 Mar 2026 / 16 Feb 2024 | **Medium.** Rate table headed "From 1 July 2023", no 2026-27 figure named. Interstate apportionment formula not on the pages read. |
| QLD | **Not read.** | — | **Low — must be sourced before build.** |
| Super guarantee | ato.gov.au | current | **High.** |

### The Queensland gap

`qro.qld.gov.au` would not resolve: the session's network allowlist held only the
wildcard `*.qro.qld.gov.au`, which does not match the apex host the site serves on.
Adding the apex was approved, but the fetch tooling was then withdrawn before the
retry landed. **Queensland is therefore the one jurisdiction with no primary source.**

Secondary guides consistently report, and I am recording these as *unverified*:
4.75% base rate / 4.95% above $6.5m Australian wages; $1.3m deduction reducing
$1 per $7 and nil at $10.4m; mental health levy 0.25% above $10m plus 0.5% above
$100m, levied separately. The config will mark every Queensland value
`verified: 'secondary-unverified'` and the UI will badge Queensland outputs
accordingly until the QRO pages are read.

---

## 3. Three findings that changed the design

These are the reason it was worth sourcing the rules before drawing the schema.

### 3.1 WA is not harmonised on contractors — the regime is a different shape, not a different number

The RevenueWA guide states plainly: *"WA is not harmonised with the other
jurisdictions regarding the treatment of contractors."* NSW, VIC and QLD run the
**relevant-contract** deemed-wages regime — payments are deemed wages unless one
of a named list of exemptions applies. WA instead applies a **common-law employee
test** on *"the totality of the relationship"*, with no relevant-contract regime
and no exemption list on the page at all.

So the contractor rule cannot be one engine parameterised per state. It needs a
discriminated union on the regime, and WA engagements are assessed on different
fields entirely. Had I assumed symmetry, every WA contractor number would have
been wrong and would have looked plausible.

### 3.2 Employment agency provisions don't just sit alongside the contractor rules — they displace them

Revenue NSW is explicit that an employment agency arrangement *"is not a 'relevant
contract' ... This means that contractor exemptions do not apply."* So the
classification is **ordered, not parallel**: test for an employment agency contract
first; only if it is not one do the relevant-contract provisions and their
exemptions come into play. A supplier who would comfortably pass the 90-day
exemption is still fully taxable if the arrangement is an agency contract.

Liability also moves, and differs by state and by arrangement:

| Arrangement | Liable party |
|---|---|
| Agency contract (NSW, VIC, WA) | The **agency** — deemed employer, taxed on amounts paid to the worker |
| Placement arrangement (VIC) | The **client** — deemed employer |
| Chain of on-hire (NSW) | The agent **closest to the client**; falls back to the upstream agent if that agent is under threshold |

Given you engage "mostly through other businesses that supply their workers",
this is likely your highest-value and highest-risk output. The register needs to
show the liable party per engagement, not just a deemed/exempt flag.

### 3.3 The marginal payroll tax rate on your next hire is materially higher than the headline rate

This is the finding that most changes your hire-versus-subcontract answer, and it
falls straight out of the threshold mechanics.

In NSW the threshold is flat, so an extra dollar of wages is taxed at the headline
5.45%. But VIC, WA and QLD all *withdraw the threshold as wages rise* — so an extra
dollar of wages both gets taxed **and** shrinks your deduction. The marginal rate is
the headline rate times a gearing factor:

| State | Mechanism (as stated by the revenue office) | Gearing | Headline | **Effective marginal** |
|---|---|---|---|---|
| NSW | Flat $1.2m threshold | 1 | 5.45% | **5.45%** |
| VIC | Threshold phases out $3m–$5m Australian wages at 50% | 1.5 | 4.85% | **7.28%** |
| WA | Threshold reduces $2 per $13 above $1m (2/13), nil at $7.5m | 15/13 | 5.5% | **6.35%** |
| QLD *(unverified)* | Deduction reduces $1 per $7 above $1.3m, nil at $10.4m | 8/7 | 4.75% | **5.43%** |

A Victorian hire inside the phase-out band carries an effective marginal payroll
tax rate of about **7.3%, not 4.85% — roughly 50% more than the rate card implies**.
That is the difference between subcontracting looking marginal and looking obvious.

The tool must therefore compute payroll tax on an incremental hire as a true
derivative of the liability function at your current wage position, never by
applying the headline rate. Three regimes follow:

1. **Below threshold** — marginal rate is **zero** until the threshold is crossed. The next hire may attract no payroll tax at all.
2. **In the taper/phase-out band** — marginal rate is the geared rate above.
3. **Above the taper** — marginal rate is the headline rate, plus any surcharge tier crossed.

The hire-vs-subcontract and scenario views will show which regime you are in and
how far you are from the next boundary.

---

## 4. Proposed schema

TypeScript, since it is also the implementation language. Four data layers plus a
config layer that the rules engine reads and nothing else writes.

### 4.0 Config layer — tax rules, versioned by financial year

Kept entirely separate from data and UI so next year's changes are a new config
file, not a code change.

```ts
type StateCode = 'NSW' | 'VIC' | 'QLD' | 'WA';
type FinancialYear = `${number}-${number}`;              // '2026-27'

/** Every sourced figure carries its provenance. Nothing enters the engine bare. */
interface Sourced<T> {
  value: T;
  sourceName: string;                                     // 'Revenue NSW'
  sourceUrl: string;
  retrievedAt: string;                                    // ISO date
  pageLastUpdated?: string;
  verified: 'primary' | 'secondary-unverified';
  note?: string;
}

/** The threshold shapes actually in use. Not interchangeable. */
type ThresholdRule =
  | { kind: 'flat'; annual: number }                                    // NSW
  | { kind: 'linear-taper';                                             // WA, QLD
      annual: number;
      reduceBy: number; perEvery: number;                 // WA 2/13; QLD 1/7
      nilAt: number; }
  | { kind: 'phase-out-band';                                           // VIC
      annual: number;
      bandFrom: number; bandTo: number;                   // $3m → $5m
      phaseOutRate: number; };                            // 0.5

interface ApportionmentRule {
  byWageShare: boolean;                                   // stateWages / australiaWideWages
  byDaysEmployed: boolean;
  daysDenominator: 365 | 'days-in-fy';
  taperBasis: 'australia-wide' | 'state';                 // which figure drives the taper
  /** Explicit, because VIC apportions first and subtracts the phase-out after. */
  order: Array<'wage-share' | 'days' | 'taper'>;
}

interface SurchargeTier { austWagesAbove: number; rate: number }

interface Surcharge {
  id: string; label: string;
  tiers: SurchargeTier[];
  /** Tiers are tested on Australia-wide wages; the rate applies to state wages. */
  base: 'state-wages-above-tier-threshold';
  leviedSeparately: boolean;                              // QLD MH levy = true
  effectiveFrom: string;
  effectiveTo?: string;                                   // VIC COVID debt: 2033-06-30
}

/** WA diverges here. Do not collapse these two. */
type ContractorRegime =
  | { kind: 'relevant-contract'; exemptions: ContractorExemption[] }     // NSW, VIC, QLD
  | { kind: 'common-law-test'; factors: string[]; ruling?: string };     // WA

interface ContractorExemption {
  code: string;                                           // 'services-180-days-or-less'
  label: string;
  test: 'days-threshold' | 'predicate';
  daysThreshold?: number;                                 // 90 | 180
  daysMeasured?: 'per-supplier-per-fy' | 'per-contract';
  partDayCountsAsWholeDay?: boolean;
  evidenceExamples: string[];
  statutoryRef?: string;                                  // 's32(2)(d)'
}

interface EmploymentAgencyRule {
  /** True in every jurisdiction checked. Drives the ordered classification. */
  displacesContractorExemptions: boolean;
  agencyContractLiableParty: 'agency' | 'client';
  placementArrangementLiableParty?: 'agency' | 'client';  // VIC: client
  chainOfHireLiableParty?: 'agent-closest-to-client';
  chainFallsBackIfBelowThreshold?: boolean;               // NSW: true
  exemptClientDeclarationForm?: string;                   // NSW opt006
}

interface StateTaxRules {
  state: StateCode;
  rate: Sourced<number>;
  rateTiers?: Sourced<Array<{ austWagesAbove: number; rate: number }>>;  // QLD 4.95%
  regionalRate?: Sourced<{ rate: number; test: string; expiresOn?: string }>;
  threshold: Sourced<ThresholdRule>;
  apportionment: Sourced<ApportionmentRule>;
  surcharges: Sourced<Surcharge[]>;
  contractorRegime: Sourced<ContractorRegime>;
  employmentAgency: Sourced<EmploymentAgencyRule>;
  groupingSingleThreshold: boolean;
}

interface TaxConfig {
  financialYear: FinancialYear;
  states: Record<StateCode, StateTaxRules>;
  superGuarantee: Sourced<{
    rate: number;                                         // 0.12
    /** Structural change: annual from 1 Jul 2026 under Payday Super, previously quarterly. */
    maxContributionBase: number; basis: 'annual' | 'quarterly';
  }>;
  workersCompRates: Sourced<Record<StateCode, number>>;   // per $100 of wages, per class
}
```

### 4.1 Entity and group

```ts
interface Entity {
  id: string; legalName: string; abn?: string;
  registeredStates: StateCode[];
  groupId?: string;
}

interface OwnershipLink {
  fromEntityId: string; toEntityId: string;
  interestPct: number; controlsBoard: boolean;
}

interface PayrollTaxGroup {
  id: string; name: string;
  memberEntityIds: string[];
  designatedGroupEmployerId: string;
  /** NSW elections: DGE / Group Single Lodger / Non-Threshold Claiming member. */
  perStateElections?: Partial<Record<StateCode, 'DGE' | 'GSL' | 'NTC'>>;
  exclusionOrders?: Array<{ entityId: string; state: StateCode; granted: boolean; ref?: string }>;
}
```

### 4.2 Office and state

```ts
interface Office {
  id: string; name: string; state: StateCode; entityId: string;
  /** VIC 85%-of-wages test; QLD regional discount. */
  isRegionalForPayrollTax: boolean;
  /** Part-year apportionment. Defaults to full FY. */
  daysEmployedInFy?: number;
}
```

### 4.3 People and roles

Roles are data, so you add them without a code change.

```ts
interface Role {
  id: string; label: string;                              // 'Commissioning engineer'
  category: 'billable' | 'partially-billable' | 'overhead';
  efficiencyPct: number;                                  // against the baseline role
  defaultTargetUtilisationPct?: number;
}

interface OnCostItem {
  code: string; label: string;
  enabled: boolean;                                       // individually toggleable
  basis: 'annual-amount' | 'pct-of-base' | 'per-hour';
  value: number;
  /**
   * CRITICAL. Cost to the business and taxable wages are not the same set.
   * Superannuation and most allowances ARE taxable wages; workers comp premium
   * and software licences are NOT. Conflating them mis-states payroll tax.
   */
  isTaxableWages: boolean;
}

interface NonBillableTime {
  annualLeaveHours: number; personalLeaveHours: number;
  publicHolidayHours: number; trainingHours: number;
  internalMeetingHours: number; travelBetweenSitesHours: number;
}

interface Person {
  id: string; name?: string;
  roleId: string; officeId: string; entityId: string;
  employmentType:
    | 'full-time' | 'part-time' | 'casual'
    | 'sole-trader-contractor' | 'labour-hire-supplied';
  supplierId?: string;                                    // when supplied
  baseRate:
    | { kind: 'annual-salary'; amount: number }
    | { kind: 'hourly'; amount: number };
  contractedHoursPerWeek: number;
  onCosts: OnCostItem[];                                  // seeded from defaults, overridable
  billability: 'billable' | 'partially-billable' | 'overhead';
  billablePct?: number;
  targetUtilisationPct: number;
  nonBillable: NonBillableTime;
  efficiencyOverridePct?: number;                         // overrides the role figure
  efficiencyRating?: EfficiencyRating;
  startDate?: string; endDate?: string;                    // drives part-year days
}
```

### 4.4 Supplier and engagement

```ts
interface EfficiencyRating {
  pct: number;
  basis: string;                                          // free-text reason
  lastReviewed: string;                                   // ISO date; staleness warnings
  reviewedBy?: string;
  /** Your "judgement + rework data" answer: evidence sits beside the rating. */
  evidence?: {
    quotedHours?: number; actualHours?: number;
    reworkEvents?: number; callbacks?: number;
  };
}

interface Supplier {
  id: string; name: string;
  entityType: 'sole-trader' | 'company' | 'partnership' | 'trust';
  engagesOwnStaff: boolean;
  arrangement: 'employment-agency' | 'labour-hire' | 'direct-contractor';
  defaultEfficiencyPct: number;
  efficiencyRating: EfficiencyRating;
}

interface Engagement {
  id: string; supplierId: string;
  officeId: string; state: StateCode; roleId: string;
  periodId: string;
  /** Cumulative per supplier ENTITY across the FY, not per project. Drives day tests. */
  daysEngagedFyToDate: number;
  scope: 'labour-only' | 'labour-plus-materials';
  materialsPortionPct?: number;                           // non-labour is not liable
  ordinarilyRequiredByBusiness: boolean;
  chargeOutRatePerHour: number;
  hoursEngaged: number;
  exemptionClaimed?: string;                              // code from that state's list
  exemptionEvidenced: boolean;                            // unevidenced ⇒ treated as deemed
  efficiencyPct: number;                                  // per-LINE override
  efficiencyRating: EfficiencyRating;
}
```

### 4.5 Hours sold — the demand-app contract

Deliberately the narrowest useful surface. Manual entry, CSV and the future demand
app all produce this one shape.

```ts
interface HoursSoldLine {
  periodId: string;                                       // '2026-07'
  state: StateCode;
  roleId: string;
  hours: number;
  /** Is the sold figure raw labour hours, or delivered-output hours? See Q1 below. */
  basis: 'raw' | 'effective';
  projectRef?: string;
  deliveryStart?: string; deliveryEnd?: string;           // spreads hours across periods
  /** Forward hook for the demand app's weighted pipeline. Defaults to 100. */
  confidencePct?: number;
  source: 'manual' | 'csv' | 'demand-app';
  importedAt?: string;
}
```

`confidencePct` and the delivery dates are the only concessions to the demand tool.
They cost nothing now and mean the integration is a file drop, not a refactor. No
forecasting logic lives in this application.

---

## 5. Calculation pipeline

Ordered, because several steps are not commutative. Every output node retains its
inputs and the rule applied, which is what makes "show working" possible.

1. Resolve `TaxConfig` for the FY; resolve each office to its state rules.
2. **Per person:** gross annual cost = base + enabled on-costs. Split the total into `taxableWages` and `nonWageCost` using `isTaxableWages`.
3. **Per engagement:** classify in order — (a) employment agency contract? then liable party per state rule and *exemptions do not apply*; (b) else relevant contract (NSW/VIC/QLD) or common-law test (WA); (c) exemption claimed **and** evidenced? else deemed wages. Strip materials and GST. Record which rule and which exemption fired.
4. **Per state:** taxable wages = employee taxable wages + deemed wages. Sum states → Australia-wide wages (the figure that drives tapers and surcharge tiers).
5. **Threshold:** apply the state's `ThresholdRule` against Australia-wide wages, then apportion by wage share and days in the state's documented `order`.
6. **Liability:** `max(0, stateWages − apportionedThreshold) × rate`, plus each surcharge tier, flagging those levied separately.
7. **Marginal rate:** the derivative of step 6 at the current position — zero below threshold, geared inside a taper, headline above it. Never the headline rate by default.
8. **Per person capacity:** contracted hours − non-billable → available; × utilisation → billable raw; × efficiency → billable effective.
9. **Cost per hour:** fully loaded cost ÷ effective billable hours, with payroll tax at the *marginal* rate from step 7.
10. **Rate card:** sell − cost → margin $ and %; breakeven utilisation; flag any role where sell < cost.
11. **Overhead recovery:** overhead-role cost pooled, then recovered by the method you select (per billable hour / per office / by revenue share). All three computed so the spread is visible.
12. **Capacity vs sold:** effective capacity − sold hours per period/office/role → surplus or shortfall; cumulative for the burn-down; shortfall closure costed per employment type at the step-7 marginal rate.

---

## 6. Open questions

Nothing here blocks me drafting the config file, but these change the engine and
I would rather ask than assume.

1. **Hours sold — raw or effective?** When you say you have sold 4,000 hours, is that raw labour hours quoted, or hours of delivered output? If a 60%-efficient crew works 4,000 raw hours they deliver 2,400. Comparing sold hours against *effective* capacity is only valid if both sides mean the same thing. I have put a `basis` flag on the line so you can mix, but I need to know the default.
2. **Workers comp.** Rates are per-industry and per-state, and yours come off your actual policies rather than a public table. Can you supply your current rate per $100 of wages per state, or should I seed placeholders you overwrite?
3. **Baseline role.** Default is intermediate technician at 100%. Confirm, or name another.
4. **Period granularity.** I propose monthly for the burn-down — it matches payroll tax lodgement and is coarse enough to enter by hand. Weekly if your delivery timeframes are tighter.
5. **Overhead recovery default.** All three methods are computed; which should the dashboard lead with?
6. **Billable sales.** You listed sales/pre-sales/design under roles and separately called "most of sales" overhead. Should pre-sales design time be partially billable, and at what split?

---

## 7. Before I build

- **Queensland must be sourced.** It is the one state with no primary figure. The apex host is now allowlisted, so a fresh session with fetch tooling should close this quickly.
- **VIC and WA should be re-read verbatim.** Both returned extracted summaries rather than page text, and neither restates its figures for FY2026-27 by name. NSW names the year explicitly; the others I want to confirm before they are relied on.
- **`allow_package_managers` is `false`** on this environment. `npm install` will be blocked the moment the build starts. Worth enabling before then, or the build stops at step one.
