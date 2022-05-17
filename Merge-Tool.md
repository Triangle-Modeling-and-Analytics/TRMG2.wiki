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
