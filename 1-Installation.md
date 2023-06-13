## Intro

TRMG2 is written entirely in GISDK using the native flowchart interface in
TransCAD. As a consequence, model installation is as simple as opening the
trmg2.model file.

## TransCAD and Computer Info

TRMG2 v1.0 was built to run in TransCAD 9 build 32765. Later versions require different 
builds (e.g. v1.1 requires 32875 ; v1.2 requires 32885). See the release notes for which build is required. 
Also, if your build of TC is too old, you will see a warning when opening the flow chart
that tells you which version of TC you need.

Caliper achieved the best run times running on the latest (as of 2022) Dell
machines with 12-th gen Intel CPUs.

**Dell XPS Desktop 8950**
- 12th Gen Intel(R) Core(TM) i9-12900K processor (16-Core, 30MB Cache, 3.2GHz to 5.2GHz )
- Performance CPU liquid cooling (optional)
- 64GB DDR5, 2x 32GB, at 4400MHz
- 2TB M.2 PCIe NVMe solid state drive
- Windows 11 Pro (this is key for optimum performance)

## Downloading the model

The model can be downloaded in two ways:

1. Download the model as a zip file from here: [Zip](https://github.com/Triangle-Modeling-and-Analytics/TRMG2/releases)
2. Clone the open source model repository from here: [Repo](https://github.com/Triangle-Modeling-and-Analytics/TRMG2)

The model downloaded from the repository will be the latest official version of
TRMG2. The model can be cloned or unzipped into any directory you choose.

## Opening the model

Find the 'trmg2.model' file in the directory you chose and drag and drop it into
TransCAD (or from TC use File -> Open).

All model scripts are compiled automatically when you open the flowchart. This
simplifies model installation and also ensures you are always running your
latest scripts when opening the model.