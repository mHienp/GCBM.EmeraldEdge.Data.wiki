GCBM Documentation : This Wiki was created in an attempt to gather and `give credits` to sources.

---

Refer to the [Generic Plan in Sprints to Implement of FLINT-Based MRV System](https://moja.global/generic-plan-in-sprints-to-implement-of-flint-based-mrv-system) to get an idea of the GCBM implementation process.

A very basic process can consist of:

#### 1. Determine administrative and forest boundaries using the [Land Sector Datasets](https://datasets.mojaglobal.workers.dev/0:)

   * See [Description](https://github.com/moja-global/Land_Sector_Datasets/blob/master/Land_Sector_Data_Analysis/Land_Sector_Dataset_Description.md) of the datasets

   * See [past contributors' exploratory data analysis notebooks](https://github.com/moja-global/Handbook/issues/8#issuecomment-1328140024) of the Land Sector Datasets for how to get administrative and forest boundaries

   * Possible to use [Colaboratory](https://colab.research.google.com) to create installation-free Python notebooks

      * At the start of every session, run this to get the geospatial analysis libraries

        `!pip install --upgrade geopandas pyshp shapely descartes rasterio`

#### 2. Install an example version for training

   * [Installation tools](https://github.com/moja-global/GCBM.Carpathians/releases/tag/install_tools)

   * [GCBM.Carpathians](https://github.com/moja-global/GCBM.Carpathians)

   * [GCBM.Belize](https://github.com/moja-global/GCBM.Belize)

   * Installation guide is in the Standalone_GCBM/documentation folder

#### 3. Select classifier (here it is LifeZone whereas it is LdSpp in the youtube tutorial)

   * Watch the first three videos of the Tutorial to adapting the GCBM template on [mojaglobal's youtube channel](https://www.youtube.com/playlist?list=PL_WECUlMWiUkIxULZzFrnu0IrfUjFRRXK)

   * Modify the Tiler of a new simulation run as necessary

#### 4. Research key tree species and existing landscape

   a) Approximate growth curves for key tree types of the forest of choice, using data from literature research

   * Research amount of biomass for different age groups

      * Normalise by area to get comparable biomass values between species on a per hectare basis

   * See this [guide](https://github.com/derha/GCBM.Carpathians.Data/blob/main/Tabular_Data/Tabular_Data.ipynb)

   * Use [Excel Solver to solve initial guesses](https://www.youtube.com/watch?v=VU1waW2WD-E) for curve fitting

      * Possible to plug these numbers into scipy.optimize.curve_fit()

         * In the rare cases when scipy.optimize.curve_fit() can't fit with these numbers, run Excel Solver again for new values

         * Otherwise, populating a growth curve table in Excel does not result in much difference

   * Volume to biomass conversion if necessary

      * See section 2.5.2.2 of [this paper](https://www.researchgate.net/publication/341041237_Modelling_forest_carbon_dynamics_for_REDD_using_the_Generic_Carbon_Budget_Model_GCBM_Pilot_Project_Los_Rios_Region_-_Chile) on using the transformation proposed by Boudewyn et al to convert from volume to biomass

   * Export to csv file

   b) Holdridge Life zones 

   * Find the Holdridge Life zones dataset from the [Land Sector Datasets](https://datasets.mojaglobal.workers.dev/0:)

   * Clip the Holdridge Life zones dataset to the boundaries of the forest of choice, which were prepared in step 1

      * See [past contributors' exploratory data analysis notebooks](https://github.com/moja-global/Handbook/issues/8#issuecomment-1328140024) for how to clip datasets 

   * Rename the DESC column to LifeZone (the classifier), this is to link with the Growth Curve csv file in step a. when running a simulation

   * Remove or fill empty rows as necessary

   * Add an Age column with all values as 0

![](https://github.com/mHienp/GCBM.EmeraldEdge.Data/blob/main/img/LifeZone.png)

   * Export to shape file

   c) Temperature layer

   * See [past contributors' exploratory data analysis notebooks](https://github.com/moja-global/Handbook/issues/8#issuecomment-1328140024) for how to clip raster layers and where to get the temperature dataset

   * Export to geotiff file   

#### 5. Combine all data, run system

   * Watch the first three videos of the Tutorial to adapting the GCBM template on [mojaglobal's youtube channel](https://www.youtube.com/playlist?list=PL_WECUlMWiUkIxULZzFrnu0IrfUjFRRXK)

   * Modify the Tiler of a new simulation run as necessary

#### 6. Analyze results

   * Use the [GCBM.Belize Postprocessing R codes](https://github.com/moja-global/GCBM.Belize#postprocessing-and-sensitivity-analysis)

   * Use [SQL in Python](https://github.com/moja-global/GCBM.Belize/pull/7#issuecomment-1051436282) for various indicators

   * Use [Taswira](https://github.com/moja-global/taswira)

   * Read a [case study](https://docs.google.com/document/d/1wKhmnXvP4mom1vaKz2gbVFzE_npyEDdmBtOTVinXX6Y/edit#heading=h.c7wb49aw32we) on how to interpret a forest's productivity

#### 7. More detailed simulations

   * Steps 1-4

      * Use multiple growth curves

   * Add disturbance layers

      * Research fire events, invasive species, human economic activities...

      * Watch the 4th and onward videos of the Tutorial to adapting the GCBM template on [mojaglobal's youtube channel](https://www.youtube.com/playlist?list=PL_WECUlMWiUkIxULZzFrnu0IrfUjFRRXK)

   * Add custom configurations

      * Research woody biomass, AGB:BGB ratio, decay rate, mortality rate, probability and frequency of extreme events...

      * See [GCBM.Belize](https://github.com/moja-global/GCBM.Belize#custom-configuration-for-belize)

   * Run the simulation and analyze results