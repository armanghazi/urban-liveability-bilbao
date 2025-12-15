\# Processing Pipeline – Urban Liveability Index



\## Step 1: Study Area Preparation

\- Load district and census section boundaries

\- Select census sections for:

&nbsp; - Deusto (including Arangoiti)

&nbsp; - San Ignacio

&nbsp; - Zorrotzaurre

\- Ensure common CRS (ETRS89 / UTM 30N)



Output:

\- Clean study area layer (census sections)



---



\## Step 2: Data Collection \& Cleaning

\- Import raw spatial datasets:

&nbsp; - Transport stops

&nbsp; - Green spaces

&nbsp; - Services (schools, health centers)

&nbsp; - Buildings

\- Import tabular data:

&nbsp; - Population

&nbsp; - Age structure

\- Clean attributes and geometries

\- Clip all layers to study area



Output:

\- Cleaned and clipped datasets



---



\## Step 3: Indicator Calculation

\- Calculate distance-based indicators:

&nbsp; - Distance to transport

&nbsp; - Distance to services

\- Calculate area/density indicators:

&nbsp; - Green space availability

&nbsp; - Built-up density

\- Join social indicators to census sections



Output:

\- Census sections with raw indicator values



---



\## Step 4: Indicator Normalization

\- Apply min–max normalization

\- Invert indicators where necessary

\- Ensure all indicators range between 0 and 1



Output:

\- Normalized indicator dataset



---



\## Step 5: Composite Index Construction

\- Assign equal weights to indicators

\- Aggregate indicators by dimension

\- Calculate final Urban Liveability Index



Output:

\- Final Urban Liveability Index per census section



---



\## Step 6: Spatial Analysis

\- Visual inspection of spatial patterns

\- Optional:

&nbsp; - Spatial autocorrelation (Moran’s I)

&nbsp; - Hotspot analysis



Output:

\- Analytical layers and statistics



---



\## Step 7: Mapping \& Visualization

\- Create maps for:

&nbsp; - Each dimension

&nbsp; - Final Liveability Index

\- Apply consistent cartographic styles

\- Prepare final layout for presentation



Output:

\- Publication-ready maps



