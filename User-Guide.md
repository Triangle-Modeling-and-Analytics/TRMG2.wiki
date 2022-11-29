<div id="model-steps" class="section level1">
<h1>4 Model Step Details</h1>

<table class="table table-striped" style="font-family: helvetica; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 18px;">
Sub-step
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 18px;">
Brief Explanation
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 18px;">
Input Files
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 18px;">
Output Files
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 18px;">
rsc file
</th>
</tr>
</thead>
<tbody>
<tr grouplength="4">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Initial Processing</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Create Initial Output Files
</td>
<td style="text-align:left;width: 10cm; ">
Scenario folder structure and geographic files are produced.
</td>
<td style="text-align:left;">
master network, master route system, master TAZ layer
</td>
<td style="text-align:left;">
scenario network, routes, TAZs
</td>
<td style="text-align:left;">
01 - CreateScenario.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Network Calculators
</td>
<td style="text-align:left;width: 10cm; ">
Initial network calculations (capacity and speed); network and SE data
error checks; area type and smoothed area type calculated; CC speeds,
bus speeds and other attributes set; highway and transit networks
created.
</td>
<td style="text-align:left;">
scenario hwy line layer, scenario transit route system, various factor
tables
</td>
<td style="text-align:left;">
prepared line layers, networks and skims
</td>
<td style="text-align:left;">
02 - Network Calculations.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Accessibility
</td>
<td style="text-align:left;width: 10cm; ">
Calculates accessibility measures: Gini-Simpson Diversity Index,
Walkability Score, Insersection terms. Calculates attractions used for
walkability model, percent of a TAZ near bus stops, and TNC wait times.
</td>
<td style="text-align:left;">
base attraction rates, accessibility parameters, all streets layer
</td>
<td style="text-align:left;">
modified SE data, accessibiity skims
</td>
<td style="text-align:left;">
03 - Accessibility.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Population Synthesis
</td>
<td style="text-align:left;width: 10cm; ">
Calculates popsyn marginals from ACS data using disaggregate curves for
HHsize, income and workers. Runs TransCAD population synthesizer.
Matches HH marginals and attempts to match person marginals using PUMS
for seed data. Determines HH auto ownership.
</td>
<td style="text-align:left;">
PUMS seed data, ACS marginals, SE data
</td>
<td style="text-align:left;">
synthesized HHs, synthesized population
</td>
<td style="text-align:left;">
04 - PopulationSynthesis.rsc
</td>
</tr>
<tr grouplength="5">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Generation Models</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Home-based Productions
</td>
<td style="text-align:left;width: 10cm; ">
Household and person data are modified to create seniors, children,
worker, accessibilities, etc. The estimated production factors are
applied to get zonal trip productions by trip type. Separately,
calibration factors are applied that provide transparency on the
original and the final calibrated values.
</td>
<td style="text-align:left;">
HH file, person file, SE data and production rates
</td>
<td style="text-align:left;">
resident trip productions by time of day within scenario_se.bin
</td>
<td style="text-align:left;">
05 - ResidentProductions.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Airport
</td>
<td style="text-align:left;width: 10cm; ">
Simple airport model that generates and distributes airport trips. Mode
choice occurs within the feedback loop and uses N_HB_O_Long
probabilities.
</td>
<td style="text-align:left;">
directionality, model and tod (3 csv files)
</td>
<td style="text-align:left;">
airport_auto_trips, airport_pa_trips, airport_transit_trips (x 4 time
periods = 12 matrices)
</td>
<td style="text-align:left;">
Airport.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
University
</td>
<td style="text-align:left;width: 10cm; ">
Separate model that generates and distributes university trips by 6
different trip purposes and 5 different modes.
</td>
<td style="text-align:left;">
modes (5), university attraction rates, directionality, gravity,
production rates, tod, trip rates (11 csv files)
</td>
<td style="text-align:left;">
university_trips (x 4 time periods = 4 matrices)
</td>
<td style="text-align:left;">
University.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Externals
</td>
<td style="text-align:left;width: 10cm; ">
Model that generates and distributes EE, IE and EI trips.
</td>
<td style="text-align:left;">
ee - tod and seed ieei - directionality, gravity, model, tod, transit (7
csv files)
</td>
<td style="text-align:left;">
ie_pa_trips.mtx, ie_od_trips.mtx
</td>
<td style="text-align:left;">
External Models.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Commercial Vehicles
</td>
<td style="text-align:left;width: 10cm; ">
Applies a basic QRFM approach with Ps = As and GM trip distribution.
</td>
<td style="text-align:left;">
generation, gravity by tod, tod (6 csv files)
</td>
<td style="text-align:left;">
cv_gravity (x 4 time periods = 4 matrices)
</td>
<td style="text-align:left;">
Commercial Vehicles.rsc
</td>
</tr>
<tr grouplength="3">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>NonMotorized Models</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
NonMotorized Choice
</td>
<td style="text-align:left;width: 10cm; ">
Vehicles per adult, income per person, and age variables are calculated.
The binary choice model is applied by looping over each trip type and
spliting trips into motorized and non-motorized. Non-motorized
indicators are added to the person table, giving person level data for
NM trips.
</td>
<td style="text-align:left;">
household and person data, accessibilities, walk accessibility
attractions, walk skims, coefficient files
</td>
<td style="text-align:left;">
daily aggregated NM trips (bin) NHB NM trips by trip purpose (7 bin
files) nm_gravity matrix
</td>
<td style="text-align:left;">
06 - NonMotorized.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
NM Distribution
</td>
<td style="text-align:left;width: 10cm; ">
Trips are aggregated to TAZs and a gravity model is applied using walk
accessibility attractions and walk skims.
</td>
<td style="text-align:left;">
NA
</td>
<td style="text-align:left;">
NA
</td>
<td style="text-align:left;">
NA
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
NM Time-of-Day
</td>
<td style="text-align:left;width: 10cm; ">
The trip table is split into NM trips by TOD using the same TOD factors.
</td>
<td style="text-align:left;">
NA
</td>
<td style="text-align:left;">
NA
</td>
<td style="text-align:left;">
NA
</td>
</tr>
<tr grouplength="2">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Time of Day</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Aggregation to Zones
</td>
<td style="text-align:left;width: 10cm; ">
Up to this point the models are disaggregate (by persons and/or HHs). At
this step, data is aggregated by TAZ and added to the sedata output
file. Market segments get collapsed except for work trips.
</td>
<td style="text-align:left;">
Disaggregate person and HH data
</td>
<td style="text-align:left;">
scenario_se.bin
</td>
<td style="text-align:left;">
07 - Aggregation.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Time of Day Split
</td>
<td style="text-align:left;width: 10cm; ">
TOD factors get applied to resident HB models. The remainder of the
model steps will feedback by TOD.
</td>
<td style="text-align:left;">
TOD factors and resident trip productions
</td>
<td style="text-align:left;">
resident trip productions by TOD in scenario_se.bin
</td>
<td style="text-align:left;">
08 - Time of Day.rsc
</td>
</tr>
<tr grouplength="2">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Skimming</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Roadway Skims
</td>
<td style="text-align:left;width: 10cm; ">
A skim matrix for the highway network is created which includes
zone-to-zone congested travel time, distance, and toll cost. Also
because TOD happens later, directionality is applied here to create
skims that are a weighted average of the PA and AP travel time.
</td>
<td style="text-align:left;">
highway network, TAZ file, SE table, DirectionFactorsSkims tabel.
</td>
<td style="text-align:left;">
output
</td>
<td style="text-align:left;">
10 - Skimming.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Transit Skims
</td>
<td style="text-align:left;width: 10cm; ">
Skims for each transit mode and access mode by TOD are created.
</td>
<td style="text-align:left;">
transit route layer, transit mode table, access mode, transit network
(tnw)
</td>
<td style="text-align:left;">
output
</td>
<td style="text-align:left;">
NA
</td>
</tr>
<tr grouplength="4">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Home-based Choice Models</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Parking Probabilities
</td>
<td style="text-align:left;width: 10cm; ">
Auto travelers parking location and mode (walk or transit) from parking
lot to final destination is determined; only applied to parking
districts (CBD and universities with limited, paid parking). Results of
the parking model influence both mode choice and destination choice.
</td>
<td style="text-align:left;">
SE data, walk skim
</td>
<td style="text-align:left;">
output
</td>
<td style="text-align:left;">
11 - Parking.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Mode Probabilities
</td>
<td style="text-align:left;width: 10cm; ">
Aggregate mode choice probabilities between zonal pairs are calculated.
</td>
<td style="text-align:left;">
SE data, synthesized household table, transit mode, access modes,
roadway and transit skims, trip production rates
</td>
<td style="text-align:left;">
output
</td>
<td style="text-align:left;">
12 - Mode Choice.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Destination Probabilities
</td>
<td style="text-align:left;width: 10cm; ">
Jobs are split into high- and low-earning and then destination choice
probabilities are calculated.
</td>
<td style="text-align:left;">
SE table, Args.ResDCAttrRates, Args.ResTODFactors, Args.ResDCSizeCoeffs,
skim files, shadow price
</td>
<td style="text-align:left;">
output
</td>
<td style="text-align:left;">
13 - Destination Choice.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Application of Probabilities
</td>
<td style="text-align:left;width: 10cm; ">
A destination choice matrix by trip purpose and TOD is created.
</td>
<td style="text-align:left;">
SE table, destination choice probability matrix, mode choice probability
matrix
</td>
<td style="text-align:left;">
output_matrices
</td>
<td style="text-align:left;">
NA
</td>
</tr>
<tr grouplength="2">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Non-Home-Based Models</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
NHB Generation by Mode
</td>
<td style="text-align:left;width: 10cm; ">
NHB trips based on HB trip attraction ends are generated.
</td>
<td style="text-align:left;">
HB trip matrices, SE table, TOD factor, NHB generation parameters
</td>
<td style="text-align:left;">
nhb_dir + “/generation.bin”
</td>
<td style="text-align:left;">
14 - NHB Models.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
NHB Destination Choice
</td>
<td style="text-align:left;width: 10cm; ">
The destination choice models for NHB purposes are run.
</td>
<td style="text-align:left;">
SE table, nhb_dir + “/generation.bin”, intraClusterMtx = skims_folder +
“IntraCluster.mtx”, NHB DC coefficients
</td>
<td style="text-align:left;">
NHBTripsForDC.bin, NHB model files, NHB probability files, total NHB
trips
</td>
<td style="text-align:left;">
NA
</td>
</tr>
<tr grouplength="3">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Special Market DC &amp; MC</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Airport MC
</td>
<td style="text-align:left;width: 10cm; ">
Airport trips are generated and distributed.
</td>
<td style="text-align:left;">
SE table, highway skim files, airport model file, highway network,
airport_tod factor
</td>
<td style="text-align:left;">
Airport trips production in SE table, airport_pa_trips.mtx
</td>
<td style="text-align:left;">
Airport.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
University DC &amp; MC
</td>
<td style="text-align:left;width: 10cm; ">
University trips are generated and distributed by mode and TOD.
</td>
<td style="text-align:left;">
SE table, university production rates, attraction rates, tod, gravity,
highway skims, mode share probability, directionality factor
</td>
<td style="text-align:left;">
Productions and attractions added to SE table, university_**.mtx
</td>
<td style="text-align:left;">
University.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Commercial Vehicles DC
</td>
<td style="text-align:left;width: 10cm; ">
CV trips are generated and distributed.
</td>
<td style="text-align:left;">
SE table, CV trip rate, highway skim
</td>
<td style="text-align:left;">
cv trip generation in SE table
</td>
<td style="text-align:left;">
Commercial Vehicles.rsc
</td>
</tr>
<tr grouplength="4">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Roadway Assignment</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Create Assignment Matrices
</td>
<td style="text-align:left;width: 10cm; ">
Four TOD matrices for HB, NHB, Airport and University trips are
generated. Auto person trips from resident matrices are categorized as
SOV1, HOV2, HOV3 using occupancy/ shares factors and are then converted
to vehicle trips assigned using directionality factors. Trip
conservation snapshots are taken along the way to see if trips are lost.
</td>
<td style="text-align:left;">
directionality_factors.csv; other_shares_hb.csv
</td>
<td style="text-align:left;">
trip_conservation.csv
</td>
<td style="text-align:left;">
16 - Create Assignment Matrices.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Pre Assignment
</td>
<td style="text-align:left;width: 10cm; ">
Network check to see if HOV lanes exist. If present, HOV lanes will be
excluded from SOV and truck assignment.
</td>
<td style="text-align:left;">
vot_params.csv
</td>
<td style="text-align:left;">
n/a
</td>
<td style="text-align:left;">
17 - Roadway Assignment.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
AM/MD/PM/NT Assignment
</td>
<td style="text-align:left;width: 10cm; ">
Assigns trips in four TOD matrices to the roadway network in parallel
order with feedback loops for each TOD period.
</td>
<td style="text-align:left;">
scenario_links, od_veh_trips_**.mtx, vot_params.csv, net_TOD_mode.net
</td>
<td style="text-align:left;">
scenario_links and net_TOD_mode.net
</td>
<td style="text-align:left;">
NA
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Post Assignment
</td>
<td style="text-align:left;width: 10cm; ">
Updates congested travel time on the route network, bus speeds, and
%RMSE for skims used to achieve convergence.
</td>
<td style="text-align:left;">
scenario_links, skim_sov/hov_TOD.mtx
</td>
<td style="text-align:left;">
scenario_links, skim_sov/hov_TOD.mtx
</td>
<td style="text-align:left;">
NA
</td>
</tr>
<tr grouplength="1">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Convergence</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Convergence
</td>
<td style="text-align:left;width: 10cm; ">
Calculates %RMSE for each zonal pair on SOV/HOV TOD matrices used in
assignment (transit links and low demand ij pairs are ignored). Once the
%RMSE for CongTime for all pairs, for each purpose, show minimal
residual difference from the previous CongTime, the model converges.
</td>
<td style="text-align:left;">
scenario_links, skim_sov/hov_TOD.mtx
</td>
<td style="text-align:left;">
avg_skim_TOD_Purp_hov/sov.mtx
</td>
<td style="text-align:left;">
17 - Roadway Assignment.rsc
</td>
</tr>
<tr grouplength="1">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Hourly Roadway Assignment</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Peak Hour Roadway Assignment
</td>
<td style="text-align:left;width: 10cm; ">
Assigns peak hour volumes of the PM period (pkhr factor = .39) to one
hour of capacity
</td>
<td style="text-align:left;">
scenario_links, od_veh_trips_PM.mtx
</td>
<td style="text-align:left;">
pmpk_hr_assn.bin, od_veh_trips_PM_PKHR.mtx
</td>
<td style="text-align:left;">
17 - Roadway Assignment.rsc
</td>
</tr>
<tr grouplength="2">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Transit Assignment</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Create Transit Matrices
</td>
<td style="text-align:left;width: 10cm; ">
Creates matrices including airport, NHB, university and external transit
trips.
</td>
<td style="text-align:left;">
NA
</td>
<td style="text-align:left;">
trip_matrices
</td>
<td style="text-align:left;">
18 - Transit Assignment.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Run Transit Assignment
</td>
<td style="text-align:left;width: 10cm; ">
Assigns combined transit matrix files to transit network and route
system.
</td>
<td style="text-align:left;">
mtx_file, net_file
</td>
<td style="text-align:left;">
FlowTable, OnOff, TransitLinkFlows, WalkFlow
</td>
<td style="text-align:left;">
NA
</td>
</tr>
<tr grouplength="2">
<td colspan="5" style="size:16; background-color: lightgrey">
<strong>Summaries</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Maps
</td>
<td style="text-align:left;width: 10cm; ">
Creates maps that show count difference; speed by TOD; VOC by TOD for
LOS D &amp; LOS E.
</td>
<td style="text-align:left;">
several
</td>
<td style="text-align:left;">
output_summaries
</td>
<td style="text-align:left;">
19 - Summaries.rsc
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Calibration Reports
</td>
<td style="text-align:left;width: 10cm; ">
Creates summary reports that show model results.
</td>
<td style="text-align:left;">
several
</td>
<td style="text-align:left;">
output_summaries
</td>
<td style="text-align:left;">
NA
</td>
</tr>
</tbody>
</table>
</div>
<div id="modifiable-inputs" class="section level1">
<h1>Modifiable Inputs</h1>

