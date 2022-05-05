# Overview

TRMG2 contains a generalized transit manager. Given a list of project IDs, it
transfers routes from a master link layer to a scenario link layer. It
also includes reporting features to review how well the process performed.

# How it works

In the master route system, each route includes specific stop locations. These
stop locations are spatially joined to the scenario highway network's node layer.
The scenario route is then created by drawing a route along the path of
scenario nodes.

In future year scenarios, areas of the highway network can look very different
from the base year. For example, a road where a bus ran in the base year may
be closed. This tool will find a new shortest path between the stops that
haven't changed.

# How to manage transit using this tool

## Master Transit Route System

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

## TransitProjectList.csv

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

## rts_creation_results.csv

This report will be located in the same directory as the scenario route system
created by the transit manager. It contains information used to determine if
the transfer process worked well.

![](images/transit_manager/rts_creation_results.png)

The most useful statistics compare the route length between the master and
scenario route systems. Large deviations, either in absolute or percentage
terms, indicate a problem that needs manual review. Additionally, a count of
the number of missing stops is provided.

# Example issues and solutions

The two most common problems encountered are that the scenario route will either
be longer or shorter than the master route.

## Scenario route is too long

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

## Scenario route is too short

When checking the report, you may find that the scenario route is instead much
shorter than the master route. This can often be caused by missing stops in the
master route system. In the image below, the master route is on the left, and it
is missing stops on the east side of the route. The scenario route ends at the
last stop.

![](images/transit_manager/route_too_short.png)

Another potential problem is a long express route with limited or no stops in
the middle of the route. It is possible for the shortest path between stops
to be a different route than what is coded in the master route.

### Shape Stops
To address this, the transit manager can make use of a `shape_stop` attribute
on the master route system. If included in the stop attribute table, any stops
marked with a 1 will be used to help build the route path, but are then removed.
In this way, stops can be used as guideposts for the route without providing
accessibility where none should exist.
