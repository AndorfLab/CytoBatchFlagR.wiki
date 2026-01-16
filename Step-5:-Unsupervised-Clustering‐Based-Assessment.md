
# Step 5: Unsupervised Clustering-Based Assessment

The final assessment is a clustering-based assessment of the dataset. This can be used to check if problematic batches impact downstream cell clusters.

***

First, choose the markers you want to include for clustering. That can either be done by:
- Selecting the markers in a pop-up window, or
- If a 'status' column was included in the marker file, then filtering by values in that column

```{r Select markers to use for clustering, close the app to save list}

# Select the markers used for clustering in this pop-up window
# Click 'Done' once markers are chosen
pheno_markers <- selectMarkerList(marker_tbl, column_name = "PnS")

# Alternatively, use this if you want to select all 'phenotype/lineage' markers
# pheno_markers <- as.character(marker_tbl[which(marker_tbl$status=="phenotype"),"PnS"])

```

Once the markers have been selected, set some parameters. This should include the number of cells to randomly downsample to, the number of metaclusters to make in the unsupervised clustering algorithm, and thresholds 1 and 2. 

The thresholds should be a numeric multiplier for the expected proportion threshold (e.g., 2 for 2x expected). The default for threshold 1 is 2 and the default for threshold 2 is 1.5.

To make the cells that are subsampled reproducible, set the seed to a number. If you want the subsampling to be random each time you run the function, set seed <- NULL.

```{r Select parameters for clustering assessment}

# Number of cells to downsample
num <- 50000

# Number of clusters to make in FlowSOM
meta_cluster_num <- 10

# Seed for reproducability 
seed <- 150

# Set threshold 1
# If the contribution of cells from a batch in a given cluster is
# greater than [threshold1] times the expected proportion based on the total number of batches, these batches are flagged
set_threshold1 <- 2.0

# Set threshold 2
# If a cluster had 1 or more batches that were flagged in part 1 (where threshold 1 was used), then part 2 is done for that cluster(s)
# Here, a batch is flagged if its contribution is greater than [threshold2] times the expected proportion in that cluster for the given control 
set_threshold2 <- 1.5

```

Next, run the FlowSOM unsupervised clustering algorithm, which will put cells into clusters based on their marker expression values. 

FlowSOM is a popular clustering algorithm made for cytometry data. Read more about it here: https://doi.org/10.1002/cyto.a.22625 

This function also uses ConsensusClusterPlus output plots to aid in determining the optimal number of clusters (k). Read more about it here: https://pubmed.ncbi.nlm.nih.gov/20427518/ 

The ConsensusClusterPlus plots are saved in the folder that begins with cluster_plots. 

```{r Clustering based assessment; Generate unique clusters}

# Uses FlowSOM unsupervised clustering to get put each cell into a cluster based on marker expression values
filter_df <- getFlowSOM_clusters(data_f = ffdf, 
                                 markers = pheno_markers, 
                                 seed = seed,
                                 meta_cluster_num = meta_cluster_num, 
                                 samps = sample_ids, 
                                 num = num, 
                                 output_dir = output.dir)

# Gets the cluster for each cell from the FlowSOM clustering above
cell_cluster_vector <- filter_df[,"cluster"]

```

Now a bar plot showing cluster sizes (number and percent of cells) can be created.

The horizontal red line represents 0.5% of all analyzed cell and can be used to indicate the very small clusters that are below this line.

```{r Generate bar plot of cluster sizes}

# Generate cluster sizes plot
# Axis size, plot width, and plot height are customizable
clusterSizes_plot(cluster_df = filter_df, 
                  seed = seed, 
                  meta_cluster_num = meta_cluster_num,
                  output_dir = output.dir, 
                  width = 11.5, 
                  height = 8)

```

The scaled median marker expression values for the clusters can be shown in a heatmap.

```{r Generate heatmap of clusters}

# Generates a heatmap of scaled median marker expression for each cluster, ordered by cluster number
# axis_size: Numeric value specifying font size for axis labels
# num_size: Numeric value specifying font size for numbers displayed in the heatmap cells
# width, height: Numeric values specifying the dimensions of the output plot in inches
clustering_heatmap(cluster_df = filter_df, 
                   markers = pheno_markers, 
                   cluster_colrs = clustColors, 
                   cell_cluster_vector = cell_cluster_vector, 
                   seed = seed, 
                   meta_cluster_num = meta_cluster_num, 
                   axis_size = 15, 
                   num_size = 8.4, 
                   output_dir = output.dir, 
                   width = 11.5, 
                   height = 8)

```

