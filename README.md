# Texas public works bid tabulations (DFW)

Public bid tabulations and award documents for city, county and TxDOT lettings, mostly in the Dallas-Fort Worth area. We collected them from the issuing agencies' public web pages, mostly city council and commissioners court agenda systems, plus TxDOT's public bid tabulation archive. No login was needed for any of them.

The files are the original documents as the agencies published them. We did not edit them. They are the raw material behind the companion estimator project:
https://github.com/grintCactus/texas-public-works-opcc-estimator

## What is here

- 2150 files, 782 MB in total: 1830 PDF, 287 ZIP, 17 DOCX, 16 XLSX.
- City, county and other agency documents: 1863 files, lettings from 2013 to 2026.
- `txdot_archive/zips/`: 287 monthly archives from TxDOT's public bid tabulation directory (https://ftp.txdot.gov/pub/txdot-info/cmd/cserve/bidtab/), lettings from 2010 to 2024. Each zip holds one plain-text tabulation per project, for all of Texas.
- `dallas_wu/`, `other_tx_reference/`: 3 public unit-cost reference documents (average bid unit prices, cost estimating manuals).
- `manifest.csv`: one row per file (see below).

Files sit in one folder per issuing agency, under the names they were saved with. Documents taken from a city's Legistar agenda system sit under `legistar/<city>/`. A few Word and Excel files had been saved with a `.pdf` ending; they carry their real ending here.

## manifest.csv

| Column | Meaning |
|---|---|
| path | file path in this repository |
| owner | folder of the issuing agency |
| project_title | project name, from the agency's listing, the file name, the council agenda item or the document's heading; blank when none was reliable |
| letting_date | bid opening (letting) date as far as we could tell |
| work_type | rough work category (pavement, drainage, erosion, utility, ...) |
| md5, size_bytes | checksum and size of the file |
| pages | page count, for PDFs |
| source_page_url | the public page or link we took the file from, where we recorded it |
| fetched_at | when we downloaded it, where we recorded it |

1708 of 2150 files have a recorded source link. Titles, dates and work types were compiled automatically and can be wrong; the documents themselves are authoritative.

## Counts by owner and letting year

