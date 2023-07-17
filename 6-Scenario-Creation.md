## Intro

Models are used to predict travel behavior given various scenarios of land use
and transport capacity. Base year scenarios are used to verify that model
predictions are reasonable while future year scenarios are used to make
planning decisions.

## Base year scenario

The model comes with the base year scenario folder included. Find it under
the "scenarios" directory. Note that it includes both the highway and transit
project lists.

To select it in the flowchart, use the scenario dropdown menu as shown below.

![base_year](images/scenario_creation/select_base_year.png)

Once selected, find the TRMG2 drop down menu and choose "Create Scenario."

![create_scenario](images/scenario_creation/create_scenario_menu.png)

This will build the scenario from the master files and include the appropriate
transit routes and roadway projects.

## Custom scenarios

Custom scenarios can be created using the following steps.

First, create a folder in the "scenarios" directory and include the roadway
and transit project lists with the appropriate project IDs.

Next, from the scenario dropdown, choose "New Scenario."

![new_scenario](images/scenario_creation/new_scenario.png)

New scenarios can inherit parameters from other scenarios becoming child
scenarios. To do that, select the scenario to inherit from before clicking the
"Add a New Scenario" button. For this example, we set up a new scenario without
inheriting anything by highlighting "Scenarios" before clicking the button.

![add_scenario](images/scenario_creation/add_scenario.png)

This will have the same parameters as the base year scenario, but importantly,
any changes made to the base scenario's paramters will not affect the test
scenario. For child scenarios, changes made to parent scenarios are inherited.

Name the new scenario, accepting all other defaults, and click "OK."

![name_scenario](images/scenario_creation/name_scenario.png)

Click "OK" again to close the scenario dialog box. 

Select the "test" scenario from the scenario dropdown box and double click empty
space in the flowchart to open the parameter editor. 

The most common parameter to edit will be the scenario folder found here:

![scen_folder](images/scenario_creation/scen_folder.png)

Another common one is which master SE data file to use. Change that here:

![master_se](images/scenario_creation/master_se.png)

Note: using the browse button currently removes the relative path and replaces
it with an absolute path. For now, just type the new file name manually.

Other parameters are unlikely to be changed for most model applications.

Many of the model's parameters are stored in CSV files to make viewing them
in GitHub easier. The flowchart can be used to browse to those files or open
them in TransCAD. Currently, CSV files cannot be edited in TransCAD, but this is
under active development and will change.

## Running the scenario

The scenario can be run using the green play arrow in the toolbar. This is the
most common method. Alternatively, individual model steps can be run by right
clicking them and choosing the relevant option under the "Run" context menu.

## Frequently asked questions
<div id="new-scenario" class="section level1">
<table class="table table-striped" style="font-family: helvetica; margin-left: auto; margin-right: auto;">

<tbody>
<tr>
<td style="text-align:left;">
<strong>Question</strong>
</td>
<td style="text-align:left;">
<strong>What is the general procedure to create a new scenario?</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
1
</td>
<td style="text-align:left;">
Using File Explorer, create a new scenario subfolder in the folder.
</td>
</tr>
<tr>
<td style="text-align:left;">
2
</td>
<td style="text-align:left;">
Create and populate the highway and transit project lists that will be
used to create the scenario (RoadwayProjectList.csv,
TransitProjectList.csv). They should be placed in the main scenario
folder: _name.
</td>
</tr>
<tr>
<td style="text-align:left;">
3
</td>
<td style="text-align:left;">
Open ‘trmg2.model’. Click on the scenario drop down box. Click on ‘New
Scenario’ and create the scenario with the given defaults.
</td>
</tr>
<tr>
<td style="text-align:left;">
4
</td>
<td style="text-align:left;">
Once created, click on the scenario drop down box and select the
scenario that you just created in step 1. Click on ‘modify parameters’.
Select ‘Main Scenario’ and change the ‘Scenario Folder’ to the one
created in step 1.
</td>
</tr>
<tr>
<td style="text-align:left;">
5
</td>
<td style="text-align:left;">
If you need to change the se data file, click on the scenario drop down
box to select the scenario that was just created, right click in the
model panel beside the flow chart, select ‘master files’ and then
‘master SE’. Click the icon to the right of the file name to select the
correct se_xxxx.bin input file. Note that this is the se_xxxx.bin file
that will be copied to the scenario folder (_name) as ‘scenario_se.bin.’
</td>
</tr>
<tr>
<td style="text-align:left;">
6
</td>
<td style="text-align:left;">
In the upper menu, choose ‘TRMG2’ and ‘Create Scenario’
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Question</strong>
</td>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Any other helpful tips and tricks when creating scenarios?</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
1
</td>
<td style="text-align:left;">
If you are running a fixed OD assignment, then you can create the new
scenario and then go into the scenario input folder to make changes to
the scenario links layer, the scenario_se.bin file, etc.
</td>
</tr>
<tr>
<td style="text-align:left;">
2
</td>
<td style="text-align:left;">
Note that the field ‘UpdatedWithP’ will indicate which project was the
last one to update the base network attributes. If it is empty, the
scenario links layer for that link is using the base master link layer
attributes. This field is at the end of the master links layer field
list just prior to the scenario link attribute calculations.
</td>
</tr>
<tr>
<td style="text-align:left;">
3
</td>
<td style="text-align:left;">
If you are running a FY scenario, change the SE file in the ‘Master SE’
field, under the Master Files section prior to creating the scenario.
Since G2 renames these as ‘scenario_se.bin’ in the scenario input file,
there is no way to know which SE file is used unless the files are
opened and totals are checked.
</td>
</tr>
<tr>
<td style="text-align:left;">
4
</td>
<td style="text-align:left;">
Note that Area Type is dynamic. It is a calculated field based on the scenario's SE data and network geography. Apply caution when comparing TAZ area type across multiple scenarios, as the value and designation may change.
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>


