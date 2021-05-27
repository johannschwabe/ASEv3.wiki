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
![property-detail](https://github.com/johannschwabe/ASEv3/blob/main/wiki/Property-detail-1.png)
![property-detail](https://github.com/johannschwabe/ASEv3/blob/main/wiki/Property-detail-2.png)

The property detail page shows

## AirBnB detail
![AirBnB-detail](https://github.com/johannschwabe/ASEv3/blob/main/wiki/AirBnB-detail.png)

