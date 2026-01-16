
This section explains the required input files for the tool. Please ensure all files are placed in the same directory. 

## Marker Panel File

This marker panel file should be a TSV, TXT, or CSV file (called `panel_markers.tsv`,`panel_markers.txt` or `panel_markers.csv`). It should contain the following columns:   

1. Marker names [Called "PnS"]

2. Metal/fluorophore names [Called "PnN"]

Please ensure that the marker and metal/fluorophore names match the ones present in the FCS files. CytoBatchFlagR will not be able to detect them before transformation if they do not match. If your marker and fluorophore/metal names are switched, consider installing the [cytutils R package](https://github.com/ismms-himc/cytutils) to rename them in your FCS files before transformation with CytoBatchFlagR.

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
The tool requires a folder/directory with all FCS files that will be assessed with CytoBatchFlagR. 


Example folder structure:

<img width="383" height="260" alt="image" src="https://github.com/user-attachments/assets/9c0d9f65-0b1b-43c1-8e9c-e7cc06175f8b" />

