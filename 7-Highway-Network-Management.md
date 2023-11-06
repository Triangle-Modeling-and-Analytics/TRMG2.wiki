# Intro
In TRMG2, highway projects are managed using a master link layer and a list of
project IDs to include in each scenario.  When a scenario is being created, the
scenario creation tool reads the user-provided list of project IDs, and includes those projects in
the scenario network.

This arrangement facilitates model application in several ways:
- Central database of projects
- Avoids repetitive coding tasks
- Provides clarity as to which projects are included in a given scenario

This page provides guidance on how to use the project management system, which
has been designed to be lightweight and easy to learn.

# Master Link Layer
This layer is in the "master/networks" folder.

![Master Network](images/roadway_manager/master_links.png)

The layer contains fields for base and project attributes. **All future year projects should be coded within this layer, using the coding guidance provided below.** There is space for links to have up to 5 associated projects.
Note that the master route system is built off of the master link layer.  

# RoadwayProjectList.csv

Each scenario must have a copy of this file as an input.  It is located in the
top level of the scenario directory.

![PList Location](images/roadway_manager/project_list_location.png)

The file contains a single column named "ProjID" along with a list of project
IDs that will be included in the scenario. Note that the order projects appear is important. Projects should be listed in the order that they will be implemented. The attributes associated with the link’s last project will be used to update values. See Project Coding for further details.

![PList](images/roadway_manager/project_list.png)

This file must be present even if no projects are being included in the scenario
(a base year network). To create a base year network, simply create a
RoadwayProjectList.csv file with the ProjID column without including any IDs.

# Project Coding Info & Tips

Within the master link layer, use 'highway projects' to represent roadway widenings, new alignments or closings. Each project is associated with a user-defined project ID. During scenario creation, if the project ID is listed in the RoadwayProjectList.csv file, the project attributes overwrite the base attributes.

The project attribute fields include:p1ID, p1ABLanes, p1BALanes, p1PostedSpeed, p1HCMMedian, p1DTWB, p1HOV, p1BOSSS and p1TollType

Here is an example of a link with the following attributes within the master link layer:

- ABLanes: 2
- p1ID: A121
- p1ABLanes: 3

If project ID A121 is included in the RoadwayProjectList.csv, then the scenario
network will have an ABLanes value of 3 for this link. If A121 is not included, the ABLanes
value will remain 2. 

During scenario creation, ALL fields for a selected 
project will be copied over to the base project attributes (even fields with 
null values). Thus, if a project is in the p1ID field, then **fill out ALL p1 attribute fields**. If it is left blank intentionally, those attribute values will also be blank (or zero). A good way to avoid this is to copy and paste all network attributes into the p1 attribute fields and manually change those associated with the project. Note that the project ID that was used to update attributes will appear in the ‘UpdatedWithP’ field.

In general, create the .net file before starting any highway coding. Also, keep the MasterRoutes.rts file open (but it can be hidden) during highway coding. This method allows the transit route system to update automatically for most highway attribute changes.

## Roadway Improvements around Validation Year
While reviewing the master links layer, if links have incorrectly coded attributes in the validated base year, then those attributes should be updated. This would typically apply to HCMType, AB/BALanes, PostedSpeed, DTWB, HCMmedian, etc. However, if roadways have been improved after the current validation year (e.g. after 1/1/2020 for TRMG2v1.3), then a project should be created in the p1ID-p4ID fields and these projects should be added to the first year of the MTP cycle project list (e.g. for the 2050 MTP, these project IDs would be added to the 2030 project list).  When the validation year gets pushed out, these projects should be added to the base attributes of the new master links layer and the p1ID-p4IDs would be removed from the master links layer and the interim year project lists.

## Links with Multiple Projects
Also note that there are multiple sets of project fields (e.g. p1ID, p2ID, p3ID). These 
accommodate links with overlapping projects. If the p1 fields are filled with
attributes of the A121 project, then project A122 attributes can be placed in
the p2 fields. **If you include both A121 and A122 in the same scenario, the one**
**listed last in RoadwayProjectList.csv will be used and is the one listed in the 
'UpdatedWithP' field.** 

## Projects and Project Groups
Projects with the same project ID should be coded in the same field across links. For example, if project A1000 is added to p2ID on a given link, then A1000 should be added in at p2ID on all other links associated with this project. TRMG2 will check for this and update the scenario links layer, but the scenario creation step will need to be restarted to complete this model step. In some cases, the tool will not be able to reconcile the projects into the same group and will create an error. In this case, manually place the projects in the same group.

## Project ID naming convention
The project ID fields (p1ID, P2Id, etc) are text fields. In the master_links layer, 
the project ID field can be a decimal number and end in zero (e.g., 182.10), however, 
when a scenario is built using the RoadwayProjectList.csv file and the project ID is 
included in the .csv file, these projects will be treated as numbers and will lose 
the zero at the end. Therefore, if you use project IDs that are numbers, do not end 
them in a zero (e.g.,182.10).  If you begin the project ID with a letter (e.g., A421.10), 
the project ID will be treated as a text field in the .csv file and will retain 
the zero.

## Link Directionality
If you change a two-way link to one-way, then change the direction on the project 
(p1Dir-p5Dir). Also make sure that the project AB/BA lanes correctly match the 
topology and link direction. If not, the scenario will build correctly, but the 
model run will result in an error. 

## New Location and Road Closure Projects
During scenario creation, after selecting the appropriate project attributes,
the model takes a second pass of the network.  If any link has -99 lanes in both
directions it is removed.

