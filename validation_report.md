# Validation report — Ukraine Companies with Public Procurement Activity (v2026.12)

Built 2026-12-10. This report records what was measured, what was excluded, and
what the dataset does not claim. All figures below are full-population counts from
the build, not samples.

## Sources

| Source | Snapshot / window | Records |
|---|---|---:|
| EDR legal entities (UO.xml) | 2026-11-10 | 2,022,930 SUBJECT records |
| Prozorro tenders feed (scan) | feed window 2026-04-30 – 2026-12-10 | 2,376,545 tenders scanned, 2,269,547 contracts seen |
| Prozorro tender details | tenders with a contract ≥ 5,000,000 UAH | 19,591 tenders fetched |
| In-scope contracts (≥5M UAH, signed 2026-06-01 – 2026-12-10) | — | 18,425 |

## Registry processing (EDR)

- Records with an EDRPOU code: 2,022,780; missing code excluded: 150; non-8-digit code excluded: 25; individual-entrepreneur legal form excluded: 4.
- Duplicate codes: 25,054 EDRPOU codes had more than one record (26,700 extra records). Resolution rule: keep the record with status "registered" first, then the latest registration date, then the highest record id. `duplicate_records_count` in `companies.csv` shows how many registry records shared each code.
- After deduplication: 1,996,051 unique companies.
- Branches: 50,816 branch records for 11,745 parent companies (all registry); 2,094 belong to companies in this product.
- Authorized capital converted at the NBU official rate for 2026-11-10: 45.4123 UAH/USD.
- Personal names (founders, UBO, signers, members) were parsed into aggregates only and are not present in any output file. Founder/UBO parsing is pattern-based on the registry's semi-structured text; counts can miss non-standard phrasings.

## Procurement processing (Prozorro)

- Tenders scanned (feed window from 2026-04-30): 2,376,545, with 2,269,547 contracts published; 21,582 (0.95%) are at or above the 5,000,000 UAH threshold. Tender details fetched: 19,591. Within them: contracts below threshold 1,134, contracts outside the signing window 3,159, in scope 18,425.
- Supplier instances by identifier class (in-scope contracts): corporate 8-digit EDRPOU 17,556; individual 10-digit 566 (excluded, numbers never stored); other formats 303 (excluded).
- Contracts with at least one corporate supplier: 17,556 (95.28% of in-scope contracts). Contracts with only individual/foreign suppliers: 869 — counted here, not in the tables.
- Contract–supplier rows delivered: 17,556 covering 17,556 distinct contracts.
- Buyer identifier class: corporate 19,589; other 2.
- Values: UAH as published; USD at the NBU official rate on the signing date (nearest prior day), stored per row. Total supplier-share value in scope: 922,906,279,596.34 UAH (20,547,549,009.1 USD).
- Awards without a published contract are not included; the contracts table is built from published contracts. Bidder identities are not included; only the number of bids per tender is kept (tender_bids_count).

## Join measurement

| Side | Unique corporate codes | Matched in EDR | Join rate |
|---|---:|---:|---:|
| Suppliers | 5,177 | 5,144 | 99.36% |
| Buyers | 2,990 | 2,682 | 89.7% |

Unmatched codes (331) are delivered in `unmatched_companies.csv` with their contract activity. Expected causes: registration after the 2026-11-10 registry snapshot, state and military bodies that do not appear in the legal-entities registry file (visible among unmatched buyers), and data-entry errors in Prozorro. Companies in `companies.csv`: 7,692 (5,144 suppliers, 2,682 buyers; a company can be both).

## Monthly inflow (for update expectations)

New in-scope contracts by signing month (last 6 months; 2026-12 is partial, to 2026-12-10):

| Month | Contracts |
|---|---:|
| 2026-07 | 2,814 |
| 2026-08 | 2,718 |
| 2026-09 | 2,782 |
| 2026-10 | 2,604 |
| 2026-11 | 2,900 |
| 2026-12 | 1,945 |

Supplier companies first appearing by month:

| Month | New supplier companies |
|---|---:|
| 2026-07 | 1,015 |
| 2026-08 | 677 |
| 2026-09 | 610 |
| 2026-10 | 496 |
| 2026-11 | 556 |
| 2026-12 | 318 |

## Column fill rates

### companies.csv (7,692 rows)

