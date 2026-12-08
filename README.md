<p align="center">
<img src="banner.png" width="100%" alt="Road2R — a field guide to R for data science, statistics, and bioinformatics">
</p>

<p align="center">
<a href="#package-catalog"><img src="https://img.shields.io/badge/packages-314-276DC3?style=flat-square&amp;labelColor=0B1F3A" alt="314 packages"></a>
<a href="#contents"><img src="https://img.shields.io/badge/topics-17-2A9D8F?style=flat-square&amp;labelColor=0B1F3A" alt="17 topics"></a>
<a href="#the-four-maps"><img src="https://img.shields.io/badge/maps-4-6C5CE7?style=flat-square&amp;labelColor=0B1F3A" alt="4 workflow maps"></a>
<a href="https://github.com/Ronlee12355/Road2R/stargazers"><img src="https://img.shields.io/github/stars/Ronlee12355/Road2R?style=flat-square&amp;labelColor=0B1F3A&amp;color=E9B44B" alt="GitHub stars"></a>
<a href="LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0-8C99A8?style=flat-square&amp;labelColor=0B1F3A" alt="GPL-3.0"></a>
</p>

---

## Overview

Road2R is a curated collection of R resources for people who work with data — and for those still finding their way in. It gathers the packages that do the daily work, the diagrams that show how they fit together, and the books, blogs, and cheat sheets worth returning to.

It began as a list of the most popular packages on CRAN. It has since grown into a map of the wider ecosystem: data wrangling, visualization, machine learning, text mining, time series, package development, and the bioinformatics and single-cell tooling that R does so well.

- **The catalog** — 314 packages across 17 topics, each with a link and a one-line note on what it does.
- **The maps** — four workflow diagrams for data science, text mining, R package development, and modeling.
- **The reading room** — books, courses, blogs, and cheat sheets for going deeper.

## Contents

