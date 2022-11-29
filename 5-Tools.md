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
