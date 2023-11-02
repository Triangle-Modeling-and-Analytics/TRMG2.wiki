# Acronyms

This is a page of acronyms found in the model. These are often used to shorten
file, field, or matrix core names.

## Market Segments

- v0: zero-vehicle
- ilvi: income-low; vehicle-insufficient
- ilvs: income-low; vehicle-sufficient
- ihvi: income-high; vehicle-insufficient
- ihvs: income-high; vehicle-sufficient

## Transit

Transit networks/skims/assignment files have the following pattern:
[access mode]_[primary mode])

- Access Mode
  - w: walk
  - pnr: park and ride
  - knr: kiss and ride
- Primary Mode
  - lb: local bus (Mode = 2)
  - eb: express bus (Mode = 3)
  - brt: bus rapid transit (Mode = 4)
  - cr: commuter rail (Mode = 5)
  - lr: light rail (Mode = 6)
  - all: non-home-based transit trips which use any transit mode


## Other Modes

- SOV: Single-occupancy vehicle
- HOV2: High-occupancy vehicle (2 passengers)
- HOV3: High-occupancy vehicle (3+ passengers)
- Auto Pay (Uber/Lyft/Taxi)
- CV: commercial vehicle
- SUT: Single-unit trucks
- MUT: Multi-unit trucks

## Trip Types

Trip types have the following pattern:

[tour type]\_[homebased]\_[purpose]\_[duration]

- TourType
  - W: Work
  - N: Non-work
- Homebased
  - HB: Home-based (one trip end at home)
  - NH: Non-home-based
- Purpose
  - Work tours:
    - W: Work
    - WR: Work related (e.g. a delivery)
    - EK12: Escort child to school
    - O: Other
  - Non-work tours:
    - K12: school (K-12)
    - OME: Maintenance, shopping, dining
    - OMED: Medical
    - OD: Other / discretionary (all other trips)
- Duration
  - Long: Activity above 30 minutes
  - Short: Activity below 30 minutes
  - All: Long and short durations (meaning duration was not used to stratify)

## University Trips

- UC1: On Campus
- UCC: Inter Campus (campus to campus)
- UCO: Cambus-based-other (campus to other)
- UNC: Home-based-campus (home to campus)
- UHO: Home-based-other (home to other)