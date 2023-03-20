## Installation
The reporting toolbox is embedded in the G2. No more installation required.

## Running the utilities
The user can run these Utilities after one or two model runs are complete. These tools are located under the “TRMG2” menu that appears after the model is opened in TransCAD. Click “TRMG2” on the menu bar and select, “Utilities.” All tools can be called from there.


# Highway Analysis

## Desire lines

This tool facilitates the creation of desire line maps that are easy to
interpret. Desire line maps that show all trips between all zones are difficult
to use to find meaningful patterns. This tool helps isolate flows to/from
specific zones or districts and uses aggregation to improve map readability.

- Using the Tool

  - Find it in the TRMG2 drop down menu: 
  TRMG2 -> Utilities -> Highway Analysis -> Desire Lines

  ![UI](images/desire_lines/pic1.png)

- Input
  - Origin or Destination
    - Whether you want to see flows to or from the zones you select.
  - Aggregation
    - Whether you want the zones you select to be aggregated to a district or
    remain separate zones.
  - Create Selection Set
    - This opens a map to let you select the zone(s) of interest.
  - Time of Day
    - Used to select which time period to view.
  - Mode
    - Used to select which mode of trips to view.

As you select options, the tool will assist you by generating help text in the
right window. This is a good way to ensure that the options you have chosen
will give you the results you want.

![UI](images/desire_lines/pic2.png)

- Output
  - A map with trip flows represented by desire lines.

## Fixed OD assignment

A common use of the model is to measure a small change to the roadway
transportation network. In these cases, a full model run is often not required.
Instead, TRMG2 lets you point to an already-completed scenario as the source of
converged travel demand. This is done using the Fixed OD Assignment utility.

- When not to use this tool

  - Changes in land use require a full model run to predict the demand for new
  persons.
  - Changes in the transit network require a new model run to update modal
  choices.
  - Large changes in the roadway network (that might affect destination choice
  decisions) require a full model run. For example, a new alternative with many
  new projects included.

- Create a new scenario

  Create a new scenario following the 
  [[scenario creation guide|Scenario-Creation]]. This scenario should look almost 
  the same as a scenario you have already fully run, but it may have an extra
  project included or you might make manual changes in the roadway network after
  the automated creation.

- Using the tool

  - Find it in the TRMG2 drop down menu:

    TRMG2 -> Utilities -> Fixed OD Assignment

    ![UI](images/fixed_od_assignment/ui.png)

  - Use the browse button and select a scenario that has been run through the full
    model.
  - Use the flowchart's dropdown menu to make your newly-created scenario active.
  - Press 'Run'.

- What the tool does

  - Initial Processing (including calculation of capacities and .net creation)
  - Copies the assignment matrices from your completed scenario
  - Runs roadway assignment
  - Runs relevant summaries

  New roadway map summaries are created along with summary tables. These can be
  used to measure and observe the impact of the project.

# Scenario comparison tools

## Scenario comparison

The scenario comparison tool allows you to quickly generate maps and reports that show differences between two previously-run scenarios. With the model flowchart open, find the tool in the TRMG2 dropdown menu:

