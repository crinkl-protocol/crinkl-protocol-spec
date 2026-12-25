---
status: draft
layer: applications
version: vnext
normative: true
implementationStatus: PARTIAL_NON_PRODUCTION_ENGINEERING
---

# Campaign template catalog

A Campaign is a row in this catalog: a composition of `ConditionV1` primitives,
its parameters, the `CampaignEpochV2` purpose slot it fills, and the proof
family that executes it. Marketing names are catalog rows. They are never
schema fields, enum values, circuit identities or public inputs.

This page restores the marketing-alias table that the earlier public
`CAMPAIGN_SPEND_PROOF_PRIMITIVES.md` carried (last full text at public-spec
commit `bb8f021`, removed 2026-08-12), re-expressed over the current grammar in
[`condition-v1.md`](../conditions/condition-v1.md). The internal mirror is
`crinkl-protocol` `protocol/applications/campaigns/CAMPAIGN_TEMPLATE_CATALOG.md`;
the two pages are kept identical in substance, and the internal page is
authority when they differ.

## Reading rules

1. **Executing family.** A template is runnable only when a registered proof
   family executes its exact composition. A family is a circuit identity,
   verifying key, public-input ABI and profile reference. "Planned" means a
   family identity has not been assigned; it is not a promise of a date.
2. **Parameter versus family.** A value is a parameter only when the executing
   family reads it from the committed rule. A value baked into a circuit as a
   constant is not a parameter, however it is labelled.
