## Intro

Each scenario run generates many output files. This wiki page highlights some
of the most important output files that are likely to be reviewed after each
run.

## Loaded Network

outputs/networks/scenario_links.dbd

This roadway layer contains all the detailed assignment results in addition to 
summary fields (e.g. daily flows). This is the layer used
to create all maps and any summary tables related to flows by facility type.

Some key fields to get started:

- AB_Flow_Daily / BA_Flow_Daily
- Total_Flow_Daily
- VMT/VHT/Delay fields by TOD (e.g. AB_VMT_AM, AB_Delay_PM)
- AB_VOC_AM (for each period)
- AB_TransitFlow / BA_TransitFlow

Keep in mind that most, if not all, fields have pop-up help. Hover over the
field names to get more information.

## SE Data

outputs/sedata/scenario_se.bin

The output SE data contains a large number of fields. Remember that you can
filter which fields are visible using Dataview -> Fields -> Show/Hide... From
that menu, you can start typing the name of a field to find it quickly.

In this file, you can see most of the output zonal-level data. For example:

- AreaType
- access_walk (walk accessibility)
- Productions/Attractions for various models (e.g. 'CV' and 'CVa')

## Summaries

outputs/_summaries/

This directory contains many useful maps, tables and matrices including:

- Congestion cost
- Maps (VOC, speed, count difference)
- Daily parking matrix
- Resident HB and NHB destination choice and mode choice summaries 
- Link summaries (congested VMT, VHT, delay and demand)
- Transit summaries (ridership, passenger miles and hours, transit flow by link)
- VMT and delay (delay, VMT, and VMT impacted by congestion)

Note: files in the trip_conservation folder were used during model development to ensure that trips weren't being lost between model steps. They can be largely ignored.

### Communities of Concern

outputs/_summaries/Communities_of_Concern

This directory has summaries and maps that focus on EJ communities of concern
(e.g. poverty, zero car, and seniors).

As an example, the maps below show the number of jobs that each Poverty CoC zone
can reach in 30 minutes.

![auto](images/community_of_concern/Poverty_CoC_Jobs_auto.png)

![auto](images/community_of_concern/Poverty_CoC_Jobs_transit.png)

## Naming conventions

Various fields and matrix cores follow a trip type naming convention with four
components. For example: W_HB_W_All.

- W: Trip on work tour
- HB: Trip is homebased
- W: Trip purpose is work
- All: Activity duration is "all" (both short and long duration activities)

The look up for all possible combinations can be found [here](https://caliper-corporation.github.io/TRMG2/survey_processing.html#exploratory-data-analysis).

## Matrices

Matrices can be used to summarize and investigate various steps of the model.
The list below shows for each major step of the model where you can find
related matrices.

### Residents
- Parking: output/resident/parking/
- Mode Choice: output/resident/mode (for logsums and probabilities)
- Destination Choice: output/resident/dc (for logsums and probabilities)
- PA trips: output/resident/trip_tables

The PA trip matrices above contain cores from MC and DC. For example:

- dc_v0: person trip matrix from DC for the v0 segment
- mc_sov: person trip SOV matrix from MC
- sov: final person trip SOV matrix that has parking convlution applied

Because NHB models are run after HB models, those matrices are stored separately
here:

output/resident/nhb/dc/trip_matrices