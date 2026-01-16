
Once Steps 2, 3, and 5 are completed, all IQR-based, EMD-based, and cluster-based flags have been generated. As a result, an overall summary of flags from all assessments can be created.

***

The following function creates a heatmap depicting all flags. This conveys the same information from Step 4, with the addition of the clustering results.

This plot is ranked by most to least flagged batches and markers across metrics. Flagged boxes appear in red, non-flagged boxes in grey, and NA values are shown in white.

If your data has a large amount of markers and/or batches, you may want to split the data into multiple plots to improve readability. The markers_per_plot and batches_per_plot parameters can be used in these cases. 

markers_per_plot and batches_per_plot indicate the maximum number of markers and batches to include in each plot, respectively. For example if you set markers_per_plot = 20 and the panel includes 49 markers, then 3 images will be created. Plot 1 and 2 will have 20 markers each and Plot 3 will have 9 markers. If you set them at NULL, then all markers/batches will be included in the outputted plot. 

Additionally, min_batch_effect can be used to filter out batch-control combinations that contain few flags. A value of 0 means no filtering. Every flagged batch, even with very small effect sizes, will be shown. A value of 3 means all batch-controls that have less than 3 flags are removed. This can be done to focus the heatmap on batch-controls that have increased risk of batch effects. Likewise, min_marker_effect can be used to filter out markers in the same manner. A value of 5 would mean markers with less than 5 flags across the IQR-based and EMD-based metrics are filtered out. 

```{r Ranked, summarized heatmap of all assessment metrics}

# Large heatmap with all the flags
generate_ranked_flagged_hmap_all(emd_df = emdf,
                                 iqr_df = iqrdf,
                                 cluster_df = filter_df, 
                                 cell_cluster_vector = cell_cluster_vector,
                                 set_threshold1 = set_threshold1,
                                 set_threshold2 = set_threshold2,
                                 batch_list = batches, 
                                 controls = controls, 
                                 markers = markers_1,
                                 batch_cols = batchColours, 
                                 output_dir = output.dir,
                                 markers_per_plot = NULL,
                                 batches_per_plot = NULL,
                                 min_batch_effect = 0,
                                 min_marker_effect = 0) 

```

All finished! The outputted metrics and figures should provide you with a comprehensive assessment of your dataset. Now you can determine the right solution to correct for these potential batch effects. It may be best to exclude potential problematic batches or markers altogether from your downstream analysis. Alternatively, you can apply a suitable batch normalization algorithm to your data.