3. **Absence is answered from the Crinkl purchase tree.** "Has not purchased"
   always means: has not purchased within the Crinkl ecosystem. The declared
   universe of an `ABSENCE_NON_MEMBERSHIP` requirement is the Crinkl anchored
   purchase tree at one signed checkpoint. That checkpoint is the boundary
   required by [section 7 of the campaigns page](README.md#7-absence-and-observable-history)
   and the declared scope of the
   [`EvidenceCompletenessPolicyV1`](../conditions/buyer-state-evaluation-policies-v1.md)
   in both of its proof modes.
   The universe is exactly what the tree holds at that checkpoint, so the
   tree answers the question:
   - `NOT_SATISFIED` when the tree holds a matching purchase of the subject
     inside the window;
   - `SATISFIED` when it holds none;
   - `INDETERMINATE` only when the checkpoint, the subject binding or a
     referenced policy is missing, stale or unverifiable. `INDETERMINATE` is
     never the standing answer of a template because the template is about
     absence.

   A purchase the tree does not hold, and a purchase it holds without the
   product fact the statement asks about, are not matches and do not make the
   result `INDETERMINATE`. An invalidated purchase is not a match. A corrected
   purchase counts as corrected. The claim stays bounded: "no match in the
   Crinkl purchase tree at this checkpoint", never global nonexistence.

   Two things are kept apart:
   - **The answer is available.** An evaluator reads the tree at the
     checkpoint and signs the result, bound to the checkpoint it read. Its
     proof mode is `SIGNED_COVERAGE_ATTESTATION`.
   - **A zero-knowledge proof of that answer is not built.**
     `COMMITTED_UNIVERSE_NON_MEMBERSHIP` is unchanged and stays reserved for
     it: a verifiable non-membership proof over the same tree. No registered
     family proves absence, the form of such a proof is open, and no absence
     result is accepted on chain. Under rule 1 an absence template is
     therefore answerable, not runnable as a proof family. Every registered
     family below proves that qualifying purchases exist.
4. **Purpose slot.** `AUDIENCE` templates fill `CampaignEpochV2.audienceRuleRef`
   and qualify who may be offered something; `CONVERSION` templates fill
   `conversionRuleRef` and establish the purchase a Campaign pays for. The same
   Condition hash may fill either slot; purpose is not part of definition
   identity.
5. **Definition identity.** `definitionRef = conditionId(ConditionV1)`, the
   SHA-256 of the RFC 8785 bytes of the Condition. Two Campaigns that share a
   Condition share a definition reference.

## Registered families at this revision

| Family | Relation | Proof profile | Public inputs | Maturity |
|---|---|---|---|---|
| Atomic product purchase | one purchase of one exact product, brand and category, at a store in a committed set of up to sixteen, inside committed day and time bounds, with minimum quantity, minimum net amount and currency | `campaign.atomicProductPurchase.solanaGroth16.v1`, ref `sha256:720fcfb3af3490ba98d151aa7c334aeb10b23dfc7abf088195cf11430f463c68`, circuit `ATOMIC_PRODUCT_PURCHASE_MATCH_GROTH16_BN254_V1` | `CAMPAIGN_FIELD, CAMPAIGN_EPOCH_FIELD, PURPOSE_FIELD, CLOSED_RULE_COMMITMENT, APPROVED_PURCHASE_ROOT, ENTITLEMENT_NULLIFIER, RESULT_COMMITMENT, RECIPIENT_COMMITMENT` | non-production; one finalized Devnet `ACCEPT` |
| Distinct purchase count, audience | four distinct witnessed qualifying purchases inside the inclusive `-44..0` day interval, `CAMPAIGN_INFLUENCED` provenance, one issuer and namespace; a positive lower bound, not complete-history equality | `campaign.distinctPurchaseCount.audience.groth16.v1`, ref `sha256:95f70a5f920be518cfa8a1d56a6dbccc792eeba8258492014bab1f2afddd7319`, circuit `BUYER_STATE_DISTINCT_PURCHASE_COUNT_GTE_AUDIENCE_GROTH16_BN254_V1` | `CAMPAIGN_FIELD, CAMPAIGN_EPOCH_FIELD, PURPOSE_FIELD, CLOSED_RULE_COMMITMENT, HISTORY_INPUT_COMMITMENT, DISTINCTNESS_COMMITMENT, TEMPORAL_AGGREGATE_COMMITMENT, RESULT_COMMITMENT` | non-production; one finalized Devnet `ACCEPT`; `AUDIENCE` only |
| Set-membership product purchase | one purchase with merchant, product-set and spend-total requirements plus the mandatory `SPEND_VALIDITY` guard | `campaign.atomicProductSetPurchase.solanaGroth16.v1`, ref `sha256:264957c61830a91f85c226925df1dd6273df883a34446c19a95540d68a939df0`, circuit `ATOMIC_PRODUCT_SET_PURCHASE_MATCH_GROTH16_BN254_V1` | registered eight-input ABI matching the atomic input order | registered setup is retained and the Platform compiler port is merged; a non-production source materializer is implemented; proof, Devnet acceptance and runtime remain unavailable |
| Parameterized purchase count | at least `N` distinct qualifying purchases inside a committed window over committed product, brand, category and store sets | `campaign.distinctPurchaseCount.solanaGroth16.v2`, ref `sha256:343f5b26c54f9db9edd2c597792964dd3a3580c25ce94a9aa962272be54bec2c`, proposed relation `BUYER_STATE_DISTINCT_PURCHASE_COUNT_GTE_GROTH16_BN254_V2` | `CAMPAIGN_FIELD, CAMPAIGN_EPOCH_FIELD, PURPOSE_FIELD, CLOSED_RULE_COMMITMENT, HISTORY_INPUT_COMMITMENT, ENTITLEMENT_NULLIFIER, RESULT_COMMITMENT, RECIPIENT_COMMITMENT` | `AUDIENCE` only; structural compiler dispatch is merged, while a current-profile proof/program is pending and historical offline proof evidence is retained |

The earlier public `single-product-purchase-match-v1` conformance package is a
separate draft relation with a different ABI and is not an alias for either
registered family.

## Templates

| Template | Primitive composition | Parameters | Purpose slot | Executing family | Maturity |
|---|---|---|---|---|---|
| Verified purchase | `SPEND_VALIDITY` | issuer set, accepted statuses, window | either | any family (guard) | runnable inside every family; never standalone |
| Exact product purchase | `SPEND_VALIDITY` + `MERCHANT_PRODUCT_CATEGORY_RELATIONSHIP` (`BUYER_STATE_SINGLE_PRODUCT_PURCHASE_V1`) | product, brand, category refs; store set; day and time bounds; minimum quantity; minimum net amount; currency | `CONVERSION` | atomic product purchase | non-production |
| Product-set purchase | `SPEND_VALIDITY` + merchant + product-set + spend-total requirements in the S1 `ALL` composition | product, brand, category and store selections; day and time bounds; minimum quantity; minimum net product amount; product currency; minimum receipt total; receipt currency | `CONVERSION` | set-membership product purchase | compiler accepts this exact canonical S1 statement/profile shape; no immutable selections are supplied by this catalog, so a real definition fails closed without them |
| Brand purchase | as above with any product of one brand | brand set of one; product set = all of brand | `CONVERSION` | set-membership product purchase | requires the same immutable source selections; no all-products-of-brand catalog artifact is supplied here |
| Category purchase | as above with any product in a category | category set; product set = all in category | `CONVERSION` | set-membership product purchase | `AUDIENCE` is not admitted by the S1 profile; immutable source selections remain required |
| In-window buyer | `SPEND_VALIDITY` + `RECENCY_LIFECYCLE` (`BUYER_STATE_PURCHASE_IN_WINDOW_V1`) | relative window | `AUDIENCE` | none | no standalone recency proof family is registered; a relative window inside the S1 `CONVERSION` relation does not admit or compile this standalone audience statement |
| Frequent buyer, four in 45 days | `SPEND_VALIDITY` + `FREQUENCY_INTENSITY` (`BUYER_STATE_DISTINCT_PURCHASE_COUNT_GTE_V1`, `minimumDistinctPurchaseCount = 4`, window `-44..0`) | none beyond the frozen values; issuer and namespace | `AUDIENCE` | distinct purchase count, audience | non-production |
| Repeat buyer at brand, N of W | `SPEND_VALIDITY` + `FREQUENCY_INTENSITY` over a brand set | `N` = 2 through 8; window start = `-365..0`, end = `0`; brand set | `AUDIENCE` | parameterized purchase count | S2 is `AUDIENCE` only; structural compiler dispatch is merged, while a current-identity proof is pending (historical offline evidence is retained). A Platform tally over accepted Outcomes is an application computation, not this template |
| Spend intensity | `SPEND_VALIDITY` + `FREQUENCY_INTENSITY` (`BUYER_STATE_SPEND_TOTAL_CENTS_GTE_V1`) | threshold, currency, window | `AUDIENCE` | none | statement adopted; no family |
| Market buyer | `SPEND_VALIDITY` + `MARKET_CONTEXT` (`BUYER_STATE_PURCHASE_IN_MARKET_V1`) | market entity; window | `AUDIENCE` | none | statement adopted; no family; store geography, not residence |
| Competitor-category buyer, positive | `SPEND_VALIDITY` + `FREQUENCY_INTENSITY` over a competitor category set | `N` = 2 through 8; window start = `-365..0`, end = `0`; category set | `AUDIENCE` | parameterized purchase count | S2 is `AUDIENCE` only; exact immutable committed sets are required, structural compiler dispatch is merged, and a current-identity proof is pending (historical offline evidence is retained) |
| Conquest, new-to-brand | competitor-category buyer + `ABSENCE_NON_MEMBERSHIP` on the sponsor brand | as above + coverage window | `AUDIENCE` | none | sponsor-absence leg: answered from the Crinkl purchase tree at a signed checkpoint (reading rule 3), evaluator-signed, non-production; no zero-knowledge family. Competitor leg: as the row above |
| New-to-brand | `ABSENCE_NON_MEMBERSHIP` on one brand within a coverage window | brand set; coverage window | `AUDIENCE` | none | answered from the Crinkl purchase tree at a signed checkpoint (reading rule 3), evaluator-signed, non-production; no zero-knowledge family |
| Lapsed buyer | prior brand purchase + `ABSENCE_NON_MEMBERSHIP` since a cutoff | brand set; lapse window; coverage window | `AUDIENCE` | none | answered by the same rule (reading rule 3); no lapsed statement profile is published yet, so no evaluator runs it; no zero-knowledge family |
| Treated buyer | any positive template + `provenanceRequirement.acceptedEvidenceClasses = [CAMPAIGN_INFLUENCED]` with an authenticated exposure link | exposure policy | `AUDIENCE` | distinct purchase count, audience (registered V1 and V2 profiles) | non-production |
| Verified conversion after qualification | an admitted count `AUDIENCE` template + an exact-product or product-set `CONVERSION` template in one signed Epoch | both sets of parameters | both slots | separately compiled audience and conversion legs | an Epoch can bind and compile both rule references, but no registered profile binds them into one composed proof or execution capability |

Composition of two positive requirements over different purchases in one proof
(`ALL` over several witnesses, `ANY`, `AT_LEAST`) has no registered family. A
template that needs it is design only until a composition profile is adopted.

## What a catalog row is not

- It is not a reward policy. Reward, budget, capacity and settlement terms are
  separate content-addressed policies on the Epoch.
- It is not a source catalog. A Campaign product-set selection requires its
  exact immutable product-catalog, brand-registry, category-snapshot and store
  selection references; planning or taxonomy snapshots do not supply them.
- It is not a runtime capability. Family maturity differs: atomic exact-product
  and the fixed V1 audience count have Devnet evidence; S1 and S2 do not.
- It is not a business claim. A runnable template proves that qualifying
  purchases exist; it does not prove complete history, absence outside the
  Crinkl purchase tree, neutrality, causal lift or market supply.

## Sources

- `crinkl-protocol@47d0e358bb10e261dd8ab41c096cf3deaa8e333c`:
- `crinkl-protocol@52144c93`: current catalog/profile authority, including
  the registered S1 and S2 machine-profile artifacts.
  `protocol/applications/schemas/condition_v1.schema.json`,
  `protocol/applications/conditions/BUYER_STATE_CONCRETE_STATEMENTS.md`,
  `protocol/applications/campaigns/CAMPAIGN_ATOMIC_PRODUCT_PURCHASE_GROTH16_PROFILE.md`,
  `protocol/applications/campaigns/CAMPAIGN_PURCHASE_REUSE_POLICY.md`,
  `protocol/applications/campaigns/CAMPAIGN_ATOMIC_PRODUCT_SET_PURCHASE_GROTH16_PROFILE.md`,
  `protocol/applications/campaigns/CAMPAIGN_DISTINCT_PURCHASE_COUNT_AUDIENCE_GROTH16_PROFILE.md`,
  `protocol/applications/campaigns/CAMPAIGN_DISTINCT_PURCHASE_COUNT_GROTH16_V2_PROFILE.md`,
  `protocol/applications/schemas/distinct_purchase_count_dependencies_v1.schema.json`,
  `protocol/applications/schemas/campaign_bn254_store_set_selection_v1.schema.json`,
  `protocol/applications/artifacts/distinct_purchase_count_groth16_candidate_profile_v2.json`,
  `protocol/applications/artifacts/distinct_purchase_count_audience_groth16_proof_profile_v1.json`.
- `crinkl-platform@3a2a3d8637d5b3c0ee49f8578469902c460558ca`:
  Platform PR #688 (`f5675df2`) S0 contract port and Platform PR #689 S1
  contract-only port; neither supplies a new circuit artifact, proof-profile
  content reference, setup, proof, Solana action, runtime, Outcome, or
  economics.
- `crinkl-protocol-spec@660dd846`, `protocol/CAMPAIGN_SPEND_PROOF_PRIMITIVES.md`
  and `bb8f021`, `protocol/applications/conditions/campaign-commitment.md`:
  historical six-family grammar and marketing-alias table.