| Column | Filled |
|---|---:|
| `edrpou` | 100.0% |
| `record_id` | 100.0% |
| `company_name_original` | 100.0% |
| `company_name_romanized` | 100.0% |
| `short_name_original` | 93.02% |
| `short_name_romanized` | 93.02% |
| `legal_form_original` | 100.0% |
| `legal_form_en` | 100.0% |
| `status_original` | 100.0% |
| `status_en` | 100.0% |
| `registration_date` | 99.73% |
| `authorized_capital_uah` | 93.95% |
| `authorized_capital_usd` | 93.95% |
| `statute_en` | 100.0% |
| `founding_document_code` | 5.58% |
| `state_involvement` | 100.0% |
| `executive_power_name_original` | 6.6% |
| `executive_power_edrpou` | 6.47% |
| `superior_management_original` | 79.88% |
| `superior_management_romanized` | 79.88% |
| `in_taxpayer_register` | 100.0% |
| `taxpayer_register_since` | 99.32% |
| `in_single_contribution_register` | 100.0% |
| `single_contribution_since` | 93.56% |
| `founders_count` | 100.0% |
| `corporate_founder_edrpous` | 0.0% |
| `founders_total_share_uah` | 86.93% |
| `ubo_status` | 100.0% |
| `ubo_count` | 100.0% |
| `ubo_citizenships_en` | 62.03% |
| `ubo_influence_types_en` | 62.03% |
| `ubo_max_share_pct` | 61.93% |
| `ubo_max_share_band` | 61.93% |
| `signers_count` | 100.0% |
| `members_count` | 100.0% |
| `termination_started_date` | 1.38% |
| `bankruptcy_date` | 0.07% |
| `terminated_date` | 0.03% |
| `predecessor_edrpous` | 16.02% |
| `assignee_edrpous` | 1.56% |
| `branches_count` | 100.0% |
| `duplicate_records_count` | 100.0% |
| `is_supplier` | 100.0% |
| `is_buyer` | 100.0% |
| `contracts_won_count` | 66.87% |
| `tenders_won_count` | 66.87% |
| `buyers_served_count` | 66.87% |
| `contracts_won_value_uah` | 66.87% |
| `contracts_won_value_usd` | 66.87% |
| `active_contracts_count` | 66.87% |
| `terminated_contracts_count` | 66.87% |
| `first_contract_date` | 66.87% |
| `last_contract_date` | 66.87% |
| `cpv_divisions` | 66.87% |
| `cpv_division_names_en` | 66.87% |
| `top_cpv_division` | 66.87% |
| `supplier_region_en` | 60.13% |
| `contracts_awarded_count` | 34.87% |
| `suppliers_used_count` | 34.87% |
| `contracts_awarded_value_uah` | 34.87% |
| `contracts_awarded_value_usd` | 34.87% |
| `first_award_date` | 34.87% |
| `last_award_date` | 34.87% |
| `buyer_region_en` | 33.46% |

### contracts.csv (17,556 rows)

| Column | Filled |
|---|---:|
| `contract_id` | 100.0% |
| `contract_code` | 100.0% |
| `tender_id` | 100.0% |
| `tender_code` | 100.0% |
| `tender_title_ua` | 100.0% |
| `award_id` | 100.0% |
| `contract_status` | 100.0% |
| `contract_status_en` | 100.0% |
| `award_status` | 100.0% |
| `procurement_method` | 100.0% |
| `procurement_method_en` | 100.0% |
| `main_category` | 99.95% |
| `date_signed` | 100.0% |
| `tender_date_created` | 100.0% |
| `period_start` | 0.0% |
| `period_end` | 0.0% |
| `value_uah` | 100.0% |
| `value_uah_net` | 100.0% |
| `value_usd` | 100.0% |
| `usd_rate_uah_per_usd` | 100.0% |
| `usd_rate_date` | 100.0% |
| `vat_included` | 100.0% |
| `currency` | 100.0% |
| `suppliers_on_contract` | 100.0% |
| `supplier_share_value_uah` | 100.0% |
| `supplier_share_value_usd` | 100.0% |
| `supplier_edrpou` | 100.0% |
| `supplier_name_original` | 100.0% |
| `supplier_name_romanized` | 100.0% |
| `supplier_in_edr` | 100.0% |
| `supplier_region_original` | 86.49% |
| `supplier_region_en` | 86.49% |
| `supplier_locality_original` | 80.27% |
| `supplier_scale_en` | 56.96% |
| `buyer_edrpou` | 99.99% |
| `buyer_name_original` | 100.0% |
| `buyer_name_romanized` | 100.0% |
| `buyer_in_edr` | 100.0% |
| `buyer_kind_en` | 100.0% |
| `buyer_region_original` | 81.53% |
| `buyer_region_en` | 81.53% |
| `buyer_locality_original` | 79.38% |
| `cpv_codes` | 100.0% |
| `cpv_divisions` | 100.0% |
| `cpv_division_names_en` | 100.0% |
| `items_count` | 100.0% |
| `tender_bids_count` | 100.0% |

## Honest limits

- The current official EDR file contains **no addresses and no KVED industry codes** (removed under martial law). Region fields come from Prozorro addresses. Do not treat supplier region as a registered address.
- Registry status, capital and UBO data are as of 2026-11-10; companies change after that date.
- Prozorro covers **public procurement only**, and this edition covers **contracts of 5,000,000 UAH and above signed 2026-06-01 to 2026-12-10**. Absence from this dataset does not mean a company is inactive or wins no smaller contracts. Company aggregates cover in-scope contracts only.
- Contract values are awarded/published values, including VAT where flagged; they are not evidence of payment or delivery. Cancelled and terminated contracts are included with their status.
- Company-name romanization is mechanical (national transliteration); the Ukrainian original is authoritative.
- CPV division names are the standard CPV 2008 English division titles; item-level CPV descriptions remain available from the CPV standard. CPV codes are as published in Prozorro items.
- UBO share percentages are as declared in the registry text; the dataset stores the maximum declared share and a band, not a verified ownership calculation.

## Reproducibility

Pipeline scripts are kept with the product build (EDR parse/dedupe, Prozorro fetch
with at-collection privacy filtering, join/aggregate, documentation). Re-running
them against the same snapshots reproduces these tables; update builds re-fetch
the Prozorro feed from the last watermark and the newest EDR snapshot.
