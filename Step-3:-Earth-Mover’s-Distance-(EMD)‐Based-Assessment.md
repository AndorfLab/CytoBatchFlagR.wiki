
The EMD-based assessment uses the EMD equation for pairwise comparisons between every marker in the control samples.

***

First, the data needs to be prepared prior to calculating the EMD.

```{r prepare data for EMD calculations}

cdf <- data.frame(reshape_df(df = ffdf, 
                             sample_col_name = "control", 
                             batch_col_name = "batch", 
                             markers = markers_1))

```

Next, get the pairwise EMD between markers for each sample.

To speed up this process, subsampling can be done prior to computing EMD. num is the number of cells to subsample per marker per sample, while seed is set to make all subsampling reproducible. If you want the subsampling to be random each time you run the function, set seed = NULL.

```{r Pairwise EMD per marker for each control sample across batches}

# Get EMDs
# num and seed can be set to a number
pairwise_EMDs_per_marker <- EMD_list(df = cdf, 
                                     samps = sample_ids, 
                                     markers = markers_1, 
                                     batch_list = batches, 
                                     control_list = controls, 
                                     num = 20000,
                                     seed = 350)

# Optionally, save EMD matrix list
# saveRDS(pairwise_EMDs_per_marker, 
#        file = file.path(output.dir,"pairwise_EMDs_across_all_markers_and_controls.rds"))

# If you later want to read that file back in, use:
# readRDS(file = file.path(output.dir,"pairwise_EMDs_across_all_markers_and_controls.rds"))

```

The code below uses heatmaps to visualize EMDs of pairs of batches for every marker and control.

The default threshold is 5, but this can be changed based on your data. 

```{r Pairwise EMD heatmaps}

# Define EMD threshold here
emd_threshold <- 5

# Axis size, plot width, and plot height are customizable
generate_EMD_heatmaps(emds_list = pairwise_EMDs_per_marker, 
                      batch_list = batches, 
                      markers = markers_1, 
                      controls = controls, 
                      threshold = emd_threshold, 
                      output_dir = output.dir, 
                      axis_size = 18, 
                      width = 11.5, 
                      height = 8)

```

Next, create boxplots of pairwise EMDs ordered by median EMDs per batch. 

In the produced figures, the red horizontal line represents the user-defined threshold. The box itself is outlined in red when the batch's median EMD is greater than the threshold.

```{r ordered pairwise EMD boxplots}

# Plot width and plot height are customizable
generate_EMD_boxplots(distdf = pairwise_EMDs_per_marker, 
                      batch_list = batches, 
                      markers = markers_1, 
                      control_list = controls, 
                      batch_colours = batchColours, 
                      threshold = emd_threshold, 
                      output_dir = output.dir,
                      width = 11.5, 
                      height = 8)

```

Finally, create a results dataframe of median EMD values and the corresponding generated flags. 

```{r Dataframe of median EMD values per marker, per control, per batch and flags are generated}

emdf <- data.frame(emd_med_vals(em_dists = pairwise_EMDs_per_marker, 
                              markers = markers_1, 
                              samps = sample_ids, 
                              control_list = controls, 
                              batch_list = batches, 
                              threshold = emd_threshold, 
                              output_dir = output.dir, 
                              num = 20000))
```

Again, you may want to remove some objects that are loaded into R to save space before moving on to the next step.

```{r Remove EMD objects}

rm(cdf)
rm(pairwise_EMDs_per_marker)

```