![image](https://user-images.githubusercontent.com/10221750/195120207-3a5be1cd-ea1a-4c07-b9ff-28a3f98b00bb.png)

The dialog box will ask you to select the two scenario folders you want to compare. The subarea polygon layer is optional, but if included, it will be added to maps and several reports will be calculated for the subarea as well as the entire model region.

![image](https://user-images.githubusercontent.com/10221750/195120763-7aaa9840-f6a4-424c-b5db-11a3ead65913.png)

- Outputs

  All outputs are stored in the "New Scenario" folder you selected in a new subfolder called "comparison_outputs". This output folder is created 
  automatically.

  ![image](https://user-images.githubusercontent.com/10221750/195121434-7e0e44fb-793d-4e8b-af27-6fa329db3922.png)

  In that folder are two subfolders.

  ![image](https://user-images.githubusercontent.com/10221750/195121959-027e1fbb-71b7-400d-8830-879826e655a9.png)

  The folder "maps" contains a number of maps showing the differences of various metrics like input SE data and output link-level metrics.

  ![image](https://user-images.githubusercontent.com/10221750/195123840-a910e57c-d610-4c2e-aa9e-50c7a5885b6a.png)

  The folder "output" is designed to mimic the scenario output folder. For example, the SE Data table is in output/sedata. There is the raw difference 
  table as well as summary tables for the region (and optionally the subarea).

  ![image](https://user-images.githubusercontent.com/10221750/195123527-a6800431-e0cf-4cd4-88a0-d36565310c2a.png)

  This organizational structure was adopted to allow for additional difference metrics/tables to be built over time. Any model output file could be 
  added to the comparison tool in the future, and this way, it will always have an exact location in the "comparison_outputs" folder.

# Input data processing tools

## Diff tool

This tool is used to track changes between two link layers. It tracks both
spatial and attribute changes. After selecting the base and new link layers, two
maps will be created highlighting these differences.

Note: fields are added to the new link layer to track attribute changes

- Using the Tool

  Find it in the TRMG2 drop down menu:

  TRMG2 -> Utilities -> Diff Tool

  ![UI](images/diff_tool/ui.png)

- Input

  - Old/Base DBD: The original/modified layer. This will displayed in the left
    map and any links deleted in the 'New DBD' will be highlighted.
  - New DBD: This is the link layer that has been modified. It will be shown in
    the right map, and any attribute or spatial changes will be highlighted.

- Output

  Two maps with selection sets created to identify where changes have taken place.
  Note that the 'New DBD' is modified by having additional fields added. Existing
  fields are not modified.

## Merge line layers

The master link layer is managed jointly by DCHC MPO and CAMPO. This often
requires them to make edits at the same time. This tool makes it easier to merge
those disparate edits back together.

- Using the Tool

  Find it in the TRMG2 drop down menu:

  TRMG2 -> Utilities -> Merge Tool

  ![UI](images/merge_tool/ui.png)

- Input

  - Original Layer: The link layer to update.
  - New Layer: the layer that contains updated links.
  - Polygon layer: defines a subarea of the link layer to update. DCHC and CAMPO
    layers are provided for convenience, but any custom polygon can be used, as
    well.
  - Create Map: optional button. Creates a map of all three layers to assist in
    review before performing the merge.

  If you are unsure of the extent of the changes between two layers, you can use
  the diff tool to highlight differences (TRMG2 -> Utilities -> Diff Tool).

- Output

  None of the input files are modified. Instead, a new geographic file is created
  in a "merge_tool" folder in the same directory as the original layer. Review
  the results before deciding to replace the original link layer.

## Update SE data

For some applications, a modeler may want to increase the employment or housing
in several zones while maintaining the county-level totals. This tool facilitates
that use case by adjusting all non-modified zones to maintain the original
totals.

- Using the Tool

  Find it in the TRMG2 drop down menu:

  TRMG2 -> Utilities -> Update SE Data

  ![UI](images/se_update_tool/ui.png)

- Input

  - Original SE: The original SE data file. This is used to calculate county
    control totals. It is not modified by the tool.
  - New SE: New SE data where some zones have been modified. It is modified by the tool.
  - Base SE: Optional argument. If provided, only the growth since the base year
    is modified (no zone will have less than base year se data).
  - TAZ Layer: Defaults to the master TAZ layer. The TAZ layer is not modified,
    and is only used to lookup the county for each zone.
  - Update: Performs the adjustment.

  The following fields will be identified and adjusted by the tool as needed:
    - HH
    - HH_POP
    - Employment fields

- Output

  The 'New SE' file is modified by the tool to preserve county-level totals.

- Notes

  Make sure there are no negative values after running this tool. If negative values are 
  found, manually change these to zeros. This will be fixed in the next model version.
