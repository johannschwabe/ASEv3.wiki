# Features
## Map Based Overview
To get an overview over the AirBnBs and Sales a map is the natural way. Thus our application resolves around this map. 
![Overview](https://github.com/johannschwabe/ASEv3/blob/main/wiki/overview.png)
To make the map as expressiv as possible while not cluttering it we give the user the possibility to customise it to fit his needs. For this is the settings menu (opened & closed with the Sandwich-button on the top right) the user can toggle:
* Markers
* Heat map
* Neighbourhood borders

Additionally, users can decide on whether they want to visualize AirBnBs or the Property data. Unfortunately, showing both datasets at the same time is not possible due to performance constraints. This is a feature that may be implemented in future updates.
For the heat map, users can customise the visualisation radius of the data points, meaning the pixel range over which they affect the heatmap visualisation.

Using these options, the user can find an area that he considers interesting. But to be able to find a specific property, more detailed information is needed. To get this, the user can click on a property marker. Since both datasets contain a large number of properties, marker clustering is applied in order to reduce clutter on the map. Clicking a marker cluster will zoom in, revealing the properties belonging to the cluster. Clicking a marker will then open another panel with more detailed information about the respective property or AirBnB.

## Property detail
<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/Property-detail-1.png" alt="detail-1" width="350"/>
<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/Property-detail-2.png" alt="detail-2" width="350"/>

The property detail page shows all the information prospective buyers may want to know: Most prominently, the location and price. Additionally, we also show our computed overall rating, as well as a comparison between the estimated market price and the actual sale price. Also, the neighbourhood is given a rating based on its Airbnbs and the estimated break-even duration is computed.

Below, detailed property information is shown. Lastly, this detail view includes an interactive break-even calculator where users can enter their own pricing, occupancy and mortgage information in order to create a custom break-even calculation.

## AirBnB detail
<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/AirBnB-detail.png" alt="airbnb-detail" width="350"/>


