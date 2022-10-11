## Intro

The scenario comparison tool allows you to quickly generate maps and reports that show differences between two previously-run scenarios. With the model flowchart open, find the tool in the TRMG2 dropdown menu:

![image](https://user-images.githubusercontent.com/10221750/195120207-3a5be1cd-ea1a-4c07-b9ff-28a3f98b00bb.png)

The dialog box will ask you to select the two scenario folders you want to compare. The subarea polygon layer is optional, but if included, it will be added to maps and several reports will be calculated for the subarea as well as the entire model region.

![image](https://user-images.githubusercontent.com/10221750/195120763-7aaa9840-f6a4-424c-b5db-11a3ead65913.png)

## Outputs

All outputs are stored in the "New Scenario" folder you selected in a new subfolder called "comparison_outputs". This output folder is created automatically.

![image](https://user-images.githubusercontent.com/10221750/195121434-7e0e44fb-793d-4e8b-af27-6fa329db3922.png)

In that folder are two subfolders.

![image](https://user-images.githubusercontent.com/10221750/195121959-027e1fbb-71b7-400d-8830-879826e655a9.png)

The folder "maps" contains a number of maps showing the differences of various metrics like input SE data and output link-level metrics.

![image](https://user-images.githubusercontent.com/10221750/195123840-a910e57c-d610-4c2e-aa9e-50c7a5885b6a.png)

The folder "output" is designed to mimic the scenario output folder. For example, the SE Data table is in output/sedata. There is the raw difference table as well as summary tables for the region (and optionally the subarea).

![image](https://user-images.githubusercontent.com/10221750/195123527-a6800431-e0cf-4cd4-88a0-d36565310c2a.png)

This organizational structure was adopted to allow for additional difference metrics/tables to be built over time. Any model output file could be added to the comparison tool in the future, and this way, it will always have an exact location in the "comparison_outputs" folder.