<table class="table table-striped" style="font-family: helvetica; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 18px;">
Files
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 18px;">
Brief Description
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 18px;">
Data Development
</th>
</tr>
</thead>
<tbody>
<tr grouplength="3">
<td colspan="3" style="size:16; background-color: lightgrey">
<strong>Networks</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
scenario_routes.rts
</td>
<td style="text-align:left;width: 10cm; ">
Transit route system network used in a scenario.
</td>
<td style="text-align:left;">
Model User
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
scenario_links.dbd
</td>
<td style="text-align:left;width: 10cm; ">
Highway network used in a scenario including highway and transit only
links.
</td>
<td style="text-align:left;">
Model User
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
init_cong_time.bin
</td>
<td style="text-align:left;width: 10cm; ">
Congested travel times from a tightly converged model run used as a
‘warm start’ for feedback in Choice Models.
</td>
<td style="text-align:left;">
Caliper/Model User
</td>
</tr>
<tr grouplength="1">
<td colspan="3" style="size:16; background-color: lightgrey">
<strong>SE Data</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
scenario_se.bin
</td>
<td style="text-align:left;width: 10cm; ">
TAZ-level socio-economic data including HH, pop, population descriptive
variables, employment, univ stud, K12 stud, parking data, external
station perc
</td>
<td style="text-align:left;">
Census, MPOs, TJCOG (CommunityViz)
</td>
</tr>
</tbody>
</table>
</div>
<div id="unodifiable-inputs" class="section level1">
<h1>Unodifiable Inputs</h1>

