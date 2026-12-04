[![SpecStream DA](https://api.specstream.ai/v1/badge/authority?domain=specstream.ai)](https://specstream.ai/tools/backlink-checker)

# US FMCSA freight carriers, 2026

SpecStream, the live web data engine.

The 10,000 largest US based motor carriers on the FMCSA register that are companies or public bodies, ranked by power units, with USDOT and MC docket number, city and state, power units and drivers, cargo carried, operation (interstate or intrastate, for hire or private fleet), a hazardous materials flag, roadside inspections, vehicle and driver out of service orders and crashes of the last 24 months, and the FMCSA SAFER record for each. Together they run 3,167,013 power units and 3,038,998 drivers. Fleet telematics, fuel card, insurance, factoring, equipment, tire and freight brokerage teams use it to size and rank every fleet worth a sales call.

## In numbers

| | |
|---|---|
| Carriers | 10,000 |
| Power units | 3,167,013 |
| Drivers | 3,038,998 |
| Median fleet | 124 power units (smallest 70) |
| States, DC and territories | 53 |
| Cities | 3,099 |
| Roadside inspections, 24 months | 1,658,764 |
| Crashes, 24 months | 93,224 |

## What the data shows

* The top 10 fleets run 14.2% of the power units here: Federal Express Corporation 138,481; United Parcel Service Inc 112,321; Penske Truck Leasing Co LP 38,075; First Student Inc 34,955; J B Hunt Transport Inc 25,280.
* By power units the leading states are TX 9.2%; TN 7.2%; GA 6.9%; IL 6.8%; PA 6.3%.
* 83.9% operate interstate; 58.6% haul for hire and 56.6% run a private fleet for their own goods (some do both).
* 2,943 carriers carry the FMCSA hazardous materials flag and run 41.9% of the power units.
* The 10,000 fleets logged 2.9 crashes per 100 power units in 24 months.
* Of 4,674 carriers with 50 or more inspections, the median vehicle out of service rate is 10.2%; 102 sit at 30% or more, a ready list for safety, maintenance and insurance sellers.
* Most carried cargo: General freight 5,490; Building materials 4,282; Machinery and large objects 3,483; Liquids and gases 2,223.

## Columns

| Column | What it holds |
|---|---|
| legal_name, dba_name | Carrier as registered with FMCSA and its trade name |
| usdot_number, mc_docket_number | USDOT number and operating authority docket |
| city, state | Carrier's city and state |
| power_units, drivers | Trucks and tractors, and drivers, as last reported |
| cargo_carried | Cargo classes |
| operation | Interstate or intrastate, for hire, private property or passenger |
| added_by_fmcsa | Date FMCSA first added the carrier |
| inspections_24m, vehicle_oos_24m, driver_oos_24m, crashes_24m | Inspections, out of service orders and crashes of the last 24 months |
| source | The carrier's FMCSA SAFER snapshot |
| hazmat_carrier | True when the FMCSA register flags the carrier for hazardous materials |

## Live lookup, full list and API

* Free lookup of new US trucking companies by state, fleet and cargo: https://specstream.ai/tools/fmcsa-carrier-lookup
* Every active US carrier by state, city, cargo and type, refreshed daily: https://specstream.ai/data/carriers
* Monthly Pro Pass: $49 a month for 5,000 rows a month across every ready list, plus $49 of API credit: https://specstream.ai/data/carriers
* The same rows by API: `GET https://api.specstream.ai/v1/data/lists/rows`. New accounts get $2 of credit, no card: https://specstream.ai/signup

## Sources and license

FMCSA census and SAFER data, a US government work. Street address, ZIP, phone and email are left out, and every row is a company or public body (sole proprietors are left out). This sample is released under CC BY 4.0: credit SpecStream (https://specstream.ai).

Also on Hugging Face: https://huggingface.co/datasets/SpecStreamAI/us-fmcsa-freight-carriers-2026 and Kaggle: https://www.kaggle.com/datasets/specstream/us-fmcsa-freight-carriers-2026

## Related data and plans

* New carriers every week: [carriers monitor](https://specstream.ai/carriers-monitor)
* Open samples with DOIs: [global freight and logistics companies](https://zenodo.org/records/24810784) and [US WARN notices 2025 to 2026](https://zenodo.org/records/24814065)
* API reference, quickstarts and the MCP server: [specstream.ai/docs](https://specstream.ai/docs)
* Every request ready to run in Postman: [SpecStream API collection](https://www.postman.com/specstream-9463290/specstream/collection/b1o0cmn/specstream-api)
* Ready datasets searched in plain words: [dataset finder](https://specstream.ai/tools/dataset-finder)
* Current offers: [specstream.ai/deals](https://specstream.ai/deals)
* Monthly plans: Starter $49, Growth $199 and Scale $499, each fee paid back as API credit; Enterprise from $2,500 a month. Every new account starts with $2 of credit, no card: [specstream.ai/pricing](https://specstream.ai/pricing)
