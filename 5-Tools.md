# Diff Tool
## Intro

This tool is used to track changes between two link layers. It tracks both
spatial and attribute changes. After selecting the base and new link layers, two
maps will be created highlighting these differences.

Note: fields are added to the new link layer to track attribute changes

## Using the Tool

Find it in the TRMG2 drop down menu:

TRMG2 -> Utilities -> Diff Tool

![UI](images/diff_tool/ui.png)

### Input

- Old/Base DBD: The original/modified layer. This will displayed in the left
  map and any links deleted in the 'New DBD' will be highlighted.
- New DBD: This is the link layer that has been modified. It will be shown in
  the right map, and any attribute or spatial changes will be highlighted.

### Output

Two maps with selection sets created to identify where changes have taken place.
Note that the 'New DBD' is modified by having additional fields added. Existing
fields are not modified.

# Fixed OD Assignment
## Intro

A common use of the model is to measure a small change to the roadway
transportation network. In these cases, a full model run is often not required.
Instead, TRMG2 lets you point to an already-completed scenario as the source of
converged travel demand. This is done using the Fixed OD Assignment utility.

## When not to use this tool

- Changes in land use require a full model run to predict the demand for new
  persons.
- Changes in the transit network require a new model run to update modal
  choices.
- Large changes in the roadway network (that might affect destination choice
  decisions) require a full model run. For example, a new alternative with many
  new projects included.

## Create a new scenario

Create a new scenario following the 
[[scenario creation guide|Scenario-Creation]]. This scenario should look almost 
the same as a scenario you have already fully run, but it may have an extra
project included or you might make manual changes in the roadway network after
the automated creation.

## Using the tool

Find it in the TRMG2 drop down menu:

TRMG2 -> Utilities -> Fixed OD Assignment

![UI](images/fixed_od_assignment/ui.png)

- Use the browse button and select a scenario that has been run through the full
  model.
- Use the flowchart's dropdown menu to make your newly-created scenario active.
- Press 'Run'.

## What the tool does

- Initial Processing (including calculation of capacities and .net creation)
- Copies the assignment matrices from your completed scenario
- Runs roadway assignment
- Runs relevant summaries

New roadway map summaries are created along with summary tables. These can be
used to measure and observe the impact of the project.

# Merge Tool
## Intro

The master link layer is managed jointly by DCHC MPO and CAMPO. This often
requires them to make edits at the same time. This tool makes it easier to merge
those disparate edits back together.

## Using the Tool

Find it in the TRMG2 drop down menu:

TRMG2 -> Utilities -> Merge Tool

![UI](images/merge_tool/ui.png)

### Input

- Original Layer: The link layer to update.
- New Layer: the layer that contains updated links.
- Polygon layer: defines a subarea of the link layer to update. DCHC and CAMPO
  layers are provided for convenience, but any custom polygon can be used, as
  well.
- Create Map: optional button. Creates a map of all three layers to assist in
  review before performing the merge.

If you are unsure of the extent of the changes between two layers, you can use
the diff tool to highlight differences (TRMG2 -> Utilities -> Diff Tool).

### Output

None of the input files are modified. Instead, a new geographic file is created
in a "merge_tool" folder in the same directory as the original layer. Review
the results before deciding to replace the original link layer.
