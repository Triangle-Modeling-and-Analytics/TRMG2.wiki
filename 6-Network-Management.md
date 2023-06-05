# Roadway Management

## Intro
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

## RoadwayProjectList.csv

Each scenario must have a copy of this file as an input.  It is in the
top level of the scenario directory.

![PList Location](images/roadway_manager/project_list_location.png)

The file contains a single column named "ProjID" along with a list of project
IDs that will be included in the scenario.

![PList](images/roadway_manager/project_list.png)

This file must be present even if no projects are being included in the scenario
(a base year network). To create a base year network, simply create a
RoadwayProjectList.csv file with the ProjID column without including any IDs.

## Master Link Layer
This layer is in the "master/networks" folder.

![Master Network](images/roadway_manager/master_links.png)

The layer contains fields for base and project attributes. During scenario
creation, if the project ID is listed in the RoadwayProjectList.csv file, the project
attributes overwrite their base counterparts.

The project attribute fields look like the following.

- p1ID
- p1ABLanes
- p1BALanes
- p1PostedSpeed
- etc.

Say a link has the following attributes:

- ABLanes: 2
- p1ID: A121
- p1ABLanes: 3

If project ID A121 is included in the RoadwayProjectList.csv, then the scenario
network will have an ABLanes value of 3. If A121 is not included, the ABLanes
value will remain 2. During scenario creation, all the fields for a selected 
project will be copied over to the base project attributes (even fields with 
null values) and the field ‘UpdatedWithP’ will be populated with the project ID.
For example, if you add a project in the p1ID field, then you must fill out the 
rest of the p1 fields, unless leave blank intentionally, to ensure the scenario 
will build correctly.

There are multiple sets of project fields (e.g. p1ID, p2ID, p3ID). These are to
accommodate links with overlapping projects. If the p1 fields are filled with
attributes of the A121 project, then project A122 attributes can be placed in
the p2 fields. **If you include both A121 and A122 in the same scenario, the one**
**listed last in RoadwayProjectList.csv will be used and is the one listed in the 
'UpdatedWithP' field.** Also, keep projects within the same project group. In 
other words, do not use the p1 fields for some links of A121 and the p2 fields for 
others. If projects are split between groups, the scenario creation tool will 
attempt to clean up the project IDs by putting them in different groups. If this 
occurs and the scenario tool can reconcile the project IDs into different groups, 
then the scenario tool will need to be restarted to complete the building of the 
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
then the project ID will be treated as a text field in the .csv file and will retain 
the zero.


### New location and road closure projects
During scenario creation, after selecting the appropriate project attributes,
the model takes a second pass of the network.  If any link has -99 lanes in both
directions it is removed.

Knowing this, coding road closures or new-location projects is simple.  For road
closures, the project lane fields (e.g., p1ABLanes/p1BALanes) contain -99.  If 
the project is included in the scenario, the -99 lane information will cause the 
link to be removed. New location projects have a -99 in the base lane fields 
(e.g., ABLanes/BALanes) attribute information.  This way, the links are removed 
unless the project is selected for that scenario.

## Turn Penalties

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

![Interchange 2](images/roadway_manager/turnpen2.png)

In nearly every case, turn penalties can be avoided by editing the
link layer.


# Transit Management
## Overview

TRMG2 contains a generalized transit manager. Given a list of project IDs, it
transfers routes from a master link layer to a scenario link layer. It
also includes reporting features to review how well the process performed.

## How it works

In the master route system, each route includes specific stop locations. These
stop locations are spatially joined to the scenario highway network's node layer.
The scenario route is then created by drawing a route along the path of
scenario nodes.

In future year scenarios, areas of the highway network can look very different
from the base year. For example, a road where a bus ran in the base year may
be closed. This tool will find a new shortest path between the stops that
haven't changed.

## How to manage transit using this tool

### Master Transit Route System

The first requirement is that the model makes use of a master route system. This
route system has every route of interest coded. Scenarios are then created
by choosing from these master routes. As a result, each master route must have a
project ID in a field labeled "ProjID". Multiple routes can have the same
project ID. This allows them to be grouped and turned on or off together. This
is particularly helpful given the need to break real-world transit routes into
two, directional routes in the model. Including "Project 1" in a scenario can
turn on both the east- and westbound sections of that project.

Because the scenario route system is created by linking stops together, stops
also work as guideposts. If a route takes an odd path to serve additional
areas, the stops placed along that path will make sure the scenario route
matches. If a scenario route does not match well, consider adding more stops
(or shape stops - see below).

### TransitProjectList.csv

This file, specific to each scenario, contains a list of transit project IDs to
include.

![](images/transit_manager/transitprojectlist1.png)

Optionally, it can also override the master route attributes. To do so, simply
duplicate a field name from the master route system and enter a value. This
eliminates the need to code duplicate routes simply to capture attribute changes
(e.g. an identical route but with shorter headways). If using the override
columns (as in the picture below), empty cells simply mean that the master
attribute will be used.

![](images/transit_manager/transitprojectlist2.png)

Note on mode codes: see the 'Mode_ID' field in networks/transit_mode_table.csv
to see which integer mode codes line up with which tranit types.

### rts_creation_results.csv

This report will be located in the same directory as the scenario route system
created by the transit manager. It contains information used to determine if
the transfer process worked well.

![](images/transit_manager/rts_creation_results.png)

The most useful statistics compare the route length between the master and
scenario route systems. Large deviations, either in absolute or percentage
terms, indicate a problem that needs manual review. Additionally, a count of
the number of missing stops is provided.

## Example issues and solutions

The two most common problems encountered are that the scenario route will either
be longer or shorter than the master route.

### Scenario route is too long

Sometimes, the scenario route will be longer than the master route. This usually
happens when the spatial join assigns a stop to an incorrect scenario node. The
shortest path might require that the route loop back to reach that node. In
the image below, the master route is on the left. The nearest blue node to the
orange stop is on a different link. Because the stop and node are very near
each other, the spatial join assumes the stop must be on that node. This results
in a route that looks very different, as these parallel links represent two
opposing directions of a highway.

![](images/transit_manager/route_too_long.png)

The solution here is to move the orange stop to the correct blue node in the
master network.

### Scenario route is too short

When checking the report, you may find that the scenario route is instead much
shorter than the master route. This can often be caused by missing stops in the
master route system. In the image below, the master route is on the left, and it
is missing stops on the east side of the route. The scenario route ends at the
last stop.

![](images/transit_manager/route_too_short.png)

Another potential problem is a long express route with limited or no stops in
the middle of the route. It is possible for the shortest path between stops
to be a different route than what is coded in the master route.
