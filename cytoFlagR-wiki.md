# Getting started


# ${\color{#539DDD}{\textnormal{\textbf{Required\thinspace inputs\thinspace and\thinspace file\thinspace formats}}}}$

<dl>
<h3> Marker panel file called `panel_markers.tsv`,`panel_markers.txt` or `panel_markers.csv` with the following columns:  

<h4>  <dd>1. metal/fluorophore names [Column 1: "PnN"]

<h4>  2. marker names [Column 2: "PnS"]
</dl>

Please ensure that the marker and metal/fluorophore names match ones present in the FCS files.<br> CytoFlagR will not be able to detect them before transformation if they do not match. If your marker and fluorophore/metal names are switched, you may install and use `cytutils` R package from [here](https://github.com/ismms-himc/cytutils) to rename them in your FCS files before transformation using`cytoFlagR`.

Example marker panel file 
<p style="text-indent: 40px;">
   <img src="https://github.com/AndorfLab/cytoFlagR/blob/main/Figures/marker_panel_file.PNG" height="250">
</p>

<dl>
<h3> FCS files information file called `fcs_file_info.csv`, `fcs_file_info.tsv` or `fcs_file_info.txt` with the following columns:  

<h4> <dd>1. FCS file names [Column 1: "file"]<br>(example: 'example_fcs_file_control_x_batch_1.fcs')

<h4> 2. control sample names [Column 2: "control"]<br>(example: 'control_1', 'PMA_stimulated_control_1', etc.)

<h4> 3. batch number  [Column 3: "batch"]<br>Please make sure your batch number starts with "B" or any other suitable alphabet if they are just numbers (for example: 01, 02, 03, etc. should be B01, B02, B03, etc.)

</dl>

Please ensure that the column containing the file names is called `‘file’`, the columns containing control sample names and batch numbers should be called `'control'` and `'batch'`.

Example FCS meta-data file 
<p style="text-indent: 40px;">
   <img src="https://github.com/AndorfLab/cytoFlagR/blob/main/Figures/fcs_info.PNG" height="350">
</p>

### A folder/directory with all FCS files to be assessed using cytoFlagR.  
#### If you use `devtools::install_github()` to download cytoFlagR, all FCS files must be stored in the `data/` folder

#### Example folder structure 
<img src="https://github.com/AndorfLab/cytoFlagR/blob/main/Figures/folder_structure.png" height="250">

# ${\color{#539DDD}{\textnormal{\textbf{Example\thinspace Usage}}}}$

#### In this example, the CytoNorm dataset [(Van Gassen et al. 2020)](https://doi.org/10.1002/cyto.a.23904) is used. This is a mass cytometry dataset with 10 batches and 4 control samples (two unstimulated and two IFNa-LPS stimulated controls). Download the FCS files from FlowRepository [FR-FCM-Z247](http://flowrepository.org/id/FR-FCM-Z247)

#### Load all required functions to use cytoFlagR. Make sure they are within your `cytoFlagR` folder. These functions are required for cytoFlagR to run on your data. Refer to folder structure above

```
source("cytoFlagR_R_functions.R")

source("auto_threshold_func.R")

source("auto_threshold_func_cytof.R")

source("editMarkerTable.R")

source("generate_marker_expression_densities.R")

source("selectMarkerList.R")

source("referenceMarkerSelection.R")
```


#### Select your data folder using the pop-up. Read the FCS meta-data and marker information files.

```
work.dir<-getwd() ### this command stores the location of the folder where cytoFlagR and related files are stored
### folder where all FCS files, marker information file, and FCS meta-data file exist
data.dir<-rstudioapi::selectDirectory(caption = "Select FCS file folder", label = "Select", 
                                      path = getActiveProject()) 
### FCS information file
fcs.info<-data.frame(readr::read_delim(file.path(data.dir,"fcs_file_info.csv")))

### marker and fluorophore/metal tag information file
marker_tbl<-data.frame(readr::read_delim(file.path(data.dir,"panel_markers.tsv")))
```

#### Create an output folder to store cytoFlagR's outputs.<br>Extract the list of markers and fluorophore/metal tags from your marker table.<br>An example of what the created output folder would be named as: `output_25.05.15_173512` which is the "date_time" when the folder was created
```
### this command creates the output folder where cytoFlagR is located.  
output.dir<-file.path(paste0("output_",format(Sys.time(), "%Y.%m.%d_%H%M%S")))
dir.create(output.dir,recursive = TRUE, showWarnings = FALSE) ### this is the folder where your outputs

### store the list of your metal tags or fluorophore names used along with the list of your marker names
tag_list<-marker_tbl[,"PnN"]
markers<-marker_tbl[,"PnS"]
```


# ${\color{#539DDD}{\textnormal{\textsf{Step\thinspace 1}}}}$

<dl>
<h4> Select an appropriate cofactor to transform your fcs files using `arcsinh` transformation. This changes with the dataset type.

<h4> Cofactors commonly used in the field are -
<h4> <dd>1. Mass Cytometry (CyTOF) datasets: 5 (some older publications also use 8 or 15)
<h4> 2. Conventional Flow Cytometry datasets: 150
<h4> 3. Spectral Flow Cytometry datasets: 6000
</dl>

<h4> A transformed data frame with batch and control sample information is created

```
### transformation cofactor. Set your own according to data type here:

cf<-5 

### create a transformed dataframe of all FCS files

ffdf<-create_transformed_dataframe(cf = cf, fcs_info = fcs.info, tag_list = tag_list, 
                                   marker_list = markers, marker_tbl = marker_tbl, 
                                   tag_colm = "PnN", marker_colm = "PnS", 
                                   output_dir = output.dir, file_dir = data.dir)
```


<h4> Preliminary visual inspection of data. The first output visualizations of cytoFlagR are:
<dl>
<h4>   <dd>i. a barplot for the number of cells per control sample to check for variations in cell number 
<h4>  ii. a Multi-Dimensional Scaling Plot to check for batches that are separated
<h4> iii. a UMAP of cells in the control samples coloured by batch to check for uneven batch mixing
</dl>

<h4> NOTE: you can set your own axis label size as well as plot width and height for all the plots cytoFlagR generates. Generating the UMAP plot takes some time, please be patient. 


```
controls<-as.character(unique(fcs.info$control)) ### you may input your own character list if you want the names to be ordered. For example: controls<-as.character("control_1","control_2","control_3")

batches<-as.character(unique(fcs.info$batch)) ### you may input your own character list if you want the names to be ordered. For example: batches<-as.character("batch_1","batch_2",...,"batch_10")

sample_ids<-as.character(unique(fcs.info$sample_id))

###~ number of cells per sample ~###
### axis size, plot width, and plot height are customizable
generate_number_of_cells_plot(df = ffdf, batch_colm = "batch", control_colm = "control", 
                              batch_list = batches, control_list = controls, output_dir = output.dir, 
                              axis_size = 20, width = 22.5, height = 14.6)

###~ MDS plot across samples ~###
### axis size, plot width, and plot height are customizable
generate_MDS_plot(df = ffdf, batch_colm = "batch", control_colm = "control", 
                  marker_list = markers,sample_colours = sample_colours, output_dir = output.dir, 
                  axis_size = 15, width = 6.2, height = 6)

###~ UMAP of controls annotated with batch colours ~###
### axis size, plot width, and plot height are customizable
generate_UMAP(df = ffdf, batch_colm = "batch", control_colm = "control", 
              marker_list = markers, batch_list = batches, control_list = controls, 
              sample_ids = sample_ids, batch_colours = batchColours, output_dir = output.dir, 
              axis_size = 11, width = 5, height = 5)

```

<h4> For the IQR-based assessments, marker expression distributions across batches for every control are divided into negative and positive populations using a threshold value. This is generated automatically by cytoFlagR.<br> Marker expression density plots are generated for each marker with automated thresholds. 

In the code below, change `dataset type` to "flow" if using spectral or conventional flow data.

```
### Use this to interface to deselect markers you don't want to evaluate and save the rest to calculate marker thresholds:
markers_1<-selectMarkerList(marker_tbl, column_name = marker_col)

#### dataset type: change to "flow" if using spectral or conventional flow data
#### you may set subsample = "yes" if you want to use a subsampled version of your data to calculate these thresholds
auto_cutoffs<-data.frame(automated_threshold_DF(df = ffdf, markers = markers_1, 
                                                control_list = controls, batch_list = batches, 
                                                batch_colm = "batch", subsample = "no", 
                                                dataset_type = "mass",output_dir = output.dir))

### plot and save marker expression densities to pdf
write_density_plot_per_marker(marker_list = markers_1, df = ffdf, batch_list = batches, 
                              control_list = controls, auto_cutoffs = auto_cutoffs, 
                              batch_colm = "batch", control_colm = "control", 
                              output_dir = output.dir, wd = 12, ht = 11, axis_size = 14,
                                        file_name = "panel_marker_expression_densities")
```

NOTE: Using `editMarkerTable` below, marker threshold values can be updated and saved based on user discretion 
<h4> launch interface to update your marker thresholds and save them. <br>
Or, if you are satisfied with the current marker thresholds, please launch this app and download the existing marker thresholds to use the dataframe for the subsequent steps of cytoFlagR.

```
### launch interface to update your marker thresholds
### Change automated marker threshold values, close the app after downloading file

editMarkerTable(auto_cutoffs)
```

<h4> Generate biaxial dotplots of marker densities against a reference marker with automated thresholds.<br>You can choose a marker from your marker list using `referenceMarkerSelection` to plot this against other markers in the biaxial density plots of marker expression.

NOTE: This process takes an even longer time than the UMAPs, you may choose to skip it or generate these plots after the other steps of `cytoFlagR`. Launch the interface to choose a reference marker for the dot-plots.

```
### launch the interface to choose a reference marker
ref_marker<-referenceMarkerSelection(marker_tbl, column_name = marker_col)

### plot and save the dot plots as pdf
draw_biaxial_dotplots(df = ffdf, ref_marker = ref_marker, marker_list = markers_1, 
                      control_list = controls, batch_list = batches, 
                      samps = sample_ids, auto_cutoffs = updated_auto_cutoffs, 
                      wd = 15, ht = 20, axis_size = 25, output_dir = output.dir)
```


# ${\color{#539DDD}{\textnormal{\textsf{Step\thinspace 2}}}}$
#### These automated marker thresholds are used to get the negative populations, positive populations, and percent positive cells of all markers and all controls. The MFI values for negative and positive populations are calculated along with the percent of positive cells which are used by cytoFlagR for the IQR-based assessments.

```
### MFIs of negative population
nMFIdf<-data.frame(neg_mfi_df_all(df = ffdf, markers = markers_1, cutf = updated_auto_cutoffs, 
                                  sample_col_name = control_col, batch_col_name = batch_col, 
                                  min_cells = TRUE))
### MFIs of positive population
pMFIdf<-data.frame(pos_mfi_df_all(df = ffdf, markers = markers_1, cutf = updated_auto_cutoffs, 
                                  sample_col_name = control_col, batch_col_name = batch_col, 
                                  min_cells = TRUE))
### percent of positive cells
posdf<-data.frame(percent_pos_df_all(df = ffdf, markers = markers_1, cutf = updated_auto_cutoffs, 
                                     ctrls = controls, sample_col_name = control_col, 
                                     batch_col_name = batch_col))
```

#### Problematic batches present within each control sample for every marker are flagged for each of the three IQR based metrics (-MFI, +MFI, and %pos).<br>Batches flagged in the -MFI, +MFI, and %pos metric are visualized for every marker across all control samples visualized as boxplots

```
### dataframe with IQR metric flags saved as a csv file
iqrdf<-iqr_dataframe(neg_df = nMFIdf,pos_df = pMFIdf, percent_pos_df = posdf, 
                       markers = markers_1, sample_col_name = control_col, 
                     batch_col_name = batch_col, output_dir = output.dir)

### optional: you can change the names of controls to 1, 2, 3, 4, etc.
control_labels<-as.character(seq(1,length(controls)))
names(control_labels)<-controls ### assign control sample name to labels

### if using different labels for controls, use ctrl_labs = control_labels, 
### else use ctrl_labs = controls while generating IQR boxplots below:

###~~ Generate boxplot of flagged batches for each marker (variable axes) ~~###

###~ boxplots with flags for -MFI metric ~###
generate_IQR_metric_boxplots(iqr.plt = iqrdf, type = "-MFI", markers = markers_1, 
                             ctrl_labs = controls, colours = batchColours, 
                             batch_list = batches, control_list = controls, output_dir = output.dir, 
                             width = 11, height = 10)

###~ boxplots with flags for +MFI metric ~###
generate_IQR_metric_boxplots(iqr.plt = iqrdf, type = "+MFI", markers = markers_1, 
                             ctrl_labs = controls, colours = batchColours, 
                             batch_list = batches, control_list = controls, output_dir = output.dir, 
                             width = 11, height = 10)

###~ boxplots with flags for %pos metric ~###
generate_IQR_metric_boxplots(iqr.plt = iqrdf, type = "%pos", markers = markers_1, 
                             ctrl_labs = controls, colours = batchColours, 
                             batch_list = batches, control_list = controls, output_dir = output.dir, 
                             width = 11, height = 10)


###~~ Generate boxplot of flagged batches for each marker (fixed axes) ~~###

###~ boxplots with flags for -MFI metric ~###
generate_fixed_IQR_metric_boxplots(iqr.plt = iqrdf, type = "-MFI", markers = markers_1, 
                                   ctrl_labs = controls,colours = batchColours, 
                                   batch_list = batches, control_list = controls, 
                                   output_dir = output.dir, width = 11, height = 10)

###~ boxplots with flags for +MFI metric ~###
generate_fixed_IQR_metric_boxplots(iqr.plt = iqrdf, type = "+MFI", markers = markers_1, 
                                   ctrl_labs = controls,colours = batchColours, 
                                   batch_list = batches, control_list = controls, 
                                   output_dir = output.dir, width = 11, height = 10)

###~ boxplots with flags for %pos metric ~###
generate_fixed_IQR_metric_boxplots(iqr.plt = iqrdf, type = "%pos", markers = markers_1, 
                                   ctrl_labs = controls,colours = batchColours, 
                                   batch_list = batches, control_list = controls, 
                                   output_dir = output.dir, width = 11, height = 10)

```


# ${\color{#539DDD}{\textnormal{\textsf{Step\thinspace 3}}}}$

<h4> EMD-based assessments use complete marker distributions across batches and controls. For every marker in every control sample, pairwise EMD of pairs of batches are calculated. A pair of batches with a greater EMD measure means they are more dissimilar to each other and a lower EMD measure indicates similarity between the distributions.<br>


```
### prepare data for EMD calculations, reshape the data to long form
cdf<-data.frame(reshape_df(df = ffdf, sample_col_name = "control", 
                           batch_col_name = "batch", markers = markers_1))

### pairwise EMD per marker for each control sample across batches. Default number of cells set at 20,000. Use 'num = ' to set your own number. The recommended value is 20000 cells per file.
pairwise_EMDs_per_marker<-EMD_list(df = cdf, samps = sample_ids, markers = markers_1, 
                                   batch_list = batches, control_list = controls, num = 20000)
```

<h4> A heat map of EMDs of all batch pairs for every marker and control sample are visualized as a heat map along with the median EMD value for every batch. These median EMDs are ordered and visualized as boxplots. Default threshold is 5, which is recommended for Spectral datasets. For mass cytometry datasets, recommended threshold is 3 (threshold needs to be defined by user).<br>


```
### define EMD threshold here:
emd_threshold<-3
### pairwise EMD heatmaps
#### axis size, plot width, and plot height are customizable
generate_EMD_heatmaps(emds_list = pairwise_EMDs_per_marker, batch_list = batches, 
                      markers = markers_1, controls = controls, threshold = emd_threshold, 
                      output_dir = output.dir, axis_size = 18, width = 13, height = 12)

### boxplots of pairwise EMDs ordered by median EMD values
#### axis size, plot width, and plot height are customizable
generate_EMD_boxplots(distdf = pairwise_EMDs_per_marker, batch_list = batches, 
                      markers = markers_1, control_list = controls, batch_colours = batchColours, 
                      threshold = emd_threshold, output_dir = output.dir, axis_size = 18, 
                      width = 11.5, height = 10.5)

### table of EMD metric flags
emdf<-data.frame(emd_med_vals(em_dists = pairwise_EMDs_per_marker, markers = markers_1, 
                              samps = sample_ids, control_list = controls, 
                              batch_list = batches, threshold = emd_threshold, 
                              output_dir = output.dir, num = 20000))

### remove re-shaped dataframe after EMD assessment is complete
rm(cdf)
```


# ${\color{#539DDD}{\textnormal{\textsf{Step\thinspace 4}}}}$

<h4> Next, cytoFlagR generates a summarized heat map of flags across all four assessment metrics (-MFI, +MFI, %pos, and EMD) for every marker, batch, and control sample ranked from most to least flagged batch and marker. This provides users with a comprehensive summary of potential batch effects that exist on a global scale in their data.

```
### ranked, summarized heatmap of all assessment metrics
generate_ranked_flagged_hmap(emd_df = emdf, iqr_df = iqrdf, batch_list = batches, 
                             controls = controls, markers = markers_1, 
                             batch_cols = batchColours, output_dir = output.dir)
```


# ${\color{#539DDD}{\textnormal{\textsf{Step\thinspace 5}}}}$

<h4> Clustering-based assessment of dataset. cytoFlagR evaluates cell populations determined by unsupervised clustering of control samples across all batches and selected markers to check for technical variations that can potentially impact these clusters.

```
### generate unique clusters using FlowSOM

### get the phenotype/lineage markers used for clustering. Launch the app, select markers for clustering, save and close the app
pheno_markers<-selectMarkerList(marker_tbl, column_name = marker_col)

### OR use this if your marker table specifies phenotypic markers
pheno_markers<-marker_tbl[(marker_tbl$status=="phenotype"),"PnS"]

### subsampled dataframe used to determine unique clusters of controls
### default num = 20000, you may change this value along with meta_cluster_num and seed

meta_cluster_num<-15
seed<-250
filter_df<-getFlowSOM_clusters(data_f = ffdf, markers = pheno_markers, seed = seed, 
                               meta_cluster_num = meta_cluster_num, samps = sample_ids, num = 20000, 
                               output_dir = output.dir)

### get the list of clusters determined
cell_cluster_vector<-filter_df[,"cluster"]
```

<h4> Generate barplot of cluster sizes and a heatmap of scaled median marker expressions across clusters

```
### generate cluster sizes plot
#### axis size, plot width, and plot height are customizable
clusterSizes_plot(cluster_df = filter_df, seed = seed, meta_cluster_num = meta_cluster_num, 
                  output_dir = output.dir, width = 5, height = 4)

### generate marker expression cluster heatmap
#### axis size, plot width, and plot height are customizable
clustering_heatmap(cluster_df = filter_df, markers = pheno_markers, cluster_colrs = clustColors, 
                   cell_cluster_vector = cell_cluster_vector, seed = seed, 
                   meta_cluster_num = meta_cluster_num, axis_size = 15, num_size = 8.4, 
                   output_dir = output.dir,width = 11.5, height = 8)
```

<h4> Next, cytoFlagR checks if any of the batches have an impact on the cell clusters by calculating the proportion of cells from these batches in each cluster as well as if these problematic batches exist in all or only one control sample. 

If no batches impacting clustering are found, **DO NOT** run the `proportion_of_batches_across_control_samples ` function. A UMAP of clusters coloured by batch colours is generated as an additional visualization to check if certain batches drive certain clusters.

```
### barplots of batch proportions per cluster; list of batches > 2x expected proportion saved
colr_batch<-batchColours[1:length(batches)]
#### axis size, plot width, and plot height are customizable
proportion_of_batches_per_cluster(cluster_df = filter_df, cell_cluster_vector = cell_cluster_vector, 
                                  batch_list = batches, batch_colours = batchColours, 
                                  meta_cluster_num = meta_cluster_num, seed = seed, 
                                  output_dir = output.dir, width = 2000, height = 1900, 
                                  axis_size = 12)

### batches that impact clustering
batch_props<-proportion_of_batches_per_cluster_table(cluster_df = filter_df, 
                                                     cell_cluster_vector = cell_cluster_vector, 
                                                     batch_list = batches, 
                                                     meta_cluster_num = meta_cluster_num, 
                                                     seed = seed, output_dir = output.dir)

### boxplots of proportion of batches in each cluster across all control samples
#### axis size, plot width, and plot height are customizable
proportion_of_batches_across_control_samples(cluster_df = filter_df, 
                                             cell_cluster_vector = cell_cluster_vector, 
                                             batch_props_df = batch_props, batch_list = batches, 
                                             control_list = controls, batch_colours = batchColours, 
                                             output_dir = output.dir, 
                                             meta_cluster_num = meta_cluster_num, seed = seed,
                                             axis_size = 12, width = 3800, height = 5800)

### UMAP of clusters coloured by batch
#### axis size, plot width, and plot height are customizable
generate_cluster_UMAP(df = filter_df, marker_list = pheno_markers, batch_list = batches, 
                      batch_colours = batchColours, seed = seed, meta_cluster_num = meta_cluster_num, 
                      output_dir = output.dir, axis_size = 15, width = 5, height = 5)
```

<h3> With this comprehensive assessment of your dataset using cytoFlagR, you are now able to determine the right solution to correct for these potential batch effects by exclusion of potentially problematic batches or markers from your downstream analysis or applying a suitable batch normalization tool on your data.

You can implement cytoFlagR on a spectral dataset that's described in our paper as well. Download the data from Zenodo: [15388817](https://zenodo.org/records/15388817)