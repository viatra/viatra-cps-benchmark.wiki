## Prerequisites for [MONDO-SAM](https://github.com/FTSRG/mondo-sam)

 * **Java SE 1.6**
 * **Python 3** (tested with 3.4)
 * **R** (>3.02)

## Setup:
  * Add the R directory to the PATH
  * In an admin command prompt:
    * go to the `mondo-sam/reporting/` directory and run
      * `R -f install.R`
    * go to the `mondo-sam/reporting/shiny/` directory and run
      * `R -f install.R`

## Convert the json results into a single csv:
  * `./reporting/convert_results.py `
      -j {path of the output combined json file} 
      -c {path of the output combined csv file} 
      -s {path of the directory containing the input json files}
      
## Running the shiny application:
  * Open a command prompt in the `mondo-sam/reporting/` directory and run
    * `R`
    * `library(shiny)`
    * `runApp("shiny")`
  * The shiny application should open in the default browser
  * If the plotting doesn't work, open the plot settings tab