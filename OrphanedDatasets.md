# Orphaned Datasets

## Table of Contents
+ [[Introduction|OrphanedDatasets#introduction]]
+ [[Schedule and Instructions for Adoption|OrphanedDatasets#schedule-and-instructions-for-adoption]]
  + [[Phase 1: Identification [15/06 - 15/07]|OrphanedDatasets#phase-1-identification-1506---1507]]
  + [[Phase 2: Adoption [15/07 - 15/09]|OrphanedDatasets#phase-2-adoption-1507---1509]]
+ [[Nodes with Orphaned Datasets|OrphanedDatasets#nodes-with-orphaned-datasets]]
+ [[How to read the list of orphaned datasets?|OrphanedDatasets#how-to-read-the-list-of-orphaned-datasets]]
+ [[Ways to diagnose if a dataset has been orphaned or not?|OrphanedDatasets#ways-to-diagnose-if-a-dataset-has-been-orphaned-or-not]]
+ [[Policy for reclaiming an adopted dataset|OrphanedDatasets#policy-for-reclaiming-an-adopted-dataset]]
+ [[How to re-publish a rescued dataset using the IPT|OrphanedDatasets#how-to-re-publish-a-rescued-dataset-using-the-ipt]]

## Introduction
A dataset becomes orphaned, when its data host no longer has the resources or desire to host it online. In some cases the data host even loses the dataset (e.g. due to server failure), and no other backup exists

GBIFS has identified 1597 candidate orphaned datasets that couldn't be crawled within the last 6 months. These datasets come from 60 Nodes accounting for more than 100 million occurrence records or approximately 15% of all occurrence records in GBIF.org. In some cases, 100% of occurrence data published by a country is orphaned. 

In accordance with the GBIF implementation plan (activity 4a) for 2017, GBIFS is calling on all Nodes to take part in a campaign to help rescue all orphaned datasets and get them back online. Instructions how to start are below.

![How datasets become orphaned](https://github.com/kbraak/watchdog/blob/master/OrphansFigurev2.jpg)

## Schedule and Instructions for Adoption

Please start by following the instructions under [Phase 1](OrphanedDatasets#phase-1-identification-1506---1507) that aims to identify true orphan datasets from those that were temporarily offline. Then proceed to [Phase 2](OrphanedDatasets#phase-2-adoption-1507---1509) that aims to adopt all orphan datasets to get them hosted back online. 

#### Phase 1: Identification [15/06 - 15/07]
1. Check if your Node is on [list of Nodes with Orphaned Datasets](OrphanedDatasets#nodes-with-orphaned-datasets). Nodes are best placed to identify orphans.
2. Download and review the Node's list of orphaned datasets. 
    1. Start by understanding the table - a description of each column is provided [here](OrphanedDatasets#how-to-read-the-list-of-datasets). 
    2. Then try diagnosing whether each dataset is a true orphan or not using the ways suggested [here](https://github.com/kbraak/watchdog/wiki/OrphanedDatasets#ways-to-diagnose-if-a-dataset-has-been-orphaned-or-not).  
3. Update the list: update column `Orphaned?(YES/NO)` for each dataset, indicating which are orphaned datasets and which are temporarily offline.
4. Send the updated list back to GBIFS (helpdesk@gbif.org) and indicating if your Node is capable of adopting these datasets or requires help from GBIFS. **Note: unless GBIFS hears from the Node by 15/07, it will begin adopting all datasets in the list.**
#### Phase 2: Adoption [15/07 - 15/09]
1. GBIFS/Node recovers the latest version of the dataset. Note: when the dataset has disappeared, this will require scraping the data from the GBIF index.
2. GBIFS/Node publishes and hosts the dataset on a cloud IPT indefinitely, or until its parental ownership rights are reclaimed. Instructions how to re-publish a rescued dataset using the IPT can be found [here](https://github.com/kbraak/watchdog/wiki/OrphanedDatasets#how-to-re-publish-a-rescued-dataset-using-the-ipt). A policy for reclaiming an orphaned dataset can be found [here](https://github.com/kbraak/watchdog/wiki/OrphanedDatasets#policy-for-reclaiming-an-adopted-dataset). Note: GBIFS will open up a cloud IPT to publishers, granting them an account thereby allowing them to curate it themselves.

### Nodes with Orphaned Datasets
The table below lists all Nodes with potential orphaned datasets. For each Node, the number of orphan datasets (**#Orphans**) and the number of problem hosting installations (**#Inst.**) is shown. The table also shown number of occurrence records (**#Occ.**) these datasets account for, relative to the total number of occurrence records in their country (**#Occ. Country**) as a percentage of orphaned occurrence records (**%Occ. Orph.**). It is possible to **View** or **Download** the list of orphaned datasets for that Node. To download, right click the Download link, select "save as.." and save a copy locally. 

| Node | #Orphans | #Inst. | #Occ. |  #Occ. Country | %Occ. Orph. | | 
| :---         |     ---:      |          ---: |          ---: |          ---: |          ---: |          :--- |
| ASEAN Centre for Biodiversity  | 13 | 2 | 454 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/ASEANCentreforBiodiversity.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/ASEANCentreforBiodiversity.tsv) |
| Argentina | 41 | 7 | 509065 | 1351872 | 37 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Argentina.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Argentina.tsv) |
| Australia | 44 | 4 | 1571897 | 30392352 | 5 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Australia.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Australia.tsv) |
| Austria | 13 | 12 | 3453988 | 3453988 | 100 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Austria.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Austria.tsv) |
| Belgium | 10 | 5 | 135420 | 19948541 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Belgium.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Belgium.tsv) |
| Benin | 3 | 1 | 2822 | 307592 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Benin.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Benin.tsv) |
| BioNet-EASIANET | 1 | 1 | 1901 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/BioNet-EASIANET.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/BioNet-EASIANET.tsv) |
| Bioversity International | 4 | 2 | 1980963 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/BioversityInternational.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/BioversityInternational.tsv) |
| Brazil | 9 | 5 | 135734 | 6664481 | 2 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Brazil.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Brazil.tsv) |
| CABI Bioscience | 3 | 1 | 231376 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/CABIBioscience.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/CABIBioscience.tsv) |
| Cameroon | 2 | 1 | 4509 | 10523 | 42 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Cameroon.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Cameroon.tsv) |
| Canada | 61 | 6 | 970976 | 5030107 | 19 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Canada.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Canada.tsv) |
| Chile | 6 | 1 | 15541 | 29475 | 52 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Chile.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Chile.tsv) |
| Chinese Academy of Sciences | 11 | 1 | 1101617 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/ChineseAcademyofSciences.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/ChineseAcademyofSciences.tsv) |
| Chinese Taipei | 13 | 5 | 766165 | 1397007 | 54 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/ChineseTaipei.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/ChineseTaipei.tsv) |
| Ciencia y Tecnología para el Desarrollo | 1 | 1 | 131642 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/CienciayTecnologíaparaelDesarrollo.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/CienciayTecnologíaparaelDesarrollo.tsv) |
| Colombia | 20 | 3 | 73717 | 5871682 | 1 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Colombia.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Colombia.tsv) |
| Consortium of European Taxonomic Facilities | 7 | 3 | 120126 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/ConsortiumofEuropeanTaxonomicFacilities.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/ConsortiumofEuropeanTaxonomicFacilities.tsv) |
| Costa Rica | 13 | 4 | 4003054 | 4016779 | 99 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/CostaRica.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/CostaRica.tsv) |
| Denmark | 1 | 1 | 111529 | 11928343 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Denmark.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Denmark.tsv) |
| Encyclopedia of Life | 5 | 2 | 0 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/EncyclopediaofLife.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/EncyclopediaofLife.tsv) |
| Estonia | 3 | 2 | 232529 | 2330621 | 9 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Estonia.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Estonia.tsv) |
| Finland | 19 | 5 | 2726479 | 3164965 | 86 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Finland.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Finland.tsv) |
| France | 34 | 5 | 26752664 | 40538675 | 65 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/France.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/France.tsv) |
| Germany | 236 | 26 | 4516204 | 30284719 | 14 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Germany.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Germany.tsv) |
| Iceland | 4 | 1 | 458705 | 458705 | 100 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Iceland.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Iceland.tsv) |
| Inter-American Biodiversity Information Network | 1 | 1 | 70087 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Inter-AmericanBiodiversityInformationNetwork.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Inter-AmericanBiodiversityInformationNetwork.tsv) |
| International Centre for Insect Physiology and Ecology | 3 | 1 | 3939 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/InternationalCentreforInsectPhysiologyandEcology.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/InternationalCentreforInsectPhysiologyandEcology.tsv) |
| International Centre for Integrated Mountain Development | 14 | 1 | 0 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/InternationalCentreforIntegratedMountainDevelopment.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/InternationalCentreforIntegratedMountainDevelopment.tsv) |
| Israel | 22 | 2 | 839998 | 861115 | 97 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Israel.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Israel.tsv) |
| Japan | 177 | 1 | 2590715 | 3794767 | 68 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Japan.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Japan.tsv) |
| Korea, Republic of | 10 | 7 | 614069 | 1641856 | 37 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Korea,Republicof.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Korea,Republicof.tsv) |
| Luxembourg | 1 | 1 | 1275999 | 1275999 | 100 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Luxembourg.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Luxembourg.tsv) |
| Madagascar | 4 | 3 | 19600 | 39747 | 49 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Madagascar.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Madagascar.tsv) |
| Mexico | 46 | 3 | 457164 | 8097375 | 5 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Mexico.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Mexico.tsv) |
| Netherlands | 45 | 7 | 1143265 | 26832068 | 4 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Netherlands.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Netherlands.tsv) |
| New Zealand | 8 | 3 | 23593 | 3773486 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/NewZealand.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/NewZealand.tsv) |
| Nordic Genetic Resource Center | 4 | 2 | 43720 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/NordicGeneticResourceCenter.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/NordicGeneticResourceCenter.tsv) |
| Norway | 19 | 4 | 162929 | 24059601 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Norway.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Norway.tsv) |
| Ocean Biogeographic Information System | 175 | 7 | 9521191 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/OceanBiogeographicInformationSystem.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/OceanBiogeographicInformationSystem.tsv) |
| Pacific Biodiversity Information Forum | 2 | 2 | 2487 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/PacificBiodiversityInformationForum.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/PacificBiodiversityInformationForum.tsv) |
| Pakistan | 2 | 1 | 853 | 853 | 100 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Pakistan.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Pakistan.tsv) |
| Participant Node Managers Committee | 67 | 8 | 39058 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/ParticipantNodeManagersCommittee.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/ParticipantNodeManagersCommittee.tsv) |
| Peru | 6 | 4 | 77131 | 77131 | 100 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Peru.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Peru.tsv) |
| Poland | 97 | 30 | 1619224 | 1619224 | 100 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Poland.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Poland.tsv) |
| Portugal | 4 | 3 | 26990 | 447939 | 6 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Portugal.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Portugal.tsv) |
| Scientific Committee on Antarctic Research | 31 | 2 | 275118 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/ScientificCommitteeonAntarcticResearch.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/ScientificCommitteeonAntarcticResearch.tsv) |
| Slovakia | 1 | 1 | 115284 | 115284 | 100 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Slovakia.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Slovakia.tsv) |
| Slovenia | 3 | 2 | 256458 | 266295 | 96 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Slovenia.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Slovenia.tsv) |
| Society for the Management of Electronic Biodiversity Data | 1 | 1 | 0 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/SocietyfortheManagementofElectronicBiodiversityData.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/SocietyfortheManagementofElectronicBiodiversityData.tsv) |
| South Africa | 8 | 2 | 6736314 | 21156433 | 31 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/SouthAfrica.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/SouthAfrica.tsv) |
| Spain | 110 | 5 | 3087758 | 23899312 | 12 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Spain.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Spain.tsv) |
| Sweden | 8 | 1 | 2824643 | 66098854 | 4 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Sweden.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Sweden.tsv) |
| Switzerland | 19 | 12 | 1758475 | 1803364 | 97 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Switzerland.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Switzerland.tsv) |
| Tanzania, United Republic of | 10 | 3 | 6013 | 6013 | 100 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Tanzania,UnitedRepublicof.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Tanzania,UnitedRepublicof.tsv) |
| Taxonomic Databases Working Group | 1 | 1 | 0 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/TaxonomicDatabasesWorkingGroup.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/TaxonomicDatabasesWorkingGroup.tsv) |
| Togo | 6 | 1 | 7983 | 8704 | 91 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Togo.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Togo.tsv) |
| United States | 95 | 45 | 21511255 | 340111629 | 6 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/UnitedStates.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/UnitedStates.tsv) |
| Wildscreen | 1 | 1 | 0 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/Wildscreen.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/Wildscreen.tsv) |
| World Federation for Culture Collections | 19 | 2 | 48913 | 0 | 0 | [View](https://github.com/kbraak/watchdog/blob/master/lists/orphans/WorldFederationforCultureCollections.tsv) / [Download](https://raw.githubusercontent.com/kbraak/watchdog/master/lists/orphans/WorldFederationforCultureCollections.tsv) |

### How to read the list of orphaned datasets?
| Column | Description |
| :--- | :--- |
| datasetTitle | The title of the dataset|  
| datasetKey | The GBIF key (UUID) assigned to the dataset | 
| [datasetType](https://github.com/gbif/gbif-api/blob/master/src/main/java/org/gbif/api/vocabulary/DatasetType.java) | The dataset type: OCCURRENCE, CHECKLIST, SAMPLING_EVENT, METADATA | 
| hasEndpoints | True if the dataset has an endpoint (access URL), false otherwise. | 
| numOccurrences | The number of occurrence records the dataset has | 
| numNameUsages | The number of name usages (taxa) the dataset has - only applies to datasets of type CHECKLIST |
| installationKey | The GBIF key (UUID) assigned to the installation hosting the dataset | 
| [installationType](https://github.com/gbif/gbif-api/blob/master/src/main/java/org/gbif/api/vocabulary/InstallationType.java) | The installation type: IPT_INSTALLATION, DIGIR, BIOCASE, TAPIR, HTTP_INSTALLATION | 
| organisationKey | The GBIF key (UUID) assigned to the organisation publishing/owning the dataset | 
| organisationTitle | The title of the organisation publishing/owning the dataset | 
| [participantTitle](http://www.gbif.org/participation/participant-list) | The title of the participant endorsing the dataset |
| countryOfParticipant | The country where the participant is based | 
| gbifRegistrationDate | The date the dataset was registered with GBIF | 
| [mostRecentCrawlEndpointType](https://github.com/gbif/gbif-api/blob/master/src/main/java/org/gbif/api/vocabulary/EndpointType.java) | The type of endpoint last used by GBIF to crawl the dataset | 
| mostRecentCrawlEndpointUri | The endpoint (access URL) last used by GBIF to crawl the dataset |
| mostRecentCrawlDate | The date GBIF last crawled the dataset | 
| [mostRecentCrawlStatus](https://github.com/gbif/gbif-api/blob/899b9827329577c33afdfff24bf223d8c59dc564/src/main/java/org/gbif/api/model/crawler/FinishReason.java) | The result (status), the last time GBIF crawled the dataset: NORMAL, USER_ABORT, ABORT, NOT_MODIFIED or UNKNOWN |
| potentialFalsePositive?(YES/NO) | True if this orphaned dataset is potentially a false positive, false otherwise. A list of causes can be found in the section below explaining [ways to diagnose if a dataset has been orphaned or not](OrphanedDatasets#ways-to-diagnose-if-a-dataset-has-been-orphaned-or-not). |
| orphaned?(YES/NO) | True if this dataset is orphaned, false otherwise |

### Ways to diagnose if a dataset has been orphaned or not?
1. **If the hosting installation (e.g. IPT) is offline, all the datasets it hosts are inherently offline also.** Try sorting the list by `installationKey`, and try to determine it each installation is online or not. The installation's URI may be found in the column`mostRecentCrawlEndpointUri`. If the columns `mostRecentCrawlEndpointUri`, `mostRecentCrawlDate` and `mostRecentCrawlStatus` are empty, this means GBIF hasn't been able to crawl this dataset for a very long time. Lookup the installation's homepage URI on GBIF.org, for example using the following request in your browser: http://www.gbif.org/installation/`installationKey`.
**In the best case scenario, the installation is just temporarily offline** and getting the installation back online will inherently rescue all the datasets it hosts also.
**In the worst case scenario, the installation is permanently offline** and all the datasets it hosts are orphaned. In this case, it's a matter of determining if the data has been backed up or not. If it has been backed up, the data can be republished and hosted anew for example on a cloud IPT. If it has not been backed up, the data must be scraped from GBIF.org - the last possible version of the dataset in existence. 
 
2. **If a dataset hasn't been crawled successfully by GBIF within the last 6 months, it is considered a candidate orphan dataset.** Imagine that GBIF tries to recrawl and reindex each dataset every week. The two columns `mostRecentCrawlDate` and `mostRecentCrawlStatus` explain the last time GBIF tried to crawl this dataset and the result. 
**If GBIF tried to crawl the dataset recently and it failed (`mostRecentCrawlStatus=ABORT/UNKNOWN`), then all crawl attempts within the last 6 months will have failed also.** The most likely explanation is that the dataset is offline. To check this, find out if `mostRecentCrawlEndpointUri` resolves or not. Another explanation the crawl may have failed, is that it had data errors and failed validation. These cases require follow-up with the GBIF Helpdesk to investigate why. 

3. **Mind false positives:** datasets that were flagged as potential orphans but are actually online. False positives can happen for example if the installation hosting the dataset suddenly comes back online, or if GBIF's crawlers have [technical problems](https://github.com/gbif/crawler/issues/3) crawling the dataset. 

### Policy for reclaiming an adopted dataset

Post-adoption, the original owner/publisher of a dataset that has been adopted can always reclaim their right to a) curate it and optionally b) host it. 

The goal in reclaiming a dataset is to re-publish the most complete and up-to-date version of the dataset possible. 

Note data may have been lost during adoption, for example in cases when the data was rescued by scraping it from the GBIF.org index. Nevertheless, valuable improvements may still have been made to the dataset. Note the provenance of changes to a dataset is traceable through the repository's versioning system.

Therefore in cases when an orphaned dataset gets replaced with a more up-to-date version, the owner/publisher should seek to preserve all improvements that were applied to the orphaned dataset. Together, the contributors of these improvements should continue to be credited in the dataset metadata and possibly even credited in the dataset citation depending on the significance of their contributions. 

When taking over the responsibility of hosting the dataset, the owner/publisher should a) thank its former data hosting centre (adopter) for their assistance and b) request the old dataset version be taken offline. This will ensure that only the actively curated version of the dataset remains online and gets indexed by GBIF. Note the IPT's 'migration' feature can be used to migrate a dataset between two IPTs, otherwise the GBIF Helpdesk is required to update the GBIF Registry.

On the dataset page of the GBIF Portal, changing the host results in changes to the "Host", "Installation" and "Endpoints" as shown in the screenshot below: 

![](https://github.com/kbraak/watchdog/blob/master/PortalRegistrationSection.png)

### How to re-publish a rescued dataset using the IPT

0. Prerequisite done by GBIFS: Update the GBIF Registry with an internal-only comment added to the dataset that indicates it was identified as orphaned and has been/will be rescued.
1. Get the rescued dataset from GBIFS. Note:
    1. It is an unzipped 'IPT resource folder' containing both data and metadata, named after the GBIF dataset key, e.g. "635d1600-f762-11e1-a439-00145eb45e9a".
    2. Its data consists of all verbatim occurrence data scraped from GBIF.org for that dataset
    3. Its metadata consists of the metadata scraped from GBIF.org, with the following changes:
        1. Added point of contact: Kyle Braak (helpdesk@gbif.org)  
        2. Added creator: Kyle Braak (helpdesk@gbif.org) 
        3. Added metadata provider: Kyle Braak (helpdesk@gbif.org) 
        5. Added GBIF download as DwC-A (used to rescue dataset) as an alternate format of dataset
        6. Ensured GBIF-supported license assigned
        7. Replaced citation with citation auto-generated by IPT
        8. Removed broken Logo URL (if present)
        9. Its version has been reset to 1.0
        10. Added disclaimer to description, explaining the dataset was previously orphaned and how it was rescued.
2. Configure the IPT:
    1. Add the dataset's publishing organisation. Its IPT password can be retrieved from the GBIF Helpdesk.
    2. Add a user account for the creator of the resource: Kyle Braak (helpdesk@gbif.org) to the IPT.
3. Add the rescued dataset to the IPT's /resources folder 
4. Restart Tomcat
5. Login to the IPT as an administrator
6. Update GBIF Registration (Administration tab -> GBIF Registration options -> Update Registration buttton). This updates the endpoint(s) for this dataset in the GBIF Registry, so that GBIF can crawl it again.
7. Re-publish the resource. Warning: publication may fail if the dataset never contained unique occurrenceIDs or basisOfRecord values corresponding to the [Darwin Core Type vocabulary](http://rs.gbif.org/vocabulary/dwc/basis_of_record.xml). An easy fix for occurrenceID is to update the source file (occurrence.txt), populating an occurrenceID with a GUID. One option, is to generate a GUID by concatenating these three columns together: "institutionCode:collectionCode:catalogNumber". Another alternative, is just to map occurrenceID to the gbifID source column, however, this isn't a GUID. An easy fix for basisOfRecord is to use the IPT's translation feature or assign it static value 'Unknown'. 