| Group | Topics |
| :-- | :-- |
| **01 &nbsp;·&nbsp; Work with data** | [Data Manipulation](#data-manipulation) · [Import Data](#import-data) |
| **02 &nbsp;·&nbsp; See the data** | [Visualization](#visualization) · [Interactive Graphics](#interactive-graphics) · [Network Graph](#network-graph) · [Word Cloud](#word-cloud) |
| **03 &nbsp;·&nbsp; Analyze** | [Machine Learning](#machine-learning) · [Text Mining](#text-mining) · [Time Series](#time-series) |
| **04 &nbsp;·&nbsp; Build &amp; share** | [Shiny](#shiny) · [Markdown](#markdown) · [Development in R](#development-in-r) · [Online Blogs](#online-blogs) |
| **05 &nbsp;·&nbsp; Learn** | [Learning Materials](#learning-materials) · [Cheatsheet](#cheatsheet) |
| **06 &nbsp;·&nbsp; Biology** | [Bioinformatics](#bioinformatics) · [Single-Cell](#single-cell) |

## The four maps

<p align="center"><em>Four routes through the ecosystem. Click any map to open it at full resolution.</em></p>

<p align="center">
<a href="data-science.png"><img src="data-science.png" width="760" alt="Data science workflow"></a><br>
<b>01 · Data science</b><br>
<sub>Import, tidy, transform, then loop through visualize and model.</sub>
<br><br>
</p>

<p align="center">
<a href="tidyflow.png"><img src="tidyflow.png" width="760" alt="Text mining workflow"></a><br>
<b>02 · Text mining</b><br>
<sub>From raw text to a tidy corpus, topics, and sentiment.</sub>
<br><br>
</p>

<p align="center">
<a href="package_workflow.png"><img src="package_workflow.png" width="760" alt="R package development workflow"></a><br>
<b>03 · R package development</b><br>
<sub>Idea, code, check, document, share.</sub>
<br><br>
</p>

<p align="center">
<a href="modeling-process.png"><img src="modeling-process.png" width="760" alt="Modeling process workflow"></a><br>
<b>04 · Modeling</b><br>
<sub>From problem definition to a model you can explain.</sub>
<br><br>
</p>

---

## Package catalog

Seventeen shelves, arranged from the everyday verbs of data work to the specialized libraries of biology. Every entry links to its source.

## 01 · Work with data

### Data Manipulation

> **23 packages** · Shape, join, reshape, and tidy — the verbs of everyday analysis.

- **[dplyr](https://github.com/hadley/dplyr)** — a grammar of data manipulation.
- **[tibble](https://github.com/hadley/tibble)** — efficient display structure for tabular data.
- **[dbplyr](https://github.com/tidyverse/dbplyr)** — A 'dplyr' Back End for Databases.
- **[plyr](https://github.com/hadley/plyr)** — the split-apply-combine paradigm for R.
- **[tidyr](https://github.com/tidyverse/tidyr)** — Easily Tidy Data with 'spread()' and 'gather()' Functions.
- **[jsonlite](https://arxiv.org/abs/1403.2805)** — A Robust, High Performance JSON Parser and Generator for R.
- **[stringr](https://github.com/tidyverse/stringr)** — Simple, Consistent Wrappers for Common String Operations.
- **[stringi](http://www.gagolewski.com/software/stringi/)** — Character String Processing Facilities.
- **[data.table](http://r-datatable.com)** — Extension of "data.frame".
- **[magrittr](https://github.com/smbache/magrittr)** — A Forward-Pipe Operator for R.
- **[reshape2](https://github.com/hadley/reshape)** — Flexibly Reshape Data: A Reboot of the Reshape Package.
- **[forcats](https://github.com/tidyverse/forcats)** — Tools for Working with Categorical Variables (Factors).
- **[broom](http://github.com/tidyverse/broom)** — Convert Statistical Analysis Objects into Tidy Data Frames.
- **[Matrix](http://Matrix.R-forge.R-project.org/)** — Sparse and Dense Matrix Classes and Methods.
- **[lubridate](https://github.com/tidyverse/lubridate)** — Make Dealing with Dates a Little Easier.
- **[xts](http://r-forge.r-project.org/projects/xts)** — tools for time series based data.
- **[hashmap](https://github.com/nathan-russell/hashmap)** — The Faster Hash Map.
- **[rlist](https://github.com/rekun-ken/rlist)** — A Toolbox for Non-Tabular Data Manipulation.
- **[yaml](https://github.com/viking/r-yaml/)** — Methods to Convert R Data to YAML and Back.
- **[xml2](https://github.com/hadley/xml2/)** — Parse XML.
- **[lobstr](https://lobstr.r-lib.org)** — lobstr provides tools in the same vein as str(), which allow you to dig into the detail of an object.
- **[reticulate](https://github.com/rstudio/reticulate)** — Interface to 'Python'.
- **[moderndive](https://github.com/moderndive/moderndive)** — An R package of datasets and wrapper functions for tidyverse-friendly introductory linear regression.

### Import Data

> **15 packages** · Bring data in from files, databases, URLs, and the clipboard.

- **[readr](https://github.com/tidyverse/readr)** — Read Rectangular Text Data.
- **[openxlsx](https://github.com/awalker89/openxlsx)** — Read, Write and Edit XLSX Files.
- **[readxl](https://github.com/tidyverse/readxl)** — Read Excel Files.
- **[clipr](https://github.com/mdlincoln/clipr)** — Read and Write from the System Clipboard.
- **[data.table](http://r-datatable.com)** — Extension of "data.frame".
- **[feather](https://github.com/wesm/feather)** — R Bindings to the Feather 'API'.
- **[haven](https://github.com/tidyverse/haven)** — Import and Export 'SPSS', 'Stata' and 'SAS' Files.
- **[httr](https://github.com/r-lib/httr)** — Tools for Working with URLs and HTTP.
- **[rvest](https://github.com/hadley/rvest)** — Easily Harvest (Scrape) Web Pages.
- **[DBI](http://r-dbi.github.io/DBI)** — R Database Interface.
- **[RMySQL](https://github.com/rstats-db/RMySQL)** — MySQL driver for DBI.
- **[RPostgres](https://github.com/rstats-db/RPostgres)** — Postgres driver for DBI.
- **[RSQLite](https://github.com/rstats-db/RSQLite)** — SQlite driver for DBI.
- **[git2r](https://github.com/ropensci/git2r)** — Provides Access to Git Repositories.
- **[RCurl](http://www.omegahat.net/RCurl)** — General Network (HTTP/FTP/...) Client Interface for R.

<p align="right"><sub><a href="#contents">↑ back to contents</a></sub></p>

## 02 · See the data

### Visualization

> **40 packages** · The grammar of graphics, and the constellation of extensions built around it.

- **[ggplot2](https://github.com/tidyverse/ggplot2)** — Create Elegant Data Visualisations Using the Grammar of Graphics.
- **[gganinate](http://github.com/thomasp85/gganimate)** — A Grammar of Animated Graphics.
- **[ggedit](https://github.com/metrumresearchgroup/ggedit)** — Interactive 'ggplot2' Layer and Theme Aesthetic Editor.
- **[ggfittext](https://github.com/wilkox/ggfittext)** — Fit Text Inside a Box in 'ggplot2'.
- **[ggforce](https://cran.r-project.org/package=ggforce)** — Accelerating 'ggplot2'.
- **[gggenes](https://github.com/wilkox/gggenes)** — Draw Arrow Maps in 'ggplot2'.
- **[ggnetwork](https://cran.r-project.org/package=ggnetwork)** — Geometrics to Plot Networks with ''ggplot2''.
- **[ggmap](https://github.com/dkahle/ggmap)** — Spatial Visualization with ''ggplot2''.
- **[ggpubr](http:/www.sthda.com/english/rpkgs/ggpubr)** — ''ggplot2'' Based Publication Ready Plots.
- **[ggrepel](http://github.com/slowkow/ggrepel)** — Automatically Position Non-Overlapping Text Labels with 'ggplot2'.
- **[ggridge](https://github.com/clauswilke/ggridges)** — Ridgeline Plots in 'ggplot2'.
- **[ggsci](https://github.com/road2stat/ggsci)** — Scientific Journal and Sci-Fi Themed Color palettes for 'ggplot2'.
- **[ggsignif](https://github.com/const-ae/ggsignif)** — Significance Brackets for 'ggplot2'.
- **[ggthemes](http://github.com/jrnold/ggthemes)** — Extra Themes, Scales and Geoms for 'ggplot2'.
- **[ggvis](http://ggvis.rstudio.com)** — Interactive Grammar of Graphics.
- **[cowplot](https://github.com/wilkelab/cowplot)** — Streamlined Plot Theme and Plot Annotations for 'ggplot2'.
- **[treemapify](https://github.com/wilkox/treemapify)** — Draw Treemaps in 'ggplot2'.
- **[ggalluvial](http://corybrunson.github.io/ggalluvial/)** — Alluvial Diagrams in 'ggplot2'.
- **[GGally](https://github.com/ggobi/ggally)** — Extension to 'ggplot2'.
- **[alluvial](https://github.com/mbojan/alluvial)** — Alluvial Diagrams.
- **[corrplot](https://github.com/taiyun/corrplot)** — Visualization of a Correlation Matrix.
- **[arulesViz](https://github.com/mhahsler/arulesViz)** — Visualizing Association Rules and Frequent Itemsets.
- **[gplots](https://cran.r-project.org/package=gplots)** — Various R Programming Tools for Plotting Data.
- **[rpart.plot](http://www.milbo.org/rpart-plot)** — Plot 'rpart' Models: An Enhanced Version of 'plot.rpart'.
- **[survival](https://github.com/therneau/survival/)** — Survival Analysis.
- **[pheatmap](https://cran.r-project.org/package=pheatmap)** — Pretty Heatmap.
- **[ROCR](http://rocr.bioinf.mpi-sb.mpg.de)** — Visualization the Performance of Scoring Classifiers.
- **[pROC](http://expasy.org/tools/pROC/)** — Display and Analyze ROC Curves.
- **[ggstance](https://github.com/lionel-/ggstance)** — Horizontal versions of common plots.
- **[ggExtra](https://github.com/daattali/ggExtra)** — Marginal histograms for a plot.
- **[patchwork](https://github.com/thomasp85/patchwork/)** — Simple to combine separate ggplots into the same graphic.
- **[simplifyEnrichment](https://github.com/jokergoo/simplifyEnrichment/)** — simplifyEnrichment: an R/Bioconductor package for Clustering and Visualizing Functional Enrichment Results.
- **[spiralize](https://github.com/jokergoo/spiralize)** — spiralize: an R package for visualizing data on spirals.
- **[ComplexHeatmap](https://github.com/jokergoo/ComplexHeatmap)** — Complex heatmaps reveal patterns and correlations in multidimensional genomic data.
- **[kableExtra](https://github.com/haozhu233/kableExtra)** — Build complex tables with knitr::kable().
- **[formattable](https://github.com/renkun-ken/formattable)** — Format table data to make it more readable.
- **[flextable](https://github.com/davidgohel/flextable)** — Easily create publication-ready tables.
- **[gt](https://github.com/rstudio/gt)** — Easily create publication-ready tables.
- **[basictabler](https://github.com/cbailiss/basictabler)** — Create rich-text tables.
- **[texPreview](https://github.com/metrumresearchgroup/texPreview)** — Preview and save LaTeX-rendered images in RStudio, R Markdown and Shiny.

### Interactive Graphics

> **13 packages** · Charts, maps, and tables that answer back.

- **[htmlwidgets](http://www.htmlwidgets.org/)** — framework for creating JavaScript widgets with R.
- **[networkD3](http://christophergandrud.github.io/networkD3/)** — Interative d3 network graphs.
- **[d3heatmap](https://github.com/rstudio/d3heatmap)** — Interactive d3 heatmaps.
- **[DT](http://rstudio.github.io/DT/)** — Interactive tables.
- **REmap** — Create html maps by Echarts.
- **[echarts4r](https://github.com/JohnCoene/echarts)** — EChart htmlwidget.
- **[leaflet](http://rstudio.github.io/leaflet/)** — Interactive maps.
- **[plotly](https://plot.ly/r/)** — Interactive plots.
- **[Highcharter](http://jkunst.com/highcharter/)** — Interactive Highcharts plots.
- **[visNetwork](http://dataknowledge.github.io/visNetwork)** — Interactive network graphs.
- **[reactable](https://github.com/glin/reactable)** — Interactive data tables built on React.
- **[rhandsontable](https://github.com/jrowen/rhandsontable)** — Create Excel-style editable tables.
- **[DTedit](https://github.com/jbryer/DTedit)** — Create editable tables.

### Network Graph

> **7 packages** · Relationships, rendered.

- **[igraph](http://igraph.org)** — Network Analysis and Visualization.
- **[ggnetwork](https://cran.r-project.org/package=ggnetwork)** — Geometrics to Plot Networks with ''ggplot2''.
- **[network3D](https://CRAN.R-project.org/package=networkD3)** — D3 JavaScript Network Graphs from R.
- **[network](http://statnet.org/)** — Classes for Relational Data.
- **[sna](http://www.statnet.org)** — Tools for Social Network Analysis.
- **[snow](https://CRAN.R-project.org/package=snow)** — Simple Network of Workstations.
- **[visNetwork](http://datastorm-open.github.io/visNetwork/)** — Network Visualization using 'vis.js' Library.

### Word Cloud

> **2 packages** · Words, weighted by frequency.

- **[wordcloud](http://research.cens.ucla.edu/)** — Word Clouds.
- **[wordcloud2](https://github.com/lchiffon/wordcloud2)** — Create Word Cloud by 'htmlwidget'.

<p align="right"><sub><a href="#contents">↑ back to contents</a></sub></p>

## 03 · Analyze

### Machine Learning

> **23 packages** · From regularized regression to gradient boosting and neural networks.

- **[caret](https://github.com/topepo/caret/)** — Classification and Regression Training.
- **[xgboost](https://github.com/dmlc/xgboost)** — Extreme Gradient Boosting.
- **[glmnet](http://www.jstatsoft.org/v33/i01/.)** — Lasso and Elastic-Net Regularized Generalized Linear Models.
- **[e1071](https://cran.r-project.org/package=e1071)** — Misc Functions of the Department of Statistics, ProbabilityTheory Group (Formerly: E1071), TU Wien.
- **[arules](https://github.com/mhahsler/arules)** — Mining Association Rules and Frequent Itemsets.
- **[car](https://CRAN.R-project.org/package=car)** — Companion to Applied Regression.
- **[igraph](http://igraph.org)** — PageRank algotirhm.
- **[kernlab](https://cran.r-project.org/package=kernlab)** — Kernel-Based Machine Learning Lab.
- **[modelr](https://github.com/hadley/modelr)** — Modelling Functions that Work with the Pipe.
- **[gbm](https://github.com/gbm-developers/gbm)** — gradient boosted regression models.
- **[nlme](https://cran.r-project.org/package=nlme)** — Linear and Nonlinear Mixed Effects Models.
- **[randomForest](https://www.stat.berkeley.edu/~breiman/RandomForests/)** — Breiman and Cutler's Random Forests for Classification and Regression.
- **[rpart](https://cran.r-project.org/package=rpart)** — Recursive Partitioning and Regression Trees.
- **[boot](https://cran.r-project.org/package=boot)** — Bootstrap Functions (Originally by Angelo Canty for S).
- **[nnet](http://www.stats.ox.ac.uk/pub/MASS4/)** — Feed-Forward Neural Networks and Multinomial Log-Linear Models.
- **[neuralnet](https://github.com/bips-hb/neuralnet)** — Training of Neural Networks.
- **[h2o](http://www.h2o.ai/)** — parallel distributed machine learning algorithms.
- **[mlr](https://github.com/mlr-org/mlr)** — Machine Learning in R.
- **[ggpomological](https://github.com/gadenbuie/ggpomological)** — Pomological Colors.
- **[visdat](https://github.com/ropensci/visdat)** — Preliminary Exploratory Visualisation of Data.
- **[lares](https://github.com/laresbernardo/lares)** — R Package for Analytics and Machine Learning.
- **[mlr3](https://github.com/mlr-org/mlr3)** — A clean, object-oriented rewrite of mlr.
- **[mlrCPO](https://github.com/mlr-org/mlrCPO)** — Composable Preprocessing Operators for MLR.

### Text Mining

> **5 packages** · Tidy tools for turning prose into data.

- **[tidytext](http://github.com/juliasilge/tidytext)** — Text Mining using 'dplyr', 'ggplot2', and Other Tidy Tools.
- **[widyr](http://github.com/dgrtwo/widyr)** — Widen, Process, then Re-Tidy Data.
- **[tm](http://tm.r-forge.r-project.org/)** — Text Mining Package.
- **[NLP](https://cran.r-project.org/package=NLP)** — Natural Language Processing Infrastructure.
- **[janeaustenr](https://cran.r-project.org/package=janeaustenr)** — Jane Austen's Complete Novels.

### Time Series

> **4 packages** · Forecasting, decomposition, and irregular time.

- **[xts](https://github.com/joshuaulrich/xts)** — eXtensible Time Series.
- **[forecast](https://github.com/robjhyndman/forecast)** — Forecasting Functions for Time Series and Linear Models.
- **[zoo](http://zoo.R-Forge.R-project.org/)** — S3 Infrastructure for Regular and Irregular Time Series (Z's Ordered Observations).
- **[tsfeatures](https://github.com/robjhyndman/tsfeatures)** — The R package tsfeatures provides methods for extracting various features from time series data.

<p align="right"><sub><a href="#contents">↑ back to contents</a></sub></p>

## 04 · Build &amp; share

### Shiny

> **51 packages** · Interactive applications, from first prototype to production.

- **[Shiny](https://github.com/rstudio/shiny)** — Web Application Framework for R.
- **[Shiny Tutorials](http://shiny.rstudio.com/tutorial/)** — Shiny Tutorials.
- **[shinyAce](https://github.com/trestletech/shinyAce)** — Ace editor bindings to enable a rich text editing environment within Shiny.
- **[shinyBS](https://github.com/ebailey78/shinyBS)** — Twitter Bootstrap Components for Shiny.
- **[shinythemes](https://github.com/rstudio/shinythemes)** — Themes for Shiny.
- **[shinydashboard](http://rstudio.github.io/shinydashboard/)** — Create Dashboards with 'Shiny'.
- **[shinydashboardPlus](https://github.com/DivadNojnarg/shinydashboardPlus)** — Shinydashboard Extension.
- **[gentelellaShiny](https://github.com/RinteRface/gentelellaShiny)** — Bootstrap 3 Gentelella theme for Shiny dashboards.
- **[shinyjs](https://deanattali.com/shinyjs)** — Easily Improve the User Experience of Your Shiny Apps in Seconds.
- **[Shiny Developer Conference](https://resources.rstudio.com/shiny-developer-conference)** — Shiny Developer Conference.
- **[ShinyTrials](https://github.com/Ronlee12355/ShinyTrials)** — Shiny applications with shiny & shinydashboard.
- **[shiny.io](https://www.shinyapps.io/)** — Share your Shiny Applications Online.
- **[Shiny Applications Examples](http://shiny.rstudio.com/gallery)** — Examples of interactive web apps using shiny.
- **[shiny server](https://github.com/rstudio/shiny-server)** — Host Shiny applications over the web.
- **[Mastering Shiny](https://mastering-shiny.org/)** — Mastering Shiny: a book.
- **[Awesome Shiny Extensions](https://github.com/nanxstats/awesome-shiny-extensions)** — Awesome Shiny Extensions.
- **[shiny.semantic](https://github.com/Appsilon/shiny.semantic)** — shiny.semantic: Semantic UI Support for Shiny.
- **[shinymaterial](https://github.com/ericrayanderson/shinymaterial)** — Implements Material Design in Shiny Applications.
- **[shinyUIkit](https://github.com/RinteRface/shinyUIkit)** — UIkit API for Shiny.
- **[fullPage](https://github.com/RinteRface/fullPage)** — Single page styles for Shiny apps.
- **[shinybulma](https://github.com/RinteRface/shinybulma)** — Bulma.io for Shiny.
- **[shinyMetroUi](https://github.com/RinteRface/shinyMetroUi)** — Metro 4 UI for Shiny.
- **[yonder](https://github.com/nteetor/yonder)** — A reactive web framework built on Shiny with Bootstrap 4.
- **[bs4Dash](https://github.com/DivadNojnarg/bs4Dash)** — Bootstrap 4 Shiny dashboards using AdminLTE 3.
- **[argonDash](https://github.com/RinteRface/argonDash)** — Bootstrap 4 Argon template for Shiny dashboards.
- **[tablerDash](https://github.com/RinteRface/tablerDash)** — Tabler dashboard template for Shiny with Bootstrap 4.
- **[shinyMobile](https://github.com/RinteRface/shinyMobile)** — Build mobile web apps with Shiny, based on Framework7.
- **[bootstraplib](https://github.com/rstudio/bootstraplib)** — Tools for creating custom Bootstrap 3/4 themes.
- **[fresh](https://github.com/dreamRs/fresh)** — Create new themes for shiny, shinydashboard and bs4Dash.
- **[shinyWidgets](https://github.com/dreamRs/shinyWidgets)** — A collection of custom Bootstrap 3 widgets for Shiny.
- **[bsplus](https://github.com/ijlyttle/bsplus)** — A collection of Bootstrap 3 add-ons for Shiny.
- **[slickR](https://github.com/metrumresearchgroup/slickR)** — Create carousel effects in R.
- **[shinyLP](https://github.com/jasdumas/shinyLP)** — Create landing pages for Shiny applications.
- **[shinyFiles](https://github.com/thomasp85/shinyFiles)** — Convenient access to the server-side file system from Shiny.
- **[directoryInput](https://github.com/wleepang/shiny-directory-input)** — A widget for interactively selecting a file directory.
- **[shinyTime](https://github.com/burgerga/shinyTime)** — A time input widget for Shiny.
- **[shinyMonacoEditor](https://github.com/stla/shinyMonacoEditor)** — Use the VS Code editor (Monaco Editor) in Shiny.
- **[shinyMCE](https://github.com/mul118/shinyMCE)** — Use the TinyMCE WYSIWYG editor in Shiny.
- **[sqlquery](https://github.com/dreamRs/sqlquery)** — SQL query widget with autocompletion of table and field names.
- **[pushbar](https://github.com/JohnCoene/pushbar)** — Create drawer panels in Shiny.
- **[sortable](https://github.com/rstudio/sortable)** — Enable drag-and-drop interactions.
- **[dragulaR](https://github.com/zzawadz/dragulaR)** — Drag and drop Shiny elements.
- **[dndselectr](https://github.com/serenity-r/dndselectr)** — A drag-and-drop select input for Shiny.
- **[esquisse](https://github.com/dreamRs/esquisse)** — Build 'ggplot2' plots through a drag-and-drop interface.
- **[marker](https://github.com/JohnCoene/marker)** — Highlight text in Shiny.
- **[shinysense](https://github.com/nstrayer/shinysense)** — A collection of modules that let Shiny sense the world around it: drawing, swiping, recording images from the camera, recording audio, and capturing accelerometer data.
- **[pixels](https://github.com/javierluraschi/pixels)** — Generate or draw pixels.
- **[fabricerin](https://github.com/feddelegrand7/fabricerin)** — Drawing on an HTML canvas in Shiny.
- **[heyshiny](https://github.com/jcrodriguez1989/heyshiny)** — Add speech recognition to Shiny apps.
- **[vembedr](https://github.com/ijlyttle/vembedr)** — Embed videos in Shiny apps.
- **[pianobar](https://github.com/czxa/pianobar)** — macOS only: a piano-key bar chart that plays a piano note when hovering over a bar.

### Markdown

> **4 packages** · Reproducible documents, reports, and books.

- **[rmarkdown](https://github.com/rstudio/rmarkdown)** — Dynamic Documents for R.
- **[rsconnect](https://cran.r-project.org/package=rsconnect)** — Deployment Interface for R Markdown Documents and Shiny Applications.
- **[knit](https://yihui.name/knitr/)** — A General-Purpose Package for Dynamic Report Generation in R.
- **[tinytex](https://github.com/rstudio/tinytex)** — tinytex: Helper Functions to Install and Maintain TeX Live, and Compile LaTeX Documents.

### Development in R

> **11 packages** · Packages, testing, documentation — and the tools that carry them.

- **[devtools](https://github.com/r-lib/devtools)** — Tools to Make Developing R Packages Easier.
- **[Rcpp](https://github.com/RcppCore/Rcpp)** — Seamless R and C++ Integration.
- **[testthat](https://github.com/r-lib/testthat)** — Unit Testing for R.
- **[roxygen2](https://github.com/klutometis/roxygen)** — In-Line Documentation for R.
- **[bindrcpp](https://github.com/krlmlr/bindrcpp)** — An 'Rcpp' Interface to Active Bindings.
- **[RStudio Desktop IDE](https://www.rstudio.com/products/rstudio/#Desktop)** — IDE.
- **[RStudio Server Open Source](https://www.rstudio.com/products/rstudio/#Server)** — server IDE.
- **[Anaconda](https://www.anaconda.com)** — The World's Most Popular Python/R Data Science Platform.
- **[Visual Studio Code](https://code.visualstudio.com)** — Open source code editor.
- **[goodpractice](https://github.com/MangoTheCat/goodpractice)** — Advice on R Package Building.
- **[usethis](https://github.com/r-lib/usethis)** — Automate Package and Project Setup.

### Online Blogs

> **7 packages** · Where the R community writes.

- **[RPubs](http://www.rpubs.com)** — Easy web publishing from R.
- **[Shinyapps](https://www.shinyapps.io/)** — Share your Shiny Applications Online.
- **[R-bloggers](https://www.r-bloggers.com)** — R news and tutorials contributed by (750) R bloggers.
- **[RWeekly](https://rweekly.org)** — Weekly Updates from the Entire R Community.
- **[RDocumentation](https://www.rdocumentation.org)** — Search all 16,944 CRAN, Bioconductor and GitHub packages.
- **[Rstudio Community](https://community.rstudio.com)** — The Rstudio Community.
- **[生信爱好者周刊](https://github.com/ShixiangWang/weekly)** — 生信爱好者周刊，Weekly of bioinformatics lovers.

<p align="right"><sub><a href="#contents">↑ back to contents</a></sub></p>

## 05 · Learn

### Learning Materials

> **30 packages** · Books, courses, and references worth your evenings.

- **[Writing R extension](https://cran.r-project.org/doc/manuals/r-release/R-exts.pdf)** — The online pdf of telling you how to write your own packages.
- **[R packages](http://r-pkgs.had.co.nz)** — This is the book site for “R packages”. It was published with O’Reilly in April 2015.
- **[R for Data Science](https://r4ds.had.co.nz)** — This is the website for “R for Data Science”.
- **[Text Mining with R - A Tidy Approach](https://www.tidytextmining.com)** — This is the website for Text Mining with R.
- **[R Start Here](https://github.com/rstudio/RStartHere)** — A guide to some of the most useful R Packages that we know about.
- **[ggplot2 Doc](https://ggplot2.tidyverse.org/reference/)** — Reference of ggplot2.
- **[Plotly for R](https://plotly-r.com/index.html)** — plotly for R.
- **[Efficient R programming](https://csgillespie.github.io/efficientR/)** — Efficient R programming by Colin Gillespie and Robin Lovelace.
- **[Advanced R](https://adv-r.hadley.nz/)** — Advanced R.
- **[Advanced R Solutions](https://advanced-r-solutions.rbind.io/)** — Advanced R Solutions.
- **[bookdown: Authoring Books and Technical](https://bookdown.org/yihui/bookdown/)** — Documents with R Markdown.
- **[Geocomputation with R](https://geocompr.robinlovelace.net/)** — Geocomputation with R.
- **[knitr](https://yihui.name/knitr/)** — knitr: elegant, flexible, and fast dynamic report generation with R.
- **[Machine Learning with TensorFlow(R version)](https://github.com/haven-jeon/TensorFlow-Book-R)** — This repository is for practicing R tensorflow modeling exercises.
- **[R的极客理想-高级开发篇](https://github.com/bsspirit/book-r2)** — R的极客理想-高级开发篇.
- **[swirl](https://github.com/swirldev/swirl)** — swirl is a platform for learning (and teaching) statistics and R simultaneously and interactively.
- **[stats337](https://github.com/hadley/stats337)** — Stats 337: Readings in Applied Data Science.
- **[Data Science in Education Book](https://github.com/data-edu/data-science-in-education)** — Book on data science (or data analysis) in education using R.
- **[datascience-box](https://github.com/rstudio-education/datascience-box)** — Data Science Course in a Box.
- **[R語言翻轉教室](http://www.datascienceandr.org)** — 全中文R語言互動式教材.
- **[Statistical Rethinking with brms ggplot2 and the tidyverse](https://bookdown.org/connect/#/apps/1850/access)** — Statistical Rethinking with brms, ggplot2, and the tidyverse.
- **[DataScienceR](https://github.com/ujjwalkarn/DataScienceR)** — a curated list of R tutorials for Data Science, NLP and Machine Learning.
- **[MLwR](https://github.com/dataspelunking/MLwR)** — Machine Learning with R.
- **[ml-course-r](https://github.com/faridcher/ml-course-r)** — R code for the assignments of Ng's Coursera machine learning course.
- **[Book on data science (or data analysis) in education using R](https://github.com/data-edu/data-science-in-education)** — Book on data science (or data analysis) in education using R.
- **[R Workshops for Beginners](https://github.com/Jiaying-Wu/R-Workshops-for-Beginners)** — No programming experience required!
- **[Shiny Tutorial in Chinese](http://yanping.me/shiny-tutorial/)** — Shiny中文教程.
- **[R语言教程](http://www.math.pku.edu.cn/teachers/lidf/docs/Rbook/html/_Rbook/index.html)** — R Tutorial From Peking University (Mandarin Chinese).
- **[Tidy evaluation](https://tidyeval.tidyverse.org/)** — This guide is now superseded by more recent efforts at documenting tidy evaluation in a user-friendly way.
- **[DIYtranscriptomics](https://vimeo.com/showcase/6565319)** — A full course on the analysis of RNA-seq data using R programming environment and the Bioconductor suite of software packages – a versatile and robust collection of tools for bioinformatics, statistics, and plotting.

### Cheatsheet

> **37 packages** · The one-page guides everyone actually keeps open.

- **[RStudio IDE Cheat Sheet](https://github.com/rstudio/cheatsheets/raw/master/rstudio-ide.pdf)** — RStudio IDE Cheat Sheet.
- **[R Markdown Cheat Sheet](https://github.com/rstudio/cheatsheets/raw/master/rmarkdown-2.0.pdf)** — R Markdown Cheat Sheet.
- **[Shiny](https://github.com/rstudio/cheatsheets/raw/master/shiny.pdf)** — Shiny Cheat Sheet.
- **[Package Development Cheat Sheet](https://github.com/rstudio/cheatsheets/raw/master/package-development.pdf)** — Package Development Cheat Sheet.
- **[Data Import Cheat Sheet](https://github.com/rstudio/cheatsheets/raw/master/data-import.pdf)** — Data Import Cheat Sheet.
- **[Data Transformation Cheat Sheet](https://github.com/rstudio/cheatsheets/raw/master/data-transformation.pdf)** — Data Transformation Cheat Sheet(dplyr).
- **[Data Visualization Cheat Sheet](https://github.com/rstudio/cheatsheets/raw/master/data-visualization-2.1.pdf)** — Data Visualization Cheat Sheet with ggplot2.
- **[Apply Functions Cheat Sheet with purrr](https://github.com/rstudio/cheatsheets/raw/master/purrr.pdf)** — Apply Functions Cheat Sheet.
- **[Deep Learning with Keras Cheat Sheet](https://github.com/rstudio/cheatsheets/raw/master/keras.pdf)** — Deep Learning with Keras Cheat Sheet.
- **[Sparklyr Cheat Sheet](https://github.com/rstudio/cheatsheets/raw/master/sparklyr.pdf)** — Sparklyr Cheat Sheet.
- **[Work with Strings](https://github.com/rstudio/cheatsheets/raw/master/strings.pdf)** — Work with Strings Cheat Sheet.
- **[Dates and times with lubridate](https://github.com/rstudio/cheatsheets/raw/master/lubridate.pdf)** — Dates and Times Cheat Sheet.
- **[Advanced R](https://www.rstudio.com/wp-content/uploads/2016/02/advancedR.pdf)** — Environments, data Structures, Functions, Subsetting and more by Arianne Colton and Sean Chen.
- **[Caret](https://github.com/rstudio/cheatsheets/raw/master/caret.pdf)** — Modeling and Machine Learning in R with the caret package by Max Kuhn.
- **[data.table](https://github.com/rstudio/cheatsheets/raw/master/datatable.pdf)** — Data manipulation with data.table, cheatsheet by Erik Petrovski.
- **[Base R](http://github.com/rstudio/cheatsheets/raw/master/base-r.pdf)** — Base R.
- **[cartography](https://github.com/rstudio/cheatsheets/raw/master/cartography.pdf)** — Thematic maps with spatial objects by Timothée Giraud.
- **[estimatr](https://github.com/rstudio/cheatsheets/raw/master/estimatr.pdf)** — Fast, robust estimators for common models.
- **[eurostat](https://github.com/rstudio/cheatsheets/raw/master/eurostat.pdf)** — R tools to access the eurostat database, by rOpenGov.
- **[h2o](https://github.com/rstudio/cheatsheets/raw/master/h2o.pdf)** — The R interface to h20’s algorithms for big data and parallel computing.
- **[How big is your graph?](https://github.com/rstudio/cheatsheets/raw/master/how-big-is-your-graph.pdf)** — Graph sizing with base R.
- **[LaTeX](https://wch.github.io/latexsheet/)** — A reference to the LaTeX typesetting language, useful in combination with knitr and R Markdown.
- **[leaflet](https://github.com/rstudio/cheatsheets/raw/master/leaflet.pdf)** — Interactive maps in R with leaflet, by Kejia Shi.
- **[Machine Learning Modelling](https://github.com/rstudio/cheatsheets/raw/master/Machine%20Learning%20Modelling%20in%20R.pdf)** — A tabular guide to machine learning algorithms in R, by Arnaud Amsellem.
- **[mlr](https://github.com/rstudio/cheatsheets/raw/master/mlr.pdf)** — The mlr package offers a unified interface to R’s machine learning capabilities.
- **[Mosaic](https://github.com/mlaviolet/Mosaic-cheatsheets/raw/master/mosaic-cheatsheet-gf.pdf)** — The mosaic package is for teaching mathematics, statistics, computation and modeling.
- **[nardl](https://github.com/rstudio/cheatsheets/raw/master/nardl.pdf)** — The nardl package estimates the nonlinear cointegrating autoregressive distributed lag model.
- **[xplain](https://github.com/rstudio/cheatsheets/raw/master/xplain.pdf)** — Explain statistical functions with XML files and xplain.
- **[Parallel Computation](https://github.com/rstudio/cheatsheets/raw/master/parallel_computation.pdf)** — Parallel computing in R with the parallel, foreach, and future packages. By Ardalan Mirshani.
- **[quanteda](https://github.com/rstudio/cheatsheets/raw/master/quanteda.pdf)** — Quantitative Analysis of Textual Data in R with the quanteda package by Stefan Müller and Kenneth Benoit.
- **[randomizr](https://github.com/rstudio/cheatsheets/raw/master/randomizr.pdf)** — Automate random assignment and sampling with randomizr. By Alex Coppock.
- **[Regular Expressions](https://github.com/rstudio/cheatsheets/raw/master/regex.pdf)** — Basics of regular expressions and pattern matching in R by Ian Kopacka.
- **[Simple Features (sf)](https://github.com/rstudio/cheatsheets/raw/master/sf.pdf)** — Tools for working with spatial vector data: points, lines, polygons, etc. Cheatsheet by Ryan Garnett.
- **[sjmisc](http://github.com/rstudio/cheatsheets/raw/master/sjmisc.pdf)** — dplyr friendly Data and Variable Transformation, by Daniel Lüdecke.
- **[survminer](https://github.com/rstudio/cheatsheets/raw/master/survminer.pdf)** — Elegant survival plots, by Przemyslaw Biecek.
- **[Syntax Comparison](https://github.com/rstudio/cheatsheets/raw/master/syntax.pdf)** — Three code styles compared: $, formula, and tidyverse. By Amelia McNamara.
- **[Teach R](https://github.com/rstudio/cheatsheets/raw/master/teachR.pdf)** — Concise advice on how to teach R or anything else. By Adi Sarid.

<p align="right"><sub><a href="#contents">↑ back to contents</a></sub></p>

## 06 · Biology

### Bioinformatics

> **33 packages** · Omics data, cancer subtyping, and the analysis in between.

- **[CMSclassifier](https://github.com/Sage-Bionetworks/CMSclassifier)** — An R package and an example data set are provided to run the CMSclassifier.
- **[CMScaller](https://github.com/peterawe/CMScaller)** — an R package for consensus molecular subtyping of colorectal cancer pre-clinical models.
- **[genefu](https://github.com/bhklab/genefu)** — R package providing various functions relevant for gene expression analysis with emphasis on breast and ovarian cancers.
- **[CancerSubtypes](http://bioconductor.org/packages/release/bioc/html/CancerSubtypes.html)** — Cancer subtypes identification, validation and visualization based on multiple genomic data sets.
- **[consensusOV](https://bioconductor.org/packages/release/bioc/html/consensusOV.html)** — Gene expression-based subtype classification for high-grade serous ovarian cancer.
- **[ConsensusClusterPlus](https://bioconductor.org/packages/release/bioc/html/ConsensusClusterPlus.html)** — ConsensusClusterPlus: a class discovery tool with confidence assessments and item tracking.
- **[cola](https://github.com/jokergoo/cola)** — cola: A General Framework for Consensus Partitioning.
- **[WGCNA](http://www.genetics.ucla.edu/labs/horvath/CoexpressionNetwork/Rpackages/WGCNA)** — WGCNA: an R package for weighted correlation network analysis.
- **[ImmuLncRNA](http://bio-bigdata.hrbmu.edu.cn/ImmLnc/jt-download.jsp)** — The R package 'ImmulancRNA' contains 3 method which can caculate the tumor purity, partial correlation coefficient and identify the lncRNA-pathway pairs.
- **[randomForestSRC](https://www.randomforestsrc.org/articles/getstarted.html)** — R-package for random forest analysis of regression, classification, survival and more.
- **[plsRcox](https://github.com/fbertran/plsRcox/)** — Partial Least Squares Regression for Cox Models and Related Techniques.
- **[superpc](https://cran.r-project.org/web/packages/superpc/index.html)** — Supervised Principal Components.
- **[CoxBoost](http://cran.nexr.com/web/packages/CoxBoost/index.html)** — Cox models by likelihood based boosting for a single survival endpoint or competing risks.
- **[survivalsvm](https://cran.rstudio.com/web/packages/survivalsvm/index.html)** — Survival Support Vector Analysis.
- **[GSVA](https://bioconductor.org/packages/release/bioc/html/GSVA.html)** — Gene Set Variation Analysis for microarray and RNA-seq data.
- **[isomiRseeker](https://github.com/amanzju/MDEHT/tree/master/isomiRseeker)** — Detect miRNA isoforms from small RNA-seq data.
- **[TCGAbiolinks](https://github.com/BioinformaticsFMRP/TCGAbiolinks)** — TCGAbiolinks - An R/Bioconductor package for integrative analysis with TCGA data.
- **[clusterProfiler](https://github.com/YuLab-SMU/clusterProfiler)** — clusterProfiler: an R package for comparing biological themes among gene clusters.
- **[glmnet](https://cran.r-project.org/web/packages/glmnet/index.html)** — glmnet: Lasso and Elastic-Net Regularized Generalized Linear Models.
- **[OmicCircos](https://bioconductor.org/packages/release/bioc/html/OmicCircos.html)** — an R application and package for generating high-quality circular plots for omics data.
- **[maftools](https://github.com/PoisonAlien/maftools)** — maftools - An R package to summarize, analyze and visualize MAF files.
- **[RTN](https://bioconductor.org/packages/release/bioc/html/RTN.html)** — RTN: Reconstruction of Transcriptional regulatory Networks and analysis of regulons.
- **[RedeR](https://bioconductor.org/packages/release/bioc/html/RedeR.html)** — Interactive visualization and manipulation of nested networks.
- **[GCclassifier](https://github.com/Ronlee12355/GCclassifier)** — GCclassifier: an R package for the prediction of molecular subtypes of gastric cancer.
- **[immunedeconv](https://github.com/omnideconv/immunedeconv)** — an R package for unified access to computational methods for estimating immune cell fractions from bulk RNA sequencing data.
- **[IOBR](https://github.com/IOBR/IOBR)** — comprehensive analysis of tumor microenvironment and immuno-oncology signatures.
- **[NbClust](https://cran.r-project.org/web/packages/NbClust/index.html)** — NbClust: An R Package for Determining the Relevant Number of Clusters in a Data Set.
- **[BLCAsubtyping](https://github.com/cit-bioinfo/BLCAsubtyping)** — Transcriptomic tools to classify bladder tumours according to six published molecular classifications.
- **[consensusMIBC](https://github.com/cit-bioinfo/consensusMIBC)** — This package implements a nearest-centroid transcriptomic classifier, that assigns class labels according to the consensus molecular classification of Muscle-Invasive Bladder Cancer (Manuscript submitted). The consensus classification identifies 6 molecular classes : Luminal Papillary (LumP), Luminal Non Specified (LumNS), Luminal Unstable (LumU), Stroma-rich, Basal/Squamous (Ba/Sq), Neuroendocrine-like (NE-like).
- **[classifyNMIBC](https://github.com/sialindskrog/classifyNMIBC)** — This package implements a Pearson nearest-centroid classifier that assigns class labels to single samples according to the four transcriptomic UROMOL2021 classes of non-muscle-invasive bladder cancer (NMIBC): class 1, class 2a, class 2b and class 3.
- **[oncoPredict](https://github.com/HuangLabUMN/oncoPredict/tree/main)** — Predict Response from Expression Data and Identify Cell line/Clinical Targets and Trends.
- **[Mime](https://github.com/l-magnificence/Mime)** — Mime: A flexible machine-learning framework to construct and visualize models for clinical characteristics prediction and feature selection.
- **[HNSCclassifier](https://github.com/JLI-CBB/HNSCclassifier)** — An R package for robust molecular subtype classification of Head and Neck Squamous Cell Carcinoma (HNSC).

### Single-Cell

> **9 packages** · RNA-seq and ATAC at the resolution of a single cell.

- **[Signac](https://github.com/stuart-lab/signac/)** — Signac is a comprehensive R package for the analysis of single-cell chromatin data. Signac includes functions for quality control, normalization, dimension reduction, clustering, differential activity, and more.
- **[Seurat](https://github.com/satijalab/seurat)** — Seurat is an R toolkit for single cell genomics, developed and maintained by the Satija Lab at NYGC.
- **[ccRemover](https://cran.r-project.org/web/packages/ccRemover/index.html)** — Removes the Cell-Cycle Effect from Single-Cell RNA-Sequencing Data.
- **[cellTree](https://www.bioconductor.org/packages/3.3/bioc/html/cellTree.html)** — Cell population analysis and visualization from single cell RNA-seq data using a Latent Dirichlet Allocation model.
- **[SingleR](https://bioconductor.org/packages/release/bioc/html/SingleR.html)** — Reference-Based Single-Cell RNA-Seq Annotation.
- **[CellChat](https://github.com/sqjin/CellChat)** — CellChat is an R package designed for inference, analysis, and visualization of cell-cell communication from single-cell data. CellChat aims to enable users to identify and interpret cell-cell communication within an easily interpretable framework, with the emphasis of clear, attractive, and interpretable visualizations.
- **[Harmony](https://github.com/immunogenomics/harmony)** — Fast, sensitive and accurate integration of single-cell data with Harmony.
- **[velocyto](https://velocyto.org/)** — Estimating RNA velocity in single cell RNA sequencing datasets.
- **[SCpubr](https://github.com/enblacar/SCpubr/)** — SCpubr provides a streamlined way of generating publication ready plots for known Single-Cell visualizations in a "publication ready" format (SCpubr).

<p align="right"><sub><a href="#contents">↑ back to contents</a></sub></p>

---

## Contributing

Road2R grows by accretion: a package you rely on, a diagram you drew, a book that changed how you work. Pull requests and issues are always welcome — see the [maintainer's profile](https://github.com/Ronlee12355) for contact details.

## License

Released under the [GNU General Public License v3.0](LICENSE).

<div align="center">
<br>
<sub>Maintained by <a href="https://github.com/Ronlee12355">Ronlee12355</a></sub>
</div>
