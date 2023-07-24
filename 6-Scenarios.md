# Intro

Models are used to predict travel behavior given various scenarios of land use
and transport capacity. Base year scenarios are used to verify that model
predictions are reasonable while future year scenarios are used to make
planning decisions.

# Base year scenario

The model comes with the base year scenario folder included. Find it under
the "scenarios" directory. Note that it includes both the highway and transit
project lists.

To select it in the flowchart, use the scenario dropdown menu as shown below.

![base_year](images/scenario_creation/select_base_year.png)

Once selected, find the TRMG2 drop down menu and choose "Create Scenario."

![create_scenario](images/scenario_creation/create_scenario_menu.png)

This will build the scenario from the master files and include the appropriate
transit routes and roadway projects.

# Custom scenarios

Custom scenarios can be created using the following steps.

First, create a folder in the "scenarios" directory and include the roadway
and transit project lists with the appropriate project IDs.

Next, from the scenario dropdown, choose "New Scenario."

![new_scenario](images/scenario_creation/new_scenario.png)

New scenarios can inherit parameters from other scenarios becoming child
scenarios. To do that, select the scenario to inherit from before clicking the
"Add a New Scenario" button. For this example, we set up a new scenario without
inheriting anything by highlighting "Scenarios" before clicking the button.

![add_scenario](images/scenario_creation/add_scenario.png)

This will have the same parameters as the base year scenario, but importantly,
any changes made to the base scenario's parameters will not affect the test
scenario. For child scenarios, changes made to parent scenarios are inherited.

Name the new scenario, accepting all other defaults, and click "OK."

![name_scenario](images/scenario_creation/name_scenario.png)

Click "OK" again to close the scenario dialog box. 

Select the "test" scenario from the scenario dropdown box and double click empty
space in the flowchart to open the parameter editor. 

Some common parameters to edit include:

![scen_folder](images/scenario_creation/scen_folder.png)

The SE data file is located here:

![master_se](images/scenario_creation/master_se.png)

Note: using the browse button currently removes the relative path and replaces
it with an absolute path. For now, just type the new file name manually.

## Initial Congested Time
Change the initial congested time to 2020 or 2050 (e.g. init_cong_time_2050.bin ) based on the scenario being run.  This will reduce model run time.  

## Saving Turns
The save turning movement tool will not run during a regular model run by default, unless the user turns it on. It can be turned on by making the saveturn parameter=1 in the assignment section in the scenario parameter manager. To turn it on, click the "Modify parameters" button highlighted below and find the assignment section. Then change the value to 1 (default is 0).

Other parameters are unlikely to be changed for most model applications.

Many of the model's parameters are stored in CSV files to make viewing them
in GitHub easier. The flowchart can be used to browse to those files or open
them in TransCAD. Currently, CSV files cannot be edited in TransCAD, but this is
under active development.

# Running the scenario

The scenario can be run using the green play arrow in the toolbar. This is the
most common method. Alternatively, individual model steps can be run by right
clicking them and choosing the relevant option under the "Run" context menu.

