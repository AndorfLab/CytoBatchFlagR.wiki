First, make sure you have downloaded the CytoBatchFlagR tool (see the 'Download' section in the [README](https://github.com/AndorfLab/CytoBatchFlagR#Download)).

Before running this tool, please ensure that all required R packages are installed and available in your environment.

```{r Install required CRAN packages}

# Load this function to check for missing packages and install them
source("package_installer.R")

# Packages needed
requiredPackages <- c("dplyr","scales","tidyr","reshape2","readr",
                    "matrixStats","readxl","ggplot2","ggpubr",
                    "ggridges","MASS","RColorBrewer","cowplot",
                    "ggrepel","emdist","circlize","gridExtra","stats",
                    "LaplacesDemon","pheatmap","umap","progress","crayon",
                    "patchwork","ggpmisc","viridis","tidyverse","shiny",
                    "shinyjs","DT","bslib","shinyjs","cluster","rstudioapi",
                    "grid","shinycssloaders","shinyWidgets")
# Install
package_installer(requiredPackages)

# Check if the packages can be loaded
lapply(requiredPackages, require, character.only = TRUE)

```

If you haven't done so already, install Bioconductor Manager.

```{r Optional: install BioConductor package manager}

# From Bioconductor, install Bioconductor Manager (BiocManager) and then install Bioconductor packages ("https://www.bioconductor.org/install/")

checkBiocManager_install()

```

Next, install the Bioconductor packages.

```{r Install required BioConductor packages}

# Packages needed
required_BioconductorPackages<-c("flowCore","FlowSOM","ComplexHeatmap","limma","ConsensusClusterPlus")

# Install
BioC_package_installer(required_BioconductorPackages)

# Check if the packages can be loaded
lapply(required_BioconductorPackages, require, character.only = TRUE)

```

Once packages are installed, load the libraries into R.

```{r Load all packages}

suppressPackageStartupMessages(library(dplyr))
suppressPackageStartupMessages(library(scales))
suppressPackageStartupMessages(library(tidyr))
suppressPackageStartupMessages(library(reshape2))
suppressPackageStartupMessages(library(readxl))
suppressPackageStartupMessages(library(readr))
suppressPackageStartupMessages(library(matrixStats))
suppressPackageStartupMessages(library(ggplot2))
suppressPackageStartupMessages(library(ggpubr))
suppressPackageStartupMessages(library(ggridges))
suppressPackageStartupMessages(library(MASS))
suppressPackageStartupMessages(library(RColorBrewer))
suppressPackageStartupMessages(library(cowplot))
suppressPackageStartupMessages(library(limma))
suppressPackageStartupMessages(library(ggrepel))
suppressPackageStartupMessages(library(emdist))
suppressPackageStartupMessages(library(circlize))
suppressPackageStartupMessages(library(gridExtra))
suppressPackageStartupMessages(library(LaplacesDemon))
suppressPackageStartupMessages(library(tidyverse))
suppressPackageStartupMessages(library(ComplexHeatmap))
suppressPackageStartupMessages(library(flowCore))
suppressPackageStartupMessages(library(FlowSOM))
suppressPackageStartupMessages(library(ConsensusClusterPlus))
suppressPackageStartupMessages(library(pheatmap))
suppressPackageStartupMessages(library(umap))
suppressPackageStartupMessages(library(stats))
suppressPackageStartupMessages(library(progress))
suppressPackageStartupMessages(library(crayon))
suppressPackageStartupMessages(library(cluster))
suppressPackageStartupMessages(library(patchwork))
suppressPackageStartupMessages(library(ggpmisc))
suppressPackageStartupMessages(library(viridis))
suppressPackageStartupMessages(library(shiny))
suppressPackageStartupMessages(library(shinyjs))
suppressPackageStartupMessages(library(shinyWidgets))
suppressPackageStartupMessages(library(shinycssloaders))
suppressPackageStartupMessages(library(bslib))
suppressPackageStartupMessages(library(DT))
suppressPackageStartupMessages(library(rstudioapi))
suppressPackageStartupMessages(library(grid))

```

Save the following R files that contain the CytoBatchFlagR functions in the **same folder** where this RMD file exists.              

Using *source()* allows you to read in the R functions that make up CytoBatchFlagR.

```{r CytoBatchFlagR functions: make sure you use the file path to where these files are stored}

# You may have to set the path that contains this Rmd file and the R files below. Example: 
# setwd("C:/your/path/here/CytoBatchFlagR")

source("CytoBatchFlagR_functions.R")
source("auto_threshold_func.R")
source("auto_threshold_func_cytof.R")
source("editMarkerTable.R")
source("generate_marker_expression_densities.R")
source("selectMarkerList.R")
source("referenceMarkerSelection.R")

```