<h1>Modifiable Inputs</h1>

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
station percent. Future year data comes from a CommunityViz allocation run and is added to the base year SE data. Adjustments in HH's or HH_pop can be made using the 'Update SE Data Tool'. When changing HH or HH_Pop in a TAZ, it is important to keep the HH / HH_Pop ratio consistent within that TAZ. For example, in a TAZ if you initially have 366 HHs and 1277 HH_Pop and want to reduce HH_Pop by 1000, then HHs should be reduced by a similar margin; the new HHs would be 80. Also note that each county has a specific HH, HH_Pop and employment control total. The  'Update SE Data Tool' will automaticall make adjustents to other TAZs in the same county to maintain these control totals.
</td>
<td style="text-align:left;">
Census, MPOs, TJCOG (CommunityViz)
</td>
</tr>
</tbody>
</table>
</div>

<h1>Unmodifiable Inputs</h1>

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
airport_ directionality.csv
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
ieei_ directionality.csv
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
_rts_creation _results.csv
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
The primary source for capacities is the North Carolina Statewide Model (NCSTM) model, averaged over the entire piedmont and calibrated using NCHRP 825 and observed counts. Differentiation by median type was included.
</td>
</tr>
<tr>
<td style="text-align:left;">
capacity_period_ factors.csv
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
ff_speed_ alpha_beta.csv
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
transit_mode_ table.csv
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
dc_attr_ rates.csv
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
calibration_ factors.csv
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
production_ rates.csv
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
Target_HB_ MCShares.csv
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
nhb_dc_size_ terms.csv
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
nhb_n_ auto_dc.csv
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
nhb_ transit_dc.csv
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
nhb_w_ auto_dc.csv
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
nhb_ walkbike_dc.csv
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
ParkandShuttle _CBD/Univ.csv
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
ParkandWalk _CBD/Univ.csv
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
HHSeed_PUMP _TRM.bin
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
PersonSeed_PUMS _TRM.bin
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
directionality _factors.csv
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
directionality_ skim_factors.csv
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
hov3_occ_factors _hb.csv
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
hov3_occ_factors _nhb.csv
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
other_shares _nhb.csv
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
time_of_day _factors.csv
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
university_ attraction_rates.csv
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
university_ directionality.csv
</td>
<td style="text-align:left;">
P&amp;A direction factors for university trips by TOD.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
university_ gravity.csv
</td>
<td style="text-align:left;">
P&amp;A rates for each major university and trip type.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
university_ production_rates.csv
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
university_ tod.csv
</td>
<td style="text-align:left;">
University TOD factors for each trip type.
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;">
university_ trip_rates_other.csv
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

# Flowchart Parameters

Most parameters in the flowchart are not meant to be edited during model application. This includes things like logit coefficients and other calibrated/validated model parameters. However, some model parameters are exposed to allow for scenario analysis to change.

As mentioned on the Feedback page, those parameters and warm start times can be changed here:

![image](https://github.com/user-attachments/assets/30ac7aec-8579-4163-af64-25a264c59077)

![image](https://github.com/user-attachments/assets/54837776-2aef-4b1d-9c3e-f9e52258bdf9)

Speeds and Tolls shown above is also where you can change assumptions on toll transponder ratios and turn prohibitions.




