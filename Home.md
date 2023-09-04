<a name="top"></a> Welcome to the Connectional_Variability_Gradient wiki!

## Abstract
The human cerebral cortex exhibits intricate interareal wiring at the macroscale, with substantial individual variability in these connections. Functional connectivity (FC) variability exhibits a cortical gradient, increasing from the primary sensorimotor to higher-order association areas at the regional level. However, the organization of individual FC variability across the human connectome at the edge level remains unclear. Here, we identified a connectional gradient in the edge-level FC variability. This gradient declined continuously along an axis from the edges within and between association networks to those that connect the sensorimotor and association networks. This variability gradient aligns with edge-level structural connectivity variability and is related to interregional similarities in gene and neurotransmitter receptor expression. Furthermore, the connectional variability gradient matured into an adult-like pattern with a flatter gradient slope during youth. Finally, we observed a positive relationship between variability gradient slope and performance in the higher-order cognition. Together, our results reveal a gradient of functional variability at the connectional edge level that is associated with multimodal neurobiological connectomes, refined during development, and relevant to cognition.

## Run the codes in serieal
### step_01_individual_fc_variability
This folder contains codes to extract the parcel-level BOLD signal based on the `Schaefer-400` atlas, calculate the functional connectivity, and estimate the individual variability of functional connectivity. These codes are almost identical for HCP-D and HCP (or HCP-YA), except for differences in some parameters, such as the session list. We estimated the inter-individual variability and intra-individual variability based on a linear fixed-effects (LME) model, and more details are described in [FC variability](#fc-variability). 

(1) step_01_separate_dtseries_left_right.m
> This script is used to separate the `dtseries.nii` into `L.func.gii` and `R.func.gii`, and exclude the medial wall. The HCP minimal preprocessed fMRI data were post-processed using **xcp-d** (https://xcp-d.readthedocs.io/). Post-processed steps include nuisance regression, filtering and smooth. Post-processed data `*_space-fsLR_den-91k_desc-residual_smooth_bold.dtseries.nii` for each subject was used in the following analyses.

(2) step_02_extract_parcel_signals_schaefer400.m
> This script is used to extract the mean BOLD signal data using `Schaefer-400` atlas. The session list is different between HCP-D and HCP. For HCP-D, **Four rest runs** and **five task runs** were concatenated and separated into **eight runs** to estimate `inter-subject variability` and `intra-subject variability`, respectively. For HCP, four rest runs were concatenated and separated into **twelve runs** to estimate `inter-subject variability` and `intra-subject variability`, respectively.

(3) step_03_calculate_fc_schaefer400.m
> This script is used to calculate the functional connectivity. The functional connectivity was calculated as the Pearson correlation between timeseries from region pairs.  `Schaefer-400` atlas was used, generating a `400×400 FC matrix` for each subject, and there are **79,800** unique edges (399×400/2) in each matrix. Particularly, time points with **FD > 0.3** were excluded from the correlation analysis. Then, the group-level FC matrix was obtained by averaging the FC matrices across participants and runs in each dataset. 

(4) step_04_prepare_lme_data_schaefer400.m

> This script is used to prepare data for fc variability calculation based on the LME model in R. The data is saved as a 2D matrix, dim: (session × subject) × edge. Taking the HCP-D dataset as an example, there are 415 subjects, each subject has 8 runs (as described in step_03_calculate_fc_schaefer400.m), and each run generates a FC matrix with 79,800 unique edges. Therefore, the dimension of the data matrix is 3,320×79,800. This script also generates the `subID` and `seesion` used in the LME model.

(5) step_05_lme_schaefer400.R

> This script is used to estimate the inter-variability and intra-variability of functional connectivity using a linear mixed-effects (LME) model.

(6) step_06_get_inter_individual_fc_variability.m

> The script is used to get the inter-individual FC variability matrix based on the `Schaefer-400` atlas.

---
### step_02_connectional_gradient_of_fc_variability
This folder contains codes to generate figures and results of `Figure 1. Individual variability of edge-wise functional connectivity reveals connectional hierarchy in the human brain`.

(1) step_01_connectional_gradient_of_fc_variability.m
> We plotted the inter-individual FC variability matrix at the nodal-level and network-level for both the HCP-D and HCP datasets. The similarity between the two datasets was measured by Spearman rank correlation. We grouped all edges into three types, including within-sensorimotor (S-S), within-association (A-A), and between sensorimotor-association (S-A), and compared their mean differences in FC variability using a permutation test (10,000 iterations).

(2) step_02_density_plot_nodal_level.py
> Density plot for the similarity between FC variability of HCP-D and HCP at the nodal level. 

(3) step_03_scatterplot_network_level.R
> Scatter plot for the similarity between FC variability of HCP-D and HCP at the network level. 

(4) step_04_barplot_connectional_variability_gradient_single_net.R
> Bar plot for the connectional variability gradient represented by within-network to between-network FC variability for each functional network (e.g., DM-DM, DM-FP, DM-VA, DM-DA, DM-SM, and DM-VS).

(5) step_05_barplot_connectional_variability_gradient_all_net.R

> Bar plot for the FC variability values within-sensorimotor (S-S), within-association (A-A), and between sensorimotor-association (S-A).

(6) step_05_barplot_S_A_axis.R

> Bar plot for the FC variability values within-sensorimotor (S-S), within-association (A-A), and between sensorimotor-association (S-A).

---
### step_03_white_matter_structural_connectome
This folder contains codes to generate figures and results of `Figure 3. Structural connectome basis of connectional hierarchy in FC variability`.

(1) step_01_structural_connectivity.m
> We plotted the structural connectivity (SC) matrix for both the HCP-D and HCP datasets, and calculated their similarity with FC variability using Spearman rank correlation. The connection strength of each edge was log-transformed. Particularly, we defined a `sc_mask` in our study by setting the weight of the edge to be 0 for all participants if the connection strength of this edge was 0 in at least one participant. Then, we calculated the Spearman rank correlation of connection strength between SC network and individual variability network across all edges with non-zero streamline counts.

(2) step_02_density_plot.py
> Density plot for the similarity between `FC variability` and `Structural connectivity` for both HCP-D and HCP at the nodal level. 

---
### step_04_correlated_gene_expression
This folder contains codes to generate figures and results of `Figure 4. Transcriptional similarity of gene expression underlying connectional hierarchy`. The gene expression data were obtained from the Allen Human Brain Atlas (AHBA, https://human.brain-map.org), which is a public transcriptional atlas contributed by DNA microarrays sampled from six postmortem human brains (5 males, aged 24-57). The microarray data were available in the left hemisphere for four donors, and two donors containing tissue samples from both hemispheres.

(1) step_01_get_gene_expressions.py
> We used abagen toolbox (https://abagen.readthedocs.io/) to process the gene expression data, and got the regional gene expression data (400×15,633, 15,633 is the number of retained genes) based on `Schaefer-400` atlas. The main function is presented below, and there are several key parameters:
>
> ```python
> expression, report = abagen.get_expression_data(schaefer['maps'], lr_mirror="bidirectional", missing="interpolate",sample_norm='srs', gene_norm='srs',return_donors=False, return_report=True)
> ```
>
> - `lr_mirror="bidirectional"` , as only two donors containing tissue samples from both hemispheres, to increase spatial coverage, tissue samples were **mirrored bilaterally** across the left and right hemispheres.
> - `missing="interpolate"` , If a brain region was not assigned a tissue sample, every voxel in the region was mapped to the nearest tissue sample from the donor in order to generate a **dense, interpolated** expression map. The average of these expression values was taken across all voxels in the region, weighted by the distance between each voxel and the sample mapped to it, in order to obtain an estimate of the parcellated expression values for the missing region.
> - `sample_norm='srs'` , `gene_norm='srs'` , we used **scaled robust sigmoid** to normalize microarray expression data.

(2) step_02_transcriptional_similarity.m
> First, we constrained our analyses to **2,256** `brain-specific genes` (listed [here](https://github.com/CuiLabCIBR/Connectional_Hierarchy/tree/main/step_05_correlated_gene_expression_network/brain_gene_label.xlsx)) according to previous studies. Then, we constructed the correlated gene expression network (400×400) by computing the pairwise Pearson correlation between regional transcriptional profiles (1×2,256), and a higher inter-regional transcriptional similarity indicates that the two regions are modulated by similar genes. We plotted the correlated gene expression network at both nodal-level and network-level, and calculated their similarity with FC variability using Spearman rank correlation at the nodal level.

(3) step_03_density_plot.py
> Density plot for the similarity between `FC variability` and `Transcriptional similarity` for both HCP-D and HCP at the nodal level. 

---
### step_05_receptor_similarity
This folder contains codes to generate figures and results of `Figure 5. Network of neurotransmitter receptors and transporters expression shapes connectional hierarchy`. In brief, the the PET images for 19 different neurotransmitter receptors and transporters were acquired from 1,238 healthy participants (718 males) across multiple studies. These receptors and transporters belong to nine different neurotransmitter systems, including *dopamine*, *norepinephrine*, *serotonin*, *acetylcholine*, *glutamate*, *GABA*, *histamine*, *cannabinoid* and *opioid*. The [region×receptor matrix](https://github.com/CuiLabCIBR/Connectional_Hierarchy/tree/main/step_06_receptor_similarity_network/receptor_data_scale400.csv) has been extracted by ([Hansen et al., 2022](https://www.nature.com/articles/s41593-022-01186-3)) and is available at (https://github.com/netneurolab/hansen_receptors).

(1) step_01_receptor_similarity.m
> First, we normalized the regional receptor expression data (400×19) using z-score. Then, we obtained the receptor similarity network (400×400) by computing the pairwise correlation between receptor density profiles (1×19). We plotted the receptor similarity network at both nodal-level and network-level, and calculated their similarity with FC variability using Spearman rank correlation at the nodal level.

(2) step_02_density_plot.py
> Density plot for the similarity between `FC variability` and `Receptor similarity` for both HCP-D and HCP at the nodal level. 

---
### step_06_development_effects
This folder contains codes to generate figures and results of `Figure 8. Development of connectional hierarchy in youth`.

(1) step_01_get_fc_14_age_groups.m
> To explore the maturation of connectional hierarchy in youth, we re-grouped the HCP-D participants (8~21 years old) into 14 age groups with a one-year gap, and saved the individual FC matrix for all subjects in each age group, respectively. 

(2) step_02_lme_14_age_groups.R
> The LME model was used to estimate the FC variability for each age group. 

(3) step_03_estimate_inter_edge_heterogeneity.m
> We evaluated connectional hierarchy with the  `inter-edge heterogeneity` of individual variability of between-network edges, to summarize the degree of connectional hierarchy. Specifically, we extracted 6 within-network and 15 between-network variability values from the network-level inter-individual variability matrix (6×6). The degree of connection hierarchy was defined as the inter-edge heterogeneity of individual variability, which we quantified as the median absolute deviation across these 21 variability values. With this approach, we estimated inter-edge heterogeneity of individual variability for each of the 14 age groups and evaluated the developmental changes in connectional hierarchy from 8 to 21 years old.

(4) step_04_gam_inter_edge_heterogeneity_age.R
> To model both linear and nonlinear developmental effects, we used a generalized additive model (GAM) with penalized splines, which estimates nonlinearities using restricted maximum likelihood (REML) and penalizes nonlinearity in order to avoid over-fitting the data. The mean age across participants was calculated for each age group and used in the GAM. The mean age was modeled using a penalized spline, while including sex and in-scanner head motion as model covariates, as follows:
> $$\text {Inter-edge heterogeneity} \sim s(\text {Age, } k=4)+\text {Sex}+\text {Motion}$$
> where $s()$ is the spline basis function, and $k$ is the basis dimension for smooths. As the analyses were performed at the group level, the sex in the GAM is represented by the male ratio of participants for a particular age group, and the motion was calculated by averaging the mean FD across all individuals and all runs within each age group. 
>
> To demonstrate the association between inter-edge heterogeneity and age more intuitively, the p value of $s(\text {Age})$ was transformed to a Z value, and a partial correlation was also performed with sex and motion controlled.

---
### step_07_cognitive_effects

This folder contains codes to generate figures and results of `Figure 5. Network of neurotransmitter receptors and transporters expression shapes connectional hierarchy`.

(1) step_01_receptor_similarity.m

> First, we normalized the regional receptor expression data (400×19) using z-score. Then, we obtained the receptor similarity network (400×400) by computing the pairwise correlation between receptor density profiles (1×19). We plotted the receptor similarity network at both nodal-level and network-level, and calculated their similarity with FC variability using Spearman rank correlation at the nodal level.

(2) step_02_density_plot.py

> Density plot for the similarity between `FC variability` and `Receptor similarity` for both HCP-D and HCP at the nodal level. 

---

### 

## FC variability

In this study, we estimate the `inter-individual variability` and `intra-individual variability` of each FC edge (69,751 unique edges in total, limbic network excluded) using a **linear mixed-effects (LME) model** for both HCP-YA and HCP-D datasets. The LME model was implemented with a R package Rex (https://github.com/TingsterX/Reliability_Explorer). The LME model can capture both fixed and random effects, which assumes that both the observed response variable and the residual term follow a normal distribution with zero mean and specific variance. Specifically, for each FC edge, the LME model can be written as follows:
$$FC_{i t}=\mu_{0}+\lambda_{i}+\alpha_{t}+\epsilon_{i t}, \text { where } \lambda_{i} \sim N\left(0, \sigma_{\lambda}^{2}\right), \epsilon_{t} \sim N\left(0, \sigma_{\epsilon}^{2}\right) \text {.}$$
Here, $i$ identifies the subject, *t* indicates the session, $\lambda_{i}$ and $\alpha_{t}$ measures random effect and fixed effect, respectively, and $\epsilon_{i t}$ is the residual term. The observed individual variation $\sigma_{FC}^{2}$ between $FC_{i t}$ can be decomposed into real inter-individual variation $\sigma_{b}^{2}$ across participants and the intra-individual variations $\sigma_{w}^{2}$ across sessions (captured by the residual variation $\sigma_{\epsilon}^{2}$). In this work, we used $\sigma_{b}^{2}$ and $\sigma_{w}^{2}$ to represent inter- and intra-individual variabilities for one specific FC edge. We further normalized the inter-individual variability of each FC edge by dividing the intra-individual variability with equation of $\frac{\sigma_{b}^{2}}{\sigma_{w}^{2}+\sigma_{b}^{2}}$, which was defined as the FC variability and used in our following analyses.

## Null models

To evaluate the statistical significance of the correlation between to networks, we generated null models for networks similarly as did in spatial permutation testing for the comparison of cortical properties. Specifically, we generated the null networks by randomly rearranging the order of brain regions (nodes) in the matrix. Taking the matrix estimated by Schaefer-400 parcellation as an example, the original order of node IDs in both columns and rows of the matrix is from 1 to 400. We shuffled the order of node IDs of both the columns and rows, so that the same node ID could represent different brain regions across different randomized networks. This null network preserves the mean and variance of the matrix, it also ensures that the regional profile (the column of the matrix, 400×1) included all the 400 cortical regions.

With this approach, we constructed the null distribution by generating 10,000 randomized individual variability networks and calculated their Spearman rank correlation with other networks, including hemodynamic and electromagnetic functional connectivity, structural network, correlated gene expression network, correlated neurotransmitter receptor expression network, the network of cognitive relevance and the network of disorder vulnerability. We compared the correlation value obtained by the empirical individual variability network with the ones acquired with the null networks to determine the significance level. The *P* value of this permutation testing was determined as the proportion of permutations that showed a higher correlation than the actual correlation from the real data. As we did 12 analyses (i.e., 6 for MEG data and 6 for other modalities) for each dataset, we performed a Bonferroni correction to correct for multiple comparisons (i.e., 24 in total), and the Bonferroni corrected *P* values (*P<sub>Bonf</sub>*) were reported.

## Notes

> The scripts for supplementary analyses will be uploaded in the near future...

[Back to the top.](#top)