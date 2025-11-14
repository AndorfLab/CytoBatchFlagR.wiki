
# Required Input Files

This section explains the required input files for the tool. Please ensure all files are placed in the same directory. 

## Marker Panel File

This marker panel file should be a TSV, TXT, or CSV file (called `panel_markers.tsv`,`panel_markers.txt` or `panel_markers.csv`). It should contain the following columns:   

1. Marker names [Called "PnS"]

2. Metal/fluorophore names [Called "PnN"]

Please ensure that the marker and metal/fluorophore names match the ones present in the FCS files. CytoFlagR will not be able to detect them before transformation if they do not match. If your marker and fluorophore/metal names are switched, consider installing the [cytutils R package](https://github.com/ismms-himc/cytutils) to rename them in your FCS files before transformation with cytoFlagR.

Finally, you may want to include an additional, optional column called "status". This column should be used to specify if each marker is used for "functional" or "phenotype" purposes. 

 
Example marker panel file: 
<p style="text-indent: 40px;">
<img width="133" height="203" alt="image" src="https://github.com/user-attachments/assets/5dea9acf-a731-4730-b0bf-efc270ffee97" />
</p>

## FCS Information File 

This information file should be a TSV, TXT, or CSV file (called `fcs_file_info.tsv`, `fcs_file_info.txt`, or `fcs_file_info.csv`) and contain the following columns:  

1. FCS file name [Called "file"]

2. Batch number [Called "batch"]
   * Please make sure your batch number starts with "B" or any other suitable letter if they are just numbers (for example: 01, 02, 03, etc. should be B01, B02, B03, etc.)

3. Control name [Called "control"]

4. Sample name [Called "sample_id"]

Example information file: 

<p style="text-indent: 40px;">
   <img width="322" height="295" alt="image" src="https://github.com/user-attachments/assets/6909dc07-130f-4908-9244-a2f7dad745c4" />
</p>



## FCS Files
The tool requires a folder/directory with all FCS files that will be assessed with cytoFlagR. 


Example folder structure:

<img width="383" height="260" alt="image" src="https://github.com/user-attachments/assets/9c0d9f65-0b1b-43c1-8e9c-e7cc06175f8b" />


# Prepare Example Data

In this example, the CytoNorm dataset [(Van Gassen et al. 2020)](https://doi.org/10.1002/cyto.a.23904) is used. This is a mass cytometry dataset with 10 batches and 4 control samples (two unstimulated and two IFNa-LPS stimulated controls). Please download the FCS files from FlowRepository ([FR-FCM-Z247](http://flowrepository.org/id/FR-FCM-Z247)).


First, load all required functions to use cytoFlagR. Make sure they are within your `cytoFlagR` folder. These functions are required for cytoFlagR to run on your data.

```
source("cytoFlagR_R_functions.R")

source("auto_threshold_func.R")

source("auto_threshold_func_cytof.R")

source("editMarkerTable.R")

source("generate_marker_expression_densities.R")

source("selectMarkerList.R")

source("referenceMarkerSelection.R")
```
<hr>

Next, select the folder that contains all the FCS files, the marker panel file, and the FCS information file. The following code will display a pop-up that will allow you to choose the folder. 

```
work.dir<-getwd() ### this command stores the location of the folder where cytoFlagR and related files are stored
### folder where all FCS files, marker information file, and FCS meta-data file exist
data.dir<-rstudioapi::selectDirectory(caption = "Select FCS file folder", label = "Select", 
                                      path = getActiveProject()) 
### FCS information file
### change the name of 'fcs_file_info.csv' to match your FCS information file name 
fcs.info<-data.frame(readr::read_delim(file.path(data.dir,"fcs_file_info.csv")))

### marker and fluorophore/metal tag information file
### change the name of 'panel_markers.csv' to match your marker panel file name 
marker_tbl<-data.frame(readr::read_delim(file.path(data.dir,"panel_markers.csv")))
```
<hr>

Now, create an output folder to store cytoFlagR's outputs. An example of what the created output folder would be named as is 'output_25.05.15_173512', which includes the *date_time* when the folder was created.

After the directory is created, extract the list of markers and fluorophore/metal tags from your marker table. 

```
### this command creates the output folder where cytoFlagR is located.  
output.dir<-file.path(paste0("output_",format(Sys.time(), "%Y.%m.%d_%H%M%S")))
dir.create(output.dir,recursive = TRUE, showWarnings = FALSE) ### this is the folder where your outputs

### store the list of your metal tags or fluorophore names used along with the list of your marker names
tag_list<-marker_tbl[,"PnN"]
markers<-marker_tbl[,"PnS"]
```


# Step 1: Pre-processing and Visual Assessment of the Data

First, select an appropriate cofactor to transform your FCS files using an `arcsinh` transformation. The specified cofactor is dependent on your data.

Cofactors commonly used in the field are:

1. Mass Cytometry (CyTOF) datasets: 5 (some older publications also use 8 or 15)

2. Conventional Flow Cytometry datasets: 150

3. Spectral Flow Cytometry datasets: 6000

Once a cofactor is chosen, a transformed data frame with batch and control sample information is created with the function below.

```
### transformation cofactor. Set your own according to data type here:

cf<-5 

### create a transformed dataframe of all FCS files

ffdf<-create_transformed_dataframe(cf = cf, fcs_info = fcs.info, tag_list = tag_list, 
                                   marker_list = markers, marker_tbl = marker_tbl, 
                                   tag_colm = "PnN", marker_colm = "PnS", 
                                   output_dir = output.dir, file_dir = data.dir)
```

<hr>
Next, there is a preliminary visual inspection of the data. These initial output visualizations include:

1. A barplot for the number of cells per control sample to check for variations in cell number 

2. A Multi-Dimensional Scaling (MDS) plot to check for batches that are separated

3. A Uniform manifold approximation and projection (UMAP) plot of cells in the control samples, colored by batch to check for uneven batch mixing

You can set your own axis label size, as well as plot width and height, for all the plots cytoFlagR generates. 

Generating the UMAP plot may be time-consuming, please be patient. 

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
<hr>

The next part of the code concerns the IQR-based assessments. Marker expression distributions across batches for every control are divided into negative and positive populations using a threshold value. This is generated automatically by cytoFlagR. Marker expression density plots are generated for each marker with automated thresholds. 

In the code below, change dataset_type to "flow" if using spectral or conventional flow data.

```
### Use this to interface to deselect markers you don't want to evaluate and save the rest to calculate marker thresholds:
markers_1<-selectMarkerList(marker_tbl, column_name = "PnS")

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

<hr>

The 'editMarkerTable' function will open an interface displaying your current marker thresholds. You can either change those thresholds (by clicking on the specific number in the 'cutoff' column and editing it) or you can keep them as is.

Once you’ve finalized the thresholds you want to use, click “Download new cutoffs” at the bottom of the screen and save the file for future use.

```
### launch interface to update your marker thresholds
### Change automated marker threshold values, close the app after downloading file

editMarkerTable(auto_cutoffs)
```
<hr>

Next, you can generate biaxial dotplots of marker densities against a reference marker with automated thresholds. You can choose a marker from your marker list using `referenceMarkerSelection` to plot this against other markers in the biaxial density plots of marker expression. 

Please note, this process takes even longer to run than the UMAPs do. You may want to skip it or generate these plots after the other steps of cytoFlagR. 

```
### launch the interface to choose a reference marker
ref_marker<-referenceMarkerSelection(marker_tbl, column_name = "PnS")

### plot and save the dot plots as pdf
draw_biaxial_dotplots(df = ffdf, ref_marker = ref_marker, marker_list = markers_1, 
                      control_list = controls, batch_list = batches, 
                      samps = sample_ids, auto_cutoffs = updated_auto_cutoffs, 
                      wd = 15, ht = 20, axis_size = 25, output_dir = output.dir)
```


# Step 2: Interquartile Range (IQR)-Based Assessment 

In Step 2, the automated marker thresholds are used to get the negative populations, positive populations, and percent positive cells of all markers and all controls. The MFI values for negative and positive populations are calculated along with the percent of positive cells, which are used by cytoFlagR for the IQR-based assessments.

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
<hr>

Problematic batches present within each control sample for every marker are flagged for each of the three IQR based metrics (-MFI, +MFI, and %pos). Batches flagged in the -MFI, +MFI, and %pos metric are visualized for every marker across all control samples. They are visualized as boxplots.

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


# Step 3: Earth Mover’s Distance (EMD)-Based Assessment

In this step, the EMD-based assessments use complete marker distributions across batches and controls. For every marker in every control sample, the EMD of pairs of batches are calculated. A pair of batches with a greater EMD measure means they are more dissimilar to each other, while a lower EMD measure indicates more similarity between the distributions.


```
### prepare data for EMD calculations, reshape the data to long form
cdf<-data.frame(reshape_df(df = ffdf, sample_col_name = "control", 
                           batch_col_name = "batch", markers = markers_1))

### pairwise EMD per marker for each control sample across batches. Default number of cells set at 20,000. Use 'num = ' to set your own number. The recommended value is 20000 cells per file.
pairwise_EMDs_per_marker<-EMD_list(df = cdf, samps = sample_ids, markers = markers_1, 
                                   batch_list = batches, control_list = controls, num = 20000)
```

<hr>

The next function creates a heatmap of EMDs of all batch pairs for every marker and control sample, along with the median EMD value for every batch. These median EMDs are ordered and visualized as boxplots. The default threshold is 5, which is recommended for spectral datasets. For mass cytometry datasets, the recommended threshold is 3. Either way, the threshold needs to be defined by user.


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


# Step 4: Summary of Results (For Parts 2 and 3)

Next, cytoFlagR generates a summarized heatmap of flags across all four assessment metrics (-MFI, +MFI, %pos, and EMD) for every marker, batch, and control sample, ranked from most to least flagged batch and marker. This provides users with a comprehensive summary of potential batch effects that exist on a global scale in their data.

```
### ranked, summarized heatmap of all assessment metrics
generate_ranked_flagged_hmap(emd_df = emdf, iqr_df = iqrdf, batch_list = batches, 
                             controls = controls, markers = markers_1, 
                             batch_cols = batchColours, output_dir = output.dir)
```


# Step 5: Unsupervised Clustering-Based Assessment

CytoFlagR evaluates cell populations determined by unsupervised clustering of control samples across all batches and selected markers to check for technical variations that can potentially impact these clusters.

Specifically, the [FlowSOM](https://onlinelibrary.wiley.com/doi/10.1002/cyto.a.22625) algorithm is used for clustering. 

```
### generate unique clusters using FlowSOM

### get the phenotype/lineage markers used for clustering. Launch the app, select markers for clustering, save and close the app
pheno_markers<-selectMarkerList(marker_tbl, column_name = "PnS")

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
<hr>

The following functions will generate a barplot of cluster sizes and a heatmap of scaled median marker expressions across clusters.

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
<hr>

Next, cytoFlagR checks if any of the batches have an impact on the cell clusters by calculating the proportion of cells from these batches in each cluster, as well as if these problematic batches exist in all or only one control sample. 

If no batches impacting clustering are found, **DO NOT** run the `proportion_of_batches_across_control_samples ` function. 

Finally, a UMAP of clusters colored by batch is generated as an additional visualization to check if certain batches drive certain clusters.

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

# Conclusion

The outputted metrics and figures should provide you with a comprehensive assessment of your dataset. Now, you can determine the right solution to correct for these potential batch effects. It may be best to exclude potential problematic batches or markers altogether from your downstream analysis. Alternatively, you can apply a suitable batch normalization algorithm to your data.

If you would like to try cytoFlagR on another dataset, you can also use the spectral dataset that's described in our paper. Download the data from Zenodo ([15388817](https://zenodo.org/records/15388817)).