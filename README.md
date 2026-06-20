# 🌍 SmartTravelR – Intelligent Travel Planner

SmartTravelR is an R package that helps users plan trips using data-driven techniques like clustering, PCA visualization, and simulation.

## 🚀 Features
- 📊 Destination Clustering (k-means)
- 📉 PCA Visualization
- 🎯 Recommendation System (5 user preferences)
- 💰 Trip Cost Simulation (CLT)
- 🌐 Interactive Shiny Dashboard

## 📦 Installation
```r
install.packages("devtools")
devtools::install("path/to/SmartTravelR")
```

## ▶️ Usage
```r
library(SmartTravelR)

data <- load_destinations()

cluster_destinations(data)
plot_destinations(data)

recommend_trip(data, budget=3, nature=4, adventure=4, weather=3, popularity=5)

simulate_trip_cost(days=5)
```

## Run Shiny App
```r
shiny::runApp(system.file("shiny", package = "SmartTravelR"))
```

##  Dataset
The dataset contains 150+ destinations with features:
- Budget (1–5)
- Weather (1–5)
- Nature (1–5)
- Adventure (1–5)
- Popularity (1–5)

##  Methods Used
- k-means clustering
- PCA (Principal Component Analysis)
- Simulation and CLT
- Distance-based recommendation

##  Package Structure
SmartTravelR/
 ├── R/
 ├── inst/extdata/destinations.csv
 ├── inst/shiny/app.R
 ├── DESCRIPTION
 ├── NAMESPACE
 └── README.md

## Author
Khasha Meganakshtra

##  License
For academic use.
