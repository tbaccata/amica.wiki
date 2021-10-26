## Inspecting previously analyzed output

If you just want to try out the software select the 'Load in example' option 
and press 'Upload'. After the upload the QC -, Diff. abundance - and Compare 
amica data sets - tabs open in the main tab bar.

If you want to (re-)inspect previously analyzed amica output you can just upload 
the amica_protein_groups.tsv file together with the experimental design and
after pressing the 'Upload' button you can also inspect the aforementioned tabs.

## Analyzing a data set
Automatically recognized input files are MaxQuant's 'proteinGroups.txt' file and 
FragPipe's 'combined_proteins.txt' file, however you can also upload a generic 
tab-separated format which can easily be processed by the addition of a file 
that maps relevant search engine-specific columns to a standard format.

           

After uploading all required files and pressing the 'Upload' button 
a new field becomes accessible which allows for changing analysis parameters:
[[https://github.com/tbaccata/amica/blob/master/amica/www/input_tutorial/advanced.png|alt=colorinput]]




### Accepted formats

#### amica format

| Variable name | Column name or prefix | Description | Mandatory |
| ------------- | ------------- | ------------- | ------------- |
|  Protein ID | Majority.protein.IDs  |  unique identifier  |  yes  |
|  Gene name | Gene.names  |   |  yes  |
|  LFQ intensity prefix | LFQIntensity_  |  MaxQuants (MQs) 'LFQ intensity' columns  |  no  |
|  Imputed intensity prefix | ImputedIntensity_  |  Imputed (and potentially re-normalized) intensities  |  yes  |
|  razor unique count | razorUniqueCount  |  MQs 'razor+unique count' column  |  no  |
|  razor unique prefix | razorUniqueCount  |  MQs 'razor+unique count' column per sample  |  no  |
|  p-value prefix | P.Value_ | e.g `P.Value_group1__vs__group2` | no |
|  adj. p-value prefix | adj.P.Val_ | e.g `adj.P.Val_group1__vs__group2` | no |
|  Log2 fold change prefix | logFC_ | e.g `logFC_group1__vs__group2` | yes |
|  avg. expression prefix | AveExpr_ | e.g `AveExp_group1__vs__group2` | no |
|  comparison infix | `__vs__` | see below | yes |
|  Quantified column | quantified | see below | yes |
|  Potential contaminant column | Potential.contaminant | MQs Potential.contaminants column | no |


* IntensityPrefix, ImputedIntensityPrefix and abundancePrefix columns 
are log2 transformed, all 0s need to be converted to NANs. 
No INF values allowed. amica searches for all Intensity prefixes in 
the column names, if you want to provide more than the dafalt intensities.
However, all intensity prefixes must have the same number of samples in 
order to get processed.
* ImputedIntensityPrefix should only contain filtered, 
imputed and normalized values
* Quantified column: All proteins passing filter by valid values, spectraCount and 
razorUniqueCount thresholds that have been quantified are set to "+" in 
this column. Otherwise no value ("") is written in the
column
comparisonInfix: The infix is important to retrieve the group ids 
from a group comparison (e.g for downstream visualizations like heatmaps). 
The groups before and after the ``__vs__`` infix need to match with groups 
defined in the uploaded experimental design.
razorUniqueCount is a column, razorUniquePrefix is the prefix to the 
count per sample, but they may very well have the same value 
(just like in MaxQuant’s proteinGroups.txt)
Proteins inferred from reverse hits and peptides ”only identified by 
site modifications” are not to be written into amica’s output. 
Additional columns can be added in the future but are at the
moment not considered when uploaded.

#### MaxQuant
#### FragPipe
#### Design

The design file has two columns: **samples** and **groups**. The sample names in the samples column need to match 
the column names of the input file in the order of the input file.

| groups  | samples |
| ------------- | ------------- |
| group1  | group1_sample_1  |
| group1  | group1_sample_2  |
| group1  | group1_sample_3  |
| group2  | group2_sample_1  |
| group2  | group2_sample_2  |
| group2  | group2_sample_3  |
| group3  | group3_sample_1  |
| group3  | group3_sample_2  |
| group3  | group3_sample_3  |

#### Contrast matrix
The contrast matrix tells amica which group comparisons to perform. The column names of
this file can be freely chosen, but column names must be provided. For each row in this file the
comparison group1-group2 is performed. If one wants to change the sign of the fold changes the
position of the groups needs to be switched in the file (e.g group2-group1 instead of group1-group2


| group1  | group2 |
| ------------- | ------------- |
| group1  | group2  |
| group1  | group3  |
| group2  | group3  |

#### Custom tab-delimited input

#### Specification file

The specification file needs to be uploaded if a custom tab-delimited file is analyzed. The file has two columns, Variable and Pattern, these are used to change the prefixes (or post-fixes) to identify the relevant columns in your data.

Following columns can be parsed:

Variable  |  Pattern  |  Mandatory  |
| ------------- | ------------- | ------------- |
|  proteinId  |  ...  |  yes  |
|  geneName  |  ...  |  yes  |
|  intensityPrefix  |  ...  |  yes  |
|  abundancePrefix  |  ...  |  no  |
|  razorUniqueCount  |  ...  |  no  |
|  razorUniquePrefix  |  ...  |  no  |
|  spectraCount  |  ...  |  no  |
|  contaminantCol  |  ...  |  no  |

The proteinId column must only contain unique entries.
If razorUnique count is missing some functionality will be lost (DEqMS).
It is important that the provided intensities are not log2-transformed.
An example format is provided in the examples.zip file
The specification file needs to be uploaded if a custom tab-delimited file is analyzed.
The file has two columns, Variable and Pattern, these are used to change the prefixes (or post-
fixes) to identify the relevant columns in your data.

An example `specification file` is provided here (the corresponding custom file can be downloaded in amica Input tab or from the file examples.zip):

Variable  |  Pattern  |  
| ------------- | ------------- |
|  proteinId  |  Majority.protein.IDs  |  
|  geneName  |  Gene.names  |  
|  spectraCount  |  spectraCount  |  
|  razorUniqueCount  |  razorUniqueCount  |  
|  razorUniqueCountPrefix  |  razorUniqueCount_  |  
|  abundancePrefix  |  iBAQ  |  
|  intensityPrefix  |  LFQIntensity_  |  
|  contaminantCol  |  Potential.contaminant  |


## Change colors and factors

One property that can be changed in the 'Input' tab are the colors for 
all upcoming plots. Press on 'Choose colors' to toggle the color selection 
that is separated into different categories, depending on which plots 
are outputted. The selected colors propagate to all subsequent visualizations 
(e.g groups from the exp. design will always have the same color in a plot legend.)

[[https://github.com/tbaccata/amica/blob/master/amica/www/input_tutorial/colorsOrderInput.png|alt=colorinput]]
