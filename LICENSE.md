# Licence and attribution

This dataset is a derivative work built from two open-data sources, both licensed
under Creative Commons Attribution (CC BY):

1. **Unified State Register of Legal Entities, Individual Entrepreneurs and Public
   Formations (EDR)** — Ministry of Justice of Ukraine, published via data.gov.ua.
   Snapshot used: 2026-11-10 (current official file). Only the legal-entities file
   was used; individual-entrepreneur records were not used.
2. **Prozorro public procurement data** — State Enterprise "Prozorro"
   (prozorro.gov.ua), via the public OpenProcurement API. Contracts of 5,000,000 UAH and above, signed
   2026-06-01 to 2026-12-10.

Processing applied by TEMANASHI: translation of categorical values into English,
romanization of names (Ukrainian national transliteration), deduplication of
registry records by EDRPOU code, joining of procurement contracts to registry
records, aggregation, currency conversion (National Bank of Ukraine official
rates), and validation. Personal names present in the registry source were
aggregated and are not republished. Individual taxpayer numbers present in
procurement records were excluded at collection time and are not stored.

You may use the delivered files for commercial and non-commercial purposes. When
you redistribute the data or works derived from it, attribute the sources above
(CC BY) and indicate that changes were made. This product is independent and is
not endorsed by the Ministry of Justice of Ukraine, the State Enterprise
"Prozorro", or data.gov.ua.