<table class="table table-striped" style="font-family: helvetica; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 18px;">
Files
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 18px;">
Brief Description
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 18px;">
Data Development
</th>
</tr>
</thead>
<tbody>
<tr grouplength="2">
<td colspan="3" style="size:16; background-color: lightgrey">
<strong>Accessibility</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
accessibilities.csv
</td>
<td style="text-align:left;width: 10cm; ">
Parameters for gamma function and attraction rates which will be used
for the walkability model and the GS index.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
attraction_rates.csv
</td>
<td style="text-align:left;width: 10cm; ">
Attraction rates used for the walkability model and the GS index.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr grouplength="3">
<td colspan="3" style="size:16; background-color: lightgrey">
<strong>Airport</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
airport_directionality.csv
</td>
<td style="text-align:left;width: 10cm; ">
Directionality factors to convert airport PA matrix into OD format.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
airport_model.csv
</td>
<td style="text-align:left;width: 10cm; ">
Coefficients for calculating airport production.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
airport_tod.csv
</td>
<td style="text-align:left;width: 10cm; ">
Time of day factors.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr grouplength="1">
<td colspan="3" style="size:16; background-color: lightgrey">
<strong>Assignment</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
vot_params.csv
</td>
<td style="text-align:left;width: 10cm; ">
Values representing what a driver is willing to pay to save time by
using a limited access toll facility. The values have been calibrated to
match modeled and observed volumes.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr grouplength="3">
<td colspan="3" style="size:16; background-color: lightgrey">
<strong>CV</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
cv_generation.csv
</td>
<td style="text-align:left;width: 10cm; ">
Coefficients by variable and CV type (CV, SUT, MUT).
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
cv_gravity_xx.csv
</td>
<td style="text-align:left;width: 10cm; ">
Gravity model inputs by CV type.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
cv_tod.csv
</td>
<td style="text-align:left;width: 10cm; ">
TOD factors by CV type.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr grouplength="7">
<td colspan="3" style="size:16; background-color: lightgrey">
<strong>External</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
ee_tod.csv
</td>
<td style="text-align:left;width: 10cm; ">
EE trip % by vehicle type (auto, SUT, MUT) and TOD. Percentages are the
same for each vehicle type and are borrowed.
</td>
<td style="text-align:left;">
The data available was not adequate to calculate EE TOD shares. Instead,
CV factors were used.
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
ee-seed.csv
</td>
<td style="text-align:left;width: 10cm; ">
EE beginning value for EE trip calculations from O_TAZ to D_TAZ for
three vehicle types (auto, SUT, MUT).
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
ieei_directionality.csv
</td>
<td style="text-align:left;width: 10cm; ">
IEEI PA factors by vehicle type and TOD. Same value across vehicle
types.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
ieei_gravity.csv
</td>
<td style="text-align:left;width: 10cm; ">
Gravity model coefficients.
</td>
<td style="text-align:left;">
IE/EI trips are controlled by external station volumes after EE travel
is subtracted. These trips are distributed using a gravity model. For
this model form, attractions and gamma parameters must be estimated.
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
ieei_model.csv
</td>
<td style="text-align:left;width: 10cm; ">
Coefficient for employment and population variables.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
ieei_tod.csv
</td>
<td style="text-align:left;width: 10cm; ">
TOD factors for IEEI trips.
</td>
<td style="text-align:left;">
The data available was not adequate to calculate IE/EI TOD shares.
Instead, N_HB_OD_Long factors were used (similar to HBO in other
models). Compared to using work trips, this shifts demand from the AM
and PM periods into the off peak. These travelers (e.g. with long
commutes to work) need to leave earlier in the day. They cross the model
boundary earlier (and later) than internal residents.
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
ieei_transit.csv
</td>
<td style="text-align:left;width: 10cm; ">
Zone to zone IEEI transit trips by transit type and period.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr grouplength="6">
<td colspan="3" style="size:16; background-color: lightgrey">
<strong>Networks</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
_rts_creation_results.csv
</td>
<td style="text-align:left;width: 10cm; ">
Output file comparing scenario transit route dimensions to the master.
Comparisons can be used to determine if the scenario route was created
correctly.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
bus_speeds.csv
</td>
<td style="text-align:left;width: 10cm; ">
Factors applied to auto speeds to get bus speeds for local and express
buses. The factors are based on HCMType and area type.
</td>
<td style="text-align:left;">
Caliper/ borrowed from SCAG model
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
capacity.csv
</td>
<td style="text-align:left;width: 10cm; ">
LOS D and E hourly lane capacities calculated using HCMType and area
type.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
capacity_period_factors.csv
</td>
<td style="text-align:left;width: 10cm; ">
Hours of capacity assigned to each TOD period.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
ff_speed_alpha_beta.csv
</td>
<td style="text-align:left;width: 10cm; ">
Adjustment factors applied to posted speeds to reflect realistic travel
speeds, including HCMType, AreaType, ModifyPosted, Alpha and Beta
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
transit_mode_table.csv
</td>
<td style="text-align:left;width: 10cm; ">
Classifiction of transit modes in the network and the in vehicle trave
time (IVTT), dwell, on/off times for each mode.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr grouplength="1">
<td colspan="3" style="size:16; background-color: lightgrey">
<strong>Resident</strong>
</td>
</tr>
<tr grouplength="1">
<td colspan="3" style="size:16; background-color: #F1F1F1">
<em> /auto_ownership</em>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 4em;" indentlevel="2">
ao_coefficients.csv
</td>
<td style="text-align:left;width: 10cm; ">
Coefficients for calculating the utility function of auto ownership
discrete choice multinomial logistic (MNL) regression model
</td>
<td style="text-align:left;">
Variables from the synthetic population and zonal accessibility to make
predictions
</td>
</tr>
<tr grouplength="4">
<td colspan="3" style="size:16; background-color: #F1F1F1">
<em>/dc</em>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
dc_attr_rates.csv
</td>
<td style="text-align:left;width: 10cm; ">
Attraction rate for home based work trips (double constrain)
</td>
<td style="text-align:left;">
regression model estimated from the survey data
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
dc_size_terms.csv
</td>
<td style="text-align:left;width: 10cm; ">
Factor for each destination zone representing how many individual
choices are in that zone. The term itself is a linear combination of
employment variables and their coefficients.
</td>
<td style="text-align:left;">
Observed choice data (observed OD)
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
shadow_prices.bin
</td>
<td style="text-align:left;width: 10cm; ">
This is an extra term in the utility equation that is adjusted
iteratively to match predicted attractions (double constrain). Shadow
price can represent the unknown cost (impedance) of a choosing a
destination.
</td>
<td style="text-align:left;">
Crated in model estimation iteration
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
16 more csv files
</td>
<td style="text-align:left;width: 10cm; ">
Coefficients for destination models by trip type (3 work tour and 5
non-work tour types) by zone/cluster.
</td>
<td style="text-align:left;">
Statistical model estimation
</td>
</tr>
<tr grouplength="3">
<td colspan="3" style="size:16; background-color: #F1F1F1">
<em>/disagg_model</em>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
income_curves.csv
</td>
<td style="text-align:left;width: 10cm; ">
The curve used to create synthesised income categories for each zone
from income ratio. It is used in synthesizing the population of
residents.
</td>
<td style="text-align:left;">
Estimated from ACS 5-year file
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
size_curves.csv
</td>
<td style="text-align:left;width: 10cm; ">
The curve used to create synthesised household size (1, 2, 3, 4+) for
each zone from average size. It is used in synthesizing the population
of residents.
</td>
<td style="text-align:left;">
Multiple data product
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
worker_curves.csv
</td>
<td style="text-align:left;width: 10cm; ">
The curve used to create synthesised household workers (0, 1, 2, 3+) for
each zone from average size. It is used in synthesizing the population
of residents.
</td>
<td style="text-align:left;">
Estimated from CTPP data
</td>
</tr>
<tr>
<td style="text-align:left;">
calibration_factors.csv
</td>
<td style="text-align:left;width: 10cm; ">
The calibration factors are the ratio of the observed to modeled trips.
They are applied to ensure total trip making matches the survey (based
on trip weight).
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
production_rates.csv
</td>
<td style="text-align:left;width: 10cm; ">
Trip generation production rates for 8 trip types.
</td>
<td style="text-align:left;">
Household survey use decision Trees (DT)
</td>
</tr>
<tr>
<td style="text-align:left;">
Target_HB_MCShares.csv
</td>
<td style="text-align:left;width: 10cm; ">
The targets of home-based trips that the mode choice ASCs were
calibrated to match. Cell is the % of each mode.
</td>
<td style="text-align:left;">
Generated from the survey for each combination of trip purpose and HH
market segment.
</td>
</tr>
<tr>
<td style="text-align:left;">
8 *_nest.csv files
</td>
<td style="text-align:left;width: 10cm; ">
Parent nest coefficient for each HB trip type.
</td>
<td style="text-align:left;">
household survey, transit parent nest coefficients are from transit
submodel
</td>
</tr>
<tr>
<td style="text-align:left;">
8 more csv files
</td>
<td style="text-align:left;width: 10cm; ">
Coefficient used for utility functions by each HB trip type (5 for
Nonwork HB trips; 3 for work HB trips). Note NHB mode is conditional
based on the mode of the HB leg of the tour. So NHB are not included
here. Note not all modes are available for all trip types (e.g. knr and
pnr does not apply to K12 trips.)
</td>
<td style="text-align:left;">
household survey, onboard survey,FTA/STOPS guidance(for those mode that
does not exist today)
</td>
</tr>
<tr>
<td style="text-align:left;">
nhb_dc_size_terms.csv
</td>
<td style="text-align:left;width: 10cm; ">
Factor for each destination zone representing how many individual
choices are in that zone. The term itself is a linear combination of
employment variables (K12 also used for auto trips).
</td>
<td style="text-align:left;">
Developed based on observed choice data (observed OD)
</td>
</tr>
<tr>
<td style="text-align:left;">
nhb_n_auto_dc.csv
</td>
<td style="text-align:left;width: 10cm; ">
Destination choice model coefficients for non-work non-HB trips by auto
</td>
<td style="text-align:left;">
Observed OD
</td>
</tr>
<tr>
<td style="text-align:left;">
nhb_transit_dc.csv
</td>
<td style="text-align:left;width: 10cm; ">
Destination choice model coefficients for non-HB trips by transit
</td>
<td style="text-align:left;">
Observed OD
</td>
</tr>
<tr>
<td style="text-align:left;">
nhb_w_auto_dc.csv
</td>
<td style="text-align:left;width: 10cm; ">
Destination choice model coefficients for work non-HB trips by auto
</td>
<td style="text-align:left;">
Observed OD
</td>
</tr>
<tr>
<td style="text-align:left;">
nhb_walkbike_dc.csv
</td>
<td style="text-align:left;width: 10cm; ">
Destination choice model coefficients for non-work non-HB NM trips
</td>
<td style="text-align:left;">
Observed OD
</td>
</tr>
<tr>
<td style="text-align:left;">
nhb_calibration_factors.csv
</td>
<td style="text-align:left;width: 10cm; ">
Calibration factors or ratios of observed to modeled trips. They are
applied to ensure total trip making matches the survey (based on trip
weights).
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
29 more csv files
</td>
<td style="text-align:left;width: 10cm; ">
The model coefficients for NHB trips as the result of multiple linear
regression with a forced intercept at zero, the only predictor in the
model is the HB trips by trip type.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
n_hb_**_all.csv
</td>
<td style="text-align:left;width: 10cm; ">
Binary model of nonmotorized choice for non-work HB ** trips (8 trip
types).
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
nm_gravity.csv
</td>
<td style="text-align:left;width: 10cm; ">
Factors for using a gravity model capturing the impact of walking time
to each nonmotorized trip choice.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
ParkandShuttle_CBD/Univ.csv
</td>
<td style="text-align:left;width: 10cm; ">
Model for whether auto travelers will park and take transit to their
ultimate destination in CBD / Univ.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
ParkandWalk_CBD/Univ.csv
</td>
<td style="text-align:left;width: 10cm; ">
Model for whether auto travelers will park and walk to their ultimate
destination for CBD / Univ.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
HHSeed_PUMP_TRM.bin
</td>
<td style="text-align:left;width: 10cm; ">
Household seed needed for IPF to generate synthetic households.
</td>
<td style="text-align:left;">
ACS 2014-2018 data
</td>
</tr>
<tr>
<td style="text-align:left;">
PersonSeed_PUMS_TRM.bin
</td>
<td style="text-align:left;width: 10cm; ">
Person seed needed for IPF to generate synthetic population.
</td>
<td style="text-align:left;">
ACS 2014-2018 data
</td>
</tr>
<tr>
<td style="text-align:left;">
directionality_factors.csv
</td>
<td style="text-align:left;width: 10cm; ">
Percentage of trips that start from home for each purpose and TOD.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
directionality_skim_factors.csv
</td>
<td style="text-align:left;width: 10cm; ">
Directional factors used to average skims. Note: a simple 50/50 split
was used for NHB trips and all off-peak trips.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
hov3_occ_factors_hb.csv
</td>
<td style="text-align:left;width: 10cm; ">
Factors used to convert HB PA to OD for HOV3 trips.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
hov3_occ_factors_nhb.csv
</td>
<td style="text-align:left;width: 10cm; ">
Factors used to convert NHB PA to OD for HOV3 trips.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
other_shares_hb.csv
</td>
<td style="text-align:left;width: 10cm; ">
Shares of SOV, HOV2, HOV3 for HB trips by trip type.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
other_shares_nhb.csv
</td>
<td style="text-align:left;width: 10cm; ">
Shares of SOV, HOV2, HOV3 for NHB trips by tour type.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
time_of_day_factors.csv
</td>
<td style="text-align:left;width: 10cm; ">
Resident TOD factors or the percentage of each trip type into each of
the four time periods.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
scenario_tazs.dbd
</td>
<td style="text-align:left;width: 10cm; ">
Geographic layer with all TAZs including county, mpo, tract and BG
</td>
<td style="text-align:left;">
TRM Team ; grouping similar land uses taking into account barriers like
major roadways, rivers, lakes
</td>
</tr>
<tr>
<td style="text-align:left;">
university_attraction_rates.csv
</td>
<td style="text-align:left;width: 10cm; ">
Attraction rates (intercept, retail_emp, student_off) for uho_on,
uho_off and uco.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
university_directionality.csv
</td>
<td style="text-align:left;width: 10cm; ">
P&amp;A direction factors for university trips by TOD.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
university_gravity.csv
</td>
<td style="text-align:left;width: 10cm; ">
P&amp;A rates for each major university and trip type.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
university_production_rates.csv
</td>
<td style="text-align:left;width: 10cm; ">
Trip production rates by university trip type
</td>
<td style="text-align:left;">
Trip production rates were developed based on the NCSU survey and were
compared for reasonableness to the Virginia university surveys.
</td>
</tr>
<tr>
<td style="text-align:left;">
university_tod.csv
</td>
<td style="text-align:left;width: 10cm; ">
University TOD factors for each trip type.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
university_trip_rates_other.csv
</td>
<td style="text-align:left;width: 10cm; ">
Trip rates for other modes (auto, w_lb, walk, bike).
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
univ_mc_***.csv
</td>
<td style="text-align:left;width: 10cm; ">
University mode choice coefficients for four modes and five trip types
</td>
<td style="text-align:left;">
</td>
</tr>
</tbody>
</table>
</div>
<div id="trip-details" class="section level1">
<h1>Trip Details</h1>
</div>
<div id="new-scenario" class="section level1">
<h1>New Scenario</h1>
<hr />
</div>

</body>
</html>
