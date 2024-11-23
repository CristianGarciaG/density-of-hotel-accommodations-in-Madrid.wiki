Welcome to the density-of-hotel-accommodations-in-Madrid wiki!

Introduction

This project focuses on analyzing the distribution and density of hotel accommodations in Madrid, providing valuable insights into the city's tourism landscape. By visualizing key metrics such as hotel density by postal code, the proportion of accommodation types, and identifying the most densely populated areas, this analysis aims to support urban planning, business strategies, and tourism development. The inclusion of interactive maps further enhances the accessibility and practical value of the results.

The analysis was conducted using R, leveraging a variety of powerful libraries for data manipulation, visualization, and geospatial analysis:

Data manipulation and visualization:
ggplot2, tidyverse, dplyr
Data import/export:
readxl, readr, openxlsx
Geospatial analysis and mapping:
sf, tmap, leaflet

Main Objective
The primary objective of this analysis is to explore and visualize the spatial distribution of hotel accommodations in Madrid. By identifying patterns and trends, the project provides actionable insights that can guide urban development policies, optimize tourism strategies, and inform investment decisions in the hospitality sector.

> * 1. Data and Methodology
Data Sources and Processing
The dataset for this project was sourced from the[ Community of Madrid Open Data Platform](https://datos.comunidad.madrid/dataset/alojamientos_turisticos), which provides detailed information on tourist accommodations in Madrid.
The initial steps involved cleaning the data to ensure consistency and accuracy. This included organizing postal codes, removing unnecessary spaces, and filtering the dataset to focus exclusively on relevant accommodation types: hotels, hostels, and camping sites. Hotels were further categorized into hotels and apartment hotels for more detailed analysis.

Techniques Used
Data Cleaning:
Ensured postal codes were properly formatted and removed extraneous characters.
Filtered the dataset to retain only key accommodation types (hotels, hostels, and camping sites).
Data Manipulation and Analysis:
Created an interactive map to visualize the hotel density across Madrid.
Filtered the data further to focus on the five postal codes with the highest hotel density for deeper analysis.
Generated a bar chart to highlight the proportion of accommodation types, providing insights into the most common categories.
Geospatial Visualization:
Developed a second interactive map that specifically highlights the five densest areas, offering a more focused view of high-density zones.
















