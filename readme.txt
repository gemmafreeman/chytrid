title:    Analysis snapshot: Visible chytrid signs in Wet Tropics amphibians'
subtitle: Management recommendations for Queensland National Parks and Wildlife'
author: 'emma Monique Freeman, SID: 49479557'
date:   "`r Sys.Date()`"


## What this is

An R Markdown webpage analysing Queensland Parks and Wildlife Service (QPWS) survey data 
on visible chytrid signs in the common mistfrog (*Litoria rheocola*), waterfall frog 
(*L. nannotis*) and cane toad (*Rhinella marina*) across 15 Wet Tropics national parks, 
summer 2023/24. The page ends with management recommendations.


## How to knit

1. Unzip the folder.
2. Open `chytrid-webpage.Rproj` in RStudio.
3. Open `index.Rmd` and click Knit. No changes are needed.

Knitting takes about 5 minutes. It produces `index.html`.


## Folder contents

- `chytrid-webpage.Rproj`: the R project file.
- `index.Rmd`: all data wrangling, models, figures and text. The code reads the raw CSVs from `data/`.
- `data/`: the two raw QPWS CSV files [chytrid_amphibian_data.csv], [national_park_data.csv] and the readme describing the variables.
- `Images/`: photos used in the webpage, with credits given in the figure captions.
- `index.html`: a knitted copy of the page.


## Requirements

R version: Version 2024.09.1+394 or later and RStudio. 

Packages: 
ggplot2
dplyr
tidyverse
patchwork
DHARMa
emmeans
performance
glmmTMB
ggeffects
ggtext
patchwork
ggimage

  
## Data

The data were supplied by QPWS and are used here for assessment only. 
Park names are de-identified (NP_A to NP_O). 
The response is the number of frogs examined with visible chytrid signs, not laboratory-confirmed infection.


## Acknowledgements

AI tools (Perplexity, Consensus and Claude were used for education, trouble shooting, academic research and brainstorming. 
Photos: Stephen Mahony and Jodi Rowley via FrogID, and David White via the Atlas of Living Australia.