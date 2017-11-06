# Plan for adoption

## Table of Contents
+ [[Introduction|AdoptionPlan#introduction]]
+ [[Phase 1 (2017)|AdoptionPlan#phase-1-2017]]
+ [[Phase 2 (2018)|AdoptionPlan#phase-2-2018]]

## Introduction

36.926 datasets were scanned on 6 Nov 2017. Excluding false positives resulting from the [phantom crawl bug](https://github.com/gbif/crawler/issues/3), a total of 1.004 candidate orphans were found:

* [259 datasets](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/toRescueIn2017.tsv) (254 occurrence datasets with 32.195.679 records and 5 checklists with 588.929 name usages) from 25 Nodes that never responded during the campaign and will be adopted in 2017 in [Phase 1](AdoptionPlan#phase-1-2017). Each Node's datasets will be hosted in a separate IPT. Checklists will be adopted only if the downloaded archive can be scraped from GBIF's file system.
* [579 datasets](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/toRescueIn2018.tsv) (513 occurrence datasets with 35.192.332 records and 66 checklists with 110.317 name usages) from 20 Nodes that did respond during the campaign but are being given additional time to rescue their datasets. These datasets will be adopted in 2018 in [Phase 2](AdoptionPlan#phase-2-2018). Similar to Phase 1, and each Node's datasets will be hosted in a separate IPT. Checklists will be adopted only if the downloaded archive can be scraped from GBIF's file system.
* [122 datasets](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/offlineZeroRecords.txt) with 0 records are excluded as there is no data to rescue
* [44 datasets](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/onlineButInvalid.tsv) that are online but likely just invalid won't be rescued. Rather, Jan will contact their publishers with instructions how to fix their datasets so that it can be indexed by GBIF.

## Phase 1 (2017)

[259 datasets](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/toRescueIn2017.tsv) (254 occurrence datasets with 32.195.679 records and 5 checklists with 588.929 name usages) from 25 Nodes that never responded during the campaign and will be adopted in this phase. Each Node's datasets will be hosted in a separate IPT. Checklists will be adopted only if the downloaded archive can be scraped from GBIF's file system.

| Node | #Orphans | #Inst. | #Occ. |  #Occ. Country | %Occ. Orph. | | 
| :---         |     ---:      |          ---: |          ---: |          ---: |          ---: |          :--- |
| ASEAN Centre for Biodiversity  | 8 | 1 | 722 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/ASEANCentreforBiodiversity.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/ASEANCentreforBiodiversity.tsv) |
| Australia | 36 | 3 | 236429 | 60896329 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Australia.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Australia.tsv) |
| Austria*** | 7 | 6 | 2790232 | 3427385 | 81 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Austria.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Austria.tsv) |
| BioNet-EASIANET*** | 1 | 1 | 1901 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/BioNet-EASIANET.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/BioNet-EASIANET.tsv) |
| Bioversity International*** | 4 | 2 | 1980963 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/BioversityInternational.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/BioversityInternational.tsv) |
| CABI Bioscience*** | 3 | 1 | 231376 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/CABIBioscience.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/CABIBioscience.tsv) |
| Canada | 58 | 5 | 851573 | 5339399 | 15 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Canada.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Canada.tsv) |
| Costa Rica*** | 12 | 4 | 4003054 | 4016779 | 99 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/CostaRica.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/CostaRica.tsv) |
| Estonia | 1 | 1 | 179624 | 2686195 | 6 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Estonia.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Estonia.tsv) |
| Iceland | 3 | 1 | 458705 | 458705 | 100 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Iceland.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Iceland.tsv) |
| Inter-American Biodiversity Information Network*** | 1 | 1 | 70087 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Inter-AmericanBiodiversityInformationNetwork.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Inter-AmericanBiodiversityInformationNetwork.tsv) |
| International Centre for Insect Physiology and Ecology*** | 3 | 1 | 3939 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/InternationalCentreforInsectPhysiologyandEcology.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/InternationalCentreforInsectPhysiologyandEcology.tsv) |
| Korea, Republic of*** | 4 | 3 | 2268 | 1639076 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Korea,Republicof.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Korea,Republicof.tsv) |
| Madagascar | 3 | 2 | 18754 | 43830 | 42 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Madagascar.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Madagascar.tsv) |
| Nordic Genetic Resource Center | 4 | 2 | 43720 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/NordicGeneticResourceCenter.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/NordicGeneticResourceCenter.tsv) |
| Pacific Biodiversity Information Forum*** | 2 | 2 | 2487 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/PacificBiodiversityInformationForum.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/PacificBiodiversityInformationForum.tsv) |
| Pakistan*** | 2 | 1 | 853 | 853 | 100 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Pakistan.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Pakistan.tsv) |
| Peru | 6 | 4 | 77131 | 82749 | 93 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Peru.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Peru.tsv) |
| Scientific Committee on Antarctic Research | 21 | 1 | 171663 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/ScientificCommitteeonAntarcticResearch.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/ScientificCommitteeonAntarcticResearch.tsv) |
| Slovenia | 2 | 1 | 95701 | 266295 | 35 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Slovenia.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Slovenia.tsv) |
| South Africa | 5 | 2 | 6736314 | 21740391 | 30 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/SouthAfrica.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/SouthAfrica.tsv) |
| Tanzania, United Republic of | 5 | 3 | 6013 | 6013 | 100 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Tanzania,UnitedRepublicof.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Tanzania,UnitedRepublicof.tsv) |
| Taxonomic Databases Working Group | 1 | 1 | 0 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/TaxonomicDatabasesWorkingGroup.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/TaxonomicDatabasesWorkingGroup.tsv) |
| United States | 50 | 31 | 14184731 | 351068579 | 4 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/UnitedStates.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/UnitedStates.tsv) |
| World Federation for Culture Collections | 17 | 2 | 47439 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/WorldFederationforCultureCollections.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/WorldFederationforCultureCollections.tsv) |
| **TOTALS** | **259** |  | **32195679** | **588929** |  |  |

