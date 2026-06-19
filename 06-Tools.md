Tools are embedded in TRMG2 and no further installation required. The user can run these tools after one or two model runs are complete. These tools are located under the “TRMG2” menu that appears after the model is opened in TransCAD. Click “TRMG2” on the menu bar and select, “Tools”. All tools can be called from there. Make sure the dropdown menu has the appropriate scenario selected before running the tools (user may need to re-select the appropriate scenario).

# Highway Analysis

## Desire lines

This tool facilitates the creation of desire line maps that are easy to
interpret. Desire line maps that show all trips between all zones are difficult
to find meaningful patterns. This tool helps isolate flows to/from
specific zones or districts (using district2 field) and uses aggregation to improve map readability.

- Using the Tool
  - Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Highway Analysis -> Desire Lines

  ![UI](images/desire_lines/pic1.png)

- Input
  - Origin or Destination - shows flows to or from selected zones. 
  - Aggregation - origin/destination trips will show from selected zones or aggregated to a new temporary area made up of the selected TAZs. The origin/destination trips to/from the selected zones/districts or will always be aggregated at the district2 level.
  - Create Selection Set (opens a map to select the zone(s) of interest)
  - Time of Day (select which time period to view)
  - Mode (select which mode of travel to view)

As options are selected, the tool generates help text in the right window. This ensures that the options selected 
will produce the desired results.

![UI](images/desire_lines/pic2.png)

- Output
  - A map with trip flows represented by desire lines.

## Fixed OD assignment

A common use of the model is to measure a small change to the roadway
transportation network. In these cases, a full model run is often not required.
Instead, TRMG2 lets you point to an already completed scenario as the source of
converged travel demand and use the Fixed OD assignment utility.

- When not to use this tool
  - Changes in land use that add the demand for new persons.
  - Changes in the transit that require an update modal choices.
  - Large changes in the roadway network that might affect destination choice
  decisions. For example, a new alternative with many new projects included.

