# Data dictionary — Ukraine Companies with Public Procurement Activity (v2026.12)

Encoding: UTF-8. Dates: ISO 8601 (YYYY-MM-DD). Empty cell = not present in source.
Booleans are the strings `true` / `false`.

## companies.csv

| Column | Definition | Source |
|---|---|---|
| `edrpou` | EDRPOU code (8-digit legal-entity identifier). Join key. | EDR |
| `record_id` | EDR internal record identifier of the kept registry record. | EDR |
| `company_name_original` | Company name as registered (Ukrainian). | EDR |
| `company_name_romanized` | Company name romanized (Ukrainian national transliteration). The original is authoritative. | Derived |
| `short_name_original / short_name_romanized` | Short name as registered, and romanized. | EDR / Derived |
| `legal_form_original / legal_form_en` | Organizational and legal form (OPF), original and English translation. | EDR / Derived |
| `status_original / status_en` | Registry status (STAN), original and English. One of: registered; registered, state registration certificate invalid; in termination process; bankruptcy proceedings opened; bankruptcy proceedings opened (rehabilitation); terminated; registration cancelled; archived. | EDR / Derived |
| `registration_date` | State registration date (ISO), parsed from the registration record. | EDR |
| `authorized_capital_uah / authorized_capital_usd` | Authorized (charter) capital in UAH as registered; USD at the NBU rate for the snapshot date (see validation report). | EDR / Derived |
| `statute_en` | Basis of the charter in English (founders-approved documents, or model charter). | EDR |
| `founding_document_code` | Model-charter option code string as registered (empty for most companies). | EDR |
| `state_involvement` | true if the registry names a state body exercising ownership powers (EXECUTIVE_POWER). | EDR |
| `executive_power_name_original / executive_power_edrpou` | That state body's name and EDRPOU code, when present. | EDR |
| `superior_management_original / superior_management_romanized` | Superior management body as registered (e.g., founder, general meeting), original and romanized. | EDR / Derived |
| `in_taxpayer_register / taxpayer_register_since` | Registered in the Register of Taxpayers; since date. | EDR |
| `in_single_contribution_register / single_contribution_since` | Registered in the Register of Single Social Contribution Payers; since date. | EDR |
| `founders_count` | Number of founder entries in the registry record. Names are not included. | EDR |
| `corporate_founder_edrpous` | EDRPOU codes of corporate founders where the registry text states a code (semicolon-separated). | EDR |
| `founders_total_share_uah` | Sum of founder share amounts parsed from the registry text (UAH). Pattern-based; may be empty. | EDR |
| `ubo_status` | declared / absent_with_reason / not_reported — whether ultimate beneficial owners are declared. | EDR |
| `ubo_count` | Number of declared beneficial owners. Names are not included. | EDR |
| `ubo_citizenships_en` | Declared citizenships of beneficial owners, in English (semicolon-separated, deduplicated). | EDR |
| `ubo_influence_types_en` | Declared influence types (direct/indirect decisive influence, other), in English. | EDR |
| `ubo_max_share_pct / ubo_max_share_band` | Maximum declared UBO share percentage and its band (under_25, 25-49.99, 50-74.99, 75-99.99, 100). | EDR |
| `signers_count / members_count` | Counts of authorized signers and members in the registry record. Names are not included. | EDR |
| `termination_started_date / bankruptcy_date / terminated_date` | Dates of termination start, bankruptcy/rehabilitation opening, and termination registration, when present. | EDR |
| `predecessor_edrpous / assignee_edrpous` | EDRPOU codes of predecessor and successor (assignee) companies recorded in EDR. | EDR |
| `branches_count` | Number of branches (separate subdivisions) in branches.csv for this company. | EDR |
| `duplicate_records_count` | How many EDR records shared this EDRPOU code before deduplication (1 = unique). | Derived |
| `is_supplier / is_buyer` | Whether the company appears in Prozorro scope as a supplier and/or as a buyer. | Prozorro |
| `contracts_won_count / tenders_won_count / buyers_served_count` | Distinct contracts won, distinct tenders won, distinct buyers served (scope: contracts ≥ 5,000,000 UAH signed 2026-06-01 to 2026-12-10). | Prozorro |
| `contracts_won_value_uah / contracts_won_value_usd` | Sum of supplier-share contract values won. Multi-supplier contracts are split equally among listed suppliers. | Prozorro |
| `active_contracts_count / terminated_contracts_count` | Won contracts by current Prozorro status. | Prozorro |
| `first_contract_date / last_contract_date` | Earliest and latest signing dates among won contracts. | Prozorro |
| `cpv_divisions / cpv_division_names_en / top_cpv_division` | CPV divisions (2-digit) of won contracts, their English names, and the most frequent division. | Prozorro |
| `supplier_region_en` | Most frequent supplier region from Prozorro contract addresses (not a registered address). | Prozorro |
| `contracts_awarded_count / suppliers_used_count` | Distinct contracts awarded as buyer; distinct corporate suppliers used. | Prozorro |
| `contracts_awarded_value_uah / contracts_awarded_value_usd` | Sum of supplier-share values of contracts awarded as buyer. | Prozorro |
| `first_award_date / last_award_date` | Earliest and latest signing dates among awarded contracts. | Prozorro |
| `buyer_region_en` | Most frequent buyer region from Prozorro contract addresses. | Prozorro |

