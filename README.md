# Texas public works bid tabulations (DFW)

Public bid tabulations and award documents for city, county and TxDOT lettings, mostly in the Dallas-Fort Worth area. We collected them from the issuing agencies' public web pages, mostly city council and commissioners court agenda systems, plus TxDOT's public bid tabulation archive. No login was needed for any of them.

The files are the original documents as the agencies published them. We did not edit them. They are the raw material behind the companion estimator project:
https://github.com/grintCactus/texas-public-works-opcc-estimator

## What is here

- 2,150 documents totaling 782 MB, including 1,830 PDFs, 287 ZIP archives, 17 Word documents and 16 Excel workbooks.
- The city, county and other agency folders contain 1,863 documents. Their recorded letting dates range from 2013 to 2026.
- The [Texas Department of Transportation monthly ZIP archives](Texas%20Department%20of%20Transportation/Monthly%20ZIP%20Archives) contain 287 statewide archives for 2010 through 2024. Each ZIP holds one plain-text bid tabulation per project. [TxDOT source directory](https://ftp.txdot.gov/pub/txdot-info/cmd/cserve/bidtab/)
- The [Dallas Water Utilities Department](Dallas%20Water%20Utilities%20Department) and [Other Texas References](Other%20Texas%20References) folders include three unit-cost reference documents. The mixed reference collection groups its two documents under their publishers, Dallas Water Utilities Department and City of San Antonio.

Each agency folder uses its official name. Documents from municipal council agenda systems retain the [Legistar](Legistar) source group, with the city named underneath. The five Emergency Watershed Protection bid abstracts were issued by Hill County. The Fall Branch Creek bid packet identifies Kerr County as the contracting county. Original document filenames and file contents have been preserved in this reorganization.

## manifest.csv

| Column | Meaning |
|---|---|
| path | file path in this repository |
| owner | issuing agency or publisher, using its official name |
| project_title | project name, from the agency's listing, the file name, the council agenda item or the document's heading; blank when none was reliable |
| letting_date | bid opening (letting) date as far as we could tell |
| work_type | rough work category (pavement, drainage, erosion, utility, ...) |
| md5, size_bytes | checksum and size of the file |
| pages | page count, for PDFs |
| source_page_url | the public page or link we took the file from, where we recorded it |
| fetched_at | when we downloaded it, where we recorded it |

1708 of 2150 files have a recorded source link. Titles, dates and work types were compiled automatically. Check the document itself to confirm them.

## Counts by folder and letting year

Select a folder to browse the originals. The agency link opens the official page or public document used to verify its name. Year counts use the dates recorded in the manifest.

| Folder | Issuing agency or publisher | Through 2019 | 2020 | 2021 | 2022 | 2023 | 2024 | 2025 | 2026 | Unknown | Total |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| [City of Allen](City%20of%20Allen) | [City of Allen](https://energovweb.cityofallen.org/energov/maintenance/index.html) |  |  |  |  |  |  | 1 |  |  | 1 |
| [City of Alvarado](City%20of%20Alvarado) | [City of Alvarado](https://www.cityofalvarado.org/213/Online-Services) |  |  |  |  |  | 1 | 1 | 1 |  | 3 |
| [City of Anna](City%20of%20Anna) | [City of Anna](https://annatexas.gov/923/Bid-Opportunities) |  |  | 1 | 1 | 1 | 1 |  |  |  | 4 |
| [City of Arlington](City%20of%20Arlington) | [City of Arlington](https://arlingtontx.granicus.com/MinutesViewer.php?clip_id=5513&view_id=9) | 3 | 1 |  | 13 | 14 | 14 | 9 | 9 |  | 63 |
| [City of Aubrey](City%20of%20Aubrey) | [City of Aubrey](https://www.aubreytx.gov/163/Public-Notices) |  |  |  |  |  |  | 4 | 1 |  | 5 |
| [City of Azle](City%20of%20Azle) | [City of Azle](https://www.cityofazle.org/35/Doing-Business) |  |  |  |  | 1 | 2 | 1 | 3 |  | 7 |
| [City of Balch Springs](City%20of%20Balch%20Springs) | [City of Balch Springs](https://www.balchspringstx.gov/bids.aspx) |  |  |  |  |  |  | 2 | 1 |  | 3 |
| [City of Bedford](City%20of%20Bedford) | [City of Bedford](https://bedfordtx.gov/602/Purchasing) |  |  | 2 | 2 | 5 |  |  | 1 |  | 10 |
| [City of Cedar Hill](City%20of%20Cedar%20Hill) | [City of Cedar Hill](https://cedarhilltx.com/98/Purchasing) |  | 2 | 5 | 3 | 4 | 3 | 7 | 5 |  | 29 |
| [City of Celina](City%20of%20Celina) | [City of Celina](https://www.celina-tx.gov/1415/Doing-Business-with-the-City) |  |  |  |  | 1 | 4 | 5 | 8 |  | 18 |
| [City of Colleyville](City%20of%20Colleyville) | [City of Colleyville](https://www.colleyville.com/ArchiveCenter/ViewFile/Item/89) |  |  | 3 | 5 | 2 | 9 | 4 | 2 |  | 25 |
| [City of Coppell](City%20of%20Coppell) | [City of Coppell](https://www.coppelltx.gov/1098/How-to-Conduct-Business-with-the-City-of) |  |  | 1 |  |  |  |  | 1 |  | 2 |
| [City of Crowley](City%20of%20Crowley) | [City of Crowley](https://www.ci.crowley.tx.us/media/21706) |  |  |  |  |  |  |  | 1 |  | 1 |
| [City of Decatur](City%20of%20Decatur) | [City of Decatur](https://decaturtx.org/676/Vendors) |  |  |  | 1 |  |  |  |  |  | 1 |
| [City of Denton](City%20of%20Denton) | [City of Denton](https://www.cityofdenton.com/289/Procurement) | 2 | 9 | 2 | 2 |  | 1 | 1 |  |  | 17 |
| [City of DeSoto](City%20of%20DeSoto) | [City of DeSoto](https://www.desototexas.gov/516/Purchasing) |  |  | 1 | 3 |  | 5 | 4 |  |  | 13 |
| [City of Euless](City%20of%20Euless) | [City of Euless](https://www.eulesstx.gov/home/showpublisheddocument/3506/638742548806230000) |  |  |  | 1 |  |  |  | 2 |  | 3 |
| [City of Forest Hill](City%20of%20Forest%20Hill) | [City of Forest Hill](https://www.foresthilltx.org/AgendaCenter/ViewFile/Agenda/_03042025-49) |  |  |  |  |  | 1 | 1 | 1 |  | 3 |
| [City of Forney](City%20of%20Forney) | [City of Forney](https://www.forneytx.gov/154/City-Council) |  | 6 | 2 |  | 3 | 4 |  | 1 |  | 16 |
| [City of Fort Worth](City%20of%20Fort%20Worth) | [City of Fort Worth](https://fortworthgov.legistar.com/View.ashx?GUID=3B4941F3-327F-4552-9E49-55875E8982E6&ID=1386685&M=M) |  |  | 1 |  |  |  |  |  |  | 1 |
| [City of Frisco](City%20of%20Frisco) | [City of Frisco](https://www.friscotexas.gov/585/City-Council) |  | 12 | 16 | 25 | 22 | 34 | 24 | 12 |  | 145 |
| [City of Garland](City%20of%20Garland) | [City of Garland](https://www.garlandtx.gov/758/City-Council) |  |  |  |  | 1 | 1 | 1 | 12 |  | 15 |
| [City of Glenn Heights](City%20of%20Glenn%20Heights) | [City of Glenn Heights](https://www.glennheightstx.gov/252/About-Our-City) |  |  |  |  |  | 4 |  |  |  | 4 |
| [City of Granbury](City%20of%20Granbury) | [City of Granbury](https://granbury.org/803/Elections) |  |  |  |  | 1 |  |  |  |  | 1 |
| [City of Grand Prairie](City%20of%20Grand%20Prairie) | [City of Grand Prairie](https://www.gptx.org/Government) |  | 1 |  |  |  | 3 | 9 | 2 | 1 | 16 |
| [City of Highland Village](City%20of%20Highland%20Village) | [City of Highland Village](https://www.highlandvillage.org/120/City-Council) |  |  |  |  |  | 1 |  |  |  | 1 |
| [City of Irving](City%20of%20Irving) | [City of Irving](https://irvingtx.gov/mayor-council) |  | 10 | 6 |  | 1 |  | 2 | 5 |  | 24 |
| [City of Justin](City%20of%20Justin) | [City of Justin](https://cityofjustin.com/202/City-Council) |  |  |  |  |  | 4 | 1 | 1 |  | 6 |
| [City of Kaufman](City%20of%20Kaufman) | [City of Kaufman](https://kaufmantx.org/2148/Mayor-Council) |  | 1 | 1 |  |  | 1 |  |  |  | 3 |
| [City of Keller](City%20of%20Keller) | [City of Keller](https://www.cityofkeller.com/services/city-council) |  |  |  |  |  |  |  | 1 | 1 | 2 |
| [City of Kennedale](City%20of%20Kennedale) | [City of Kennedale](https://www.cityofkennedale.com/council) |  |  |  |  |  |  |  | 1 |  | 1 |
| [City of Lancaster](City%20of%20Lancaster) | [City of Lancaster](https://www.lancaster-tx.com/100/City-Council) |  |  | 1 | 2 |  |  |  |  |  | 3 |
| [City of Lewisville](City%20of%20Lewisville) | [City of Lewisville](https://www.cityoflewisville.com/city-hall/city-council-and-mayor) |  |  |  |  |  |  |  | 1 | 1 | 2 |
| [City of Lucas](City%20of%20Lucas) | [City of Lucas](https://www.lucastexas.us/178/Elections) |  |  |  |  |  |  |  | 1 |  | 1 |
| [City of Mansfield](City%20of%20Mansfield) | [City of Mansfield](https://www.mansfieldtexas.gov/382/City-Council) |  |  |  |  |  | 1 | 2 | 9 |  | 12 |
| [City of McKinney](City%20of%20McKinney) | [City of McKinney](https://www.mckinneytexas.org/138/City-Council) |  |  |  |  |  |  |  | 1 |  | 1 |
| [City of Mesquite](City%20of%20Mesquite) | [City of Mesquite](https://cityofmesquite.com/131/City-Council) | 39 | 28 | 17 | 12 | 14 | 6 |  |  | 25 | 141 |
| [City of Midlothian](City%20of%20Midlothian) | [City of Midlothian](https://midlothian.tx.us/57/Mayor) |  |  | 5 | 4 | 7 | 4 | 5 | 2 |  | 27 |
| [City of Murphy](City%20of%20Murphy) | [City of Murphy](https://www.murphytx.org/1961/City-Council) |  |  |  |  | 3 | 1 |  | 5 |  | 9 |
| [City of North Richland Hills](City%20of%20North%20Richland%20Hills) | [City of North Richland Hills](https://www.nrhtx.com/319/Purchasing) |  |  |  |  |  | 1 |  |  |  | 1 |
| [City of Richardson](City%20of%20Richardson) | [City of Richardson](https://www.collincountytx.gov/docs/default-source/elections/election-notices/city-of-richardson-approvedcharter-election-order-ord-4569.pdf?sfvrsn=85ceb71d_3) | 1 | 19 | 13 | 19 | 17 | 8 | 13 | 4 | 1 | 95 |
| [City of Richland Hills](City%20of%20Richland%20Hills) | [City of Richland Hills](https://www.richlandhills.com/) |  |  |  |  |  |  |  | 1 |  | 1 |
| [City of Roanoke](City%20of%20Roanoke) | [City of Roanoke](https://www.roanoketexas.gov/132/Finance-Budget) |  |  | 1 | 1 | 1 |  |  | 1 |  | 4 |
| [City of Rockwall](City%20of%20Rockwall) | [City of Rockwall](https://www.rockwall.com/documents/CitySec/Election/2026/Rockwall%20Home%20Rule%20Charter%20%28Current%20Language%29.pdf) |  |  | 1 |  |  | 1 | 2 |  |  | 4 |
| [City of Rowlett](City%20of%20Rowlett) | [City of Rowlett](https://www.rowletttx.gov/1665/Governing-Documents) |  | 11 | 10 | 11 | 5 | 1 | 7 | 4 |  | 49 |
| [City of Saginaw](City%20of%20Saginaw) | [City of Saginaw](https://saginawtx.org/Document%20Center/Department/Finance/Annual%20Comprehensive%20Financial%20Reports/2023%20ACFR%20Report.pdf) |  |  | 2 | 2 | 1 |  |  |  |  | 5 |
| [City of Seagoville](City%20of%20Seagoville) | [City of Seagoville](https://www.seagoville.us/119/Mayor-City-Council) |  | 1 |  |  | 1 | 3 |  |  |  | 5 |
| [City of Southlake](City%20of%20Southlake) | [City of Southlake](https://www.cityofsouthlake.com/2795/City-E-Services) |  |  |  | 1 |  | 1 | 2 | 3 |  | 7 |
| [City of Terrell](City%20of%20Terrell) | [City of Terrell](https://terrelltx.gov/216/Finance-Department) |  |  |  |  | 2 |  |  |  |  | 2 |
| [City of Watauga](City%20of%20Watauga) | [City of Watauga](https://www.cowtx.org/1406/Residents) |  | 1 | 1 | 2 | 1 | 3 | 3 | 2 |  | 13 |
| [City of White Settlement](City%20of%20White%20Settlement) | [City of White Settlement](https://wstx.us/DocumentCenter/View/2268/2022-Candidate-Letter) |  |  |  | 3 |  | 2 |  |  |  | 5 |
| [Collin County](Collin%20County) | [Collin County](https://www.collincountytx.gov/Government/Purchasing) | 1 | 97 | 81 | 95 | 67 | 85 | 91 |  |  | 517 |
| [Dallas County](Dallas%20County) | [Dallas County](https://www.dallascounty.org/departments/purchasing/currentbids.php) | 2 |  |  |  |  | 1 |  | 2 | 3 | 8 |
| [Dallas Water Utilities Department](Dallas%20Water%20Utilities%20Department) | [Dallas Water Utilities Department](https://dallascityhall.com/departments/budget/financialtransparency/AnnualBudget/13.%20Capital%20Improvement%20Program.pdf) |  |  |  |  |  |  |  |  | 1 | 1 |
| [Denton County](Denton%20County) | [Denton County](https://www.dentoncounty.gov/507/Purchasing) |  |  |  |  |  |  | 3 | 7 |  | 10 |
| [Hill County](Hill%20County) | [Hill County](https://www.co.hill.tx.us/upload/page/7607/docs/ABSTRACT%20of%20Bids%20HC-EWP-04.pdf) | 5 |  |  |  |  |  |  |  |  | 5 |
| [Kaufman County](Kaufman%20County) | [Kaufman County](https://www.kaufmancounty.net/159/Commissioners-Court) |  |  |  |  |  |  |  | 1 |  | 1 |
| [Kerr County](Kerr%20County) | [Kerr County](https://legacy.co.kerr.tx.us/notices/docs/2026-05-27--FallBranchCreek-RequestForBidsPacket.pdf) |  |  |  |  |  |  |  |  | 1 | 1 |
| [Legistar/City of Carrollton](Legistar/City%20of%20Carrollton) | [City of Carrollton](https://carrolltontx.legistar.com/View.ashx?GUID=2673EEEF-7E3C-4F47-B4B9-81E458690CDA&ID=1416422&M=A) |  | 2 | 10 | 14 | 11 | 13 | 8 | 8 |  | 66 |
| [Legistar/City of Coppell](Legistar/City%20of%20Coppell) | [City of Coppell](https://www.coppelltx.gov/1098/How-to-Conduct-Business-with-the-City-of) |  | 4 | 13 | 3 | 3 | 5 | 7 | 3 |  | 38 |
| [Legistar/City of Farmers Branch](Legistar/City%20of%20Farmers%20Branch) | [City of Farmers Branch](https://www.farmersbranchtx.gov/doing-business-with-the-city) |  | 5 | 9 | 6 |  | 8 | 10 | 5 |  | 43 |
| [Legistar/City of Grand Prairie](Legistar/City%20of%20Grand%20Prairie) | [City of Grand Prairie](https://www.gptx.org/Government) |  | 2 |  |  |  |  |  |  |  | 2 |
| [Legistar/City of Keller](Legistar/City%20of%20Keller) | [City of Keller](https://www.cityofkeller.com/services/city-council) |  | 5 | 4 | 7 | 9 | 1 | 4 | 2 |  | 32 |
| [Legistar/City of Lewisville](Legistar/City%20of%20Lewisville) | [City of Lewisville](https://www.cityoflewisville.com/city-hall/city-council-and-mayor) |  | 6 | 7 | 6 | 1 | 1 | 10 | 6 |  | 37 |
| [Legistar/City of Mansfield](Legistar/City%20of%20Mansfield) | [City of Mansfield](https://www.mansfieldtexas.gov/382/City-Council) |  | 4 | 8 | 8 | 3 | 6 | 2 |  |  | 31 |
| [Legistar/City of McKinney](Legistar/City%20of%20McKinney) | [City of McKinney](https://www.mckinneytexas.org/138/City-Council) |  | 3 | 7 | 7 | 3 | 3 | 6 | 8 |  | 37 |
| [Legistar/City of Mesquite](Legistar/City%20of%20Mesquite) | [City of Mesquite](https://cityofmesquite.com/131/City-Council) |  | 21 | 10 | 15 | 16 | 7 | 17 | 11 |  | 97 |
| [Legistar/City of North Richland Hills](Legistar/City%20of%20North%20Richland%20Hills) | [City of North Richland Hills](https://www.nrhtx.com/319/Purchasing) |  | 1 | 4 | 6 | 6 | 8 | 7 | 2 |  | 34 |
| [Legistar/City of Plano](Legistar/City%20of%20Plano) | [City of Plano](https://www.plano.gov/procurement-project-management) |  |  |  |  |  |  |  | 5 |  | 5 |
| [Other Texas References/City of San Antonio](Other%20Texas%20References/City%20of%20San%20Antonio) | [City of San Antonio](https://www.sa.gov/files/assets/main/v/1/pwd/documents/averagebidunitpricesjune2022.pdf) |  |  |  |  |  |  |  |  | 1 | 1 |
| [Other Texas References/Dallas Water Utilities Department](Other%20Texas%20References/Dallas%20Water%20Utilities%20Department) | [Dallas Water Utilities Department](https://dallascityhall.com/departments/budget/financialtransparency/AnnualBudget/13.%20Capital%20Improvement%20Program.pdf) |  |  |  |  |  |  |  |  | 1 | 1 |
| [Parker County](Parker%20County) | [Parker County](https://www.parkercountytx.gov/) |  |  |  |  |  | 1 | 2 |  |  | 3 |
| [Tarrant County](Tarrant%20County) | [Tarrant County](https://www.tarrantcountytx.gov/en/county/about-tarrant.html) |  |  | 1 | 2 | 2 | 2 | 2 | 4 | 1 | 14 |
| [Tarrant Regional Water District](Tarrant%20Regional%20Water%20District) | [Tarrant Regional Water District](https://www.trwd.com/wp-content/uploads/2026/02/2025-Board-Approved-General-Ordinance.pdf) |  |  | 1 |  |  |  |  |  |  | 1 |
| [Texas Department of Transportation/Monthly ZIP Archives](Texas%20Department%20of%20Transportation/Monthly%20ZIP%20Archives) | [Texas Department of Transportation](https://www.dot.state.tx.us/BUSINESS/prepostletting.htm) | 120 | 33 | 36 | 33 | 30 | 35 |  |  |  | 287 |
| [Town of Addison](Town%20of%20Addison) | [Town of Addison](https://www.addisontx.gov/Government/City-Council) |  | 2 | 2 | 6 |  |  |  |  |  | 10 |
| [Town of Flower Mound](Town%20of%20Flower%20Mound) | [Town of Flower Mound](https://www.flowermound.gov/35/Government) |  |  |  |  | 1 |  |  |  |  | 1 |
| [Town of Hickory Creek](Town%20of%20Hickory%20Creek) | [Town of Hickory Creek](https://www.hickorycreek-tx.gov/voter-election-information) |  |  |  |  |  | 1 |  |  |  | 1 |
| [Town of Highland Park](Town%20of%20Highland%20Park) | [Town of Highland Park](https://hptx.org/27/Town-Government) |  |  |  |  |  |  | 4 | 5 |  | 9 |
| [Town of Little Elm](Town%20of%20Little%20Elm) | [Town of Little Elm](https://www.littleelm.gov/465/Type-of-Government) |  |  | 1 | 5 | 2 |  |  | 1 |  | 9 |
| [Town of Northlake](Town%20of%20Northlake) | [Town of Northlake](https://town.northlake.tx.us/196/About-Northlake) |  |  |  |  |  | 2 | 1 |  |  | 3 |
| [Town of Prosper](Town%20of%20Prosper) | [Town of Prosper](https://www.prospertx.gov/297/About-Prosper) |  |  |  |  |  | 1 | 4 |  | 1 | 6 |
| [Town of Shady Shores](Town%20of%20Shady%20Shores) | [Town of Shady Shores](https://www.shady-shores.com/1068/General-Information--Know-Your-Town) |  | 1 | 2 | 1 | 1 |  |  |  |  | 5 |
| [Town of Trophy Club](Town%20of%20Trophy%20Club) | [Town of Trophy Club](https://www.trophyclub.org/DocumentCenter/View/9347/Home-Rule-Charter) |  |  |  |  |  | 1 | 1 | 2 |  | 4 |
| **All** | | 173 | 288 | 288 | 327 | 263 | 306 | 290 | 177 | 38 | **2,150** |

## Rights and removal

These documents are public records of the agencies that issued them. We claim no ownership of them and add no license of our own. If you are an issuing agency or a bidder named in a document and want a correction or a file removed, please open a GitHub issue in this repository.

## What was left out

- 1 file over 95 MB, too large for GitHub
- 5 bid tabs for housing rehabilitation of named private homes
- 34 identical copies of files already here (each document appears once)
- No file had to be left out because its text could not be checked: every file was read in full, including OCR of every PDF page

