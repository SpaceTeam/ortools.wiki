1. Define your rocket in the `ork` file with nominal parameters.
2. Create a `ini` file with your simulation settings, see the examples in [examples](examples)
3. Fill the section `General` in the `ini` file:
   - SimulationIndex: Index of simulation defined in the `ork` file, start counting from 0
   - NumberOfSimulations: Number of simulations, which will be performed by `diana`
   - OrkFile: the name of your `ork` file
4. Configure the deviations for every supported parameter in the `ini`-file. If not specified otherwise, 
	normal distribution is used with mean value from the original `ork` file and the standard deviation set in your `ini` file.
	Currently supported are:
   - Section `Aerodynamics`
      - FinCant: Cant angle of the fins, calculated for every fincan in the design (degree)
	  - ParachuteCd: Drag coefficient, calculated for every parachute in the design (unitless)
	  - Roughness: Surface roughness used for drag calculation (m). 
	      Only discrete roughness-categories are used by OpenRocket, see the [Source](https://github.com/openrocket/openrocket/blob/unstable/core/src/net/sf/openrocket/rocketcomponent/ExternalComponent.java#L23-L32)
   - Section `LaunchRail`
      - [TiltMean (degree)]: consider  that for the first simulation the values set in OR will be used
      - Tilt Standard Deviation (degree)
      - AzimuthMean (degree, 0 is north): consider  that for the first simulation the values set in OR will be used
	  - Azimuth Standard Deviation (degree)	   
   - Section `Staging`: 
	Useful for rockets with more than one stage. Define the staging event (burnout, launch, etc) and the nominal delay in the `ork` file. A uniform distribution with the interval
	`(NominalDelay + StageSeparationDelayDeltaNeg, NominalDelay + StageSeparationDelayDeltaPos)` is then applied without changing the staging event.
      - StageSeparationDelayDeltaNeg (in s)
      - StageSeparationDelayDeltaPos (in s)
   - Section `Propulsion`
      - ThrustFactor: Factor applied to thrust curve (unitless, factor of 1 is nominal)
      - NozzleCrossSection: Calculates thrust increase due to decreased ambient pressure. This is set via the nozzle diameter (set 0 to deactivate this feature).
	  - Useful for rockets with more than one stage. Define the ignition event of the motors and the nominal delay in the `ork` file. A uniform distribution with the interval
	`(NominalDelay + IgnitionDelayDeltaNeg, NominalDelay + IgnitionDelayDeltaPos)` is then applied without changing the ignition event.
         - IgnitionDelayDeltaNeg (in s)
         - IgnitionDelayDeltaPos (in s)
   - Section `WindModel`
      - DataFile: see below
5. Run `diana`



