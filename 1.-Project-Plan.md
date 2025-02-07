<h1>Project Implementation Plan</h1>

<h2><b>Background: The area of work</b></h2>

<h3><i>Role of MYC in cancer</i></h3> 

MYC is a transcription factor believed to be present in all human proliferating cells. As it is involved in regulating many cell proliferation pathways, an overexpression of MYC has long been associated with a broad range of human cancers (Dhanasekaran R. et al., 2022). Within the cell, unregulated MYC production drives changes in cell metabolism, inactivation of DNA repair mechanisms, and an increase in DNA duplication events – all of which promote oncogenesis (Pelengaris, S. & Khan, M, 2003; Dominguez- Sola, D. et al., 2007; García- Gutiérrez, L., Delgado, M. D. & León, 2019). MYC also drives changes in the extracellular environment which enable such transformed cells to evade detection by the innate immune system (Rakhra, K. et al., 2010). Given the multifaceted role MYC plays in the development and maintenance of cancer cells, it is not surprising that research identifies MYC as the driving force in over 50% of cancers (Madden S.K. et al., 2021). This creates an urgency to identify drugs which inhibit the effects of MYC overexpression.  

<h3><i>MYC/MAX Interaction as Drug Target</i></h3>

Despite decades of research dedicated to developing pharmaceuticals to target MYC, its lack of enzymatic activity or receptors make it a notoriously difficult target to drug. Several non-conventional approaches to targeting MYC have been suggested, including disrupting MYC/DNA binding, disrupting translation of MYC mRNA using siRNA, and interrupting MYC’s binding with its essential binding partner MAX (Wolf E., Eilers M., 2020). For example, Omomyc—the first MYC-targeting drug to pass a Phase I clinical trial—works by binding the bHLH-Zip region on MYC (Masso-Vallez D., Soucek L., 2020). Other drugs in earlier trial phases (MYCMI6, 10058F4) have also been developed to bind this region, with promising results (Castell A., et al. 2018; Huang MJ., et al. 2006). In this project, we are also interested in identifying small molecules to interrupt MYC/MAX binding. 


<h3><i>Using Machine Learning to develop Target-Specific Scoring Functions for Structure-Based Virtual Screening</i></h3>

Together, the advent of rapid small molecule synthesis and high-throughput screening technologies have enabled researchers to simultaneously screen thousands of small molecules for activity on target proteins (source). This has been an important development in the early drug discovery process. However, the costs of these methods are high—they are resource intensive, time consuming, expensive, and often do not return a high number of promising hits (source). Therefore, the development of accurate virtual screening methods has become increasingly popular. Molecular docking is commonly used in structure-based virtual screens aimed at identifying small molecule ligands for protein targets. There are many available programs (Smina, CNN-Score) which offer physiochemically-based or ML-based estimations of potential binding affinities of ligands when docked to targets (source). Such programs conventionally include a ‘search’ step, which explores all possible configurations of a small molecule at the binding site, and a ‘scoring’ step, in which a scoring function is applied to assess the position of each docked solution from the search step (source). In recent years, machine learning has been applied to structure-based virtual screening in an attempt to improve the performance of scoring functions when applied to specific targets, such as MYC in this study (source).  

Following steps of the protocol outlined in (XYZ ET AL), the aim of this project will be to utilize machine learning algorithms to develop a MYC/MAX binding site-specific scoring function for structure-based virtual screening of potential MYC inhibitors.  

<h2><b>Implementation: How will you do it?</b></h2>

In order to develop a machine learning-derived scoring function for MYC/MAX binding site-specific virtual screening, several steps must be considered (protocol source!!). A table is included at the end outlining the four major project parts, along with brief information about their associated data, general steps, tools, and expected evaluation metrics/methods.  

<h3><i>Data collection, preprocessing, and preparation </i></h3> 

Protein (MYC, MYC/MAX complex) and identified ‘active’ or ‘inactive’ small molecule data will be derived from public sources (PDB, PubChem, ChEMBL). Property-matched ‘decoy’ small molecules will be generated using the ‘active’ small molecule structures and one of two online generators—DUDE-Z or DeepCoy. Preprocessing steps for the experimentally-derived (non-generated) small molecules will include filtering steps to ensure only unique molecules with relevant, assay-supported activity will be kept for training. Format changes for both small molecule datasets will need to be made throughout analyses (SMILES to 3D sdf files). Open Babel will be used for this. To prepare data for use in the training and test datasets, all small molecules will first be docked (likely using Smina) into the defined bHLH-Zip binding region on MYC. 

<h3><i>Benchmarking </i></h3>

