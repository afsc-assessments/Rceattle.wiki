**Adding a new parameter**
1. Add parameter to the cpp file in src/TMB
2. Add parameter to the `build_params.R` R script in the "R" folder
3. Add mapping function to `build_map.R` R script in the "R" folder
4. Add parameter to phase to `fit_mod.R` R script in the "R" folder (or `OPT-phaser.R` for more recent versions)
5. (Optional) add random effect switch in the `fit_mod.R` R script in the "R" folder
6. Add info on switches to meta_data_names excel doc in inst/extdata and or roxygen in `fit_mod.R`

**Changing data**
1. Change data in cpp in src/TMB
2. Update `read_write_excel_data.R` R script in the "R" folder
3. Adjust data checks in `data_check.R` R script in the "R" folder
4. Add data function to `rearrange_data.R` R script in the "R" folder if the data need to be rearranged for input into TMB
5. Add info to meta_data_names excel doc in inst/extdata and or roxygen in `fit_mod.R`