This section provides guidance on how to simulate an energy system. This will allow us to model the technical performance of an energy system of a given size and its ability to meet the load demanded by the community. At this stage we consider only the technical performance, rather than the financial or environmental considerations, which will come later in [Impact](#https://github.com/CLOVER-energy/CLOVER/wiki/Impact).

Before we can simulate a system we must first provide inputs for its technical performance and the conditions of the scenario under which we want it to operate.

## Energy system inputs
The inputs for the technical performance of the system are included in the `energy_system.yaml` file, which is located in the `inputs/simulation` directory of your location folder.

Let’s look at the inputs included for the Bahraich case study:
```yaml
---
################################################################################
# energy_system.yaml - Parameters for specifying a CLOVER energy system.       #
#                                                                              #
# Author: Phil Sandwell, Ben Winchester                                        #
# Copyright: Phil Sandwell & Ben Winchester, 2021                              #
# Date created: 14/07/2021                                                     #
# License: Open source                                                         #
################################################################################

ac_transmission_efficiency: 0.95 # Efficiency of AC distribution network
dc_transmission_efficiency: 0.95 # Efficiency of DC distribution network
battery: default_battery
# clean_water_tank: cold_water_tank
conversion:
  dc_to_ac: 0.95 # Conversion efficiency (0.0-1.0)
  dc_to_dc: 0.95 # Conversion efficiency (0.0-1.0)
  ac_to_dc: 0.8 # Conversion efficiency (0.0-1.0)
  ac_to_ac: 0.98 # Conversion efficiency (0.0-1.0)
diesel_generator: default_diesel
# heat_exchanger: default_heat_exchanger
# hot_water_tank: hot_water_tank
pv_panel: default_pv
# pvt_panel: default_pvt
# solar_thermal: default_solar_thermal
# water_pump: default_water_pump
```

**NOTE:** This file contains a series of new features which are currently under development, such as `heat_exchanger` or `clean_water_tank`. Whilst these lines __do__ work in CLOVER, they have not undergone the level of testing that has been carried out on the code which is publicly available and, as such, should be used with caution.

These variables control how the electricity system performs, in particular, which components to include from other files, and the various conversion efficiencies of the system. The table below describes in more
detail what each variable means:

Variable | Explanation
--- | ---
`ac_transmission_efficiency` | Transmission efficiency of an AC distribution network
`dc_transmission_efficiency` | Transmission efficiency of a DC distribution network
`battery` | The name of the battery that is being used. This battery must exist in the `battery_inputs.yaml` file
`conversion: dc_to_ac` | Conversion efficiency from DC power to an AC distribution network
`conversion: dc_to_dc` | Conversion efficiency from DC power to a DC distribution network
`conversion: ac_to_dc` | Conversion efficiency from AC power to an DC distribution network
`conversion: ac_to_ac` | Conversion efficiency from AC power to an AC distribution network
`diesel_generator` | The name of the diesel generator that is being used. This diesel generator must exist in the `diesel_inputs.yaml` file
`pv_panel` | The name of the PV panel being included. This must be defined in the `solar_generation_inputs.yaml` file

The various commented-out components correspond, as per the `battery`, `diesel_generator` and `pv_panel` variables, to components that must be defined in their respective files. In this way, the nature of the energy system can be constructed. Should you wish to change these parameters across simulations, it is recommended that you either use multiple locations, with duplicated input files, or contact the CLOVER development team to see what can be arranged.

### Battery inputs
The `battery_inputs.yaml` file contains information about the various batteries that you may wish to consider as part of your system. To select a specific battery for modelling, name it in the above `energy_system.yaml` [Energy System Inputs](#Energy-System-Inputs) section. Let's take a look at the file:

```yaml
---
################################################################################
# battery.yaml - Parameters for specifying a battery within CLOVER.            #
#                                                                              #
# Author: Phil Sandwell, Ben Winchester                                        #
# Copyright: Phil Sandwell & Ben Winchester, 2021                              #
# Date created: 12/08/2021                                                     #
# License: Open source                                                         #
################################################################################

- name: default_battery
  maximum_charge: 0.9 # State of charge (0.0 - 1.0)
  minimum_charge: 0.4 # State of charge (0.0 - 1.0)
  leakage: 0.004 # Fractional leakage per hour
  conversion_in: 0.95 # Conversion efficiency (0.0 - 1.0)
  conversion_out: 0.95 # Conversion efficiency (0.0 - 1.0)
  cycle_lifetime: 1500 # Expected number of cycles over lifetime
  lifetime_loss: 0.2 # Fractional loss over lifetime (0.0 - 1.0)
  c_rate_discharging: 0.33 # Discharge rate
  c_rate_charging: 0.33 # Charge rate
  costs:
    cost: 400 # [$/storage unit], [$/kWh] by default
    cost_decrease: 5 # [% p.a.]
    o&m: 10 # [$/storage unit], [$/kWh] by default
  emissions:
    ghgs: 110 # [kgCO2/kWh]
    o&m_ghgs: 5 # [kgCO2/kWh p.a.]
    ghg_decrease: 5 # [% p.a.]
```

The variables `maximum_charge` and `minimum_charge` refer to the maximum and minimum permitted states of charge of the battery: in this case the battery is allowed to cycle between 90% and 40% of its total capacity, resulting in a depth of discharge (DOD) of 50%, and meaning that 50% of the total installed battery capacity is actually usable by the system.

`Leakage` is the fraction of energy that leaks out of the battery every hour, in this case 0.004 or 0.4% of the energy presently stored in it per hour. `conversion_in` and `conversion_out` are the conversion efficiencies of energy being supplied to and from the battery respectively; when multiplied together these give the battery round-trip efficiency.

The `cycle_lifetime` refers to the number of charging and discharging cycles that the battery can be expected to perform over its lifetime, with the lifetime defined to be over when the battery has degraded by the `lifetime_loss` variable; in this case, the `lifetime_loss` is set to `0.2` (as is typical for this definition) and so the lifetime is over when the battery provides just 80% of its original capacity. The battery degradation is calculated by multiplying the `lifetime_loss` parameter by the energy throughput of the battery (at a given point in time) and then dividing by the expected cumulative energy throughput over the lifetime of the battery (the cycle lifetime multiplied by the depth of discharge and total capacity). This simplified method does not account for the effects of temperature or reduced cycling which may affect the lifetime of a battery in practice.

Finally for the battery parameters, `c_rate_discharging` and `c_rate_charging` are the C-rates for discharging and charging the batteries, measured as the maximum permitted fraction of the battery capacity that can be stored or supplied in one hour. These battery parameters can be taken from a datasheet provided by a battery manufacturer or used as indicative values in more general investigations. They are also agnostic to the type of battery technology being investigated, for example lead acid or lithium ion batteries. Some of these parameters will be dependent on one another: for example, a given battery being used with a higher DOD will likely have a lower cycle lifetime. These relationships are often available on battery datasheets (for example as performance curves) but need to be input manually and individually here. Similarly, higher C-rates will also likely result in lower cycle lifetimes.

### Simulation inputs
The simulation-inputs file specifies which simulations you wish to run:

```yaml
---
################################################################################
# simulations.yaml - Parameters for running a CLOVER simulations.              #
#                                                                              #
# Author: Phil Sandwell, Ben Winchester                                        #
# Copyright: Phil Sandwell & Ben Winchester, 2021                              #
# Date created: 14/07/2021                                                     #
# License: Open source                                                         #
################################################################################

- start_year: 0 # The start year for the simulation run.
  end_year: 20 # The end year for the simulation.
- start_year: 1
  end_year: 2
- start_year: 2
  end_year: 3
```

The file is structured as a long `YAML` list, where every entry in the list lays out the start and end years that you want to run for the simulations. In the above example, CLOVER would run three simulations: one for twenty years, starting at year 0, and two for one year each, beginning at the second (remember, Python begins indexing from zero) and third years respectively. These would be saved in the same output directory and distinguished by the names `simulation_1`, `simulation_2` and `simulation_3` respectively.

### Other simulation files
The other files contained within the folder are not used for simulating electricity systems, but they provide functionality for modelling hot- and clean-water systems. They are as follows:

File | Purpose
--- | ---
`heat_exchangers.yaml` | Defines a series of heat exchangers used within hot-water tanks
`tank_inputs.yaml` | Defines a series of water tanks, both hot- and clean-water-holding
`transmission_inputs.yaml` | Defines a series of components which, at an abstract level, are concerned with the transmission of some resource from some location to another. Currently, water pumps are the primary use of this file, though it is anticipated that transmission systems such as Pylons could be included here

## Scenario inputs
The inputs which describe the situation we are investigating are provided in the `scenario_inputs.yaml` file in the `inputs/scenario` directory of your location folder. These describe parameters such as the types of technologies that are being used in the system and the loads that are being met. Let’s take a look at the default inputs for Bahraich:

```yaml
---
################################################################################
# scenario_inputs.yaml - Parameters for specifying a scenario.                 #
#                                                                              #
# Author: Phil Sandwell, Ben Winchester                                        #
# Copyright: Phil Sandwell & Ben Winchester, 2021                              #
# Date created: 14/07/2021                                                     #
# License: Open source                                                         #
################################################################################

scenarios:
  - name: default
    pv: true # "true" or "false"
    battery: true # "true" or "false"
    diesel:
      mode: backup # "backup" or "disabled" currently supported
      backup:
        threshold: 0.1 # Maximum acceptible blackouts (0.0-1.0)
    grid: true # "true" or "false"
    grid_type: bahraich # The grid profile to use
    prioritise_self_generation: true # "true" or "false"
    demands:
      domestic: true # "true" or "false"
      commercial: true # "true" or "false"
      public: true # "true" or "false"
    distribution_network: dc # DC ("dc") or AC ("ac") distribution network
    resource_types:
      - electric_power
```

Many of these variables are straightforward, but the table below describes them explicitly.

Variable | Explanation
--- | ---
`name` | The unique name of the scenario. You can define multiple scenarios in this file, but each must have a unique name
`pv` | Whether solar PV is available (`true`, `on` or `yes`) or not (`false`, `off` or `no`)
`battery` | Whether battery storage is available (`true`, `on` or `yes`) or not (`false`, `off` or `no`)
`diesel` | Defines a diesel generator:
`diesel: mode` | The mode of operation of the generator, can be `backup`, where the generator is used to supplement blackouts in electricity supply, or `disabled` if you do not wish to look at diesel
`diesel: backup: threshold` | The blackout threshold which the diesel generator is used to achieve
`grid` | Whether the national grid is available (`true`, `on` or `yes`) or not (`false`, `off` or `no`)
`grid_type` | The name of the grid to use. These grids should be defined, as per the [Electricity generation](#Electricity-Generation) page, within the grid-inputs csv file. The name selected here must match a name within that file
`prioritise_self_generation` | Whether to prioritise local generation (`true`, `on` or `yes`) or energy from the grid (`false`, `off` or `no`)
`demands` | Which demands to consider
`demands: domestic` | Whether Domestic loads are included in the load profile (`true`, `on` or `yes`) or not (`false`, `off` or `no`)
`demands: commercial` | Whether Commercial loads are included in the load profile (`true`, `on` or `yes`) or not (`false`, `off` or `no`)
`demands: public` | Whether Public loads are included in the load profile (`true`, `on` or `yes`) or not (`false`, `off` or `no`)
`distribution_network` | Whether an AC or DC distribtion network is used to transmit electricity
`resource_types` | Which resource types to consider. This can be `electric_power`, `cooling`, `hot_water` or `clean_water`. **NOTE:** If you are looking at other resource types, you will need to ensure that each of the input files are setup correctly for these.

## Running a simulation
To run a simulation, we can use the `-sim` or `--simulation` option on the command-line. When doing so, we will need to tell CLOVER what sizes of components we are looking at, namely, the installed capacity of PV panels and batteries. The other components, such as the diesel generator and grid, are sized automatically by CLOVER:

* If you have run a git clone to download CLOVER, you will run the code as before:
  ```bash
  python -m src.clover -sim <location_name> -pv <pv_system_size> -b <battery_system_size>
  ```
* or, on a linux machine,
  ```bash
  ./bin/clover.sh -sim <location_name> -pv <pv_system_size> -b <battery_system_size>
  ```
* or, if you have installed the `clover-energy` package:
  ```bash
  clover -sim <location_name> -pv <pv_system_size> -b <battery_system_size>
  ```

Provided all of your input files have been setup correctly, you will see a similar output to this displayed:

```bash
$ python -u -m src.clover -l debug -sim -pv 20 -b 5


        (((((*    /(((
        ((((((( ((((((((
   (((((((((((( ((((((((((((
   ((((((((((((*(((((((((((((       _____ _      ______      ________ _____
     *((((((((( ((((((((((((       / ____| |    / __ \ \    / /  ____|  __ \
   (((((((. /((((((((((/          | |    | |   | |  | \ \  / /| |__  | |__) |
 ((((((((((((((((((((((((((,      | |    | |   | |  | |\ \/ / |  __| |  _  /
 (((((((((((*  (((((((((((((      | |____| |___| |__| | \  /  | |____| | \ \
   ,(((((((. (  (((((((((((/       \_____|______\____/   \/   |______|_|  \_\
   .((((((   (   ((((((((
             /     (((((
             ,
              ,
               (
                 (
                   (



       Continuous Lifetime Optimisation of Variable Electricity Resources
                         Copyright Phil Sandwell, 2018
                                 Version 5.1.0                                 

                         For more information, contact
                   Phil Sandwell (philip.sandwell@gmail.com),
                    Hamish Beath (hamishbeath@outlook.com),
               or Ben Winchester (benedict.winchester@gmail.com)


A single CLOVER simulation will be run for debug
Verifying location information ................................    [   DONE   ]
Parsing input files ...........................................    [   DONE   ]
Generating necessary profiles
solar profiles: 100%|██████████████████████| 10/10 [00:00<00:00, 4767.88year/s]
electric load profiles: 100%|██████████████| 20/20 [00:02<00:00,  9.11device/s]
total load profile: 100%|████████████████| 20/20 [00:00<00:00, 1749.89device/s]
grid profiles: 100%|███████████████████████████| 5/5 [00:00<00:00, 17.39grid/s]
Generating necessary profiles .................................    [   DONE   ]
Beginning CLOVER simulation runs ..............................    
Running a simulation with:
- 20.0 kWp of PV
- 5.0 kWh of storage
simulations: 100%|███████████████████████| 3/3 [00:10<00:00, 10.15s/simulation]
Beginning CLOVER simulation runs ..............................    [   DONE   ]                                                         
Time taken for simulations: 0.331 s/year
Finished. See locations/debug/outputs for output files.
```

What CLOVER has done is mostly written here:
* CLOVER has checked that your location contains all of the files needed and that your command-line parameters match up correctly,
* The input files within your location have been parsed,
* If you haven't already downloaded your solar profiles by running CLOVER without the `-sim` flag, CLOVER will now go and fetch these from the renewables.ninja web interface. Otherwise, they will simply be read in and verified that they contain the correct information,
* The electric load profiles for your location will be generated and checked,
* along with the total load profile for the electric load of your system,
* CLOVER then runs simulations as per the `simulations.yaml` file. In our example, we set up three simulations to run, one for 20 years, and two for one-year each. Each of these will be shown as it runs with a progress bar as CLOVER iterates through the system performing an hourly calcultion,.
* CLOVER then displays the average time taken for each year of simulation time.