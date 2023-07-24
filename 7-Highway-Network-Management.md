# Intro
In TRMG2, highway projects are managed using a master link layer and a list of
project IDs to include in each scenario.  When a scenario is being created, the
scenario creation tool reads the user-provided list of project IDs, and includes those projects in
the scenario network.

This arrangement facilitates model application several ways.

- Central database of projects
- Avoids repetitive coding tasks
- Provides clarity as to which projects are included in a scenario

This page provides guidance on how to use the project management system, which
has been designed to be lightweight and easy to learn.

# RoadwayProjectList.csv

Each scenario must have a copy of this file as an input.  It is in the
top level of the scenario directory.

![PList Location](images/roadway_manager/project_list_location.png)

The file contains a single column named "ProjID" along with a list of project
IDs that will be included in the scenario.

![PList](images/roadway_manager/project_list.png)

This file must be present even if no projects are being included in the scenario
(a base year network). To create a base year network, simply create a
RoadwayProjectList.csv file with the ProjID column without including any IDs.

# Master Link Layer
This layer is in the "master/networks" folder.

![Master Network](images/roadway_manager/master_links.png)

The layer contains fields for base and project attributes. 

# Project Coding

Use 'highway projects' to represent roadway widenings, new alignments or closings. Each project is associated with a user-defined project ID. During scenario creation, if the project ID is listed in the RoadwayProjectList.csv file, the project attributes overwrite their base counterparts.

The project attribute fields include:p1ID, p1ABLanes, p1BALanes, p1PostedSpeed, etc.

Here is an example of a link with the following attributes within the master link layer:

- ABLanes: 2
- p1ID: A121
- p1ABLanes: 3

If project ID A121 is included in the RoadwayProjectList.csv, then the scenario
network will have an ABLanes value of 3 for this link. If A121 is not included, the ABLanes
value will remain 2. 

During scenario creation, ALL fields for a selected 
project will be copied over to the base project attributes (even fields with 
null values) and the field ‘UpdatedWithP’ will be populated with the project ID.
Thus, a project is in the p1ID field, then fill out all remaining p1 fields. If it is left blank intentionally, those scenario values will also be blank (or zero). A good way to avoid this is to copy and paste all network attributes into the p1 attribute fields and manually change those associated with the project. 

Also note that there are multiple sets of project fields (e.g. p1ID, p2ID, p3ID). These 
accommodate links with overlapping projects. If the p1 fields are filled with
attributes of the A121 project, then project A122 attributes can be placed in
the p2 fields. **If you include both A121 and A122 in the same scenario, the one**
**listed last in RoadwayProjectList.csv will be used and is the one listed in the 
'UpdatedWithP' field.** 

It is important to keep projects within the same project group. In 
other words, do not use the p1 fields for some links of A121 and the p2 fields for 
others. If projects are split between groups, the scenario creation tool will 
attempt to clean up the project IDs by putting them in different groups; the scenario tool will need to be restarted to complete the building of the 
scenario.

If you change a two-way link to one-way, then change the direction on the project 
(p1Dir-p5Dir). Also make sure that the project AB/BA lanes correctly match the 
topology and link direction. If not, the scenario will build correctly, but the 
model run will result in an error. 

The project ID fields (p1ID, P2Id, etc) are text fields. In the master_links layer, 
the project ID field can be a decimal number and end in zero (e.g., 182.10), however, 
when a scenario is built using the RoadwayProjectList.csv file and the project ID is 
included in the .csv file, these projects will be treated as numbers and will lose 
the zero at the end. Therefore, if you use project IDs that are numbers, do not end 
them in a zero (e.g.,182.10).  If you begin the project ID with a letter (e.g., A421.10), 
the project ID will be treated as a text field in the .csv file and will retain 
the zero.

## New location and road closure projects
During scenario creation, after selecting the appropriate project attributes,
the model takes a second pass of the network.  If any link has -99 lanes in both
directions it is removed.

