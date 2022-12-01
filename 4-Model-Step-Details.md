<h1>Model Steps</h1>

<table class="table table-striped" style="font-family: helvetica; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th width = "10 pixels">
Sub-step (rsc file)
</th>
<th width = "200 pixels">
Brief Explanation
</th>
<th width = "5 pixels">
Input Files
</th>
<th width = "5 pixels">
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
NA
</td>
<td style="text-align:left;">
NA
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
NA
</td>
<td style="text-align:left;">
NA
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
<td style="text-align:left;padding-left: 2em;" indentlevel="1">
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
NA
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

<h1>Inputs</h1>
<h2>Modifiable Inputs</h2>

<table class="table table-striped" style="font-family: helvetica; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 20px;">
Files
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 20px;">
Brief Description
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;color: white !important;background-color: grey !important;font-size: 20px;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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

<h2>Unmodifiable Inputs</h2>

<table class="table table-striped" style="font-family: helvetica; margin-left: auto; margin-right: auto;">
<thead>
<tr>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;font-size: 20px;">
Files
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;font-size: 20px;">
Brief Description
</th>
<th style="text-align:left;position: sticky; top:0; background-color: #FFFFFF;font-size: 20px;">
Data Development
</th>
</tr>
</thead>
<tbody>
<tr grouplength="3">
<td colspan = "3"; style="text-align:left;font-weight: bold;font-size: 16px;">
<strong>Accessibility</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
accessibilities.csv
</td>
<td style="text-align:left;">
Parameters for gamma function and attraction rates which will be used
for the walkability model and the GS index.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;">
attraction_rates.csv
</td>
<td style="text-align:left;">
Attraction rates used for the walkability model and the GS index.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>Airport</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
airport_directionality.csv
</td>
<td style="text-align:left;">
Directionality factors to convert airport PA matrix into OD format.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;">
airport_model.csv
</td>
<td style="text-align:left;">
Coefficients for calculating airport production.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;">
airport_tod.csv
</td>
<td style="text-align:left;">
Time of day factors.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>Assignment</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
vot_params.csv
</td>
<td style="text-align:left;">
Values representing what a driver is willing to pay to save time by
using a limited access toll facility. The values have been calibrated to
match modeled and observed volumes.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>CV</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
cv_generation.csv
</td>
<td style="text-align:left;">
Coefficients by variable and CV type (CV, SUT, MUT).
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
cv_gravity_xx.csv
</td>
<td style="text-align:left;">
Gravity model inputs by CV type.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
cv_tod.csv
</td>
<td style="text-align:left;">
TOD factors by CV type.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>External</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
ee_tod.csv
</td>
<td style="text-align:left;">
EE trip % by vehicle type (auto, SUT, MUT) and TOD. Percentages are the
same for each vehicle type and are borrowed.
</td>
<td style="text-align:left;">
The data available was not adequate to calculate EE TOD shares. Instead,
CV factors were used.
</td>
</tr>
<tr>
<td style="text-align:left;">
ee-seed.csv
</td>
<td style="text-align:left;">
EE beginning value for EE trip calculations from O_TAZ to D_TAZ for
three vehicle types (auto, SUT, MUT).
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
ieei_directionality.csv
</td>
<td style="text-align:left;">
IEEI PA factors by vehicle type and TOD. Same value across vehicle
types.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
ieei_gravity.csv
</td>
<td style="text-align:left;">
Gravity model coefficients.
</td>
<td style="text-align:left;">
IE/EI trips are controlled by external station volumes after EE travel
is subtracted. These trips are distributed using a gravity model. For
this model form, attractions and gamma parameters must be estimated.
</td>
</tr>
<tr>
<td style="text-align:left;">
ieei_model.csv
</td>
<td style="text-align:left;">
Coefficient for employment and population variables.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
ieei_tod.csv
</td>
<td style="text-align:left;">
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
<td style="text-align:left;">
ieei_transit.csv
</td>
<td style="text-align:left;">
Zone to zone IEEI transit trips by transit type and period.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>Networks</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
_rts_creation_results.csv
</td>
<td style="text-align:left;">
Output file comparing scenario transit route dimensions to the master.
Comparisons can be used to determine if the scenario route was created
correctly.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
bus_speeds.csv
</td>
<td style="text-align:left;">
Factors applied to auto speeds to get bus speeds for local and express
buses. The factors are based on HCMType and area type.
</td>
<td style="text-align:left;">
Caliper/ borrowed from SCAG model
</td>
</tr>
<tr>
<td style="text-align:left;">
capacity.csv
</td>
<td style="text-align:left;">
LOS D and E hourly lane capacities calculated using HCMType and area
type.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;">
capacity_period_factors.csv
</td>
<td style="text-align:left;">
Hours of capacity assigned to each TOD period.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;">
ff_speed_alpha_beta.csv
</td>
<td style="text-align:left;">
Adjustment factors applied to posted speeds to reflect realistic travel
speeds, including HCMType, AreaType, ModifyPosted, Alpha and Beta
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td style="text-align:left;">
transit_mode_table.csv
</td>
<td style="text-align:left;">
Classifiction of transit modes in the network and the in vehicle trave
time (IVTT), dwell, on/off times for each mode.
</td>
<td style="text-align:left;">
Caliper
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>Resident</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
/auto_ownership
</td>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
ao_coefficients.csv
</td>
<td style="text-align:left;">
Coefficients for calculating the utility function of auto ownership
discrete choice multinomial logistic (MNL) regression model
</td>
<td style="text-align:left;">
Variables from the synthetic population and zonal accessibility to make
predictions
</td>
</tr>
<tr>
<td style="text-align:left;">
/dc
</td>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
dc_attr_rates.csv
</td>
<td style="text-align:left;">
Attraction rate for home based work trips (double constrain)
</td>
<td style="text-align:left;">
regression model estimated from the survey data
</td>
</tr>
<tr>
<td style="text-align:left;">
dc_size_terms.csv
</td>
<td style="text-align:left;">
Factor for each destination zone representing how many individual
choices are in that zone. The term itself is a linear combination of
employment variables and their coefficients.
</td>
<td style="text-align:left;">
Observed choice data (observed OD)
</td>
</tr>
<tr>
<td style="text-align:left;">
shadow_prices.bin
</td>
<td style="text-align:left;">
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
<td style="text-align:left;">
16 more csv files
</td>
<td style="text-align:left;">
Coefficients for destination models by trip type (3 work tour and 5
non-work tour types) by zone/cluster.
</td>
<td style="text-align:left;">
Statistical model estimation
</td>
</tr>
<tr>
<td style="text-align:left;">
/disagg_model
</td>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
income_curves.csv
</td>
<td style="text-align:left;">
The curve used to create synthesised income categories for each zone
from income ratio. It is used in synthesizing the population of
residents.
</td>
<td style="text-align:left;">
Estimated from ACS 5-year file
</td>
</tr>
<tr>
<td style="text-align:left;">
size_curves.csv
</td>
<td style="text-align:left;">
The curve used to create synthesised household size (1, 2, 3, 4+) for
each zone from average size. It is used in synthesizing the population
of residents.
</td>
<td style="text-align:left;">
Multiple data product
</td>
</tr>
<tr>
<td style="text-align:left;">
worker_curves.csv
</td>
<td style="text-align:left;">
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
/generation
</td>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
calibration_factors.csv
</td>
<td style="text-align:left;">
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
<td style="text-align:left;">
Trip generation production rates for 8 trip types.
</td>
<td style="text-align:left;">
Household survey use decision Trees (DT)
</td>
</tr>
<tr>
<td style="text-align:left;">
/mode
</td>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
Target_HB_MCShares.csv
</td>
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
/nhb
</td>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
nhb_dc_size_terms.csv
</td>
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
/nonmotorized
</td>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
n_hb_**_all.csv
</td>
<td style="text-align:left;">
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
<td style="text-align:left;">
Factors for using a gravity model capturing the impact of walking time
to each nonmotorized trip choice.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
/parking
</td>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
ParkandShuttle_CBD/Univ.csv
</td>
<td style="text-align:left;">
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
<td style="text-align:left;">
Model for whether auto travelers will park and walk to their ultimate
destination for CBD / Univ.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td style="text-align:left;">
/population_synthesis
</td>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
HHSeed_PUMP_TRM.bin
</td>
<td style="text-align:left;">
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
<td style="text-align:left;">
Person seed needed for IPF to generate synthetic population.
</td>
<td style="text-align:left;">
ACS 2014-2018 data
</td>
</tr>
<tr>
<td style="text-align:left;">
/tod
</td>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
directionality_factors.csv
</td>
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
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
<td style="text-align:left;">
Resident TOD factors or the percentage of each trip type into each of
the four time periods.
</td>
<td style="text-align:left;">
Household survey
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>TAZs</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
scenario_tazs.dbd
</td>
<td style="text-align:left;">
Geographic layer with all TAZs including county, mpo, tract and BG
</td>
<td style="text-align:left;">
TRM Team ; grouping similar land uses taking into account barriers like
major roadways, rivers, lakes
</td>
</tr>
<tr>
<td colspan = "3"; style="text-align:left;font-weight: bold;">
<strong>University</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
university_attraction_rates.csv
</td>
<td style="text-align:left;">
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
<td style="text-align:left;">
P&amp;A direction factors for university trips by TOD.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
university_gravity.csv
</td>
<td style="text-align:left;">
P&amp;A rates for each major university and trip type.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
university_production_rates.csv
</td>
<td style="text-align:left;">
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
<td style="text-align:left;">
University TOD factors for each trip type.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
university_trip_rates_other.csv
</td>
<td style="text-align:left;">
Trip rates for other modes (auto, w_lb, walk, bike).
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
univ_mc_***.csv
</td>
<td style="text-align:left;">
University mode choice coefficients for four modes and five trip types
</td>
<td style="text-align:left;">
</td>
</tr>
</tbody>
</table>
</div>
</div>

