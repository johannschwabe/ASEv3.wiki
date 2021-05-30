# Features
## Map Based Overview
To get an overview over the Airbnbs and properties for sale in NYC, a map is the natural way. Thus, our application resolves around this map view: 
![Overview](https://github.com/johannschwabe/ASEv3/blob/main/wiki/overview.png)
To make the map as expressive as possible without cluttering it, we give users the possibility to customise it to fit their needs. Using the settings menu (toggled using the menu button in the top right corner), the user can toggle:
* Markers
* Heat map
* Neighbourhood borders

Additionally, users can decide on whether they want to visualize Airbnbs or the Property data. Unfortunately, showing both datasets at the same time is not possible due to performance constraints. This is a feature that may be implemented in future updates.
For the heat map, users can customise the visualisation radius of the data points, meaning the pixel range over which they affect the heatmap visualisation. The heatmap can help users in quickly identifying areas or neighbourhoods where there are few (or many) Airbnbs and properties for sale, allowing them to find gaps in the market and identify interesting properties for sale.

Using the previously described map tools, users can find an area that they consider interesting. But in order to be able to find a specific property, more detailed information is needed. To get this, the user can click on a property marker. Since both datasets contain a large number of properties, marker clustering is applied in order to reduce clutter on the map. Clicking a marker cluster will zoom in, revealing the properties belonging to the cluster. Clicking a marker will then open another panel with more detailed information about the respective property or Airbnb.

## Property Detail View

The property detail view shows all the information prospective buyers may want to know: Most prominently, the location and price. Also, since buyers would most likely want to know how the property looks from the outside, we use Google's StreetView API to show outside a picture of the outside of each property. Additionally, we also show our computed overall rating, as well as a comparison between the estimated market price and the actual sale price. Also, the neighbourhood is given a rating based on its Airbnbs and the estimated break-even duration is computed.

Below, detailed property information is shown. Lastly, this detail view includes an interactive break-even calculator where users can enter their own pricing, occupancy and mortgage information in order to create a custom break-even calculation.

<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/Property-detail-1.png" alt="detail-1" width="350"/>
<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/Property-detail-2.png" alt="detail-2" width="350"/>

## Airbnb Detail View

The Airbnb detail view shows all relevant information for a selected Airbnb, such as location, type, pricing, and availability, as well as some host information. Since Airbnb does not provide a public API for retrieving additional information (e.g. the host's profile picture), randomized placeholder images were used.

<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/AirBnB-detail.png" alt="airbnb-detail" width="350"/>

## Table View
The table view option provides an alternative way for prospective buyers to find highly rated properties for sale. It is accessed using the table button in the top right corner. Clicking it opens a dialog containing a table with all properties' ratings, as well as some basic information. Users may sort this table by either price or rating to find a property that is of interest. If a suitable property is found, clicking the corresponding row will show the property on the map and open the corresponding detail view pane, identical to if the property was clicked on the map.

<img src="https://github.com/johannschwabe/ASEv3/blob/main/wiki/table-view.png" alt="table-view"/>

## Future Development
Some possible extensions could be made in order to expand the application's feature set and make it more useful:
- Simultaneous visualization of both Airbnb and property data for easier cross-referencing
- Allowing users to save their favorite properties and Airbnbs
- Further performance improvements

Also, for actual real-world applicability of the application, both sales and Airbnb data would have to be scraped from the corresponding live websites, since we currently use past sales data as our for-sale properties.