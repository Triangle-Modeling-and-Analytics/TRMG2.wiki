# Intro

Each scenario run generates many output files. This page first highlights some
of the most important output files that are likely to be reviewed after each
run. Also, all model outputs are summarized in a table below.

# Loaded Network

outputs/networks/scenario_links.dbd

This roadway layer contains all the detailed assignment results in addition to 
summary fields (e.g. daily flows). This is the layer used
to create all maps and any summary tables related to flows by facility type.

Some key fields include:

- AB_Flow_Daily / BA_Flow_Daily
- Total_Flow_Daily
- VMT/VHT/Delay fields by TOD (e.g. AB_VMT_AM, AB_Delay_PM)
- AB_VOC_AM (for each period)
- AB_TransitFlow / BA_TransitFlow

Keep in mind that most fields have pop-up explanation. Hover your cursor over the
field names to get more information.

# SE Data

outputs/sedata/scenario_se.bin

The output SE data contains numerous informative fields. Remember that you can
filter which fields are visible using Dataview -> Fields -> Show/Hide... From
that menu, you can start typing the name of a field to find it quickly.

In this file, you can see most of the output zonal-level data. For example:

- AreaType
- access_walk (walk accessibility)
- Productions/Attractions for various models (e.g. 'CV' and 'CVa')

# Summaries

outputs/_summaries/

This directory contains many useful maps, tables and matrices including:

