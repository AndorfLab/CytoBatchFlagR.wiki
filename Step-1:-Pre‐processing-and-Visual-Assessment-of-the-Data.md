
This step walks the user through reading in their data, transforming control samples (FCS files), and creating various plots (a MDS, UMAP, and bar plot) for initial data analysis.

***

First, select the folder that contains the FCS files, FCS metadata file, and marker information file. Make sure this folder is unzipped.

For more information about the format these files should be in, please go to the beginning of this Wiki: https://github.com/AndorfLab/CytoBatchFlagR/wiki/Wiki#required-input-files

```{r Set directory to read files}

# Folder where CytoBatchFlagR and related files are stored
work.dir <- getwd() 

# Folder where all FCS files, marker information file, and FCS metadata file are stored
data.dir <- rstudioapi::selectDirectory(caption = "Select FCS file folder", 
                                      label = "Select", 
                                      path = getActiveProject()) 

```

Load in the FCS metadata file and marker information file.

```{r Load fcs metadata file, marker information file}

# Read FCS metadata/information file
fcs.info <- data.frame(readr::read_delim(file.path(data.dir,"fcs_file_info.csv"))) 

# Read the marker and fluorophore/metal tag information file
marker_tbl <- data.frame(readr::read_delim(file.path(data.dir, "panel_markers.csv" ))) 
# Replace "-" with "."
marker_tbl$PnS <- gsub("-", ".", marker_tbl$PnS)

# Store the tag and marker lists, as well as their column names
tag_list <- marker_tbl[,"PnN"]
markers <- marker_tbl[,"PnS"]

# Replace "-" with "."
markers <- gsub("-", ".", markers)

```

Next, set the output directory. All outputted files and plots will go here. If using the code below, this directory will be made within the same directory this Rmd file is currently located.

```{r Set up output directory}

# Name of output directory - it will include the date/time this line is run
output.dir <- file.path(paste0("output_", format(Sys.time(), "%Y.%m.%d_%H%M%S")))

# This is the folder where your outputs are stored
dir.create(output.dir, recursive = TRUE, showWarnings = FALSE) 

```

Here, you should transform the data if you haven't already done so. This tool contains a function for the data to be transformed with an arcsinh function.

For the arcsinh transformation, you must set a cofactor. Cofactors commonly used in the field are:
  - Mass Cytometry (CyTOF) datasets: 5 
- Conventional Flow Cytometry datasets: 150
- Spectral Flow Cytometry datasets: 6000

```{r Set up transformation type and transform data in FCS files, echo=FALSE}

# Create a transformed dataframe of all FCS files
transformation_class <- "arcsinh" 

# Set a cofactor for arcsinh transformation
cf <- 6000

# Transform
ffdf <- create_transformed_dataframe_function(transformation_class = transformation_class, 
                                              cf = cf, 
                                              fcs_info = fcs.info, 
                                              tag_list = tag_list, 
                                              marker_list = markers, 
                                              marker_tbl = marker_tbl,
                                              tag_colm = "PnN", 
                                              marker_colm = "PnS",
                                              output_dir = output.dir, 
                                              file_dir = data.dir)

```

Set the names of the controls, batches, and sample IDs. If this is in the uploaded FCS information file, you can read that in with the code below. 

```{r names}
# Control names
controls <- as.character(unique(fcs.info$control)) 

# Batch names
batches <- as.character(unique(fcs.info$batch)) 

# Sample ID names
sample_ids <- as.character(unique(fcs.info$sample_id))

```

Now, plots can be created as an initial visual assessment of the data. 

The code below will create 3 plots:
- Plot 1 shows the number of cells per sample
- Plot 2 is an MDS plot
- Plot 3 is an UMAP plot

```{r Primary visual assessments}

# Plot 1: number of cells per sample
# Axis size, plot width, and plot height are customizable
generate_number_of_cells_plot(df = ffdf, 
                              batch_colm = "batch", 
                              control_colm = "control", 
                              batch_list = batches, 
                              control_list = controls, 
                              output_dir = output.dir, 
                              axis_size = 20, 
                              width = 11.5, 
                              height = 8)

# Plot 2: MDS plot across samples 
# Axis size, plot width, and plot height are customizable
generate_MDS_plot(df = ffdf, 
                  batch_colm = "batch", 
                  control_colm = "control",
                  marker_list = markers, 
                  sample_colours = sample_colours, 
                  output_dir = output.dir, 
                  axis_size = 24, 
                  width = 12, 
                  height = 12)

# Plot 3: UMAP of controls annotated by batch colors
# Axis size, plot width, and plot height are customizable
generate_UMAP(df = ffdf, 
              batch_colm = "batch", 
              control_colm = "control", 
              marker_list = markers, 
              batch_list = batches, 
              control_list = controls, 
              sample_ids = sample_ids, 
              batch_colours = batchColours, 
              output_dir = output.dir, 
              axis_size = 24, 
              width = 12, 
              height = 12)

```

Finally, select the markers you want to use for the IQR-based and EMD-based assessments. Once the markers are selected, click 'Done'.

```{r select markers}

# Use this interface to select markers you want to use for the IQR-based assessment
markers_1 <- selectMarkerList(marker_tbl, 
                              column_name = "PnS")


```