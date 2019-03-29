## 1. Overview
CHyF developments are under the auspices of the Canada Centre for Mapping and Earth Observation, Natural Resources Canada, with support from the National Hydrological Services, Environment and Climate Change Canada and the Canadian Society for Hydrological Sciences. The interest and advice from the United States Geological Survey and the International Joint Commission are gratefully acknowledged.

This document is the second in the Common Hydrology Features (CHyF) series:
* Volume 1: CHyF Conceptual Model
* Volume 2: CHyF Compliant Source Data Hydrography Specification
* Volume 3: CHyF Data for CHyF Services Specification
* Volume 4: Data Processing Tools
* Volume 5: Web Services and Applications

The position of this document within the scope of CHyF is shown in Figure 1 below.
Insert image here !
Figure 1: Synoptic view of CHyF data and services

The hydrographic data originates with a national or regional dataset that adheres to a different model from that used with CHyF. In most cases, elements from such datasets can be mapped into the CHyF model using tabular crosswalks or other schema transformation techniques. More involved approaches may be required with some input datasets, depending upon how structurally or semantically different the respective models are from what is described below. The requirements in the following section define a physical model for what is referred to as CHyF Compliant Source Hydrography.

## 2. CHyF Compliant Source Hydrography Requirements
The CHyF compliant source data includes hydrographic data and DEM data. The hydrographic data consists of the following three features types.
* Reach flowpaths (mandatory), representing waterbodies with linear geometry, such as single-line rivers and canals
* Skeleton flowpaths (optional), representing flow through polygonal waterbodies, including lakes, double-line rivers, and other waterbodies with polygonal geometry
* Water catchments (mandatory), representing polygonal waterbodies, including lakes, double-line rivers, and other waterbodies with polygonal geometry

Although CHyF recognizes a rich set of features, including rivers, lakes, and many other feature types, the intention here with the source hydrographic data is to provide what is necessary as input to the CHyF Data Processing Tools. The reach flowpaths and water catchments are mandatory inputs. If skeleton flowpaths are not available, they will be generated using the Tools.
The source datasets may contain additional attributes that are not used by the Tools or the CHyF web services. These attributes may include identifiers that are used in a database for management purposes. In the interest of conserving space and increasing performance, they will be stripped out at a later stage when a CHyF datastore is created for use by CHyF services.

### 2.1 Hydrography Dataset

All input data must meet the requirements described below.

#### 2.1.1 Projection
Data can be provided in any projection with a valid EPSG code; the projection information must be provided with the data. It will be converted to EPSG:4326 with 7 digits of precision past the decimal point. Some form of snap rounding may be applied to the coordinate values. If the data is converted back to the original coordinates, the coordinate values may differ.

#### 2.1.2 Format 
All data will be in vector form and will be provided as PostGIS tables or as a single GeoPackage file with a .gpkg extension. If data is available only in the shapefile format, it can be converted to a GeoPackage quite easily using QGIS, GeoTools, or other open source options. A number of geospatial commercial offerings also support such conversion. This move away from shapefiles is justified on the basis of the limitations inherent in the format.

#### 2.1.3 Datastore Structure and Names
The names for the linear features and polygonal waterbodies data must be as follows for the CHyF compliant source data hydrography. 
Add table here !

#### 2.1.4 Connectivity to Other Data
Users who wish to provide data that connects with existing data are responsible for ensuring correct connectivity. Alternatively, they may work with administrators to determine shared or adjoining boundary data. See section x.x for additional discussion on this topic.

### 2.2 Reach Flowpath Description
Reach flowpaths all have linear geometry, with the order of the vertices always in a downstream direction. The geometry must meet certain topology constraints, as described in section x.x. Attributes for the reach flowpaths are given below.

#### 2.2.1 Attributes
Five attributes are listed below.
Add table here !

Type
Various types of flowpaths exist. However, in this dataset all flowpaths are reach flowpaths, coded with a value of 1, as per the table below.
Add table here !

Subtype
An additional description of the flowpath type, that refers only to reach flowpaths. Currently not required by the CHyF services, but may be of interest to retain if in the original data or potentially for future CHyF services.
Add table here !

Rank
This refers to whether the flowpath is considered as part of a primary or secondary flow. Flowpaths with an unspecified rank may have the rank determined through later processing using the CHyF Data Processing Tools.
Add table here !

Common Name
This is the name used most commonly in the jurisdiction in which the data resides. It is used for analytical purposes and may differ from a name presented to a user, which may for example be in the language preferred by the user.

National Name ID
Given if the name appears in a national toponymic database. The National Name ID in Canada is taken from the Canadian Geographical Names Database. 

### 2.2 Skeleton Flowpath Description
Skeleton flowpaths all have linear geometry, with the order of the vertices always in a downstream direction. The geometry must meet certain topology constraints, as described in section x.x. Attributes for the skeleton flowpaths are given below.

#### 2.2.1 Attributes
Four attributes may be provided.
Add table here !

