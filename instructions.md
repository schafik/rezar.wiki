
##5 steps

**prereqs**
  - if you don't have R installed on your machine:
    - go [here](http://cran.rstudio.com/) to install basic R
    - go [here](http://www.rstudio.com/products/rstudio/download/) to install Rstudio (highly recommended) 
  - be sure the following libraries are installed: 
    - library(dplyr)
    - library(XML)
    - library(stringr)
    - library(testthat)

**Step 1: Clone this Repository to your machine**

this can be done in one of two ways:

1. enter the following into the command line: 
   - `git clone git@github.com:schafik/rezar.git your-folder-name` 

2. download the zip file [here](https://github.com/schafik/rezar/archive/master.zip)

**Step 2: Get URL**

get the url for gregorian annual prayer times for your hometown from [islamic finder](http://islamicfinder.org/)
  - *details* [on how to do this](https://github.com/schafik/rezar/wiki/step-2-details)

**Step 3: Customize Script**

follow the steps detailed in the `0_where_when.R` script.

**Step 4: Run Pipeline**

run the `get_calendar.R` script.
  - *help* [running an R script](http://www.dummies.com/how-to/content/how-to-source-a-script-in-r.html)

**Step 5: Upload Calendar**

upload the `calendario_2015.csv` to your google calendar
  - *instructions* [from google](https://support.google.com/calendar/answer/37118?hl=en) on how to upload events from a csv file 

