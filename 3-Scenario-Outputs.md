## Intro

Each scenario generates a lot of output data. This wiki page highlights some
of the most important output files that are likely to be reviewed after each
run.

## Loaded Network

outputs/networks/scenario_links.dbd

This roadway layer contains all the detailed assignment results in addition
to several layers of summary fields (e.g. daily flows). This is the layer used
to create all maps and any summary tables related to flows by facility type.

Some key fields to get started:

AB_Flow_Daily / BA_Flow_Daily
Total_Flow_Daily
VMT/VHT/Delay fields by TOD (e.g. AB_VMT_AM, AB_Delay_PM)
AB_VOC_AM (for each period)
AB_TransitFlow / BA_TransitFlow

Keep in mind that most (if not all) fields have pop-up help. Hover over the
field names to get more information.

## SE Data

outputs/sedata/scenario_se.bin

The output SE data contains a large number of fields. Remember that you can
filter which fields are visible using Dataview -> Fields -> Show/Hide... From
that menu, you can start typing the name of a field to find it quickly.

In this file, you can most of the output zonal-level data. For example:

AreaType
access_walk (walk accessibility)
Productions/Attractions for various models (e.g. 'CV' and 'CVa')

## Summaries

outputs/_summaries/

This directory contains the most common maps and tables that you will reference.

V/C Maps
Speed maps (often more useful than V/C maps)
Link summaries (e.g. congested VMT or VHT by facility type and area type)

There are also summaries of DC/MC. While these are most often referenced during
model calibration, they can be useful when comparing two scenarios.

The daily parking matrix is in this directory, which is helpful given that parking
is split over many different matrices and cores. This is a fast way of seeing
aggregate parking-related movements.

Finally, transit summaries are in this directory. Like parking, transit
information is split over a large number of files which are hard to combine
manually. The summaries in this folder (along with the link flows on the link
layer), are a valuable resource.