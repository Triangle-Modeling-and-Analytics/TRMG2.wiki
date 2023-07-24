This table contains the name and description of each model step along with which input files are used and which output files are created or edited.

<table class="table table-striped" style="font-family: helvetica; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th width = 20%>
Sub-step (rsc file)
</th>
<th width = 50%>
Brief Explanation
</th>
<th width = 20%>
Input Files
</th>
<th width = 10%>
Output Files
</th>
</tr>
</thead>
<tbody>
<tr grouplength="4">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Initial Processing</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
Create Initial Output Files (01 - CreateScenario.rsc)
</td>
<td style="text-align:left;">
Scenario folder structure and geographic files are produced.
</td>
<td style="text-align:left;">
master network, master route system, master TAZ layer
</td>
<td style="text-align:left;">
scenario network, routes, TAZs
</td>
</tr>
<tr>
<td style="text-align:left;">
Network Calculators (02 - NetworkCalculations.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Accessibility (03 - Accessibility.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Population Synthesis (04 - PopulationSynthesis.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr grouplength="5">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Generation Models</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Home-based Productions (05 - ResidentProductions.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Airport (Airport.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
University (University.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Externals (External Models.rsc)
</td>
<td style="text-align:left;">
Model that generates and distributes EE, IE and EI trips.
</td>
<td style="text-align:left;">
ee - tod and seed ieei - directionality, gravity, model, tod, transit (7
csv files)
</td>
<td style="text-align:left;">
ie_pa_trips.mtx, ie_od_trips.mtx
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Commercial Vehicles (Commercial Vehicles.rsc)
</td>
<td style="text-align:left;">
Applies a basic QRFM approach with Ps = As and GM trip distribution.
</td>
<td style="text-align:left;">
generation, gravity by tod, tod (6 csv files)
</td>
<td style="text-align:left;">
cv_gravity (x 4 time periods = 4 matrices)
</td>
</tr>
<tr grouplength="3">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>NonMotorized Models</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
NonMotorized Choice (06 - NonMotorized.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
NM Distribution (06 - NonMotorized.rsc)
</td>
<td style="text-align:left;">
Trips are aggregated to TAZs and a gravity model is applied using walk
accessibility attractions and walk skims.
</td>
<td style="text-align:left;">
n/a
</td>
<td style="text-align:left;">
n/a
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
NM Time-of-Day (06 - NonMotorized.rsc)
</td>
<td style="text-align:left;">
The trip table is split into NM trips by TOD using the same TOD factors.
</td>
<td style="text-align:left;">
n/a
</td>
<td style="text-align:left;">
n/a
</td>
</tr>
<tr grouplength="2">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Time of Day</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Aggregation to Zones (07 - Aggregation.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Time of Day Split (08 - Time of Day.rsc)
</td>
<td style="text-align:left;">
TOD factors get applied to resident HB models. The remainder of the
model steps will feedback by TOD.
</td>
<td style="text-align:left;">
TOD factors and resident trip productions
</td>
<td style="text-align:left;">
resident trip productions by TOD in scenario_se.bin
</td>
</tr>
<tr grouplength="2">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Skimming</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Roadway Skims (10 - Skimming.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Transit Skims (10 - Skimming.rsc)
</td>
<td style="text-align:left;">
Skims for each transit mode and access mode by TOD are created.
</td>
<td style="text-align:left;">
transit route layer, transit mode table, access mode, transit network
(tnw)
</td>
<td style="text-align:left;">
output
</td>
</tr>
<tr grouplength="4">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Home-based Choice Models</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Parking Probabilities (11 - Parking.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Mode Probabilities (12 - Mode Choice.rsc)
</td>
<td style="text-align:left;">
Aggregate mode choice probabilities between zonal pairs are calculated.
</td>
<td style="text-align:left;">
SE data, synthesized household table, transit mode, access modes,
roadway and transit skims, trip production rates
</td>
<td style="text-align:left;">
output
</td>
</tr>
<tr>
<td style="text-align:left;">
Destination Probabilities (13 - Destination Choice.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Application of Probabilities (13 - Destination Choice.rsc)
</td>
<td style="text-align:left;">
A destination choice matrix by trip purpose and TOD is created.
</td>
<td style="text-align:left;">
SE table, destination choice probability matrix, mode choice probability
matrix
</td>
<td style="text-align:left;">
output_matrices
</td>
</tr>
<tr grouplength="2">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Non-Home-Based Models</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
NHB Generation by Mode (14 - NHB Models.rsc)
</td>
<td style="text-align:left;">
NHB trips based on HB trip attraction ends are generated.
</td>
<td style="text-align:left;">
HB trip matrices, SE table, TOD factor, NHB generation parameters
</td>
<td style="text-align:left;">
nhb_dir + “/generation.bin”
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
NHB Destination Choice (14 - NHB Models.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr grouplength="3">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Special Market DC &amp; MC</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Airport MC (Airport.rsc)
</td>
<td style="text-align:left;">
Airport trips are generated and distributed.
</td>
<td style="text-align:left;">
SE table, highway skim files, airport model file, highway network,
airport_tod factor
</td>
<td style="text-align:left;">
Airport trips production in SE table, airport_pa_trips.mtx
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
University DC &amp; MC (University.rsc)
</td>
<td style="text-align:left;">
University trips are generated and distributed by mode and TOD.
</td>
<td style="text-align:left;">
SE table, university production rates, attraction rates, tod, gravity,
highway skims, mode share probability, directionality factor
</td>
<td style="text-align:left;">
Productions and attractions added to SE table, university_**.mtx
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Commercial Vehicles DC (Commercial Vehicles.rsc)
</td>
<td style="text-align:left;">
CV trips are generated and distributed.
</td>
<td style="text-align:left;">
SE table, CV trip rate, highway skim
</td>
<td style="text-align:left;">
cv trip generation in SE table
</td>
</tr>
<tr grouplength="4">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Roadway Assignment</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Create Assignment Matrices (16 - Create Assignment Matrices.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Pre Assignment (17 - Roadway Assignment.rsc)
</td>
<td style="text-align:left;">
Network check to see if HOV lanes exist. If present, HOV lanes will be
excluded from SOV and truck assignment.
</td>
<td style="text-align:left;">
vot_params.csv
</td>
<td style="text-align:left;">
n/a
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
AM/MD/PM/NT Assignment (17 - Roadway Assignment.rsc)
</td>
<td style="text-align:left;">
Assigns trips in four TOD matrices to the roadway network in parallel
order with feedback loops for each TOD period.
</td>
<td style="text-align:left;">
scenario_links, od_veh_trips_**.mtx, vot_params.csv, net_TOD_mode.net
</td>
<td style="text-align:left;">
scenario_links and net_TOD_mode.net
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Post Assignment (17 - Roadway Assignment.rsc)
</td>
<td style="text-align:left;">
Updates congested travel time on the route network, bus speeds, and
%RMSE for skims used to achieve convergence.
</td>
<td style="text-align:left;">
scenario_links, skim_sov/hov_TOD.mtx
</td>
<td style="text-align:left;">
scenario_links, skim_sov/hov_TOD.mtx
</td>
</tr>
<tr grouplength="1">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Convergence</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Convergence (17 - Roadway Assignment.rsc)
</td>
<td style="text-align:left;">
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
</tr>
<tr grouplength="1">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Hourly Roadway Assignment</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Peak Hour Roadway Assignment (17 - Roadway Assignment.rsc)
</td>
<td style="text-align:left;">
Assigns peak hour volumes of the PM period (pkhr factor = .39) to one
hour of capacity
</td>
<td style="text-align:left;">
scenario_links, od_veh_trips_PM.mtx
</td>
<td style="text-align:left;">
pmpk_hr_assn.bin, od_veh_trips_PM_PKHR.mtx
</td>
</tr>
<tr grouplength="2">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Transit Assignment</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Create Transit Matrices (18 - Transit Assignment.rsc)
</td>
<td style="text-align:left;">
Creates matrices including airport, NHB, university and external transit
trips.
</td>
<td style="text-align:left;">
n/a
</td>
<td style="text-align:left;">
trip_matrices
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Run Transit Assignment (18 - Transit Assignment.rsc)
</td>
<td style="text-align:left;">
Assigns combined transit matrix files to transit network and route
system.
</td>
<td style="text-align:left;">
mtx_file, net_file
</td>
<td style="text-align:left;">
FlowTable, OnOff, TransitLinkFlows, WalkFlow
</td>
</tr>
<tr grouplength="2">
<td colspan="4" style="size:16; background-color: lightgrey">
<strong>Summaries</strong>
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Maps (19 - Summaries.rsc)
</td>
<td style="text-align:left;">
Creates maps that show count difference; speed by TOD; VOC by TOD for
LOS D &amp; LOS E.
</td>
<td style="text-align:left;">
several
</td>
<td style="text-align:left;">
output_summaries
</td>
</tr>
<tr>
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
Calibration Reports (19 - Summaries.rsc)
</td>
<td style="text-align:left;">
Creates summary reports that show model results.
</td>
<td style="text-align:left;">
several
</td>
<td style="text-align:left;">
output_summaries
</td>
</tr>
</tbody>
</table>
</div>

