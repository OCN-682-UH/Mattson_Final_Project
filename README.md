### After the Burn: Managing Ecosystem Recovery in an Age of Fire

**Repository Background:** This repository houses all raw data and analysis related to my independent thesis research. This past summer I completed field data collection for this project, reading fifty field plots at the study site in Hawaii Volcanoes National Park. 

**Research Question:** My research focuses on the successional response of Hawaiian native plant communities to novel fire regimes. Over the past century, invasive plant introductions (especially invasive grasses) and anthropogenic ignitions have greatly increased the intensity and frequency of wildfire events in Hawaii and placed novel selection pressures on native plant communities. A positive-feedback loop commonly referred to as the grass-fire cycle exacerbates the effects of wildfire over time, as invasive grasses are well-suited to recover from fire, while many native species are not. My central research question is whether targeted restoration with native plant species after wildfire events could counteract the destructive effects of the grass-fire cycle. In the immediate aftermath of a burn, before re-establishment of invasive grasses, can aggressive replanting and reseeding with native species create the lasting native vegetation structure necessary to sustain durable native presence over the long term? I seek to analyze the effectiveness of a large-scale restoration project that took place following a wildfire at Hawaii Volcanoes National Park in 2000 in order to answer this question.

**Repository Structure:** This repository contains the following folders:

* *Data:* Split into four subfolders by data type (raw data, long data, wide data, and metadata). Metadata contains a data dictionary and a taxon code glossary to link shorthand taxon code with species name and vegetation type.
* *Outputs:* Contains all visual outputs rendered in my quarto doc, saved as jpg files.
* *Scripts:* Contains my quarto document with all of my code. Outputs and converted data are saved from this document into the appropriate folders. 
* *Images:* Contains all images rendered in my quarto document.

```text
Mattson_Final_Project/
├── README.md
├── Data/
│   ├── RawData/
│   ├── LongData/
│   ├── WideData/
│   └── MetaData/
├── Outputs/
├── Images/
└── Scripts/
    └── FinalProject_Quarto.qmd
```
**Viewable Quarto Document:** A web link to my Quarto document can be found [here.](https://01a254fe-aa75-6d0c-cd97-29a5af7b836e.share.connect.posit.cloud/)

**How to Reproduce:** The entire workflow can be reproduced by running the Quarto document in the scripts folder. The only files necessary to run this are the two raw data files in the RawData folder. Key converted data from the Quarto code is saved into the LongData and WideData folders as appropriate.

**Data Documentation:** All data was collected by myself over this past summer and is allowed for public use by me. While I required a National Park Service data collection permit to conduct field research, the permit places no restrictions on disseminating the data.

**Packages Required:** The following packages were used in my data analysis:

* library(tidyverse)
* library(here)
* library(ggplot)
* library(ggtext)
* library(ggrepel)
* library(kableExtra)
* library(janitor)
* library(vegan) - for multivariate analysis