- Congestion cost
- Maps (VOC, speed, count difference)
- Daily parking matrix
- Resident HB and NHB destination choice and mode choice summaries - HB mode shares - The table 'output\_summaries\resident_hb\hb_trip_mode_shares.csv' contains home based trips by mode (sov, hov2, hov3,auto_pay, school_bus, other_auto (non home auto), and the transit modes.  Although some HBU trips may originate from the home, since the model has separate university model, these trips are not included in this summary, however, they are included in the PA trip aggregation

- Link summaries (congested VMT, VHT, delay and demand)- For congested VMT, note that the congested VMT in this file (\scenarios\2050\output\_summaries\roadway_tables) is based off of a VoCE >1.00. The congested VMT included in the VMT_Delay_by_xx file (\scenarios\2050\output\_summaries\VMT_Delay) is based off of a VoCE of >1.0 as well.  For scenario comparison purposes, the congested VMT in the roadway_tables folder should be used.
- Transit summaries (ridership, passenger miles and hours, transit flow by link)
- VMT and delay (delay, VMT, and VMT impacted by congestion)

Note: files in the trip_conservation folder were used during model development to ensure that trips weren't being lost between model steps. They can be largely ignored.

## Equity
The TRMG2 built-in summaries include output performance measures that can support the evaluation of equity for plans or projects. TRMG2’s  synthetic population is used to create three categories of disadvantaged communities at the zonal level. Here, “disadvantaged communities” refer to zones that are identified as having a majority disadvantaged communities/ persons for the given the criteria. 

Calculations: for the given criteria, calculate the percentage of households with that criteria per zone for all zones. Use the zonal percentages to determine the 75th percentile threshold for the region. Any zone above the threshold is identified as a disadvantaged community for the given criteria.    

* Zero car: households with no vehicles 
* Poverty: households that are within 150% of the poverty threshold defined by Census using income, household size, presence of children, and presence of a senior (for example, if the Census 2-person household poverty line is set at $20,000 annual household income, TRMG2 identifies households earning less than $20,000 * 150% = $30,000 as poverty households)
* Senior: households with seniors

These are the following measures of equity.

### Accessibility 
Logsums can be considered a weighted average accessibility. In this analysis, the major accessibility metrics (single occupant vehicles, transit and walk) are the logsums from three separate gravity models. These models take into consideration both the time separation between zones and the number of attractions informed by the diversity of development within the zone.
Accessibility maps are generated using TRMG2 standard outputs joined to the TAZ layer. Initial breakpoints were identified using TransCAD’s “optimal breaks” setting, those breakpoints were then hard coded so that all scenarios use the same cutoffs as the base year scenario. These maps are stored in output/_summaries/accessibility. 

### Jobs within 30 minutes
Using zone to zone travel times for auto, transit, walk and non-auto during the AM period, identify all zonal interchanges with a travel time less than 30 minutes. Identify the number of jobs available at the destination location. Tabulate the number of jobs accessible for all zones identified as poverty, zero car, and senior and store this information on the output socio-economic data table. Generate thematic maps that show the magnitude of jobs available for each zone by disadvantaged community.  These maps are stored in output/_summaries/equity/maps.

### Non-motorized trip share
Using the non-motorized model output by person, aggregate on the household ID and sum the NM trips by household. Calculate the total NM trips and the NM trip share for each disadvantaged community designation. This is stored in output/_summaries/equity/ mode_shares.

### Transit mode share
Using the output from the mode choice model, summarize the mode share (auto and transit) for zones with walk access to transit only. These are in the output/_summaries/equity/mode_shares folder.

### Average commute time
Using zone to zone travel times for auto and transit and the zone to zone home-based work trips calculate a weighted travel time for both modes. Transit uses the total transit time and only the zone interchanges with transit. Summarize the average commute time for auto and the average commute time for transit. These stats are located under output/_summaries/equity/dc_skim_AM.mtx.

### Equity Vehicle-hours of delay and equity congested VMT
Skim the loaded network minimizing congested travel time and skimming delay. Use the output matrices to calculate the average delay and congested VMT for each disadvantaged community (Zero Car, Senior, Poverty) . The congested length CongLength (Skim) is the sum of only those links that are congested within each From/To TAZ trip pair. The length of any non-congested link in a From/To TAZ trip pair is not added to this congested length. The “Length (Skim)” is the sum of the am sov trip length of all links between each From/To TAZ trip pair regardless of whether it is congested or not? These are located under output/_summaries/equity/dc_skim_AM.mtx. This file also has other equity tables that are appropriate for analysis and comparison between scenarios.

# Matrices

Matrices can be used to summarize and investigate various steps of the model.
The list below shows for each major step of the model where you can find
related matrices.

Resident matrices include:
- Parking: output/resident/parking/
- Mode Choice: output/resident/mode (for logsums and probabilities)
- Destination Choice: output/resident/dc (for logsums and probabilities)
- PA trips: \output\resident\trip_matrices\

The PA trip matrices above contain cores from MC and DC. For example:
- dc_v0: person trip matrix from DC for the v0 segment
- mc_sov: person trip SOV matrix from MC
- sov: final person trip SOV matrix that has parking convlution applied

Because NHB models are run after HB models, those matrices are stored separately
here: output/resident/nhb/dc/trip_matrices

# All Outputs
This table summarizes all model outputs.

<table class="table table-striped" style="font-family: helvetica; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;font-size: 20px;">
Folder/Subfolder
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;font-size: 20px;">
Files
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;font-size: 20px;">
Brief Description
</th>
</tr>
</thead>
<tbody>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>_summaries</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
hhstrata.csv
</td>
<td style="text-align:left;">
total number of households within each of the 5 household strata
</td>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
overall_mode_shares_bycounty.bin
</td>
<td style="text-align:left;">
combines all travel markets (resident, university, trucks, airport, external, etc) into total mode share in the model. total trips by mode and county.
</td>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
overall_mode_shares_bytaz.bin
</td>
<td style="text-align:left;">
combines all travel markets (resident, university, trucks, airport, external, etc) into total mode share in the model. total trips by mode and TAZ. 
</td>
</tr>
<tr>
<td style="text-align:left;">
/accessibility
</td>
<td style="text-align:left;">
access_transit.map and access_walk.map
</td>
<td style="text-align:left;">
maps with walk and transit accessibility
</td>
</tr>
<tr>
<td style="text-align:left;">
/equity
</td>
<td style="text-align:left;">
coc_skim_AM.mtx
</td>
<td style="text-align:left;">
TransCAD matrix file with skim data used to calculate the congested travel time, transit time, delay and congested VMT for all disadvantaged communities
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
net_am.net
</td>
<td style="text-align:left;">
TransCAD network file used to generate the above referenced skims
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
taz_designation.csv
</td>
<td style="text-align:left;">
disadvantaged community designation
</td>
</tr>
<tr>
<td style="text-align:left;">
/equity/maps
</td>
<td style="text-align:left;">
DC_Jobs_*.map
</td>
<td style="text-align:left;">
TransCAD maps showing jobs within 30 minutes by auto, nonauto, transit and walk (nonauto mode is both transit and walk)
</td>
</tr>
<tr>
<td style="text-align:left;">
/equity/mode_shares
</td>
<td style="text-align:left;">
hb_trip_mode_shares_*_by_all.csv
</td>
<td style="text-align:left;">
mode share data for all home based trip purposes for disadvantaged community zones
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
hb_trip_stats_by_modeperiod_*_by_all.csv
</td>
<td style="text-align:left;">
mode share data for all home based trip purposes by period for disadvantaged community zones
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
nm_summary_*.csv
</td>
<td style="text-align:left;">
non-motorized share data by trip purposes for disadvantaged community zones
</td>
</tr>
<tr>
<td style="text-align:left;">
/maps
</td>
<td style="text-align:left;">
Count Difference - xx.map
</td>
<td style="text-align:left;">
two sets of Count Difference maps: Color Vision Deficiencies and
Standard Colors
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
speed_xx.map
</td>
<td style="text-align:left;">
speed by TOD maps
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
voc_xx_LOSx.map
</td>
<td style="text-align:left;">
VOC by TOD for LOS D&amp;E maps
</td>
</tr>
<tr>
<td style="text-align:left;">
/MOVES
</td>
<td style="text-align:left;">
xx_assignment_table.csv
</td>
<td style="text-align:left;">
initial files needed for MOVES analysis: link assignment by TOD
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
link_table.csv
</td>
<td style="text-align:left;">
initial files needed for MOVES
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
total_vehicles.csv
</td>
<td style="text-align:left;">
sum of all household vehicles in the study area
</td>
</tr>
<tr>
<td style="text-align:left;">
/parking
</td>
<td style="text-align:left;">
parking_daily.mtx
</td>
<td style="text-align:left;">
flows for parkwalk and parkshuttle
</td>
</tr>
<tr>
<td style="text-align:left;">
/resident_hb
</td>
<td style="text-align:left;">
hb_trip_mode_shares.csv
</td>
<td style="text-align:left;">
total HB person trips by trip type and mode for the resident trip models only. This table does not include HBU trips. While some HBU trips may originate from the home, they are developed in a separate HBU model, and are reported separately.
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
hb_trip_stats_by_modeperiod.csv
</td>
<td style="text-align:left;">
total HB trips by trip type, mode and TOD
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
hb_trip_stats_by_type.csv
</td>
<td style="text-align:left;">
total HB trips by trip type
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
hb_nm_summary.csv
</td>
<td style="text-align:left;">
summary table of resident homebased non-motorized trips coming out of the resident NM model
</td>
</tr>
<tr>
<td style="text-align:left;">
/resident_nhb
</td>
<td style="text-align:left;">
nhb_trip_stats_by_modeperiod.csv
</td>
<td style="text-align:left;">
total NHB trips by trip type, mode and TOD
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
nhb_trip_stats_by_type.csv
</td>
<td style="text-align:left;">
total NHB trips by trip type
</td>
</tr>
<tr>
<td style="text-align:left;">
/roadway_tables
</td>
<td style="text-align:left;">
Congested_VMT_**.csv
</td>
<td style="text-align:left;">
daily and TOD VMT by county/MPO
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
count_comparison_**.csv
</td>
<td style="text-align:left;">
modeled volumes compared to traffic counts (totals, percent dif and
percent RMSE)
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
Link_Summary_**.csv
</td>
<td style="text-align:left;">
link summaries by TOD, HCMType, AreaType including flow, VMT, VHT, delay
and mean speed
</td>
</tr>
<tr>
<td style="text-align:left;">
/transit
</td>
<td style="text-align:left;">
boardings_and_alightings_**.csv
</td>
<td style="text-align:left;">
transit flows by route, access type, mode and period
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
passenger_miles_and_hours.csv
</td>
<td style="text-align:left;">
passenger miles and hours
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
transit_flow_by_link.csv
</td>
<td style="text-align:left;">
transit flows by link
</td>
</tr>
<tr>
<td style="text-align:left;">
/trip_conservation
</td>
<td style="text-align:left;">
triptype_modelstep.csv
</td>
<td style="text-align:left;">
ongoing summary of trips through the generation process
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>airport</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
airport_auto_trips_xx.mtx
</td>
<td style="text-align:left;">
total auto airport trips by TOD (OD format)
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
airport_transit_trips_xx.mtx
</td>
<td style="text-align:left;">
total transit airport trips by TOD (OD format)
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
airport_pa_trips_xx.mtx
</td>
<td style="text-align:left;">
total airport trips by TOD (PA format)
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>assignment</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
/roadway
</td>
<td style="text-align:left;">
feedback_report_xx.csv
</td>
<td style="text-align:left;">
number of feedback iterations required to achieve convergence for each
time period
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
od_veh_trips_xx.mtx
</td>
<td style="text-align:left;">
OD demand for HB and NHB trips for each time period and auto mode
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
od_veh_trips_PM_PKHR.mtx
</td>
<td style="text-align:left;">
PM Peak hour trips; 0.39 factor applied to PM Peak Period to develop PM
Peak hour
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
pmpk_hr_assn.bin
</td>
<td style="text-align:left;">
Link flows, VOC ratios, congested travel times, congested speeds, etc
based on PM Peak hour
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
roadway_assignment_xx.bin
</td>
<td style="text-align:left;">
roadway assignment for a given time period
</td>
</tr>
<tr>
<td style="text-align:left;">
/transit
</td>
<td style="text-align:left;">
xx_access_transittriptype.bin
</td>
<td style="text-align:left;">
Milepost to milepost aggregated transit flows by TOD
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
xx_access_transittriptype_linkflow.bin
</td>
<td style="text-align:left;">
Aggregated total flows (transit and nontransit) by TOD for each transit
mode and access type
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
xx_access_transittriptype_onoff.bin
</td>
<td style="text-align:left;">
On/Off boardings for each route by TOD for each transit mode and access
type
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
xx_access_transittriptype_walkflow.bin
</td>
<td style="text-align:left;">
Transit and non-transit link flows with walk access from origin and/or
walk transfer
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
transit_xx.mtx
</td>
<td style="text-align:left;">
Trip matrices for transit trips by TOD, transit mode and access type in
OD format
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>cv</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
cv_gravity_xx.mtx
</td>
<td style="text-align:left;">
Zone to zone trip matrices for CV, SUT and MUT for four time periods
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>external</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
base_ee_table.mtx
</td>
<td style="text-align:left;">
base EE Auto, MUT and SUT zone to zone trips by TOD
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
ee_trips.mtx
</td>
<td style="text-align:left;">
EE trip matrix by vehicle type and TOD ; daily totals are in the
‘base_ee_table.mtx’
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
ie_od_trips.mtx
</td>
<td style="text-align:left;">
IEEI OD trip table
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
ie_pa_trips.mtx
</td>
<td style="text-align:left;">
IEEI PA trip table
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>networks</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
net_xx_triptype.net
</td>
<td style="text-align:left;">
TransCAD file required for advanced network analysis (shortest path,
critical link etc)
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
scenario_links.dbd
</td>
<td style="text-align:left;">
Link geometry representing the highway transportation network for a
model scenario
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
scenario_routes.dbd
</td>
<td style="text-align:left;">
Transit route geometry including transit line geometry and stop
locations
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>resident</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
dc/logsums
</td>
<td style="text-align:left;">
104 mtx files
</td>
<td style="text-align:left;">
Cluster level logsums ; 12 clusters / w_HBW ; all other trip types
</td>
</tr>
<tr>
<td style="text-align:left;">
/dc/model_files
</td>
<td style="text-align:left;">
208 dcm files
</td>
<td style="text-align:left;">
DC files by each HB trip type by vehicle segment by TOD by cluster/zone
</td>
</tr>
<tr>
<td style="text-align:left;">
/dc/probabilities
</td>
<td style="text-align:left;">
208 mtx files
</td>
<td style="text-align:left;">
DC results ; the probability of trip going from a TAZ to a TAZ/cluster
</td>
</tr>
<tr>
<td style="text-align:left;">
/dc/utilities
</td>
<td style="text-align:left;">
208 mtx files
</td>
<td style="text-align:left;">
DC utilites ; zonal (Total, scaledTotal, ExpScaledTotal); IntraCluster;
cluster (Total)
</td>
</tr>
<tr>
<td style="text-align:left;">
/disagg_model
</td>
<td style="text-align:left;">
SEDmarginals.bin
</td>
<td style="text-align:left;">
Population synthesis results aggregated to TAZs ; HH size, income,
workers
</td>
</tr>
<tr>
<td style="text-align:left;">
/mode/logsums
</td>
<td style="text-align:left;">
104 mtx files
</td>
<td style="text-align:left;">
MC logsums by HB trip type, vehicle segment and TOD
</td>
</tr>
<tr>
<td style="text-align:left;">
/mode/model_files
</td>
<td style="text-align:left;">
104 mdl files
</td>
<td style="text-align:left;">
MC model files by each HB trip type by vehicle segment by TOD
</td>
</tr>
<tr>
<td style="text-align:left;">
/mode/probabilities
</td>
<td style="text-align:left;">
104 mtx files
</td>
<td style="text-align:left;">
MC probabilities by each HB trip type by vehicle segment by TOD
</td>
</tr>
<tr>
<td style="text-align:left;">
/nhb/dc
</td>
<td style="text-align:left;">
NHBTripsForDC.bin
</td>
<td style="text-align:left;">
NHB trips for each zone by trip type by mode by TOD
</td>
</tr>
<tr>
<td style="text-align:left;">
/nhb/dc/model_files
</td>
<td style="text-align:left;">
40 dcm files
</td>
<td style="text-align:left;">
NHB Mode choice files for 40 different mode choice combinations
</td>
</tr>
<tr>
<td style="text-align:left;">
/nhb/dc/probabilities
</td>
<td style="text-align:left;">
40 mtx files
</td>
<td style="text-align:left;">
NHB Mode choice probablities for 40 different mode choice combinations
</td>
</tr>
<tr>
<td style="text-align:left;">
/nhb/dc/trip_matricies
</td>
<td style="text-align:left;">
40 mtx files
</td>
<td style="text-align:left;">
NHB trip matrix as results of destination choice ; total trip matrix and
parking model results
</td>
</tr>
<tr>
<td style="text-align:left;">
/nhb/generation
</td>
<td style="text-align:left;">
generation.bin
</td>
<td style="text-align:left;">
NHB trip generation results ; accessibilities and 116 combinations of
NHB trips
</td>
</tr>
<tr>
<td style="text-align:left;">
/nonmotorized
</td>
<td style="text-align:left;">
_agg_nm_trips_daily.bin
</td>
<td style="text-align:left;">
Aggregation of daily nm trips ; Zonal table with accessibilities and nm
trips
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
7 dcm files
</td>
<td style="text-align:left;">
nm model files
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
7 bin files
</td>
<td style="text-align:left;">
nm person trips for 7 trip types
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
nm_gravity.mtx
</td>
<td style="text-align:left;">
Impedence for gravity model used to distribute walk trips
</td>
</tr>
<tr>
<td style="text-align:left;">
/parking
</td>
<td style="text-align:left;">
ParkAvailability.mtx
</td>
<td style="text-align:left;">
Park availability matrix file
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
ParkingDCProbability.mtx
</td>
<td style="text-align:left;">
Probablity for Parking DC ; submatrices include parking availablity
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
ParkingDCUtility.mtx
</td>
<td style="text-align:left;">
Utility function for Parking DC (matrix format)
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
ParkingLogsums.bin
</td>
<td style="text-align:left;">
Logsums ; parking district, parking costs and prob of shuttle to
work/nonwork
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
8 dcm files
</td>
<td style="text-align:left;">
Model files for ParkandShuttle/ParkandWalk by CBD/Univ and work/nonwork
</td>
</tr>
<tr>
<td style="text-align:left;">
/population_synthesis
</td>
<td style="text-align:left;">
IPUIncidence.bin
</td>
<td style="text-align:left;">
Incidence table used for IPU ; Rows are HHs from the seed database,
which are from PUMA.
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
Synthesized_HHs.bin
</td>
<td style="text-align:left;">
Synthesized housholds
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
Synthesized_Persons.bin
</td>
<td style="text-align:left;">
Synthesized persons
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
Synthesized_Tabulations.bin
</td>
<td style="text-align:left;">
Aggregated zonel level summary of synthesized hh and person table
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
auto_ownership.mdl
</td>
<td style="text-align:left;">
model file for auto ownership (MNL) model file
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
IPU Weights (36 bin files)
</td>
<td style="text-align:left;">
Some weights files generated during IPU iteration
</td>
</tr>
<tr>
<td style="text-align:left;">
/trip_matrices
</td>
<td style="text-align:left;">
pa_per_trips_tour_HB_triptype_xx.mtx
</td>
<td style="text-align:left;">
PA trip table as the results of HB destination choice
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>se_data</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
scenario_se.bin
</td>
<td style="text-align:left;">
zonal model output with 600+ columns
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>skims</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
IntraCluster.mtx
</td>
<td style="text-align:left;">
binary matrix (IC - TAZs within the same Cluster ; IZ - intrazonal)
</td>
</tr>
<tr>
<td style="text-align:left;">
/nonmotorized
</td>
<td style="text-align:left;">
bike_skim.mtx
</td>
<td style="text-align:left;">
distances and times to BIKE from TAZ i to j (even if it is impractical)
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
walk_skim.mtx
</td>
<td style="text-align:left;">
distances and times to WALK from TAZ i to j
</td>
</tr>
<tr>
<td style="text-align:left;">
/roadway
</td>
<td style="text-align:left;">
accessibility_sov_AM.mtx
</td>
<td style="text-align:left;">
distances and FF times for SOV from TAZ i to j
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
avg_skim_tour_triptype_hov/sov.mtx
</td>
<td style="text-align:left;">
matrices for TOD / tour type / trip type / mode (distance, congested
time, cost, TNC cost)
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
skim_hov/sov_xx.mtx
</td>
<td style="text-align:left;">
matrix for each time period / mode
</td>
</tr>
<tr>
<td style="text-align:left;">
/transit
</td>
<td style="text-align:left;">
skim_xx_accessmode_transittype.mtx
</td>
<td style="text-align:left;">
matrix for each time period / access mode / transit type (various costs,
times and distances)
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>tazs</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
scenario_tazs.dbd
</td>
<td style="text-align:left;">
Geographic shape file ; ApproachDensity (number of intersection
approaches per sq mi)
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;">
<strong>university</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
university_trips_xx.mtx
</td>
<td style="text-align:left;">
University trips by time of day and trip type (auto, bike, pnr_lb, w_lb,
walk)
</td>
</tr>
<tr>
<td style="text-align:left;">
/mode/logsums
</td>
<td style="text-align:left;">
28 mtx files
</td>
<td style="text-align:left;">
Logsums of trips by purpose and TOD using the four modes: auto, bike,
w_lb, walk
</td>
</tr>
<tr>
<td style="text-align:left;">
/mode/model_files
</td>
<td style="text-align:left;">
28 mdl files
</td>
<td style="text-align:left;">
Model files parameter by trip type
</td>
</tr>
<tr>
<td style="text-align:left;">
/mode/probabilities
</td>
<td style="text-align:left;">
28 mtx files
</td>
<td style="text-align:left;">
Probability of trips by purpose and TOD using the four modes: auto,
bike, w_lb, walk
</td>
</tr>
</tbody>
</table>
</div>
