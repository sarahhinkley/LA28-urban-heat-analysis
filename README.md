# Urban Heat around Los Angeles 2028 Olympic Facilities
<p align="center">
<img width="1920" height="1080" alt="la-olympics" src="https://github.com/user-attachments/assets/884f140d-4d39-4716-a3b0-f84e739c83cd" />
</p>
<p align ="center">
<a href ="https://www.ksl.com/article/51597745/with-2-years-to-go-los-angeles-memorial-coliseum-prepares-to-make-olympic-history">Source: KSL</a>
</p>

## About
The analysis completed in this repository is intended to use Landsat surface temperature data to calculate the average surface temperature of the Los Angeles 2028 Summer Olympic facilities and compare them to the LA urban area's average. 

This analysis seeks to answer these two questions: Which LA28 facilities sit in areas hotter or cooler than the Los Angeles urban area as a whole on a clear summer day, and by how much? How many degrees above or below the urban area’s average each facility is, on the same date?

## Repository Overview
- `LA28-urban-heat-analysis.ipynb`: Jupyter notebook containing all code, maps, and written interpretation.
- `data/`: All data used in the analysis. This folder is listed in .gitignore.

```
LA28-urban-heat-analysis
├── README.md
├── LA28-urban-heat-analysis.ipynb
├── LICENSE
└── .gitignore
```

## About the Data
The datasets used in this analysis include one on the LA28 facilities, another with the Landsat Collection 2 Level-2 surface temperature, and a third with the U.S. Census Bureau’s 2026 TIGER/Line shapefiles for LA urban areas.

#### LA28 facilities

The data used in this analysis includes 19 permanent, on-land LA28 competition facilities in the Los Angeles area, with their approximate coordinates. The list comes from the [official LA28 venue list](https://la28.org/en/games-plan/venues.html), cross-referenced with the venue statuses on [Wikipedia](https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics). The data excludes:

- temporary venues (e.g. Venice Beach, Sepulveda Basin), since Landsat can only see what is built today;

- water venues (e.g. the Port of Los Angeles, Long Beach Marine Stadium), since over water Landsat measures the water surface;

- venues outside the Los Angeles area (e.g. Trestles, Oklahoma City, and the football stadiums in other cities).

The CSV file (`la28-facilities.csv`) can be found in the [course data directory](https://drive.google.com/drive/folders/1USqhiMLyN8GE05B8WJmHabviJGnmAsLP).

#### Landsat Collection 2 Level-2 surface temperature

The Landsat data used in this analysis (`landsat-c2-l2`) is accessed through the Microsoft Planetary Computer STAC catalog. This analysis uses the surface temperature asset (`lwir11`), where pixels are 30m and resampled from the thermal sensor’s native 100m resolution.

#### The U.S. Census Bureau’s 2026 TIGER/Line shapefiles for LA urban areas

The U.S. Census Bureau publishes a shapefile of all urban areas, which are defined as densely developed territory. Averaging temperature over an urban area describes where people actually live, without the mountains, desert or ocean that a county or city boundary would include. This analysis extracts the Los Angeles–Long Beach–Anaheim, CA urban area and use it as the reference area that each facility is compared to.

## Author
Sarah A. Hinkley: [GitHub Profile](https://github.com/sarahhinkley)

## References
Cabrero, Alex. (2026, July 14). *With 2 years to go, Los Angeles Memorial Coliseum prepares to make Olympic history*. KSL. https://www.ksl.com/article/51597745/with-2-years-to-go-los-angeles-memorial-coliseum-prepares-to-make-olympic-history 

Galaz García, C. (2025). *EDS 220: Working with environmental datasets* [Course website]. Bren School of Environmental Science & Management, University of California, Santa Barbara. https://meds-eds-220.github.io/MEDS-eds-220-course/

LA28. (n.d.). *Venues.* Retrieved November 24, 2026, from https://la28.org/en/games-plan/venues.html

Microsoft. (n.d.). *Landsat Collection 2 Level-2.* Microsoft Planetary Computer. Retrieved November 24, 2026, from https://planetarycomputer.microsoft.com/dataset/landsat-c2-l2

U.S. Census Bureau. (2026). *TIGER/Line shapefiles* [Dataset]. U.S. Department of Commerce. https://www.census.gov/geographies/mapping-files/time-series/geo/tiger-line-file.2026.html

*Venues of the 2028 Summer Olympics and Paralympics.* (2026, November 24). In *Wikipedia.* https://en.wikipedia.org/wiki/Venues_of_the_2028_Summer_Olympics_and_Paralympics
