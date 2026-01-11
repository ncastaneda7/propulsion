# Mission Design

## Mission Statement
Insert a payload of 50,000 lbf to a LEO orbit of 400 km, from Cape Canaveral (FL), with a reusable launch vehicle.

## Preliminary Design Parameters

The preliminary design of the engine and launch vehicle will be performed based on the following:

Assumptions:
- Gravity-assist trajectory
- Same engine used for all launch vehicle stages
- Methalox propellant (fuel: liquid methane, oxidizer: liquid oxygen) for all stages
- Engine cycle: full-flow staged combustion cycle

Design outputs:
- Number of X1 stages
- Number of Orion engines per X1 stages
- Propellant storage and feed system requirements

## Velocity Requirements

```{list-table} This table title
:header-rows: 1
:name: example-table

* - Parameter
  - Velocity [m/s]
* - Gravity loss
  - Drag
* - 13720
  - 2744
```

```{list-table} Mission dV Requirements
:header-rows: 1
:name: mission-dv

* - Parameter
  - Velocity [m/s]
* - Earth's Rotation
  - 400
* - Gravity loss
  - 200
* - Drag
  - 300
* - Stage 1
  - 400
* - Stage 2
  - 400
* - TOTAL
  - 1,300
```