## Phase 2 (2018)

[579 datasets](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/toRescueIn2018.tsv) (513 occurrence datasets with 35.192.332 records and 66 checklists with 110.317 name usages) from 20 Nodes that did respond during the campaign but are being given additional time to rescue their datasets. These datasets will be adopted in 2018 in this phase. Similar to [Phase 1](AdoptionPlan#phase-1-2017), and each Node's datasets will be hosted in a separate IPT. Checklists will be adopted only if the downloaded archive can be scraped from GBIF's file system.

| Node | #Orphans | #Inst. | #Occ. |  #Occ. Country | %Occ. Orph. | | 
| :---         |     ---:      |          ---: |          ---: |          ---: |          ---: |          :--- |
| Andorra** | 7 | 1 | 110719 | 110719 | 100 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Andorra.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Andorra.tsv) |
| Argentina | 3 | 2 | 396658 | 1301326 | 30 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Argentina.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Argentina.tsv) |
| Belgium | 4 | 3 | 63818 | 20918059 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Belgium.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Belgium.tsv) |
| Brazil | 53 | 3 | 607443 | 6846493 | 8 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Brazil.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Brazil.tsv) |
| Chinese Taipei | 1 | 1 | 63719 | 1535182 | 4 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/ChineseTaipei.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/ChineseTaipei.tsv) |
| Denmark | 1 | 1 | 111529 | 27612211 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Denmark.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Denmark.tsv) |
| Finland | 6 | 3 | 34559 | 25286056 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Finland.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Finland.tsv) |
| France | 10 | 2 | 25754050 | 41989474 | 61 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/France.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/France.tsv) |
| Germany | 44 | 11 | 879424 | 32522362 | 2 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Germany.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Germany.tsv) |
| Israel | 20 | 1 | 404578 | 861115 | 46 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Israel.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Israel.tsv) |
| Japan | 132 | 1 | 2067869 | 4247455 | 48 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Japan.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Japan.tsv) |
| Mexico | 42 | 3 | 457164 | 6825299 | 6 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Mexico.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Mexico.tsv) |
| Netherlands | 4 | 1 | 59243 | 27852278 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Netherlands.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Netherlands.tsv) |
| New Zealand | 1 | 1 | 23593 | 3788610 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/NewZealand.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/NewZealand.tsv) |
| Participant Node Managers Committee** | 54 | 3 | 5833 | 0 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/ParticipantNodeManagersCommittee.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/ParticipantNodeManagersCommittee.tsv) |
| Poland | 95 | 30 | 1619224 | 1619782 | 99 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Poland.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Poland.tsv) |
| Portugal | 4 | 3 | 26990 | 465487 | 5 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Portugal.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Portugal.tsv) |
| Spain | 94 | 2 | 2277867 | 24400609 | 9 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Spain.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Spain.tsv) |
| Sweden | 1 | 1 | 0 | 70770153 | 0 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Sweden.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Sweden.tsv) |
| Switzerland | 3 | 2 | 228052 | 1803364 | 12 | [View](https://github.com/gbif/watchdog/blob/master/lists/orphansOct17/Switzerland.tsv) / [Download](https://raw.githubusercontent.com/gbif/watchdog/master/lists/orphansOct17/Switzerland.tsv) |
| **TOTALS** | **579** |  | **35192332** | **110317** |  |  |

** Requires additional communication because these Nodes or Publishers either a) didn't have any orphan datasets when campaign started or b) weren't contacted directly during campaign

*** Country Node or Other Associate Participant is no longer active
 