Next, a bar plot and text file is generated that depict batch proportions per cluster and indicate batches that exceed the threshold. This uses threshold 1, which was set above.

In the bar plot, the batches that are above the threshold are designated with a bold, black outline. 

Additionally, the batches that are above the threshold are designated in the console and in the CSV file (TRUE in the above_threshold column).

```{r Bar plot of batch proportions per cluster; list of batches > 2x expected proportion saved}

# Batch colors
colr_batch <- batchColours[1:length(batches)]

# Generates a bar plot of batch proportions for each cluster, outlining in bold batches that exceed a specified threshold
# width, height: Numeric values specifying the dimensions of the output plot in inches
# axis_size: Numeric value specifying font size for axis labels
proportion_of_batches_per_cluster(cluster_df = filter_df, 
                                  cell_cluster_vector = cell_cluster_vector, 
                                  set_threshold1 = set_threshold1, 
                                  batch_list = batches, 
                                  batch_colours = batchColours, 
                                  seed = seed, 
                                  output_dir = output.dir, 
                                  width = 11.5, 
                                  height = 8, 
                                  axis_size = 18)

# Generates a table of batch proportions for each cluster, with a column indicating batches that exceed a specified threshold
batch_props <- proportion_of_batches_per_cluster_table(cluster_df = filter_df,
                                                        cell_cluster_vector = cell_cluster_vector,
                                                        set_threshold1 = set_threshold1,
                                                        batch_list = batches, 
                                                        seed = seed, 
                                                        output_dir = output.dir)

```

Now, the second assessment that examines batch proportions per cluster across controls is done. This uses threshold 2, designated above. Boxplots and a text file of results are generated with the code below. 

In the plot, flags that signify a batch above the threshold are marked with the name of that batch next to the flagged point. In contrast, a point without a label indicates it was not flagged. Only clusters that have at least one batch above the first threshold, threshold 1, are included in the outputted plot. 

Additionally, the batches that are above the threshold are designated in the console and in the CSV file (TRUE in the above_threshold column).

If the code above (that used threshold 1) revealed no batches impacting clustering, skip this step and go directly to plotting the UMAP of clusters (next section).

A seed can be set to ensure the jitter pattern (offset location of the points) in the plot is the same each time. If you want the jitter to be random each time you run the function, set seed = NULL.

```{r Boxplots of batch proportions per cluster across controls}

# Generates boxplots of batch proportions across control samples for clusters impacted by batch effects, highlighting batches that exceed a specified threshold
# axis_size: Numeric value specifying font size for axis labels
# width, height: Numeric values specifying the dimensions of the output plot in inches
proportion_of_batches_across_control_samples(cluster_df = filter_df,
                                             cell_cluster_vector = cell_cluster_vector,
                                             batch_props_df = batch_props,
                                             set_threshold2 = set_threshold2, 
                                             batch_list = batches, 
                                             control_list = controls, 
                                             batch_colours = batchColours, 
                                             output_dir = output.dir, 
                                             seed = seed, 
                                             axis_size = 12, 
                                             width = 11.5, 
                                             height = 8)

# Generates a table of batch proportions across control samples for clusters that were over threshold 1, with a column indicating batches that exceed a specified threshold 2
bath_controls_props <- proportion_of_batches_across_control_samples_table(cluster_df = filter_df, 
                                                                          cell_cluster_vector = cell_cluster_vector, 
                                                                          set_threshold2 = set_threshold2, 
                                                                          batch_props_df = batch_props, 
                                                                          batch_list = batches, control_list = controls, 
                                                                          output_dir = output.dir, 
                                                                          seed = seed)

```

Finally, a UMAP that colors cells by batch is made as a final visualization of the clustering assessment.

Set num to the number of cells to downsample to per clusters. If a cluster has < num cells, all cells will be included. To make the cells that are subsampled reproducible, set the seed to a number. If you want the subsampling to be random each time you run the function, set seed = NULL.

```{r UMAP of clusters annotated by batch colours}

# Axis size, plot width, plot height, seed, and number of cells (num) are customizable
generate_cluster_UMAP(df = filter_df, 
                      marker_list = pheno_markers, 
                      batch_list = batches, 
                      batch_colours = batchColours, 
                      seed = seed,
                      num = 2000,
                      output_dir = output.dir, 
                      axis_size = 24, 
                      width = 12, 
                      height = 12)
```