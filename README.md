# MF ERHS 535 Homework 5

Author: Marisa Foster
Date: November 11, 2026
Course: ERHS 535

## Project Overview
 This project evaluates monthly homicide data in Baltimore, Maryland from a Washington Post dataset.
 There is a specific focus on highlighting the overall trends with a line, displaying the differences in winter and summer months, and 
 highlighting the arrest of Freddie Gray.
 
## Data
The data is from the Washington Post homicides in 50 large US cities found on github:
https://github.com/washingtonpost/data-homicides. 

## R Packages

To mimic the plot for the homework assignment, the following R packages were used:
- tidyverse
- lubridate
- ggplot2
- ggthemes

## R Code
- The data was imported and filtered by city (Baltimore). 
- Lubridate was used to convert dates to the proper date format.
- Group by and summarise were used to group by season, month, and year then summarise total monthly homicides.
- Mutate was used to paste together the year and month with a place holder "01" as the day.
- Arrange was used to arrange the data by year and month.
- geom_col created the bar plot and geom_smooth drew the loess curve over the data. Span was manipulated to change how the line followed the data in the columns.
- scale_fill_manual() was used to change the winter and summer data to light blue and light grey.
- geom_vline added a red, vertical dotted line to April 30, 2015 to highlight the arrest of Freddie Gray.
- annotate() was used to add the text to the plot "Arrest of Freddie Grey" to the area by the vertical red line.
- labs() and theme_dark were used to add appropriate labels and a dark background.