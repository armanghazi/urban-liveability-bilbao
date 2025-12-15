\# Data Mapping – Urban Liveability Index



\## Dimension 1: Accessibility



\### Indicator: Distance to Public Transport

\- Data source: Open Data Bilbao / OSM

\- Data type: Point (transport stops)

\- Spatial unit: Census sections

\- Operation: Minimum distance from centroid to nearest stop

\- Direction: Lower distance = higher liveability (inverse)



\### Indicator: Distance to Essential Services

\- Data source: Open Data Bilbao

\- Data type: Point (schools, health centers)

\- Spatial unit: Census sections

\- Operation: Average distance to nearest services

\- Direction: Lower distance = higher liveability (inverse)



---



\## Dimension 2: Environment



\### Indicator: Green Space Availability

\- Data source: Bilbao Open Data / OSM

\- Data type: Polygon (green areas)

\- Spatial unit: Census sections

\- Operation: Area of green spaces per section

\- Direction: Higher value = higher liveability



\### Indicator: Urban Density

\- Data source: Catastro

\- Data type: Polygon (buildings)

\- Spatial unit: Census sections

\- Operation: Built-up area / total area

\- Direction: Higher density = lower liveability (inverse)



---



\## Dimension 3: Services



\### Indicator: Education Accessibility

\- Data source: Open Data Bilbao

\- Data type: Point (schools)

\- Spatial unit: Census sections

\- Operation: Distance to nearest education facility

\- Direction: Lower distance = higher liveability (inverse)



\### Indicator: Health Services Accessibility

\- Data source: Open Data Bilbao

\- Data type: Point (health centers)

\- Spatial unit: Census sections

\- Operation: Distance to nearest health center

\- Direction: Lower distance = higher liveability (inverse)



---



\## Dimension 4: Social Context



\### Indicator: Population Density

\- Data source: INE / Eustat

\- Data type: Tabular + polygon

\- Spatial unit: Census sections

\- Operation: Population / area

\- Direction: Medium values preferable (to be normalized)



\### Indicator: Aging Index

\- Data source: INE / Eustat

\- Data type: Tabular

\- Spatial unit: Census sections

\- Operation: Population over 65 / under 15

\- Direction: Higher value = lower liveability (inverse)



