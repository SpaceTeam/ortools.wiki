1. Define your rocket in the `ork` file with nominal parameters.
2. Create a `ini` file with your simulation settings, see the examples in [examples](examples)
3. Fill the section `General` in the `ini` file:
   - SimulationIndex: Index of simulation defined in the `ork` file, start counting from 0
   - NumberOfSimulations: Number of simulations, which will be performed by `diana`
   - OrkFile: the name of your `ork` file
4. Configure the deviations for every supported parameter in the `ini`-file. 
5. Run `diana`