To represent road closures, make the project lane fields (e.g., p1ABLanes/p1BALanes) contain -99.  If 
the project is included in the scenario, the -99 lane information will cause the 
link to be removed. 

New location projects have a -99 in the base lane fields 
(e.g., ABLanes/BALanes) attribute information.  If the project is included within the scenario project list, it remains in the network. If the project is not included in the scenario project list, these links get removed.

## Turn Penalties

Turn penalties are used to penalize or prohibit vehicle flows in the
model that cannot (or are not) made in the real world. For example, as freeway
congestion increases, the model might send vehicles down off-ramps and back up 
on-ramps to make use of excess capacity. 

A turn penalty is often employed to prevent this movement. However, turn penalties are based on link
IDs which can change over time as people edit the master link layer.
Updating the turn penalty file may get forgotten. 

The preferred approach is to use link geography to prevent flows. This way,
flow restrictions are clear.

An example is shown below. The US-1 / I-40 interchange near Crossroads
has auxiliary lanes that vehicles use to exit and enter the
freeway. In the real world, it is physically possible for cars to use those
lanes for through travel, but no meaningful volume does so. The image below
shows how the link layer is modified to reflect this without using
turn penalties. Vehicles can follow the red or green paths, but they cannot
travel directly through the interchange on the auxiliary lane as the red and
green paths do not intersect at a node.

![Interchange 2](images/roadway_manager/turnpen1.png)

A second example is shown below at the interchange of US 70 and NC 540 in Brier
Creek. Again, an auxiliary lane exists and technically could be used for through
trips. In the model, there is a small disconnect between the red and green
links. This preserves the look of the link layer but prevents flow. (If the
appearance is not important, the red link could be removed entirely.)

![Interchange 2](images/roadway_manager/turnpen2.png)

A third case is at the intersection of Walnut Street and Piney Plains.

![Interchange 3](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/blob/Nita/WikiImages/intersection3.png)

In nearly every case, turn penalties can be avoided by editing the
link layer.

## Toll Links

For all toll links, enter the toll cost on the base field TollCostT/TollCostNT and 
identify the toll type in the project (p1-p5) TollType field. Note that the 
TollCost represents the total toll for that link. It can be entered as a lump 
sum for a particular section of toll road (e.g., at a toll gantry) or as a cost 
on all links of a project by multiplying the toll cost per mile by the link 
length. 

A link should not be identified with TollCostT/TollCostNT unless it has 
TollCost assigned to it. For now, since the TollCost is a base data item, the 
toll cost value cannot be adjusted in a scenario. If toll gantries are being 
used, care must be taken to make sure that all links on the toll road are 
covered by a gantry to prevent assignment by non-tolled vehicles. 

For TollCost: 
TollType = 'none' (toll is not applied)
TollType = 'Toll' (toll is applied to all vehicles as: SOV – 1x, HOV – 1x, SUT – 2x, MUT – 4x)
TollType = 'HOT' (all vehicles pay toll except HOV: SOV – 1x, HOV – 0x, SUT – 2x; MUT – 4x)

Note that the percentage of vehicles with transponders (TollCostT vs TollCostNT) 
can be changed in the model setup. See parameter 'TransponderRatio'.

For existing toll links (Triangle Expressway and NC 540 from I-40 to NC 55), tolls are applied at the specific links where existing toll gantries are located.

Because future toll gantry locations are unknown, for future toll links (NC540 from NC 55 east), tolls are applied on individual links on a per mile basis using the same rate (transponder $0.20/mile, non-transponder $0.39/mile). 

For Managed Lane projects, the same toll values were used. Note that because of the model structure (congestion and delay are calculated differently and this impacts how traffic is assigned to parallel facilities), the managed lanes had very low assignments. Toll rates may be revisited in the future.

## HCMedian Type

HCMMedian should be coded consistently across the region: 
- Restrictive - 8% capacity increase, with median or barrier and divided facility.
- NonRestrictive - 4% capacity increase, center turn lanes, one-way streets. 
- None – no median, typically two- or four-lane highways with no turn lane, median or barrier. 

Ignored for freeways and superstreets (restrictive median is assumed). 

## Ramps

Ramps are treated differently in TRMG2. Capacities of ramps are not required. During a model 
run, the ramp HCMType takes the classification of a link that it is attached to. 
This change is noted in the scenario_links.dbd layer in the field ‘ramp’. This 
field is added to note that it was originally classified as a ramp but the HCMType 
was changed during the model run. 

In a scenario_links.dbd file, notice that there are no HCMType = ‘ramp’ and Ramp = ‘yes’ for any link that was originally classified as a ramp. Note also that this may result in unexpected classification, especially where ramps are split between the on-ramp end and the 
off-ramp end. For example, in these cases it might classify the on-ramp end as 
“Freeway” and the off-ramp end as “Arterial.”

## Auxiliary Lanes

For controlled access facilities with ramps, a continuous on/off ramp (auxiliary lane) may require special coding. Some examples include: 
* I-40 WB from Wade Ave to Harrison Ave (a continuous on/off ramp between the two interchanges that is just over 1 mile) 
* I-40 EB from Wade Ave to NC 54 (a continuous on/off ramp between Wade and NC 54) 

There is an informal agreement with FHWA (in regards to the MTP and air quality) that any auxiliary lane greater than 1 mile (measured from gore to gore) should be coded as an extra lane of capacity. Thus any auxiliary lane that is less than 1 mile should not be coded as an extra lane of capacity.