**[[HOME|Home]] » [[NetTools|nettools]] » Roadway Manager**

## Intro
In TRMG2, highway projects are managed using a master network and a list of
project IDs to include in each scenario.  When a scenario is being created, the
model reads the user-provided list of project IDs, and includes those projects in
the scenario network.

This arrangement facilitates model application in a number of ways.

  * Central database of projects
  * Avoids repetitive coding tasks
  * Provides clarity as to which projects are included in a scenario

This page provides guidance on how to use the project management system, which
has been designed to be light weight and easy to learn.

## RoadwayProjectList.csv

Each scenario must have a copy of this file as an input.  It is located in the
top level of the scenario directory.

![PList Location](images/project_list_location.png)

The file contains a single column named "ProjID" along with a list of project
IDs that will be included in the scenario.

![PList](images/project_list.png)

This file must be present even if no projects are being included in the scenario
(a base year network).  In this case, the "ProjID" column would simply be blank.

## Master Link Layer
This layer is located in the "master/networks" folder.

![Master Network](images/master_links.png)

The database contains fields for base and project attributes. During scenario
creation, if the project ID is listed in RoadwayProjectList.csv, the project
attributes overwrite their base counter parts.

The project attribute fields look like the following.

  * p1ID
  * p1ABLanes
  * p1BALanes
  * p1PostedSpeed
  * etc.

Say a link has the following attributes:

  * ABLanes: 2
  * p1ID: A121
  * p1ABLanes: 3

If project ID A121 is included the RoadwayProjectList.csv, then the scenario
network will have an ABLanes value of 3. If A121 is not included, the ABLanes
value will remain 2.

There are multiple sets project fields (e.g. p1ID, p2ID, p3ID). These are to
accomomdate links with overlapping projects. If the p1 fields are filled with
attributes of the A121 project, then project A121 attributes can be placed in
the p2 fields. If you include both A121 and A122 in the same scenario, the one
listed last in RoadwayProjectList.csv will be used.

### New location and road closure projects
During scenario creation, after selecting the appropriate project attributes,
the model takes a second pass of the network.  If any link has -99 lanes in both
directions it is removed.

Knowing this, coding road closures or new-location projects is simple.  For road
closures, the project lanes fields contain -99.  If the project is included in
the scenario, the -99 lane information will cause the link to be removed. New
location projects have -99 base lane attribute information.  This way, the links
are removed unless the project is selected for that scenario.
