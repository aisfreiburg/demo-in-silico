# Network Pharmacology Demo
Chaga Mushroom (Inonotus obliquus) against Colorectal Cancer

Colorectal cancer (CRC) is one of the most prevalent cancers in the world with a high mortality rate. The current existing treatments as surgery, chemotherapy, and targeted therapies are still unable to suppress the CRC recurrence rate, leading to poor prognosis. Asia has a long, well-established history of using natural resources in medicine, such as mushrooms. Literature has mentioned the promising benefits of Chaga mushrooms (Inonotus obliquus) as antioxidant and anti-inflammatory agents, as well as the distinctive immune-regulating properties. Due to their excellent properties, they have been extensively used in traditional treatments in Eastern Europe and Asia. On the other hand, Chaga mushrooms have been used by many cancer patients as a supplementary medication during chemotherapy or radiotherapy, even though the phytochemicals and anticancer mechanisms of Chaga mushrooms are not well understood. This report aimed to identify molecular possible mechanisms of Chaga mushrooms against CRC using network pharmacology.

About 25 active compounds of Chaga mushrooms were obtained through the literature including quercetin, epigallocatechin-3-gallate, kaempferol, myricetin, isorhamnetin, salicylic acid, tangeretin, betulinic acid, oleanolic acid, ellagic acid, 3,4,5-trihydroxybenzoic acid, protocatechuic aldehyde, ferulic acid, catechin, protocatechuicacid, p-coumaric acid, ergosterol, vanillic acid, caffeate, p-MCA, lanosterol, ergosterol peroxide, trametenolic acid, epicatechin gallate, and cedar acid. Identification using PubChem was performed to obtain the SMILES codes and underwent further analysis using SwissTargetPrediction, resulting in 466 targets of Chaga mushrooms. On the other hand, about 196 CRC-associated genes were obtained through OMIM database. In this step, there were 20 overlapping genes identified through Venny. 
<img width="1280" height="1280" alt="download (3)" src="https://github.com/user-attachments/assets/ff3c91c0-1bf5-4492-943e-ab4ffa32d605" />
Figure 1. Overlapping genes analysis using Venny.
<img width="2704" height="2264" alt="20 prot" src="https://github.com/user-attachments/assets/084e8c1c-c3c8-4865-8f6e-3408c679e05e" />
Table 1. List of overlapping genes based on Venny.

Protein-protein interaction (PPI) network was performed by inserting combination of both CRC and compound targets in STRING database (high confidence (0.700)), resulting in a TSV file to run in Cytoscape. In this platform, analysis using Cytocluster and Cytohubba features was undergone to identify the top 20 proteins that obtained in both combined and overlapping target proteins. In this report, the top 20 overlapping proteins were represented based on degree to show the correlations of each gene (Table 2). In this section, CTNNB1, STAT3, and SRC were considered as the most dominant genes with many communications as reflected by the high degree scores.
<img width="2704" height="2264" alt="cyto 20 deeeeeeegr" src="https://github.com/user-attachments/assets/2aee6b3d-cc2c-45ad-8283-9341b53e6b9c" />
Table 2. List of overlapping proteins based on degree.

As the analysis was heading back to STRING, the top 20 overlapping genes performed network construction (Figure 2). This plot showed the correlation of each protein and which proteins had multiple interactions. According to this analysis, CTNNB1 held many molecular interactions and this result was consistent to Table 1. In this platform, enrichment analysis including KEGG pathway and gene ontology (cellular process, biological process, and molecular function) performed to reveal further functions of the proteins in different conditions. This process was also running simultaneously in ShinyGO platform. 
<img width="975" height="640" alt="string_normal_image (1)" src="https://github.com/user-attachments/assets/58e3e188-a00a-49b1-91fe-2379295636b4" />
Figure 2. Network constructed from the overlapping genes.
<img width="5274" height="2946" alt="enrichment_KEGG_sim0 8_graph" src="https://github.com/user-attachments/assets/aa982fdc-7eae-4d06-8896-8d38d59bca3d" />
Figure 3. KEGG pathways enrichment indicated the correlation of overlapping genes in different diseases. Most of the genes were indicated to play pivotal roles in breast cancer, predominantly. On the other hand, very small correlations were observed in the proteoglycans in cancer. 
<img width="5274" height="2418" alt="enrichment_Component_sim0 8_graph" src="https://github.com/user-attachments/assets/13274436-b652-4b9b-bef5-42ce460bc628" />
Figure 4. Cellular component enrichment of overlapping genes showed the majority of genes functioned in the PI3K complexes, predominantly in class IB and IA. Only small fractions operated in cell-cell junctions.
<img width="5274" height="2946" alt="enrichment_Function_sim0 8_graph" src="https://github.com/user-attachments/assets/04a00b86-6db6-4165-888f-b409b76ae7d8" />
Figure 5. Molecular function enrichment indicated the location in which the overlapping genes altered their function. The vast majority of genes exerted their functions in nuclear estrogen receptor binding and relatively small functions were detected in altering 1-PI3K activity.
<img width="5274" height="2946" alt="enrichment_Process_sim0 8_graph" src="https://github.com/user-attachments/assets/f71378e2-a42a-4391-a5c4-3dbd20e69c5e" />
Figure 6. Biological process enrichment highlighted the mechanisms involving the overlapping genes that predominantly functioned in reproductive structure development. 

Furthermore, visualisation using Cytoscape was performed by combining 3 different files including Chaga mushrooms targets for all compounds, the top 20 overlapping genes based on degree, and the KEGG enrichment result, leading to the network of the complex mechanisms of Chaga mushrooms against CRC. 
<img width="820" height="404" alt="Merged Network(1)" src="https://github.com/user-attachments/assets/5dc2dedd-09c4-4469-b2bc-f1f3ce76a92d" />

Figure 7. Visualisation using Cytoscape.