Knowing this, coding road closures or new-location projects is simple.  For road
closures, the project lane fields (e.g., p1ABLanes/p1BALanes) contain -99.  If 
the project is included in the scenario, the -99 lane information will cause the 
link to be removed. New location projects have a -99 in the base lane fields 
(e.g., ABLanes/BALanes) attribute information.  This way, the links are removed 
unless the project is selected for that scenario.

# Turn Penalties

Turn penalties are used to penalize or prohibit vehicle flows in the
model that cannot (or are not) made in the real world. For example, as freeway
congestion increases, the model might send vehicles down off ramps and back up the
on ramp to make use of the excess capacity. A turn penalty is often employed
to prevent this movement.

However, turn penalties are stored in a separate file and are not visible when
looking at the link layer. In addition, the turn penalties are based on link
IDs. These link IDs can change over time as people edit the master link layer,
and they will often forget to check/update turn penalties. Because of this,
the preferred approach is to use link geography to prevent flows. This way,
when future editors are working on the layer, it is clear what the restrictions
are.

An example of this is shown below. The US-1 / I-40 interchange near Crossroads
has auxiliary lanes that are used by vehicles exiting and entering the
freeway. In the real world, it is physically possible for cars to use those
lanes for through travel, but no meaningful volume does so. The image below
shows how the TRMG2 link layer is modified to reflect this without using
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

# Toll Links

For toll links, enter the toll cost on the base field TollCostT/TollCostNT and 
identify the toll type in the project (p1-p5) TollType field. Note that the 
TollCost represents the total toll for that link. It can be entered as a lump 
sum for a particular section of toll road (e.g., at a toll gantry) or as a cost 
on all links of a project by multiplying the toll cost per mile by the link 
length. A link should not be identified with TollCostT/TollCostNT unless it has 
TollCost assigned to it. For now, since the TollCost is a base data item, the 
toll cost value cannot be adjusted in a scenario. If toll gantries are being 
used, care must be taken to make sure that all links on the toll road are 
covered by a gantry to prevent assignment by non-tolled vehicles. For TollCost, 
TollType = 'none' (toll is not applied); TollType = 'Toll' (toll is applied to 
all vehicles as: SOV – 1x, HOV – 1x, SUT – 2x, MUT – 4x); TollType = 'HOT' 
(all vehicles pay toll except HOV: SOV – 1x, HOV – 0x, SUT – 2x; MUT – 4x). 
Note that the percentage of vehicles with transponders (TollCostT vs TollCostNT) 
can be changed in the model setup. See parameter 'TransponderRatio'.

# HCMedian Type

HCMMedian should be coded consistently across the region: 
- Restrictive - 8% capacity increase, with median or barrier and divided facility.
- NonRestrictive - 4% capacity increase, center turn lanes, one-way streets. 
- None – no median, typically two or four lane highways with no turn lane or median 
  or barrier. 

Ignored for freeways and superstreets (restrictive median is assumed). 

# Ramps

Ramps are treated differently. Capacities of ramps are not required. During a model 
run, the ramp HCMType takes the classification of a link that it is attached to. 
This change is noted in the scenario_links.dbd layer in the field ‘ramp’. This 
field is added to note that it was originally classified as a ramp but the HCMType 
was changed during the model run. In a scenario_links.dbd file, notice that there 
are no HCMType = ‘ramp’, and the ramp field = ‘yes’ for any link that was originally 
classified as a ramp. Note also that this classification may result in unexpected 
classification, especially where ramps are split between the on-ramp end and the 
off-ramp end. For example, in these cases it might classify the on-ramp end as 
“Freeway” and the off-ramp end as “Arterial.”

# Auxiliary Lanes

For control of access facilities with ramps. If there is an auxiliary lane or 
continuous lane between ramp termini, then the lane should be coded as an additional 
general-purpose lane. If the distance is less than one mile, the auxiliary lane 
should not be added to the number of through lanes. Note that in the transfer of the 
routes from the master routes layer to the scenario routes layer that the route IDs 
will change.  However, in the scenario_routes layer, the ProjID, the scenario route 
ID (Route_ID) and the master route ID (Master_Route_ID) will be included.

