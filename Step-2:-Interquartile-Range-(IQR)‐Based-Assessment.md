
The IQR-based assessment analyzes each marker in each control sample for the negative and positive populations, as well as the percent of positive cells.

***

First, the tool generates automated marker thresholds for each marker in the dataset. These thresholds split the data into positive and negative groups.

Depending on how large your data is, this process could take a long time to run. You may want to subsample cells by setting subsample = "yes" and specifying the number of cells by setting num. 

```{r Automated Marker Threshold Calculation}

# Subsample: change to "yes" if you want CytoBatchFlagR to subsample your data to calculate the marker thresholds
# If you set subsample = "yes", the seed and number of cells per batch to downsample to (num) should also be set
# For biomodal detection,  width_cutoff, sep_peaks, dip_cutoff, and min_peak_height_frac can be changed from the default values
# width_cutoff: Minimum allowable peak width (set to exclude spurious narrow peaks)
# sep_peaks: Minimum separation required between peaks
# dip_cutoff: Minimum dip strength (valley) required between peaks 
# min_peak_height_frac: Minimum relative peak height as a fraction of max peak
# For unimodal thresholds, shoulder_frac can be changed
# shoulder_frac: Fraction of peak density height used to define the shoulder
auto_cutoffs <- data.frame(automated_threshold_DF(df = ffdf, 
                                                  markers = markers_1,
                                                  control_list = controls, 
                                                  batch_list = batches,
                                                  batch_colm = "batch", 
                                                  subsample = "yes", 
                                                  seed = 450,
                                                  num = 20000,
                                                  width_cutoff = 0.4,
                                                  sep_peaks = 0.5,
                                                  dip_cutoff = 0.15,
                                                  min_peak_height_frac = 0.008,
                                                  shoulder_frac = 0.05,
                                                  output_dir = output.dir))

```

Next, density plots and biaxial plots can be created to visualize the data and help determine if the automated marker thresholds are sufficient or if they should be overridden. 

Prior to making these plots, you may want to downsample your data because it can be time-consuming to use all cells when your dataset is large. 

There are 4 sampling_type options:
  - "none": No subsampling
- "overall_min": Take the same number of cells equal to the smallest sample size across all samples
- "fixed": Take exactly n_cells cells per sample. If a sample has fewer than n_cells, it takes all available cells for that sample
- "batch_min": For each batch, compute the minimum sample size within that batch. Then for every sample in that batch, take that batch’s minimum count. This equalizes cell counts within each batch.

When sampling_type = "fixed", you must have n_cells set. n_cells should be an integer specifying how many cells to take per sample.

```{r sampling prior to plotting}

# The subsampling done here will be used when making the density and biaxial plots  

# Set sampling type
# Set as "fixed", "overall_min", "batch_min", or "none" 
sampling_type <- "overall_min"  

# This will only be used if "fixed" was chosen for sampling_type
n_cells <- 15000

# Show original number of rows and columns of the cytometry data
print(dim(ffdf))

# Subsample data
ffdf_sampled <- sample_cells(df = ffdf, 
                             sampling_type = sampling_type, 
                             n_cells = n_cells)

# Show post-subsampled number of rows and columns of the cytometry data
print(dim(ffdf_sampled))

```

Now, you can plot the marker expression densities across controls and batches with the automated cutoff shown. This process can be very slow and may take a while to generate density plots, depending on data size.

To further speed up the process, ref_subsampling can be set to "yes", which means the reference will be subsampled. Concurrently, the ref_subsampling_size can be set to a number, specifying number of cells per sample for reference subsampling. The seed can also be set to ensure reproducibility. If ref_subsampling = "no", the reference will contain all cells.

If your data has a large amount of batches, you may want to split the data into multiple plots to improve readability. The batches_per_plot parameter can be used in this case. batches_per_plot indicates the maximum number of batches to include in each plot. For example, if you have 12 batches and batches_per_plot = 5, then for each marker you will have 3 plots (plot 1: batches 1-5, plot 2: batches 6-10, plot 3: batches 11-12). batches_per_plot = NULL is used if you want to include all batches.

Once these plots are outputted, examine the densities to help determine if the automated cutoffs sufficiently split the marker expression values into a negative and positive population. 

