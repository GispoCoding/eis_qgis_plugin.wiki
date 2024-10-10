
## Using Mineral system proxies

The Mineral system proxies page was included in EIS Wizard to implement a Mineral systems approach for mineral exploration in EIS QGIS Plugin. You can utilize the collected information about mineral system proxies to prepare data for modelling in a knowledge-driven fashion. However, in case you intend to use machine learning models, you can also try other methods for data selection and preparation, such as the feature importance tool.

How you decide which proxies you prepare will likely be a combination of different factors: The importance of the proxy, what data you have available and which proxies you assume will be the most important for your specific study. Those that decide to use the *Custom* mineral system will rely on their own knowledge of the relevant proxies but can still take advantage of the proxy list representation we have created.

Often an MPM workflow is iterative, and when already modeling, you might decide you have too few proxy datasets prepared and come back to prepare more proxies. Because of this, EIS Wizard was designed to make it easy to jump back and forth between the steps by not restricting the user to linear, tunnel-like workflow.

## Proxies view

The Mineral system proxies view is the first page that you should open once you open the EIS Wizard. The view
helps you to select and generate data for modeling the occurrence of a certain type of mineral system. The view
presents a list of proxies, divided into tabs for each mineral system critical component (3) which are
- *Source*
- *Active/structural pathways*
- *Depositional processes*
- *Mineralisation, remobilization, modification*.

The mineral system is selected at the top of the view (1). The options are
- *IOCG*
- *Li-Pegmatites* (Not implemented yet)
- *Co-VMS* (Not implemented yet)
- *Custom*

Scale of the study area is also needed (2), as different proxies are important at different scales. Available scales are
- *Regional*
- *Camp*
- *Deposit*

Importance of the proxies at different scales are represented by the color of the “*” character before each proxy name. Red marks high importance, orange moderate importance and green low importance.

![mineral_system_proxies](https://github.com/user-attachments/assets/eb7f3733-d900-4c20-8447-348bda6c7d8c)

## Proxy processing view

By pressing the *Process* button (4) on the right side of some proxy, a new page opens for
processing your input data. There are currently 2 different workflows (both of them have their own pages) that are mapped to the proxies: 
- Compute distance to features
- Interpolate + Compute distance to anomaly

### Distance to features

Distance to features tool is used to compute distance to points, lines or polygons. By selecting only
part of the features in the data set using an expression in the Selection parameter distance to, e.g., anomalous
points can be computed.

![Proxy_distance_to_features](https://github.com/user-attachments/assets/2af9d032-6271-49a0-9d4e-aac59cde800c)

### Distance to anomaly

In case of computing distance to anomalous raster values, the raster is optionally generated first using the
*Interpolation* view. Methods for interpolation to choose from are inverse distance weighting (IDW) and
kriging.

![Proxy_interpolation](https://github.com/user-attachments/assets/58d3bc35-d093-4871-abc7-829088468d04)

Distance to the anomalies in the raster is then computed on the second view of the workflow called *Distance to anomaly* accessed by pressing the *Next* button on the *Interpolation* view. Anomaly can be defined as values higher or lower than a threshold, when one threshold value is given. It is also possible to provide two threshold values, when anomaly is defined either as in-between or outside these values.

![Proxy_distance_to_anomaly](https://github.com/user-attachments/assets/cf0b5d2c-52aa-4730-8f65-59f2f086b67d)