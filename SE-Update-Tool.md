## Intro

For some applications, a modeler may want to increase the employment or housing
in several zones while maintaining the county-level totals. This tool facilitates
that use case by adjusting all non-modified zones to maintain the original
totals.

## Using the Tool

Find it in the TRMG2 drop down menu:

TRMG2 -> Utilities -> Update SE Data

![UI](images/se_update_tool/ui.png)

### Input

- Original SE: The original se data file. This is used to calculate county
  control totals. Is not modified by the tool.
- New SE: new se data where some zones have been modified. Is modified by the tool.
- Base SE: Optional argument. If provided, only the growth since the base year
  is modified (no zone will have less than base year se data).
- TAZ Layer: defaults to the master TAZ layer. The TAZ layer is not modified,
  and is only used to lookup the county for each zone.
- Update: performs the adjustment

The following fields will be identified and adjusted by the tool as needed:

- HH
- HH_POP
- Employment fields

### Output

The 'New SE' file is modified by the tool to preserve county-level totals.
