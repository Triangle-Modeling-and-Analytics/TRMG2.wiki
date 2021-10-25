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
- Large changes in the roadway network (that might effect destination choice
  decisions) require a full model run. For example, a new alternative with many
  new projects included.

## Create a new scenario

Create a new scenario following the [[scenario creation
guide|Scenario-Creation]]. This scenario should look almost the same as a
scenario you have already fully run, but it may have an extra project included
or you might make manual changes in the roadway network after the automated
creation.

## Using the tool

Find it in the TRMG2 drop down menu:

TRMG2 -> Utilities -> Fixed OD Assignment

![UI](images/roadway_manager/project_list_location.png)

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