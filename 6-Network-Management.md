# Roadway Project Management

## Intro
In TRMG2, highway projects are managed using a master network and a list of
project IDs to include in each scenario.  When a scenario is being created, the
model reads the user-provided list of project IDs, and includes those projects in
the scenario network.

This arrangement facilitates model application in a number of ways.

- Central database of projects
- Avoids repetitive coding tasks
- Provides clarity as to which projects are included in a scenario

This page provides guidance on how to use the project management system, which
has been designed to be lightweight and easy to learn.

## RoadwayProjectList.csv

Each scenario must have a copy of this file as an input.  It is located in the
top level of the scenario directory.

![PList Location](images/roadway_manager/project_list_location.png)

The file contains a single column named "ProjID" along with a list of project
IDs that will be included in the scenario.

![PList](images/roadway_manager/project_list.png)

This file must be present even if no projects are being included in the scenario
(a base year network). To create a base year network, simply create a
RoadwayProjectList.csv file with the ProjID column without including any IDs.

## Master Link Layer
This layer is located in the "master/networks" folder.

![Master Network](images/roadway_manager/master_links.png)

The database contains fields for base and project attributes. During scenario
creation, if the project ID is listed in RoadwayProjectList.csv, the project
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
value will remain 2.

There are multiple sets of project fields (e.g. p1ID, p2ID, p3ID). These are to
accommodate links with overlapping projects. If the p1 fields are filled with
attributes of the A121 project, then project A122 attributes can be placed in
the p2 fields. If you include both A121 and A122 in the same scenario, the one
listed last in RoadwayProjectList.csv will be used. Also, keep projects within
the same project group. In other words, do not use the p1 fields for some links
of A121 and the p2 fields for others.

### New location and road closure projects
During scenario creation, after selecting the appropriate project attributes,
the model takes a second pass of the network.  If any link has -99 lanes in both
directions it is removed.

Knowing this, coding road closures or new-location projects is simple.  For road
closures, the project lane fields contain -99.  If the project is included in
the scenario, the -99 lane information will cause the link to be removed. New
location projects have -99 base lane attribute information.  This way, the links
are removed unless the project is selected for that scenario.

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

In nearly every case, turn penalties can be avoided by editing the
link layer.