| Folder | Agency | <=2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | unknown | Total |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| `addison` | Addison |  | 2 | 2 | 6 |  |  |  |  |  | 10 |
| `allen` | Allen |  |  |  |  |  |  | 1 |  |  | 1 |
| `alvarado` | Alvarado |  |  |  |  |  | 1 | 1 | 1 |  | 3 |
| `anna` | Anna |  |  | 1 | 1 | 1 | 1 |  |  |  | 4 |
| `arlington` | Arlington | 3 | 1 |  | 13 | 14 | 14 | 9 | 9 |  | 63 |
| `aubrey` | Aubrey |  |  |  |  |  |  | 4 | 1 |  | 5 |
| `azle` | Azle |  |  |  |  | 1 | 2 | 1 | 3 |  | 7 |
| `balch_springs` | Balch Springs |  |  |  |  |  |  | 2 | 1 |  | 3 |
| `bedford` | Bedford |  |  | 2 | 2 | 5 |  |  | 1 |  | 10 |
| `cedar_hill` | Cedar Hill |  | 2 | 5 | 3 | 4 | 3 | 7 | 5 |  | 29 |
| `celina` | Celina |  |  |  |  | 1 | 4 | 5 | 8 |  | 18 |
| `colleyville` | Colleyville |  |  | 3 | 5 | 2 | 9 | 4 | 2 |  | 25 |
| `collin_county` | Collin County | 1 | 97 | 81 | 95 | 67 | 85 | 91 |  |  | 517 |
| `coppell` | Coppell |  |  | 1 |  |  |  |  | 1 |  | 2 |
| `crowley` | Crowley |  |  |  |  |  |  |  | 1 |  | 1 |
| `dallas_county` | Dallas County | 2 |  |  |  |  | 1 |  | 2 | 3 | 8 |
| `dallas_wu` | Dallas Water Utilities |  |  |  |  |  |  |  |  | 1 | 1 |
| `decatur` | Decatur |  |  |  | 1 |  |  |  |  |  | 1 |
| `denton` | Denton | 2 | 9 | 2 | 2 |  | 1 | 1 |  |  | 17 |
| `denton_county` | Denton County |  |  |  |  |  |  | 3 | 7 |  | 10 |
| `desoto` | DeSoto |  |  | 1 | 3 |  | 5 | 4 |  |  | 13 |
| `euless` | Euless |  |  |  | 1 |  |  |  | 2 |  | 3 |
| `flowermound` | Flower Mound |  |  |  |  | 1 |  |  |  |  | 1 |
| `forest_hill` | Forest Hill |  |  |  |  |  | 1 | 1 | 1 |  | 3 |
| `forney` | Forney |  | 6 | 2 |  | 3 | 4 |  | 1 |  | 16 |
| `fortworth` | Fort Worth |  |  | 1 |  |  |  |  |  |  | 1 |
| `frisco` | Frisco |  | 12 | 16 | 25 | 22 | 34 | 24 | 12 |  | 145 |
| `garland` | Garland |  |  |  |  | 1 | 1 | 1 | 12 |  | 15 |
| `glenn_heights` | Glenn Heights |  |  |  |  |  | 4 |  |  |  | 4 |
| `granbury` | Granbury |  |  |  |  | 1 |  |  |  |  | 1 |
| `grand_prairie` | Grand Prairie |  | 1 |  |  |  | 3 | 9 | 2 | 1 | 16 |
| `hickory_creek` | Hickory Creek |  |  |  |  |  | 1 |  |  |  | 1 |
| `highland_park` | Highland Park |  |  |  |  |  |  | 4 | 5 |  | 9 |
| `highland_village` | Highland Village |  |  |  |  |  | 1 |  |  |  | 1 |
| `hill_county_ewp` | Hill County (NRCS EWP) | 5 |  |  |  |  |  |  |  |  | 5 |
| `irving` | Irving |  | 10 | 6 |  | 1 |  | 2 | 5 |  | 24 |
| `justin` | Justin |  |  |  |  |  | 4 | 1 | 1 |  | 6 |
| `kaufman_city` | Kaufman (city) |  | 1 | 1 |  |  | 1 |  |  |  | 3 |
| `kaufman_county` | Kaufman County |  |  |  |  |  |  |  | 1 |  | 1 |
| `keller` | Keller |  |  |  |  |  |  |  | 1 | 1 | 2 |
| `kennedale` | Kennedale |  |  |  |  |  |  |  | 1 |  | 1 |
| `lancaster` | Lancaster |  |  | 1 | 2 |  |  |  |  |  | 3 |
| `legistar/carrolltontx` | Carrollton (Legistar) |  | 2 | 10 | 14 | 11 | 13 | 8 | 8 |  | 66 |
| `legistar/cityofkeller` | Keller (Legistar) |  | 5 | 4 | 7 | 9 | 1 | 4 | 2 |  | 32 |
| `legistar/cityoflewisville` | Lewisville (Legistar) |  | 6 | 7 | 6 | 1 | 1 | 10 | 6 |  | 37 |
| `legistar/coppell` | Coppell (Legistar) |  | 4 | 13 | 3 | 3 | 5 | 7 | 3 |  | 38 |
| `legistar/farmersbranch` | Farmers Branch (Legistar) |  | 5 | 9 | 6 |  | 8 | 10 | 5 |  | 43 |
| `legistar/grandprairie` | Grand Prairie (Legistar) |  | 2 |  |  |  |  |  |  |  | 2 |
| `legistar/mansfield` | Mansfield (Legistar) |  | 4 | 8 | 8 | 3 | 6 | 2 |  |  | 31 |
| `legistar/mckinney` | McKinney (Legistar) |  | 3 | 7 | 7 | 3 | 3 | 6 | 8 |  | 37 |
| `legistar/mesquite` | Mesquite (Legistar) |  | 21 | 10 | 15 | 16 | 7 | 17 | 11 |  | 97 |
| `legistar/nrhtx` | North Richland Hills (Legistar) |  | 1 | 4 | 6 | 6 | 8 | 7 | 2 |  | 34 |
| `legistar/plano` | Plano (Legistar) |  |  |  |  |  |  |  | 5 |  | 5 |
| `lewisville` | Lewisville |  |  |  |  |  |  |  | 1 | 1 | 2 |
| `littleelm` | Little Elm |  |  | 1 | 5 | 2 |  |  | 1 |  | 9 |
| `lucas` | Lucas |  |  |  |  |  |  |  | 1 |  | 1 |
| `mansfield` | Mansfield |  |  |  |  |  | 1 | 2 | 9 |  | 12 |
| `mckinney` | McKinney |  |  |  |  |  |  |  | 1 |  | 1 |
| `mesquite` | Mesquite | 39 | 28 | 17 | 12 | 14 | 6 |  |  | 25 | 141 |
| `midlothian` | Midlothian |  |  | 5 | 4 | 7 | 4 | 5 | 2 |  | 27 |
| `murphy` | Murphy |  |  |  |  | 3 | 1 |  | 5 |  | 9 |
| `north_richland_hills` | North Richland Hills |  |  |  |  |  | 1 |  |  |  | 1 |
| `northlake` | Northlake |  |  |  |  |  | 2 | 1 |  |  | 3 |
| `nrcs_ewp` | NRCS Emergency Watershed Protection |  |  |  |  |  |  |  |  | 1 | 1 |
| `other_tx_reference` | Other Texas reference documents |  |  |  |  |  |  |  |  | 2 | 2 |
| `parker_county` | Parker County |  |  |  |  |  | 1 | 2 |  |  | 3 |
| `prosper` | Prosper |  |  |  |  |  | 1 | 4 |  | 1 | 6 |
| `richardson` | Richardson | 1 | 19 | 13 | 19 | 17 | 8 | 13 | 4 | 1 | 95 |
| `richland_hills` | Richland Hills |  |  |  |  |  |  |  | 1 |  | 1 |
| `roanoke` | Roanoke |  |  | 1 | 1 | 1 |  |  | 1 |  | 4 |
| `rockwall` | Rockwall |  |  | 1 |  |  | 1 | 2 |  |  | 4 |
| `rowlett` | Rowlett |  | 11 | 10 | 11 | 5 | 1 | 7 | 4 |  | 49 |
| `saginaw` | Saginaw |  |  | 2 | 2 | 1 |  |  |  |  | 5 |
| `seagoville` | Seagoville |  | 1 |  |  | 1 | 3 |  |  |  | 5 |
| `shady_shores` | Shady Shores |  | 1 | 2 | 1 | 1 |  |  |  |  | 5 |
| `southlake` | Southlake |  |  |  | 1 |  | 1 | 2 | 3 |  | 7 |
| `tarrant_county` | Tarrant County |  |  | 1 | 2 | 2 | 2 | 2 | 4 | 1 | 14 |
| `terrell` | Terrell |  |  |  |  | 2 |  |  |  |  | 2 |
| `trophy_club` | Trophy Club |  |  |  |  |  | 1 | 1 | 2 |  | 4 |
| `trwd` | Tarrant Regional Water District |  |  | 1 |  |  |  |  |  |  | 1 |
| `txdot_archive` | TxDOT bid tabulation archive (FTP) | 120 | 33 | 36 | 33 | 30 | 35 |  |  |  | 287 |
| `watauga` | Watauga |  | 1 | 1 | 2 | 1 | 3 | 3 | 2 |  | 13 |
| `white_settlement` | White Settlement |  |  |  | 3 |  | 2 |  |  |  | 5 |
| **All** | | 173 | 288 | 288 | 327 | 263 | 306 | 290 | 177 | 38 | **2150** |

## Rights and removal

These documents are public records of the agencies that issued them. We claim no ownership of them and add no license of our own. If you are an issuing agency or a bidder named in a document and want a correction or a file removed, please open a GitHub issue in this repository.

## What was left out

- 1 file over 95 MB, too large for GitHub
- 5 bid tabs for housing rehabilitation of named private homes
- 34 identical copies of files already here (each document appears once)
- No file had to be left out because its text could not be checked: every file was read in full, including OCR of every PDF page

