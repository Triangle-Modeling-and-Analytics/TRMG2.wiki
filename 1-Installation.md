<h1>Introduction</h1>

TRMG2 is written entirely in GISDK using the native flowchart interface in
TransCAD. As a consequence, model installation occurs by opening the
trmg2.model file.

<h1>TransCAD and Computer Information</h1>

TRMG2 v1.0 uses TransCAD 9 Build 32765. Later versions require different 
Builds (e.g. v1.1 requires 32875 ; v1.2 requires 32885). See the release notes for which Build is required. 
If your version of TC is too old, a warning message will appear when opening the flow chart.

As of 2022, Caliper achieved the best processing times using the latest Dell
machines with 12-th gen Intel CPUs.

**Dell XPS Desktop 8950**
- 12th Gen Intel(R) Core(TM) i9-12900K processor (16-Core, 30MB Cache, 3.2GHz to 5.2GHz )
- Performance CPU liquid cooling (optional)
- 64GB DDR5, 2x 32GB, at 4400MHz
- 2TB M.2 PCIe NVMe solid state drive
- Windows 11 Pro (this is key for optimum performance)

<h1>Download the model</h1>

The model can be downloaded in two ways:

1. Access a zip file here: [Zip](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/releases)
2. Clone the open source model repository from here: [Repo](https://github.com/Triangle-Modeling-and-Analytics/TRMG2)

The model downloaded from the repository will be the latest official version of
TRMG2. The model can be cloned or unzipped into any directory you choose.

<h1>Open the model</h1>

Find the 'trmg2.model' file, drag and drop it into TransCAD (or from TC, use File -> Open).

All model scripts are compiled automatically when the flowchart is opened. This
simplifies model installation and also ensures that the latest scripts are used.

<h1>Run the model</h1>

Follow these steps to run the model:

1. From the scenario drop-down menu and select the desired scenario. Click the Add/Remove Scenarios button if a desired scenario doesn't appear within the drop-down menu.
2. From the TRMG2 menu, select Create Scenario. Note that this step is REQUIRED and must be run without error. If an error message is returned, after fixing the issue, rerun the Create Scenario step. 
3. Click the Modify Parameters button to access a variety of adjustable parameters. This steps is OPTIONAL. 
4. Use the green arrow buttons to start the model run(s). 
 