## contracts.csv

| Column | Definition | Source |
|---|---|---|
| `contract_id / contract_code` | Prozorro contract UUID and public contract code (UA-...-cN). | Prozorro |
| `tender_id / tender_code / award_id` | Parent tender UUID, public tender code, and award UUID. | Prozorro |
| `tender_title_ua` | Tender title as published, in original Ukrainian (free text; not translated). | Prozorro |
| `contract_status / contract_status_en` | Contract status as published (pending, active, terminated, cancelled) with English gloss. | Prozorro |
| `procurement_method / procurement_method_en` | Tender procurement method type (e.g., aboveThreshold, reporting, priceQuotation) with English label. From the tender record. | Prozorro |
| `main_category` | Main procurement category: goods, services, or works. | Prozorro |
| `date_signed / tender_date_created / period_start / period_end` | Contract signing date (fallback: contract publication or award date when signing date is absent), tender creation date, and contract period (ISO dates). | Prozorro |
| `award_status` | Status of the award behind the contract (active, pending, cancelled, unsuccessful). | Prozorro |
| `tender_bids_count` | Number of bids submitted in the tender (participation depth; bidder identities are not included). | Prozorro |
| `value_uah / value_uah_net / currency / vat_included` | Contract value as published (UAH), net-of-VAT amount when published, currency, VAT-included flag. | Prozorro |
| `value_usd / usd_rate_uah_per_usd / usd_rate_date` | USD conversion at the NBU official rate on the signing date (nearest prior day); rate and rate date stored per row. | Derived |
| `suppliers_on_contract / supplier_share_value_uah / supplier_share_value_usd` | Number of suppliers listed on the contract; this supplier's equal share of the value. | Derived |
| `supplier_edrpou / supplier_name_original / supplier_name_romanized` | Supplier EDRPOU code and name (original and romanized). | Prozorro |
| `supplier_in_edr` | true if the supplier code matches the EDR snapshot used. | Derived |
| `supplier_region_original / supplier_region_en / supplier_locality_original` | Supplier region and locality from the Prozorro contract address. Not a registered address. | Prozorro |
| `supplier_scale_en` | Supplier size self-declared in Prozorro (micro / SME / large), when stated. | Prozorro |
| `buyer_edrpou / buyer_name_original / buyer_name_romanized / buyer_in_edr` | Buyer (procuring entity) code, name, and EDR match flag. | Prozorro |
| `buyer_kind_en` | Buyer kind: general, special (sectoral), or defense procuring entity. | Prozorro |
| `buyer_region_original / buyer_region_en / buyer_locality_original` | Buyer region and locality from the Prozorro contract address. | Prozorro |
| `cpv_codes / cpv_divisions / cpv_division_names_en / items_count` | CPV (DK021) codes of contract items, their 2-digit divisions, English division names, and item count. | Prozorro |

## branches.csv

| Column | Definition | Source |
|---|---|---|
| `parent_edrpou` | EDRPOU code of the parent company (in companies.csv). | EDR |
| `branch_edrpou` | Branch's own EDRPOU code. | EDR |
| `branch_name_original / branch_name_romanized` | Branch name, original and romanized. | EDR |
| `branch_create_date` | Branch creation date as registered. | EDR |

## unmatched_companies.csv

Corporate EDRPOU codes found in Prozorro scope but not in the EDR snapshot
(2026-11-10): `edrpou`, `name_original`, `name_romanized`, `is_supplier`,
`is_buyer`, `contracts_count`, `total_share_value_uah`, `total_share_value_usd`,
`first_contract_date`, `last_contract_date`. Values are supplier-share values.
