
An example spectral flow cytometry dataset is available on [Zenodo](https://zenodo.org/records/18275173). This mock dataset contains 8 batches with 2 controls across the batches. This data was selected to show potential batch effects and to highlight key features of the application while keeping runtime and complexity low. Its primary purpose is to help users quickly become familiar with the tool and explore how batch effects can be identified and visualized. 

The functions and parameter settings described in this Wiki and the accompanying R Markdown file are broadly configured to run with this example dataset. However, these settings should not be interpreted as optimal or universally applicable. Users are strongly encouraged to experiment with different parameters to better understand the tool’s behavior and adapt it to their specific use cases. For instance, marker selection, the number of subsampled cells, threshold values, and the number of clusters can all be adjusted to explore how these choices influence batch effect detection.

When analyzing your own data, be sure to modify parameters as needed to reflect your experimental design, panel composition, and data characteristics.