- Create a new scenario following the 
  [create scenario guide](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/wiki/2-Scenarios#create-scenarios). When created, this scenario will look the same as an already run scenario.  A common change is to add an extra project or make small changes in the roadway network file (input\networks\scenario_links.dbd) after the automated scenario creation.

- Using the tool
  - Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Fixed OD Assignment

    ![UI](images/fixed_od_assignment/ui.png)

  - Use the browse button and select a scenario that has been run through the full model.
  - Use the flowchart's dropdown menu to activate the newly-created scenario.
  - Press 'Run'.

- What the tool does
  - Initial Processing (including calculation of capacities and .net creation)
  - Copies the assignment matrices from your completed scenario
  - Runs roadway assignment
  - Runs relevant summaries

  New roadway map summaries are created along with summary tables. These can be
  used to measure and observe the impact of the project.

## Fixed OD (Multiple Projects)

<img width="461" alt="image" src="https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/10221750/fac16ddf-8548-4b8a-b157-3ce5341de2b0">

This is an extension of the Fixed OD tool that allows the user to run many single-project scenarios. For example, you might have 10 projects and you want to run 10 scenarios (one for each project).

The tool requires two things:

1. A fully-run scenario used as the reference.
2. A list of projects to be analyzed.

<img width="357" alt="image" src="https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/10221750/89290ca2-09f8-46f2-b0cc-c69c15f30adb">

The reference scenario could be the base year, a future existing+committed scenario, or a full MTP scenario. The project list contains the project IDs to be analyzed individually. The radio button specifies whether projects in the list should be added to the reference scenario
or removed. The tool will check that projects to add don't exist in the reference scenario and that projects to remove do exist.

The result of the run will be many different scenarios folders based on the reference scenario. In the image below, the base_2020 scenario was the reference.

<img width="131" alt="image" src="https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/10221750/efc288be-a81a-4340-b392-c8128b64d14c">

In each folder, you'll have the same outputs and summaries produced by the fixed OD tool.


# Accessibility Analysis

## Population and employment accessibility

This tool estimates the number and percentage of regional population and employment that can be reached from each TAZ via auto and transit within a user-specified time threshold. The tool uses the highway and transit skim matrices to calculate travel time in the selected time period between TAZs. Auto travel time uses the highway skim matrix. Transit travel time uses the “TotalTime” core in the transit skim matrix, which includes time for access/egress, waiting, transfer and in-vehicle.

- Using the tool
  - Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Population and Employment Accessibility
  - Use the dropdown menus to select time threshold in minutes and the time of day period.

![](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/blob/Nita/WikiImages/PopEmpAccessTool.png)

- Input
  - The tool takes user customized inputs like time threshold and time of day.

- Output
  - The outputs of the tool are saved in the scenario directory: \Output\_summaries\ Pop_EmpReachedByHighwayTransit
  - This tool generates one CSV report which includes the number and percentage of regional population and 
    employment that can be reached from each TAZ via auto and transit within the user-specified time threshold.

## Transit poverty HH coverage

This tool estimates the number and percent of poverty households within a user-defined radius of a transit stop or a transit route (e.g., 0.25 miles). A buffer is created and the number of poverty households within the buffer is estimated based on the buffer area. The tool calculates the coverage of poverty households for all transit modes for selected time of day and daily. The 2020 poverty definition comes from American Community Survey 5-Year estimates (2016-2020).

- Using the tool
  - Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Transit Poverty Coverage
  - The tool requires two inputs outside of TRMG2; navigate to the block group and census poverty data files 
    which are located under model root folder: other\_reportingtool.
  - Use the dropdown menus to select a stop or route radius and the time of day period.

![](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/blob/Nita/WikiImages/TransitPovertyHHCoverage.png)

- Output
  - The outputs are saved in the scenario directory: \output\_summaries \Transit_Poverty_HH_Coverage
  - The tool creates CSV reports for the specified time period and buffer radius for each transit mode and also 
    all modes combined. It also generates aggregated results by MPO and county.

## Transit HH strata coverage
This tool estimates the number of households by household strata within a user-defined radius around transit stops and/or transit routes based on selected time of day. A buffer is created around the transit stop or route using the radius. The number of households within the buffer is estimated based on the buffer area. Household strata categorizes are based on income and vehicle availability: income high vehicle insufficient (ihvi) ; income high vehicle sufficient (ihvs) ; income low vehicle insufficient (ilvi) ; income low vehicle sufficient (ilvs) ; zero car households (v0).
 
- Using the tool
  - Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Transit HH Strata Coverage
  - Use the dropdown menus to select a stop or route radius and the time of day period.

![](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/blob/Nita/WikiImages/TransitHHStrataCoverage.png)

- Output
  - The outputs are saved in the scenario directory: \output\_summaries \Transit_HH_Strata_Coverage
  - The tool creates CSV reports for the specified time period and buffer radius, for each transit mode and 
    also all modes combined. It also generates aggregated results by MPO and county.

# Matrix Aggregation and Deletion

## Motorized Trip Matrix Aggregation
TRMG2 generates disaggregate results and users may want to combine outputs for analysis. This tool mimics a traditional trip based model by restructuring motorized production-attraction person trip matrices (resident, university, and non-home based) into 5 trip purposes: HBW, HBSch, HBO, HBU, and NHB.

- Using the tool
  - Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Matrix Aggregation –> Motorized Trip Matrix Aggregation
![image](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/71019177/182821cf-c0da-4535-8f6c-89aa368502a4)

  - Output
  - The outputs are saved in the scenario directory: \output\_summaries\PersonTrip_aggregation\pa_mototrip_matrix_daily.mtx
  - PA motorized person trip tables for each time period and daily are created. The trip tables include HBW, HBSch, HBO and HBU.

## Nonmotorized Trip Matrix Aggregation
TRMG2 generates disaggregate results and users may want to combine outputs for analysis. This tool mimics a traditional trip based model by restructuring nonmotorized production-attraction person trip matrices (resident, university, and non-home based) into 5 trip purposes: HBW, HBSch, HBO, HBU, and NHB.

- Using the tool
  - Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Matrix Aggregation –> NM Trip Matrix Aggregation

![](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/blob/Nita/WikiImages/NMagg.png)

  - Outputs from the scenario selected in the G2 interface will be aggregated.

- Output
  - The outputs are saved in the new scenario directory: \output\_summaries\PersonTrip_aggregation
  - PA nonmotorized trip tables for each time period and daily are created

## Daily Matrix Creation
This tool is used to combine AM, MD, PM, NT time of day matrices into Daily for three markets: auto OD, transit OD, and university OD.  

- Using the tool
  - Find the tool in the TRMG2 drop down menu: TRMG2 -> Tools -> Matrix Aggregation and Deletion -> Daily Matrix Creation

- Input
  - Time of day auto OD matrices under “/output/assignment/roadway”
  - Time of day transit OD matrices under “/output/assignment/transit”
  - Time of day university OD matrices under “/output/university”

- Output
  - Daily auto OD matrices under “/output/assignment/roadway”
  - Daily transit OD matrices under “/output/assignment/transit”
  - Daily university OD matrices under “/output/university”

## Delete Matrix Files
This tool creates a “slim model run” by deleting logsums and probability matrices that typical model users do not use. This reduces the output folder by ~50 GB. 

- Using the tool
  - First, using the Model dropdown menu in the TRMG2 interface, select the scenario to apply this tool on.
  - Find the tool in the TRMG2 drop down menu: TRMG2 -> Tools -> Matrix Aggregation and Deletion -> Delete Matrix Files

- After running this tool, matrix files under the following folders will be deleted:
  - "/output/resident/mode/logsums"
  - "/output/resident/mode/probabilities"
  - "/output/resident/dc/logsums"
  - "/output/resident/dc/probabilities"
  - "/output/university/dc/logsums"
  - "/output/university/dc/probabilities"
  - "/output/ resident/nhb/dc/probabilities"

# Scenario Comparison 

## Transit scenario comparison
This tool compares the transit performance in a selected time period between any two scenarios. It calculates the difference in transit trip making and transit travel time aggregated from an origin zone. It also captures the change transit access for an origin zone. 

- Using the tool
  - Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Transit Scenario Comparison Tool
  - Use the tool interface to select the old/base scenario. The new scenario is the one selected in the G2 interface.
  - The base/old scenario is optional. If you leave it blank, the tool will only generate results for the new scenario instead of doing comparison.

![](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/blob/Nita/WikiImages/TransitScenarioComparison.png)

- Output
  - The outputs are saved in the new scenario directory: \output\_summaries\Transit_Scenario_Comparison
  - The tool creates maps and CSV reports for the specified time period.

## Zonal VMT comparison
To evaluate a project’s impact on VMT, the metric - Zonal VMT Ratio - is used. VMT ratio is calculated using zonal and regional VMT as described below:

Zonal VMT = ∑_(Zone 1)^(Zone n)〖auto trips to zone*auto skim distance to zone〗 (n = number of TAZs)
Zonal VMT per capita = zonal VMT / zonal population    
Regional VMT per capita = regional VMT / regional population

- Using the tool
  - Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Zonal VMT comparison
  - Use the tool interface to select the old/base scenario. The new scenario is the one selected in the G2 interface.

![](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/blob/Nita/WikiImages/ZonalVMT.png)

- Output
  - The outputs are saved in the new scenario directory: \output\_summaries\Zonal_VMT_Comparison
  - The tool creates maps, matrices and CSV reports.

## Scenario comparison

The scenario comparison tool allows you to quickly generate maps and reports that show differences between two previously-run scenarios. With the model flowchart open, find the tool in the TRMG2 --> Tools dropdown menu.

In the dialog box, select the two scenario folders to compare. The subarea polygon layer is optional, but if included, it will be added to maps and several reports will be calculated for the subarea as well as the entire model region.

![image](https://user-images.githubusercontent.com/10221750/195120763-7aaa9840-f6a4-424c-b5db-11a3ead65913.png)

- Output
  - All outputs are stored in the "New Scenario" folder, in a new subfolder called "comparison_outputs" which is created 
  automatically. In that folder are two subfolders. 
  - The subfolder "maps" contains a number of maps showing the differences of various metrics like input SE data and output 
  link-level metrics.
  - The subfolder "output" is designed to mimic the scenario output folder. For example, the SE Data table is in output/sedata. There is the raw 
  difference table as well as summary tables for the region (and optionally the subarea).
  - This organizational structure was adopted to allow for additional difference metrics/tables to be built over time. Any model output file could be 
  added to the comparison tool in the future, and this way, it will always have an exact location in the "comparison_outputs" folder.

# Input Data Processing 

## Diff tool

This tool is used to track spatial and attribute changes between two link layers. After selecting the base and new link layers, two
maps will be created highlighting these differences.

Note: fields are added to the new link layer to track attribute changes

- Using the Tool
  - Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Diff Tool

  ![UI](images/diff_tool/ui.png)

- Input
  - Old/base DBD: The original/unmodified layer. This will be displayed in the left
    map and any links deleted in the 'New DBD' will be highlighted.
  - New DBD: The modified layer. This will be displayed in the right map, and any 
    attribute or spatial changes will be highlighted.

- Output
  - Two maps with selection sets are created to identify where changes have taken place.
  - Note that the 'New DBD' is modified by having additional fields added. Existing fields are not modified. 

## Merge line layers

The master line layer is managed jointly by DCHC and CAMPO. This often
requires them to make edits at the same time. This tool makes it easier to merge
those disparate edits back together.

- Using the Tool
  Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Merge Tool

  ![UI](images/merge_tool/ui.png)

- Input
  - Original Layer: the link layer to update.
  - New Layer: the layer that contains updated links.
  - Polygon layer: defines a subarea of the link layer to update. DCHC and CAMPO
    layers are provided for convenience, but any custom polygon can be used, as well.
  - Create Map: optional button that creates a map of all three layers to assist in
    review before performing the merge.

  If the extent of the changes between two layers are unclear, use the diff tool to 
  highlight differences (TRMG2 -> Tools -> Diff Tool).

- Output
  - Input files are not modified. Instead, a new geographic file is created
  in a "merge_tool" folder in the same directory as the original layer. Review
  the results before replacing the original link layer.

## Update SE data

For some applications, a modeler may want to increase the employment or housing
in several zones while maintaining the county-level control totals. This tool facilitates
that by adjusting all non-modified zones to maintain the original totals.

- Using the Tool
  Find it in the TRMG2 drop down menu: TRMG2 -> Tools -> Update SE Data

 
<img width="524" height="392" alt="image" src="https://github.com/user-attachments/assets/e5f5f8e8-3032-41f6-9ff5-a9d971c8ff31" />


- Input
  - Original SE: the original SE data file (e.g. se_2055) which is used to calculate county
    control totals. It is not modified by the tool.
  - New SE: new SE data where some zones have been modified. This file is modified by the user. When changing HH or HH_Pop in a TAZ, it is important to keep the HH_Pop / HH ratio consistent within that TAZ.  For example, in a TAZ if you initially have 366 HHs and 1277 HH_Pop and want to reduce HH_Pop by 1000, then HHs should be reduced by a similar margin by calculating the ppDU for that particular TAZ (HH_pop/HH); the new HHs would be 80.
  - Base SE: Used to calculate the growth since the base year by both TAZ and developing the control totals for each category by county.
    This file is NOT modified, but is only used to determine the growth between the base and original SE data to determine which TAZs should be changed in the New SE file.
  - TAZ Layer: Defaults to the master TAZ layer. The TAZ layer is not modified,
    and is only used to lookup the county for each zone.

  The following fields will be identified and adjusted by the tool:
    - HH
    - HH_POP
    - Employment fields

- Output
  - The Original SE and new SE files are not modified by the tool. The adjusted numbers by TAZ and category are written to a new file that is based on the new SE file name: e.g. se_2055_DP2_testFranklin_update.bin.

- Notes
  - Adjsutments are made in two ways.
1. If there is enough growth by county by catgegory (e.g. HH, HH_pop, etc), to accomodate the new growth allocated to a TAZ in the 'new SE' file, then each non-affected TAZ loses part of it's new growth based on a ratio of growth/total_growth*new se data. In no case should the SE data by catgegory be less than the value that is in the 'Base SE' file.
2. In some cases the new growth by category and TAZ will exceed the available allocation by county.  In this case, the new growth will be accepted for the adjusted TAZs.  In the GUI, the user will also be asked to enter a factor for cases when the new growth exceeds the allocation in any one category by county.  Factors between 0 and 1 can be entered.  In all cases below, the totals in the new_SE will be more than the original control total by county and category.
- 2a. a factor of 0 should keep the base_SE values for each TAZ and the new total of any category affected will be the base_SE value plus the new SE in any adjusted TAZ.
- 2b. a factor of .5 should keep the base_SE values plus half of the growth between base_SE and the original_SE and the new total of any category affected will be the base_SE value plus one half of the growth by TAZ plus the new SE in any adjusted TAZ.
- 2c. a factor of 1 should keep the base_SE values plus all of the growth between base_SE and the original_SE and the new total of any category affected will be the base_SE value plus the full growth allocation plus the plus the new SE in any adjusted TAZ.

## Route Import
This tool is used to import transit routes onto a selected highway layer. There are two types of input supported: transit RTS file or multiple GTFS text files. This tool can fix transit routes broken during highway editing and save time in transit editing if the route has GTFS file available from transit agency. 
<img width="365" height="161" alt="image" src="https://github.com/user-attachments/assets/97885bc3-5e69-4367-8e2b-00d5b577e385" />

- Using the Tool
  - First, find the tool in the TRMG2 drop down menu: TRMG2 -> Tools -> Input Data Processing -> Route Import
  - Select the highway link layer that you want to import the routes. 
  - Add routes file. You can either import one RTS file or multiple GTFS text files. 
  - Set buffer. The buffer size is only used if the inputs are GTFS files. If the tool cannot find available highway link at the exact location to place transit route, it will first try to find the minimum path within the buffer. If still not available, then the route will be placed on the highway links with minimum travel time. This is used to ensure transit route alignment is correct.

- Output
  - The route layer generated will be saved in the same directory as the highway layer.
  - If importing RTS file, a creation report will be generated under the highway layer directory which summarized the difference between input and output route layer. 



# Performance Measures

## MOVES Input Preparation
This tool uses TRMG2 output data to develop MOVES4 air quality analysis input files. MPOs will run MOVES4 to obtain emissions values that are included in their Metropolitan Transportation Plans.

- Using the Tool
  - First, using the Model dropdown menu in the TRMG2 interface, select the scenario to apply this tool on.   
  - Find the tool in the TRMG2 drop down menu: TRMG2 -> Tools -> Performance Measures -> MOVES Input Preparation

![](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/blob/Nita/WikiImages/moves.png)

  - A user can run this tool for each MPO area, county, or the entire region. The tool uses outputs from the scenario selected in the G2 interface. The user manually selects the scenario year using the dropdown list.
  - Five MOVES4 input files are generated:
  - 1.	Road Type: This file describes the allocation of total VMT to the four MOVES4 road types. It is calculated as 𝑟𝑜𝑎𝑑𝑇𝑦𝑝𝑒𝑉𝑀𝑇𝐹𝑟𝑎𝑐𝑡𝑖𝑜𝑛 =VMT for road type/∑All VMT
  - 2.	Speed: This file describes the average speed distribution including a fraction in each of 16 speed bins. Collectively, these sums to one for each hour of the day. These vary by hour, weekday or weekend, road type, and source type. The fractions are based on time (vehicle hours traveled) spent in each speed bin. All source types within the same speed bin and hour will have the same distribution. Hours in the same time-of-day will have the same distribution. 𝑎𝑣𝑔𝑆𝑝𝑒𝑒𝑑𝐹𝑟𝑎𝑐𝑡𝑖𝑜𝑛 = 𝑆𝑒𝑔𝑚𝑒𝑛𝑡𝑇𝑖𝑚𝑒/∑𝐵in1-16(𝑆𝑒𝑔𝑚𝑒𝑛𝑡𝑇𝑖𝑚𝑒)
  - 3.	Source type VMT: VMT for each source type is proportional to the source type population based on total VMT from the model and monthly adjustment factor. Weekend VMT is factored using a file containing weekend to weekday VMT ratios.
  - 4.	Hour VMT: Hourly VMT distributions describe how models allocate daily total VMT to 24 hours since the model uses time-of-day periods and not individual hours. The hours in the same time-of-day period will be considered equal. Weekend data will be left as is.
  - 5.	Vehicles: The number of vehicles by county or region is provided. This file is used as a check to the vehicle population developed from DAQ data.

- Output
  - Outputs are saved here: \output\_summaries\MOVES
  - Five csv files are generated: Road type fraction, Source type VMT, Speed, Vehicle, Hourly VMT fraction 

## Concatenate CSV files
This tool copies data from each of a model run's .csv files into the \output\_summaries folder.  This allows for ease of processing and reviewing the data since it is consolidated into one output file.

- Using the Tool
  - First, using the Model dropdown menu in the TRMG2 interface, select the scenario to apply this tool on.   
  - Find the tool in the TRMG2 drop down menu: TRMG2 -> Tools -> Performance Measures -> Concatenate CSV Files
  - To edit the csv files that will export to the combined file, update the table names file located here: other\_reportingtool\concatenate_tablenames.csv

- Output
  - Outputs are saved here: \output\_summaries\concatenate_summary.csv   
  - The data will be copied to a sheet in the .csv file (.csv export does not allow multiple sheets) starting with the records in the first file name.  You can remove file names from the list and they will not be exported or you can also rearrange the file names if you’d like the output in a different order.
  - Note that if the tool cannot locate a file listed in this table -- concatenate_tablenames.csv -- it will create a warning note, but will continue running. If this happens, just click through the warnings.  
  - Each time the tool is run, the concatenate_summary.csv output file will be overwritten with new data. Rename the file or save as an .xlsx file in order to keep the previous results.  

## Highway Buffer Performance
This tool selects all links within a user-defined buffer distance of an identified corridor (set of links) or a node(s) and sums attributes (volumes, capacities. delays, etc). For links that cross the buffered area, the links are clipped.
<img width="614" height="384" alt="image" src="https://github.com/user-attachments/assets/d75d41d9-f60f-4bf4-8226-9251614f3c26" />

- Using the Tool
  - First, a link or node ID CSV file needs to be created. A simple way to do so is to open the network and select all desired links or selected node(s). Copy the selected link/node IDs to an empty spreadsheet and save it as CSV format. The output summary will be named after this CSV file so please make it descriptive. For instance, an identified corridor on US 70 can be called "us70.csv". Note: this CSV file must not have a header.
  - Using the Model drop down menu in the TRMG2 interface, select the scenario to apply this tool on. 
  - Find the tool in the TRMG2 drop down menu: TRMG2 -> Tools -> Performance Measures -> Highway Buffer Performance
  - Choose the link ID CSV you just created.
  - Choose the desired buffer distance.
<img width="623" height="452" alt="image" src="https://github.com/user-attachments/assets/73ef4564-8b89-433c-a2c9-0b309d3c55db" />

- Output
  - Outputs are saved here: \output\_summaries\Highway_Buffer_Performance  
  - Using the node option allows you to analyze the measures at an intersection 
<img width="692" height="647" alt="image" src="https://github.com/user-attachments/assets/2e24867a-e562-4893-926f-47eabfe29a73" />

  - Various buffer distances are provided. If the buffer distance is .005, this allows for the summary of measures focusing on the corridor in question with minimal other links included. A buffer distance of .25 mile would be good for an intersection analysis.  For corridors, a buffer distance of .50 mile would work well. 

# TIA Site Analysis
**CAUTION: Do not run this tool prior to reading the study report documenting this process. The report is titled Using Vehicle Miles Traveled as a Metric for Evaluating the Transportation Impacts of Land Use Changes located here.**
[TIA Final Report.pdf](https://github.com/user-attachments/files/15916765/TIA.Final.Report_091823.pdf)

**NOTE: This tool is not intended for systems planning analysis or MTP development. It is only intended for use in calculating the change in vehicle miles traveled (VMT) that will result from a change to land use entitlement for a specific location. Running the select link analysis as a part of this tool will overwrite the existing link assignment data fields, as intended, yielding slightly different results.**

This tool was developed to support the use of VMT as a metric for project evaluation during a Traffic Impact Analysis (TIA) using the TRMG2.
Depending on the project’s land use characteristics, a TIA site analysis using VMT as reporting measure may require different forms of VMT metrics. As identified during the VMT study for City of Raleigh, there are 4 VMT metrics under 2 categories supported in this suite of tools:
- Zone VMT Metrics
  - Total VMT/capita (useful to evaluate large area land use plans) 
  - Home-based VMT per resident (useful to evaluate residential projects) 
  - Home-based work VMT per employee (useful to evaluate commercial projects) 
- Link VMT Metric
  - Total VMT: link VMT of the market area served by the project (useful to evaluate retail projects over 50,000 sqft).

A detailed definition of each metric can be found in the attached report. If your project has only one land use type or has a dominant use, then only one appropriate metric needs to be calculated. However, if the project is mixed use, the recommended approach is to distribute each land use type into separate TAZs in order to isolate the impact.

## Zone VMT Metrics
This tool calculates the three zone VMT metrics as mentioned above.
- Using the Tool
  - First, using the Model dropdown menu in the TRMG2 interface, select the scenario of interest.
  - Find the tool in the TRMG2 drop down menu: TRMG2 -> Tools -> TIA Site Analysis -> Zone VMT Metrics
  - The default boundary used to generate a baseline threshold is for the City of Raleigh. NOTE: If the user would like to customize the geographic boundary used to generate the baseline threshold, this can be done by editing the boundary file located under the installation folder and path TRMG2\other\_reportingtool\TIA_boundary.bin. Open the bin file and modify field name “is_in_boundary” to include a “1” only for the boundary zones of interest.
  
<img width="294" alt="TIA1" src="https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/12397769/a8af84da-028e-4410-b154-6a4760d9c6ce">

- Output
  - Outputs are saved here: \output\_summaries\VMT_TIA
  - The following files are generated: 
    - Zone_VMT.csv: this spreadsheet contains the three zone VMT metrics by TAZ.
    - TransCAD maps showing whether TAZ performs better or worse than the threshold determined by the input boundary.
## Link VMT Metric
Calculating link VMT metric is more complicated than zone VMT. It consisted of three steps – two of them are automated using this tool while the other one requires some manual work. These steps are described below:
### 1 Select link analysis
This tool calculates traffic flow going into the study zone(s) of the TIA project. Before running this tool, you will need to build the link query   - using the incoming direction of the centroid connectors of the study zone(s) and name the query “Query1”. 
- Using the Tool
  - First, using the Model dropdown menu in the TRMG2 interface, select the scenario of interest.
  - Find the tool in the TRMG2 drop down menu: TRMG2 -> Tools -> TIA Site Analysis -> Link VMT Metric -> Select Link Analysis
<img width="247" alt="TIA2" src="https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/12397769/6fbc1a4a-f0a2-49bd-80d0-639c5d611d68">

- Output
  - Outputs are saved here: \output\networks
  - The following file is updated: 
    - Scenario_links.dbd: it will include critical query directional flow fields for each time of day. 

### 2 Define market served by the project
In this step, you will need to identify the cutoff threshold for the local and extended markets served by the project. This step is done manually outside of the tool by following the steps below:
1. Create the “Total_Flow_Query1” field in the scenario_links.dbd file of the project scenario using the formula “AB_Flow_Query1_AM + BA_Flow_Query1_AM + AB_Flow_Query1_MD + BA_Flow_Query1_MD + AB_Flow_Query1_PM + BA_Flow_Query1_PM + AB_Flow_Query1_NT + BA_Flow_Query1_NT”
2. Create a selection set of links named “highway” that exclude non-highway links using query “HCMType <> 'TransitOnly' and HCMType <> null and HCMType <> 'CC'”
3. Calculate the sum of “Total_Flow_Query1” for “highway” selection set – this serves as the regional select link flow total. 
4. Calculate 96% and 90% of the regional select link flow total, which will become the target value for the extended market flow total and the local market flow total, respectively.
5. Starting with a general default value of 5 trips, create a subset of “highway” using query “Total_Flow_Query1 >= 5” and see if the sum of “Total_Flow_Query1” for the new subset matches the targeted local market flow as calculated in Step 4 (or within 1% difference). 
    - If yes, then “5” becomes the minimum number of trips for local market. 
    - If not, repeat step #5 with a new cutoff number.
6. Repeat step #5 to define the minimum number of trips for the extended market, such that you match the targeted extended market flow. The starting point for this minimum number of trips will be lower than that identified for the local market. 

### 3 Calculate link VMT
This tool calculates total daily VMT of the markets specified in the earlier step (local, extended, and regional) served by the project. Before running this tool, make sure have two completed scenarios: a scenario with the project and a base scenario without the project. 
  
- Using the Tool
  - First, using the Model dropdown menu in the TRMG2 interface, select the scenario with the project.
  - Find the tool in the TRMG2 drop down menu: TRMG2 -> Tools -> TIA Site Analysis -> Link VMT Metric -> Calculate Link VMT
  - Fill the minimum number of trips for each market based on the cutoff threshold defined in earlier step.
  - Select the scenario directory without the project as the base scenario.
<img width="293" alt="TIA3" src="https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/12397769/5f73b602-8ada-4064-8f84-48ea86c5308b">

- Output
  - Outputs are saved here: \output\_summaries\VMT_TIA 
  - The following file is generated: 
    - Link_vmt.csv: it will include total daily link VMT for each markets and scenario.

# Non-motorized Project Evaluation Enhancement
ITRE has enhanced the TRMG2 to include speed override fields for both walking and biking. These fields are intended to increase walk/bike speeds where sidewalks, bike lanes, and other infrastructure has been built to support these modes. “Unincluded attributes” is a phrase most commonly used when discussing the rail mode, because most models do not understand things like safety, cleanliness, or reliability. Instead, bonus time is given to rail to approximate the value of these features.

In the same way, walk and bike speed can now be increased to approximate the value of safety, attractiveness, or other attributes that might induce more people to walk. By default, these field values are null and walk/bike speeds default to 3mph and 15mph, respectively.

Currently, this feature is intended for scenario testing only. The base year network has not been updated to reflect a full sidewalk or bike lane inventory, and the model has not been calibrated to account for these changes. This should be considered as a future improvement to the model, but for now these fields can be used to measure non-motorized project impacts.

# Communities of Concern Tool
The CoC tool allows the user to select various combinations of communities of concern and then generate statistics about them. After a scenario has been run, the tool can be used from the drop-down menu:

![image](https://github.com/user-attachments/assets/99cbfc52-d290-43e9-9393-b73522e4f55e)

When the tool opens, a few options are available:

![image](https://github.com/user-attachments/assets/a8ca1697-dec9-49c2-a7b7-c0374a619b9c)

  * CoC definition file
    * A simple CSV that establishes the communities of concern and assigns TAZs to each.
  * Select zones using
    * Selected categories: the user can select from the listed categories (hold Control).
    * Number of categories: zones that match at least N number of categories will be selected.
  * Combine categories using
    * If using selected categories, "and" means a zone must match all categories while "or" means any category.
  * MPO Filter
    * Select which MPO(s) or neither MPO

Press "Run" to run the analysis

## Output

All outputs are written to the scenarios "output/_summaries/coc" folder. A separate folder is created for each unique analysis run:

![image](https://github.com/user-attachments/assets/e2c5ebe7-7cc4-4004-ad6f-c54a217c8723)

Each analysis generates maps and summary tables:

![image](https://github.com/user-attachments/assets/d5f19213-f96a-4c15-b7b1-123bfaf6c464)

Example summary map:

![image](https://github.com/user-attachments/assets/a3a245b9-35e5-477a-b7e3-09e9e7079487)

Example AM_per_capita_metrics.csv summary table:

| DC  | Population | HoT      | HoT_per_capita | Delay   | Delay_per_capita|Avg_HBW_TravelTime|CoC_TAZs_in_Geo|CoC_TAZs_w_TT_lt_Avg|Avg_Delay_per_capita|CoC_TAZs_w_DPC_lt_Avg
|-----|----------|--------|-----|----------|-----|------|--------|------|----|---
| CoC | 1,688,208| 58,766 | .035| 8,425.27 | .005|18.475|1,302.00|756.00|.005|793

Field |  Description
-- | --|
DC | Name of disadvantaged community (always 'CoC')| 
Population | CoC population| 
HoT| Hours of travel| 
HoT_per_capita | HoT / CoC population| 
Delay  | Hours of delay experienced by CoC| 
Delay_per_capita | Delay / CoC population| 
Avg_HBW_TravelTime | Average HBW travel time| 
CoC_TAZs_in_Geo | # of TAZs that are CoC| 
CoC_TAZs_w_TT_lt_Avg | CoC TAZs with < average travel time| 
Avg_Delay_per_capita| Average delay per CoC population| 
CoC_TAZs_w_DPC_lt_Avg | CoC TAZs with < average delay per capita| 

Example dc skim file

Matrix |  Description
-- | --|
CongTime | Congested time| 
FFTime (Skim) |  Freeflow time|
CongLength (Skim) | total length of links that are congested| 
HBW_Trips |  Home-based work trips|
All_Trips |  All trips|
TransitTime |  Transit Time|
WalkTime |  Walk time|
NonAutoTime |  Minimum of walk and transit time|
Employment |  Total employment|
COC |  Marks the origin as a CoC TAZ|

The remaining fields calculate various metrics for only the CoC TAZs in the matrix. Their exact formulas can be found [here](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/blob/main/src/19%20-%20Summaries.rsc#L2058).

