# Introduction

Models are used to predict travel behavior given various scenarios of land use
and transport capacity. Validation year scenarios are used to verify that model
predictions are reasonable while future year scenarios are used to make
planning decisions. The model package includes validation year, the MTP year, plus interim year scenarios.

# Validation Year Scenario

The model comes with the validation year scenario folder included. Find it under
the "scenarios" directory. Note that it includes both the highway and transit
project lists.

To select it in the flowchart, use the scenario dropdown menu as shown below.

![image](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/71019177/3e409410-0631-431a-9f22-65c880b39183)


Once the scenario is selected in the TRMG2 drop down menu, check the input parameters as noted in section 6 below. Once confirmed, choose "Create Scenario."


![create_scenario](images/scenario_creation/create_scenario_menu.png)


This will build the scenario from the master files and include the appropriate
transit routes and roadway projects. Note that this step is REQUIRED prior to running the model and must be run without error. If an error message is returned, after fixing the issue, rerun the "Create Scenario" step.

# Create New Scenarios

Custom scenarios can be created using the following steps.

1. Create a folder in the "scenarios" directory and include the roadway
and transit project lists with the appropriate project IDs.

2. New scenarios can inherit parameters from other scenarios becoming child
scenarios or be created as a new scenario. In the "Scenario Selection" dropdown, Select "Design or Edit Model" to create a new scenario that uses the master files or the scenario to inherit from.
 
For this example, we set up a new scenario without inheriting anything by highlighting "Design or Edit Model" first.

![image](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/71019177/ba85804c-c530-428f-9246-035ba440629d)

This will have the same parameters as the base year scenario, but importantly,
any changes made to the base scenario's parameters will not affect the test
scenario. For child scenarios, changes made to parent scenarios are inherited from the child scenario.

3. From the "Add/Remove Scenario" menu item dropdown, choose the "Add a New Scenario" button

![image](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/71019177/642584b9-f954-4dad-9b7f-a396c1a0e80d)

4. Name the new scenario, accepting all other defaults, and click "OK".

5. Click "OK" again to close the scenario dialog box. 

6. Check/modify common scenario input parameters:

Select the created scenario (e.g. test) from the scenario dropdown box and double click empty
space in the flowchart to open the parameter editor, or select the "Modify Parameters" menu option. 

![image](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/71019177/9e55cffe-9c24-4165-acfc-37c6ecdd9b06)


Make sure that the Scenario Folder is pointing to the correct location. To change it, click on the folder icon on the right. In the pop-up, select the folder location in the "Value" section and browse to the correct folder location in the dropdown.

![image](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/71019177/b31a924f-0e0c-4baa-b715-8ca62193efc0)

If se data alterations are involved in this scenario (e.g. you're running the 2050 scenario), right click in the model panel beside the flow chart, select "master files" and then "Master SE". Click the icon to the right of the file name to select the edited se_xxxx.bin input file. Note that this is the se_xxxx.bin file that will be copied to the scenario folder (_name) as "scenario_se.bin". The SE data file is located here:

![image](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/71019177/885c3d8c-3d46-49bb-923b-60727bdc2ae3)

Also, check the initial congested times file and ensure it is set to the correct year. Find this under Modify Parameters / Network Calculations / Speeds & Tolls. This will minimize model running time.

![image](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/71019177/9e8cac61-f73a-4c97-ab91-2005ead840e9)

Other parameters are unlikely to be changed for most model applications. However, if you'd like to save turns for the AM/PM assignment, you can change the save turn flag to 1.  Find this under Modify Parameters / Assignment

![image](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/assets/71019177/d3988db7-60bf-4981-9d58-9251c6980c20)

Many of the model's parameters are stored in CSV files to make viewing them
in GitHub easier. The flowchart can be used to browse to those files or open
them in TransCAD. Currently, CSV files cannot be edited in TransCAD, but this is
under active development.

7. From the TRMG2 menu, highlight the new scenario, and select "Create Scenario" from TRMG2 menu option. Note that this step is REQUIRED and must be run without error. If an error message is returned, after fixing the issue, rerun the "Create Scenario" step.

# Run Scenarios

The scenario can be run using the green play arrow in the toolbar. This is the
most common method. Alternatively, individual model steps can be run by right
clicking them in the flowchart and choosing the relevant option under the "Run" context menu. Note that "Run Model to Here" will run the model to this step but will not run this step.