```{r Generate marker expression densities with automated marker cutoffs}

# Plot and save densities to pdf
# Axis size, plot width, plot height, output file name, and seed are customizable
write_density_plot_per_marker(marker_list = markers_1, 
                              df = ffdf_sampled, 
                              batch_list = batches,
                              control_list = controls, 
                              auto_cutoffs = auto_cutoffs,
                              batch_colm = "batch", 
                              control_colm = "control",
                              output_dir = output.dir, 
                              wd = 11, 
                              ht = 10, 
                              axis_size = 14,
                              file_name = "marker_expression_densities_original_cutoffs",
                              ref_subsampling = "yes", 
                              samps = sample_ids, 
                              ref_subsampling_size = 20000,
                              seed = 450, 
                              batches_per_plot = NULL)

```

Based on your assessment of the data, you may want to edit some marker threshold values.

You can run the function below to optionally edit and update marker thresholds. Make sure you close the app after downloading a file with the new, edited threshold values.

When choosing a threshold, make sure there is data (cells) both to the right and left of the threshold line. Some downstream functions will not work if there are no cells in the positive or negative population. 

```{r Change automated marker cutoff values and save table, close the app after downloading file}

# Launch interface to update your marker thresholds
editMarkerTable(auto_cutoffs)

# After downloading the file, the new cutoffs are saved and assigned in R as updated_auto_cutoffs.

```

If you want to further examine the new automated cutoffs, you can optionally choose to re-plot marker expression densities across controls and batches with the new automated cutoffs.

```{r OPTIONAL: Re-plot marker expression densities with new marker cutoff values}

# Axis size, plot width, and plot height are customizable
write_density_plot_per_marker(marker_list = markers_1, 
                              df = ffdf_sampled, 
                              batch_list = batches, 
                              control_list = controls, 
                              auto_cutoffs = updated_auto_cutoffs, 
                              batch_colm = "batch", 
                              control_colm = "control", 
                              output_dir = output.dir, 
                              wd = 11, 
                              ht = 10, 
                              axis_size = 14, 
                              file_name = "marker_expression_densities_updated_cutoffs", 
                              ref_subsampling = "yes", 
                              samps = sample_ids, 
                              ref_subsampling_size = 20000,
                              seed = 450, 
                              batches_per_plot = NULL)

```

Next, you can generate biaxial dot plots against a reference marker.

This process can be very slow and may take a while to generate plots, depending on data size.

```{r biaxial dot plots of marker densities against a reference marker}

# Choose a reference marker using the pop-up interface
ref_marker <- referenceMarkerSelection(marker_tbl, 
                                       column_name = "PnS")

# Pick a sampling_type for the biaxial plots: "overall_min" or "batch_min"
# "overall_min": pick the minimum number of cells of any file as sampling size (quicker plot)
# "batch_min": the minimum number of cells of a file in a batch as sample size (very slow) 
# Axis size, plot width, and plot height are customizable
draw_biaxial_dotplots(df = ffdf_sampled, 
                      ref_marker = ref_marker, 
                      marker_list = markers_1, 
                      control_list = controls, 
                      batch_list = batches, 
                      batch_col_name = "batch", 
                      control_col_name = "control", 
                      samps = sample_ids, 
                      auto_cutoffs = updated_auto_cutoffs, 
                      wd = 12, 
                      ht = 11, 
                      axis_size = 18, 
                      output_dir = output.dir)

```

Using the thresholds, get the negative population (-MFI), positive population (+MFI), and percent positive (%pos) cells for all markers and controls.

```{r Get negative populations, positive populations, and percent positive cells of all markers and all controls}

# -MFI
nMFIdf <- data.frame(neg_mfi_df_all(df = ffdf, 
                                    markers = markers_1, 
                                    cutf = updated_auto_cutoffs, 
                                    sample_col_name = "control", 
                                    batch_col_name = "batch", 
                                    min_cells = TRUE))

# +MFI
pMFIdf <- data.frame(pos_mfi_df_all(df = ffdf, 
                                    markers = markers_1, 
                                    cutf = updated_auto_cutoffs, 
                                    sample_col_name = "control", 
                                    batch_col_name = "batch", 
                                    min_cells = TRUE))

# %pos
posdf <- data.frame(percent_pos_df_all(df = ffdf, 
                                       markers = markers_1, 
                                       cutf = updated_auto_cutoffs, 
                                       sample_col_name = "control", 
                                       batch_col_name = "batch"))
```

Now, you can generate a dataframe that contains flags generated from all 3 IQR metrics above (-MFI, +MFI, and %pos).

```{r Generate flags of IQR assessment metrics to find problem batches and markers}
iqrdf <- iqr_dataframe(neg_df = nMFIdf, 
                       pos_df = pMFIdf, 
                       percent_pos_df = posdf, 
                       markers = markers_1, 
                       sample_col_name = "control", 
                       batch_col_name = "batch", 
                       output_dir = output.dir)

# Optional: you can change the names of controls to 1, 2, 3, 4, etc.
control_labels <- as.character(seq(1,length(controls)))

# Assign control sample name to labels
names(control_labels) <- controls

```