<tr>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Question</strong>
</td>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>What are helpful network coding tips and tricks?</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
1
</td>
<td style="text-align:left;">
The basic procedure is to update project fields (p1-p5) with updated
data attributes.
</td>
</tr>
<tr>
<td style="text-align:left;">
2
</td>
<td style="text-align:left;">
If a link is only active in the future, add the line geography to the
highway layer and place -99 values in the AB/BALanes field.
</td>
</tr>
<tr>
<td style="text-align:left;">
3
</td>
<td style="text-align:left;">
If a link will be removed as part of a future project, enter -99 in the
p1-p5 AB/BAlanes fields. Prior to the final build of the highway_links
layer, these links will be removed from the scenario network.
</td>
</tr>
<tr>
<td style="text-align:left;">
4
</td>
<td style="text-align:left;">
For toll links, enter the toll cost on the base field
TollCostT/TollCostNT and identify the toll type in the project (p1-p5)
TollType field. Note that the TollCost represents the total toll for
that link. It can be entered as a lump sum for a particular section of
toll road (e.g. at a toll gantry) or as a cost on all links of a project
by multiplying the toll cost per mile by the link length. A link should
not be identified with TollCostT/TollCostNT unless it has TollCost
assigned to it. For now, since the TollCost is a base data item, the
tolls cost value cannot be adjusted in a scenario. If toll gantries are
being used, care must be taken to make sure that all links on the toll
road are covered by a gantry to prevent assignment by non-tolled
vehicles.
</td>
</tr>
<tr>
<td style="text-align:left;">
5
</td>
<td style="text-align:left;">
For TollCost, TollType = ‘none’ (toll is not applied); TollType = ‘Toll’
(toll is applied to all vehicles as: SOV &lt;96&gt; 1x, HOV &lt;96&gt;
1x, SUT &lt;96&gt; 2x, MUT &lt;96&gt; 4x); TollType = ‘HOT’ (all
vehicles pay toll except HOV: SOV &lt;96&gt; 1x, HOV &lt;96&gt; 0x, SUT
&lt;96&gt; 2x; MUT &lt;96&gt; 4x). Note that the percentage of vehicles
with transponders (TollCostT vs TollCostNT) can be changed in the model
setup. See parameter ‘TransponderRatio’.
</td>
</tr>
<tr>
<td style="text-align:left;">
6
</td>
<td style="text-align:left;">
In the ‘RoadwayProjectList.csv’ file, projects should be listed in the
order that they will be implemented. The attributes associated with the
link’s last project will be used to update values. The ‘UpdatedWithP’
field denotes which project was used to update the base link attributes.
Only those links with updated items in the p1-p5 fields will have
attributes updated.
</td>
</tr>
<tr>
<td style="text-align:left;">
7
</td>
<td style="text-align:left;">
Projects with the same project ID should be coded in the same field
across links (e.g. If project A1000 is added to p2ID on link 25000, then
A1000 should be added in at p2ID on all other links associated with this
project). G2 will check for this and update the scenario links layer,
but you will need to restart the scenario creation tool, once this has
updated the p1-p5 fields. In some cases, the tool will not be able to
reconcile the projects into the same group and will create an error. In
this case, manually place the projects in the same group.
</td>
</tr>
<tr>
<td style="text-align:left;">
8
</td>
<td style="text-align:left;">
HCMMedian should be coded consistently across the region: Restrictive -
8% capacity increase, with median or barrier and divided facility;
NonRestrictive - 4% capacity increase, center turn lanes, one way
streets; None &lt;96&gt; no median, typically two or four lane highways
with no turn lane or median or barrier; Ignored for freeways and
superstreets (restrictive median is assumed)
</td>
</tr>
<tr>
<td style="text-align:left;">
9
</td>
<td style="text-align:left;">
If you change a two-way link to one-way, then change the direction on
the project (p1Dir-p5Dir). Also make sure that the AB/BA lanes correctly
match the topology and link direction. If not, the scenario will build
correctly, but the model run will result in an error.
</td>
</tr>
<tr>
<td style="text-align:left;">
10
</td>
<td style="text-align:left;">
Turn prohibitors/penalties are not used in TRMG2. If a turn prohibitor
is needed, then edit the network geography to prevent specific turns. In
most cases, this involves bifurcating the links at an intersection. See
note in user guide.
</td>
</tr>
<tr>
<td style="text-align:left;">
11
</td>
<td style="text-align:left;">
For speed, lane and other base year attribute changes, edit the base
attributes instead of creating a project that has to be kept track of.
</td>
</tr>
<tr>
<td style="text-align:left;">
12
</td>
<td style="text-align:left;">
Always create the .net file before highway coding and preferably use the
Master Routes.rts file for highway coding. This method allows the
transit route system to update automatically for most highway attribute
changes.
</td>
</tr>
<tr>
<td style="text-align:left;">
13
</td>
<td style="text-align:left;">
Ramps are treated differently. Capacities of ramps are not required.
During a model run, the ramp HCMType takes the classification of a link
that it is attached to. This change is noted in the scenario_links.dbd
layer in the field &lt;91&gt;ramp&lt;92&gt;. This field is added to note
that it was originally classified as a ramp but the HCMType was changed
during the model run. In a scenario_links.dbd file, notice that there
are no HCMType = &lt;91&gt;ramp&lt;92&gt;, and the ramp field =
&lt;91&gt;yes&lt;92&gt; for any link that was originally classified as a
ramp.
</td>
</tr>
<tr>
<td style="text-align:left;">
14
</td>
<td style="text-align:left;">
A continuous on/off ramp (auxiliary lane) may require special coding. Some examples include: A. I-40 WB from Wade Ave to Harrison Ave (a continuous on/off ramp between the two interchanges that is just over 1 mile) B. I-40 EB from Wade Ave to NC 54 (a continuous on/off ramp between Wade and NC 54). There is an informal agreement with FHWA (in regards to the MTP and AQ) that any auxiliary lane greater than 1 mile should be coded as an extra lane of capacity. Thus any auxiliary lane that is less than 1 mile should not be coded as an extra lane of capacity.
</td>
</tr>


