**This section no longer works for v1.3 and later. Under Construction.**
# Intro

Models are used to predict travel behavior given various scenarios of land use
and transport capacity. Validation year scenarios are used to verify that model
predictions are reasonable while future year scenarios are used to make
planning decisions. The model package includes validation year, the MTP year, plus interim year scenarios.

# Validation year scenario

The model comes with the validation year scenario folder included. Find it under
the "scenarios" directory. Note that it includes both the highway and transit
project lists.

To select it in the flowchart, use the scenario dropdown menu as shown below.

![base_year](images/scenario_creation/select_base_year.png)

Once selected, find the TRMG2 drop down menu and choose "Create Scenario."

![create_scenario](images/scenario_creation/create_scenario_menu.png)

This will build the scenario from the master files and include the appropriate
transit routes and roadway projects.

# Create scenarios

Custom scenarios can be created using the following steps.

1. Create a folder in the "scenarios" directory and include the roadway
and transit project lists with the appropriate project IDs.
2. From the scenario dropdown, choose "New Scenario."

![new_scenario](images/scenario_creation/new_scenario.png)

3. New scenarios can inherit parameters from other scenarios becoming child
scenarios. Select the scenario to inherit from before clicking 
"Add a New Scenario". For this example, we set up a new scenario without
inheriting anything by highlighting "Scenarios" first.

![add_scenario](images/scenario_creation/add_scenario.png)

This will have the same parameters as the base year scenario, but importantly,
any changes made to the base scenario's parameters will not affect the test
scenario. For child scenarios, changes made to parent scenarios are inherited.

4. Name the new scenario, accepting all other defaults, and click "OK."

![name_scenario](images/scenario_creation/name_scenario.png)

5. Click "OK" again to close the scenario dialog box. 

Select the "test" scenario from the scenario dropdown box and double click empty
space in the flowchart to open the parameter editor. 

Some common parameters to edit include:

![scen_folder](images/scenario_creation/scen_folder.png)

If se data alterations are involved in this scenario, right click in the model panel beside the flow chart, select ‘master files’ and then ‘master SE’. Click the icon to the right of the file name to select the edited se_xxxx.bin input file. Note that this is the se_xxxx.bin file that will be copied to the scenario folder (_name) as ‘scenario_se.bin'. The SE data file is located here:

![master_se](images/scenario_creation/master_se.png)

Also, check the initial congested times file and ensure it is set to the correct year. Find this under Modify Parameters / Network Calculations / Speeds & Tolls. This will minimize model running time.

Other parameters are unlikely to be changed for most model applications.

Many of the model's parameters are stored in CSV files to make viewing them
in GitHub easier. The flowchart can be used to browse to those files or open
them in TransCAD. Currently, CSV files cannot be edited in TransCAD, but this is
under active development.

6. From the TRMG2 menu, select Create Scenario. Note that this step is REQUIRED and must be run without error. If an error message is returned, after fixing the issue, rerun the Create Scenario step.

# Run scenarios

The scenario can be run using the green play arrow in the toolbar. This is the
most common method. Alternatively, individual model steps can be run by right
clicking them and choosing the relevant option under the "Run" context menu.