The resulting data can be visualized. The flags generated by the IQR-based metrics are shown in a boxplot. These flags are marked with the name of that batch next to the flagged point. In contrast, a point without a label indicates it was not flagged.

The boxplots below have free axes, meaning the axes will change with each boxplot depending on the underlying data. 

Seed can be set to ensure the jitter pattern (offset location of the points) in the plot is the same each time. If you want the jitter to be random each time you run the function, set seed = NULL.

```{r Generate boxplot of flagged batches for each marker (variable axes)}

# If using different labels for controls, use ctrl_labs = control_labels, 
# Otherwise, use ctrl_labs = controls while generating the IQR boxplots below

# Plot width, plot height, and seed are customizable

# -MFI
# Boxplots with flags 
generate_IQR_metric_boxplots(iqr.plt = iqrdf, 
                             type = "-MFI", 
                             markers = markers_1,
                             ctrl_labs = controls, 
                             colours = batchColours, 
                             batch_list = batches, 
                             control_list = controls, 
                             output_dir = output.dir, 
                             width = 11, 
                             height = 10,
                             seed = 450)

# +MFI
# Boxplots with flags
generate_IQR_metric_boxplots(iqr.plt = iqrdf, 
                             type = "+MFI", 
                             markers = markers_1, 
                             ctrl_labs = controls, 
                             colours = batchColours,
                             batch_list = batches, 
                             control_list = controls, 
                             output_dir = output.dir, 
                             width = 11, 
                             height = 10,
                             seed = 450)

# %pos
# Boxplots with flags
generate_IQR_metric_boxplots(iqr.plt = iqrdf, 
                             type = "%pos", 
                             markers = markers_1,
                             ctrl_labs = controls, 
                             colours = batchColours, 
                             batch_list = batches, 
                             control_list = controls, 
                             output_dir = output.dir, 
                             width = 11, 
                             height = 10,
                             seed = 450)

```

The boxplots below have fixed axes, meaning the axes are set to be the same across all boxplots per metric. This is done to have a standard comparison with the same axes across all the markers.

Seed can be set to ensure the jitter pattern (offset location of the points) in the plot is the same each time. If you want the jitter to be random each time you run the function, set seed = NULL.

```{r Generate boxplot of flagged batches for each marker (fixed axes)}

# If using different labels for controls, use ctrl_labs = control_labels, 
# Otherwise, use ctrl_labs = controls while generating the IQR boxplots below

# Plot width, plot height, and seed are customizable
# y_limits can be set at "auto", which sets the minimum and maximum respectively as the minimum and maximum values across controls and markers.
# Alternatively, these values can be set with c(min, max). For example, c(0, 10) would set the minimum as 0 and the maximum as 10 across all markers for that metric. 

# -MFI
# Boxplots with flags 
generate_fixed_IQR_metric_boxplots(iqr.plt = iqrdf, 
                                   type = "-MFI", 
                                   markers = markers_1, 
                                   colours = batchColours, 
                                   control_list = controls, 
                                   batch_list = batches, 
                                   output_dir = output.dir, 
                                   width = 11, 
                                   height = 10,
                                   ctrl_labs = controls,
                                   y_limits = "auto",
                                   seed = 450)

# +MFI
# Boxplots with flags 
generate_fixed_IQR_metric_boxplots(iqr.plt = iqrdf, 
                                   type = "+MFI", 
                                   markers = markers_1, 
                                   colours = batchColours, 
                                   control_list = controls, 
                                   batch_list = batches, 
                                   output_dir = output.dir, 
                                   width = 11, 
                                   height = 10,
                                   ctrl_labs = controls,
                                   y_limits = "auto",
                                   seed = 450)

# %pos
# Boxplots with flags 
generate_fixed_IQR_metric_boxplots(iqr.plt = iqrdf, 
                                   type = "%pos", 
                                   markers = markers_1, 
                                   colours = batchColours, 
                                   control_list = controls, 
                                   batch_list = batches, 
                                   output_dir = output.dir, 
                                   width = 11, 
                                   height = 10, 
                                   ctrl_labs = controls,
                                   y_limits = "auto",
                                   seed = 450)

```

Lastly, you may want to remove some objects that are loaded into R to save space before moving on to the next step.

```{r remove objects}

rm(auto_cutoffs)
rm(updated_auto_cutoffs)
rm(ffdf_sampled)
rm(nMFIdf)
rm(pMFIdf)
rm(posdf)

```