<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Question</strong>
</td>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>What are helpful transit route system coding tips and tricks?</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
1
</td>
<td style="text-align:left;">
Open the Master Routes.rts file and create a new .net file to activate
the Route Editing toolbar
</td>
</tr>
<tr>
<td style="text-align:left;">
2
</td>
<td style="text-align:left;">
In the ‘TransitProjectList.csv’ file, update the headways ( “AMHeadway”,
“MDHeadway”, “PMHeadway”, or “NTHeadway”) by adding values to each
ProjID. If a new value is not included, then headways are not updated in
the ’ scenario_routes.rts’ file.
</td>
</tr>
<tr>
<td style="text-align:left;">
3
</td>
<td style="text-align:left;">
Initially create a transit route without stops. Select the newly created
route and all other existing routes along the corridor to add stops.
This method allows stops for multiple routes to be added to one node,
including the beginning and end stops. This technique also minimizes
instances of ‘node clusters’ near one other along a highway link which
results in excessive small link segments.
</td>
</tr>
<tr>
<td style="text-align:left;">
4
</td>
<td style="text-align:left;">
In some cases, scenario transit routes will build to match the Master
Route coded. In most cases there will be some deviation due to the use
of the shortest path method that automatically builds a route scenario
from the Master Routes. To minimize this, the highway links used for the
transit route should be split along the route path and transit shape
stops should be used at the split locations. This will assist with route
building. Transit shape stops should be selected and filled with the ‘1’
in the ‘shape_stop’ field. Performing this step will remove the shape
stops from the actual route once it is built in the scenario.
</td>
</tr>
<tr>
<td style="text-align:left;">
5
</td>
<td style="text-align:left;">
For routes that traverse bifurcated or one-way links at any point, start
the route on any segment of the directional link to inform TRM G2 of
directionality for the IB/OB route. The route can always be extended in
either direction from this link. This method prevents the user from
coding an IB/OB route and not being able to choose the correct one way
directional link during coding which can result in the user having start
over.
</td>
</tr>
<tr>
<td style="text-align:left;">
6
</td>
<td style="text-align:left;">
New transit routes or modified alignment need to be coded in the Master
Routes file. A new transit route or alternative alignment for existing
routes should not be coded in a scenario route system. The stops
associated with these routes need to be tagged or recognized by TRMG2
and this only happens during the Create Scenario step.
</td>
</tr>
</tbody>
</table>
<hr />
</div>