Type
In this dataset all flowpaths are skeleton flowpaths, coded with a value of 2.
Add table here !

Rank
This refers to whether the flowpath is considered as part of a primary or secondary flow.
Add table here!

Common Name
This is the name used most commonly in the jurisdiction in which the data resides. It is used for analytical purposes and may differ from a name presented to a user, which may for example be in the language preferred by the user.

National Name ID
Given if the name appears in a national toponymic database. The National Name ID in Canada is taken from the Canadian Geographical Names Database.
 
### 2.3 Water Catchment Description
Water catchments all have polygonal geometry, and may or may not contain holes. The orientation of any inner boundaries (inner rings) is opposite of the outer boundary (outer ring), which may be oriented in either a clockwise (CW) or counter-clockwise (CCW) direction. The geometry must meet certain topology constraints, as described in section x.x. Attributes are given below.

#### 2.3.1 Attributes
Three attributes may be provided for the source data.
Add table here !

Type
In this dataset all catchments are water catchments, coded with a value of 3.
Add table here !

Common Name
The Common Name may correspond to the original waterbody feature from which the catchment was derived. It may differ from a name presented to a user, which may for example be in the language preferred by the user.

National Name ID
Given if the name appears in a national toponymic database. 

### 2.4 Topology Rules
The linear waterbodies redefined as terrestrial flowpaths and the polygonal waterbodies redefined as water and ocean catchments must meet a set of topology rules. These are as follows.
Some of the material below references the Dimensionally Extended nine-Intersection Model (DE-9IM) model that describes the relationship between two geometries. More details on this model can be found here.

#### 2.4.1 Elementary Flowpaths
The elementary flowpaths of interest here are all reach flowpaths or skeleton flowpaths.

EF Rule 1: Each elementary flowpath must be represented geometrically by a valid single part linestring, following the OGC specification.

EF Rule 2: The order of vertices for each elementary flowpath must be in a downstream direction.

EF Rule 3: Elementary flowpaths must form a directed, acyclic network, that need not be fully connected. When considering just reach flowpaths, in most cases the network will consist of a comparatively large number of unconnected, small subnetworks.

EF Rule 4: Where a flowpath meets another flowpath, the point of intersection is always at an endpoint for each flowpath. That is, the flowpaths can touch one another, but they cannot cross one another. With reach and skeleton flowpaths, touching may be at one endpoint, or at both endpoints in the case of a loop (i.e. braid).

This rule can be stated more formally as follows:
DE-9IM Matrix: Elementary Flowpath - Elementary Flowpath Interactions
Add table here !

EF Rule 5: At any node with multiple outflows, one and only one outflow must be primary. (This rule does not apply if the source data does not have the attribute rank populated.)

#### 2.4.2 Elementary Catchments

The elementary catchments of interest here are all water catchments.

EC Rule 1: Each elementary catchment must be represented geometrically by a valid single part polygon geometry, following the OGC specification. However, both clockwise (CW) and counter clockwise (CCW) outer boundary orientations are supported.

EC Rule 2: Elementary catchments should form a complete coverage. They must not overlap and they must not contain gaps.

EC Rule 3: Catchments that touch must share exactly the same vertices along the boundary where they touch.

EC Rule 4: Elementary catchments may be disjoint, they may meet at a single point, or they may share a boundary edge.

This can be expressed using the DE-9IM matrix.
Add table here !

#### 2.4.3 Elementary Catchments & Elementary Flowpaths

EFEC Rule 1: An elementary flowpath must not cross the boundary of an elementary catchment.

EFEC Rule 2: Where a reach flowpath meets a water catchment, it must meet at a vertex on the boundary of the polygon representing the boundary of the catchment. Other than at that endpoint, the flowpath is outside of the catchment.

EFEC Rule 3: Every water catchment must contain at least one skeleton flowpath. If skeleton flowpaths are not provided, this rule does not apply.

EFEC Rule 4: Any water catchment with no inflows, such as isolated lakes or small lakes with only an outflow, must meet the following two conditions: (i), it must contain a skeleton flowpath with the first vertex coincident with a vertex on the boundary of the catchment, and (ii), it must contain a skeleton flowpath with the last vertex coincident with a vertex on the boundary of the catchment. They may or may not be the same skeleton flowpath. 

These four rules can be represented through the DE-9IM matrix.

DE-9IM Matrix: Elementary Flowpath - Elementary Catchment Interactions
Add table here !

## 3 DEM Data Requirements
The Digital Elevation Model is provided in 32-bit floating point GeoTIFF format. LZW compression is recommended. The data should be in an equal area projection valid for the area of interest.  All elevation data should be provided in meters.

For performance reasons this TIFF image should be tiled with 1024x1024 tiles.  This can be achieved using gdal_translate with the options -co “TILED=YES” -co “BLOCKXSIZE=1024” -co “BLOCKYSIZE=1024”.

A later version of this specification will support DEM data provided as a point cloud. The intent would be to handle lidar data available in the LAS format or in PostgreSQL. The software to make this practical is currently under consideration.




