Find answers to commonly asked questions

# Frequently asked questions
<div id="new-scenario" class="section level1">
<table class="table table-striped" style="font-family: helvetica; margin-left: auto; margin-right: auto;">


<tr>
<td style="text-align:left;">
</td>
<td style="text-align:left;">
</td>
</tr>
<tr>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>Question</strong>
</td>
<td style="text-align:left;font-weight: bold;font-size: 20px;">
<strong>What are helpful transit route system coding tips and tricks?</strong>
</td>
</tr>
<tr>
<td style="text-align:left;">
1
</td>
<td style="text-align:left;">
Open the Master Routes.rts file and create a new .net file to activate
the Route Editing toolbar
</td>
</tr>
<tr>
<td style="text-align:left;">
2
</td>
<td style="text-align:left;">
In the ‘TransitProjectList.csv’ file, update the headways ( “AMHeadway”,
“MDHeadway”, “PMHeadway”, or “NTHeadway”) by adding values to each
ProjID. If a new value is not included, then headways are not updated in
the ’ scenario_routes.rts’ file.
</td>
</tr>
<tr>
<td style="text-align:left;">
3
</td>
<td style="text-align:left;">
Initially create a transit route without stops. Select the newly created
route and all other existing routes along the corridor to add stops.
This method allows stops for multiple routes to be added to one node,
including the beginning and end stops. This technique also minimizes
instances of ‘node clusters’ near one other along a highway link which
results in excessive small link segments.
</td>
</tr>
<tr>
<td style="text-align:left;">
4
</td>
<td style="text-align:left;">
In some cases, scenario transit routes will build to match the Master
Route coded. In most cases there will be some deviation due to the use
of the shortest path method that automatically builds a route scenario
from the Master Routes. To minimize this, the highway links used for the
transit route should be split along the route path and transit shape
stops should be used at the split locations. This will assist with route
building. Transit shape stops should be selected and filled with the ‘1’
in the ‘shape_stop’ field. Performing this step will remove the shape
stops from the actual route once it is built in the scenario.
</td>
</tr>
<tr>
<td style="text-align:left;">
5
</td>
<td style="text-align:left;">
For routes that traverse bifurcated or one-way links at any point, start
the route on any segment of the directional link to inform TRM G2 of
directionality for the IB/OB route. The route can always be extended in
either direction from this link. This method prevents the user from
coding an IB/OB route and not being able to choose the correct one way
directional link during coding which can result in the user having start
over.
</td>
</tr>
<tr>
<td style="text-align:left;">
6
</td>
<td style="text-align:left;">
New transit routes or modified alignment need to be coded in the Master
Routes file. A new transit route or alternative alignment for existing
routes should not be coded in a scenario route system. The stops
associated with these routes need to be tagged or recognized by TRMG2
and this only happens during the Create Scenario step.
</td>
</tr>
</tbody>
</table>
<hr />
</div>