<h1>Outputs</h1>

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
nm_summary.csv
</td>
<td style="text-align:left;">
summary table of motorized and non-motorized trips for each trip purpose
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
total HB trips by trip type and mode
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

<h1>Trip Details</h1>

<table class="table table-striped" style="font-family: helvetica; margin-left: auto; margin-right: auto;">
<tbody>
<tr>
<td style="text-align:left;">
<strong>Trip Purpose</strong>
</td>
<td style="text-align:left;">
<strong>Description</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
N_HB_K12
</td>
<td style="text-align:left;">
HB School Trip on Non-Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
N_HB_OD
</td>
<td style="text-align:left;">
HBO - Discetionary Trip on Non-Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
N_HB_OME
</td>
<td style="text-align:left;">
HBO - Maintenance Trip on Non_Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
N_HB_OMED
</td>
<td style="text-align:left;">
HBO - Medical Trip on Non_Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
W_HB_EK12
</td>
<td style="text-align:left;">
HB School Trip on Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
W_HB_O
</td>
<td style="text-align:left;">
HBO Trip on Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
W_HB_W
</td>
<td style="text-align:left;">
HBW Trip on Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
N_NH_K12
</td>
<td style="text-align:left;">
NHB School Trip on Non_Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
N_NH_O
</td>
<td style="text-align:left;">
NHB Other - Non-work Trip on Non_Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
N_NH_OME
</td>
<td style="text-align:left;">
NHB Other - Maintenance Trip on Non_Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
W_NH_EK12
</td>
<td style="text-align:left;">
NHB School Trip on Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
W_NH_O
</td>
<td style="text-align:left;">
NHB Other - Work Trip on Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
W_NH_WR
</td>
<td style="text-align:left;">
NHB Work Related Trip on Work Tour
</td>
</tr>
<tr>
<td style="text-align:left;">
UC1
</td>
<td style="text-align:left;">
On Campus
</td>
</tr>
<tr>
<td style="text-align:left;">
UCC
</td>
<td style="text-align:left;">
Inter Campus (campus to campus)
</td>
</tr>
<tr>
<td style="text-align:left;">
UCO
</td>
<td style="text-align:left;">
Cambus-based-other (campus to other)
</td>
</tr>
<tr>
<td style="text-align:left;">
UNC
</td>
<td style="text-align:left;">
Home-based-campus (home to campus)
</td>
</tr>
<tr>
<td style="text-align:left;">
UHO
</td>
<td style="text-align:left;">
Home-based-other (home to other)
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Destination Duration</strong>
</td>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Description<strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
All
</td>
<td style="text-align:left;">
All durations
</td>
</tr>
<tr>
<td style="text-align:left;">
Long
</td>
<td style="text-align:left;">
Long duration (&gt;30 minutes)
</td>
</tr>
<tr>
<td style="text-align:left;">
Short
</td>
<td style="text-align:left;">
Short duration (&lt;30 minutes)
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Vehicles</strong>
</td>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
Description
</td>
</tr>
<tr>
<td style="text-align:left;">
v0
</td>
<td style="text-align:left;">
Zero vehicles
</td>
</tr>
<tr>
<td style="text-align:left;">
vi
</td>
<td style="text-align:left;">
Insufficient vehicles (HH autos &lt; HH workers)
</td>
</tr>
<tr>
<td style="text-align:left;">
vs
</td>
<td style="text-align:left;">
Sufficient vehicles (HH autos &gt;= HH workers)
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Income</strong>
</td>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Description</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
ih
</td>
<td style="text-align:left;">
High Income (HH Income &gt;$70K)
</td>
</tr>
<tr>
<td style="text-align:left;">
il
</td>
<td style="text-align:left;">
Low Income (HH Income &lt; $70K)
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Trip Modes</strong>
</td>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Description</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
walk/bike
</td>
<td style="text-align:left;">
non-motorized modes
</td>
</tr>
<tr>
<td style="text-align:left;">
SOV
</td>
<td style="text-align:left;">
single-occupany auto
</td>
</tr>
<tr>
<td style="text-align:left;">
HOV2
</td>
<td style="text-align:left;">
high-occupany auto 2-persons
</td>
</tr>
<tr>
<td style="text-align:left;">
HOV3
</td>
<td style="text-align:left;">
high-occupany auto 3+ people
</td>
</tr>
<tr>
<td style="text-align:left;">
CV
</td>
<td style="text-align:left;">
commercial vehicle autos and small trucks
</td>
</tr>
<tr>
<td style="text-align:left;">
SUT
</td>
<td style="text-align:left;">
commercial vehicle medium trucks
</td>
</tr>
<tr>
<td style="text-align:left;">
MUT
</td>
<td style="text-align:left;">
commercial vehicle large trucks
</td>
</tr>
<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Transit Modes</strong>
</td>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Description</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
lb
</td>
<td style="text-align:left;">
local bus
</td>
</tr>
<tr>
<td style="text-align:left;">
eb
</td>
<td style="text-align:left;">
express bus
</td>
</tr>
<tr>
<td style="text-align:left;">
all
</td>
<td style="text-align:left;">
all NHB transit trips
</td>
</tr>
<tr>
<td style="text-align:left;">
brt
</td>
<td style="text-align:left;">
bus rapid transit
</td>
</tr>
<tr>
<td style="text-align:left;">
cr
</td>
<td style="text-align:left;">
commuter rail
</td>
</tr>
</tbody>
</table>
</div>