At least two generic scoring functions will be used as benchmarks to evaluate the ML target-specific scoring function(s) developed in this project. A program using one classical scoring function (either Smina or DOCK) will be used, and one program using a generalized machine learning scoring function will be used (for example, either CNN-Score or RF-Score-VS v2). The 3D structures of the true actives and property-matched decoys will be docked into MYC’s 3D structure and scored using these programs. The scores for each docked pose will then be used to generate a list of ‘hits,’ or program-predicted actives that are true actives. Evaluation metrics for each benchmarking tool used in this step will include a PR (precision recall) curve, EF1% (enrichment factor), and NEF1% (a metric derived from enrichment factor). More evaluation metrics may be considered after further literature review. These analyses will be used later when evaluating the developed models’ performance. 

<h3><i>Preparation of Training/Test sets for model </i></h3>

Since there is not a publicly available benchmarking dataset for MYC (on DUD-E/DUDE-Z, DEKOIS 2.0, or LIT-PBCA), the experimentally collected data of determined ‘true actives’ and ‘true inactives’ will be used with DeepCoy generated, property-matched ‘decoy’ molecules. After the amount of available data is clearer, I can make a decision on whether or not to use an unbiasing method when splitting the data into training and test sets. An unbiasing approach would involve treating the ‘true inactives’ and ‘decoys’ interchangeably in the test and train sets and using a method like asymmetric validation embedding (AVE) to split the data in a way that reduces hidden biases. For large amounts of data, a faster approach would involve carefully separating the ‘true active’ molecules into the training and test sets based on clustering, and keeping ‘decoys’ and ‘true inactives’ isolated to the train set or test set, respectively. In either case, the ratio of active to inactive/decoy molecules in the test and training sets should be considered. More review of the literature also needs to be done to determine what factors to consider when making these decisions.  

<h3><i>Model Development </i></h3>

In order to train machine learning models, a featurization step is necessary to convert the physicochemical properties of the molecules into computer-readable formats. PLEC (protein-ligand extended connectivity) fingerprints are one such featurization tool—the Open Drug Discovery Toolkit will be used to extract PLEC features from the docked structures in this study. The exact supervised machine learning algorithm(s) used in this study will be determined after considering time/computing constraints and other factors unique to this project and aim. A more thorough review of the literature is needed. However, several ML algorithms have been used previously for this purpose, including: RF, extreme gradient boosting (XGB), support vector machine (SVM), and neural networks (ANN & DNN). 

After the models are built, trained, and tested, their performance will be evaluated alongside the previously described benchmarks. Again, evaluation metrics will include the PR curve, EF1%, and NEF1%. The aim is to gain insight on whether and how the performance of a target-specific machine learning scoring function compares to more conventional/generic scoring functions when predicting ‘active’ small molecules that bind to MYC.

<h2><b>References</b></h2>

1. Dhanasekaran R, Deutzmann A, Mahauad-Fernandez WD, Hansen AS, Gouw AM, Felsher DW. The MYC oncogene - the grand orchestrator of cancer growth and immune evasion. Nat Rev Clin Oncol. 2022 Jan;19(1):23-36. doi: 10.1038/s41571-021-00549-2.  

2. Pelengaris, S. & Khan, M. The many faces of c- MYC. Arch. Biochem. Biophys. 416, 129–136 (2003). 

3. Dominguez- Sola, D. et al. Non- transcriptional control of DNA replication by c- Myc. Nature 448, 445–451 (2007). 

4. García- Gutiérrez, L., Delgado, M. D. & León, J. MYC oncogene contributions to release of cell cycle brakes. Genes 10, 244 (2019). 

5. Rakhra K, et al. CD4+ T cells contribute to the remodeling of the microenvironment required for sustained tumor regression upon oncogene inactivation. Cancer Cell 18, 485–498 (2010). 

6. Madden, S.K., de Araujo, A.D., Gerhardt, M. et al. Taking the Myc out of cancer: toward therapeutic strategies to directly inhibit c-Myc. Mol Cancer 20, 3 (2021). 

7. Wolf, Elmar, and Martin Eilers. “Targeting MYC Proteins for Tumor Therapy.” Annual Review of Cancer Biology, vol. 4, no. 1, Mar. 2020, pp. 61–75. 

8. Massó-Vallés, Daniel, and Laura Soucek. “Blocking Myc to Treat Cancer: Reflecting on Two Decades of Omomyc.” Cells, vol. 9, no. 4, Apr. 2020, p. 883. PubMed, https://doi.org/10.3390/cells9040883. 

9. Castell A, Yan Q, Fawkner K, Hydbring P, Zhang F, Verschut V, Franco M, Zakaria SM, Bazzar W, Goodwin J, Zinzalla G, Larsson LG. A selective high affinity MYC-binding compound inhibits MYC:MAX interaction and MYC-dependent tumor cell proliferation. Sci Rep. 2018 Jul 3;8(1):10064. 

10. Huang MJ, Cheng YC, Liu CR, Lin S, Liu HE. A small-molecule c-Myc inhibitor, 10058-F4, induces cell-cycle arrest, apoptosis, and myeloid differentiation of human acute myeloid leukemia. Exp Hematol. 2006 Nov;34(11):1480-9. 