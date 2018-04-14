## Generating the coverage configurations

PySpatialOpt relies on the arcpy and pyqgis geometry engines to build the coverage dictionaries which are used by the various models. There are two types of coverages: binary (0 or 1) and partial (continuous). 

#### The coverage configuration structure
PySpatialOpt uses a dictionary/json structure to store the relationships between facilities and demand units. Examples can be seen [here](https://github.com/apulverizer/pyspatialopt/tree/master/tests/valid_coverages). The structure is shown below:

```
{
  "totalDemand": <total demand>,
  "totalServiceableDemand": <total serviceable demand>,
  "facilities": {
    <facility-type>: [
      <facility-id 1>,
      <facility-id 2>
    ]
  },
  "demand": {
     <demand-id 1>: {
       "demand": <demand at demand-id 1>,
       "area":<area of demand-id 1>,
       "serviceableDemand": <serviceableDemand at demand-id 1>,
       "coverage": {
         <facility-id 1> : <coverage provided by facility-id 1>,
         <facility-id 2> : <coverage provided by facility-id 2>
       }
    },
    <demand-id 2>: {
       "demand" : <demand at demand-id 2>,
       "serviceableDemand": <serviceableDemand at demand-id 2>,
       "coverage": {
         <facility-id 1> : <coverage provided by facility-id 1>,
         <facility-id 2> : <coverage provided by facility-id 2>
       }
    }
  },
  "type" :{
    "mode": "coverage",
    "type": "binary/partial"
  },
  "version": <version>
}
```

Demand is rounded to the nearest integer number to avoid floating point arithmetic issues. Calculated serviceable demand is always rounded up unless it exceeds the actual demand. This ensures that models are not infeasible due to floating point issues. Therefore, if the input demand is very small it may be best to scale the demand before generating the coverage and solving the model.

#### Binary Coverage
In binary coverage, a demand point or polygon is only considered to be covered if it is completely covered by a facility service area. To generate the binary coverage configuration, each facility service area and each demand unit are iterated over and checked to see if the facility covers the demand unit or not. If it does, then that facility is given a "1" in the configuration for that demand unit. If it doesn't cover it then that facility is not added to the configuration for that demand unit.

#### Partial Coverage
In partial coverage, a demand polygon can be considered partially covered if any part of it is intersected by a facility service area. The area that is intersected is areal interpolated (using the demand variable) to estimate the amount of coverage provided. To generate the partial coverage configuration, each facility and each demand unit are iterated over and checked to see if they intersect. If they do intersect then the facility is added to the coverage configuration for that demand unit and given a value equal to the areal interpolated demand. If the two polygons do not intersect, the facility is not added to the configuration for the demand unit.

The difference between binary and partial coverage is illustrated in the image below. The green polygons represent demand areas, the yellow dots represent facilities, and the dashed yellow circles represent the service areas. As you can see, if binary coverage (centroid) is used, only D1 and D3 would be considered covered. If binary coverage (polygon) is used, only D3 would be covered. Finally if partial/complementary coverage is used, about 80% of D1 would be covered, 50% of D2 would be covered, and 100% of D3 would be covered. 

[[img/binary_vs_complementary.JPG]]

#### Traumah Coverage
In the traumah coverage schemea, air depots and trauma centers must be placed as pairs. It is basically the binary coverage with a slight enhancement. A demand unit is covered by either a TraumaCenter if it is within a certain drive time of the trauma center or an ADTCPair (Air Depot, Trauma Center Pair) if a helicopter can depart the air depot, fly to the incident, and then fly to the trauma center in set amount of time. This scheme differs from the partial and binary coverage scheme in that it uses a different key value pairing to store the id of the Trauma Center or Air Depot rather than the amount of coverge provided.

#### Serviceable Demand
Serviceable demand is the amount of demand that can actually be reached, if every facility was used. This is included in the library for cases when it may be impossible to cover all of the demand but you still want to cover as much as physically possible. If you are combining two coverages and wish to use the serviceable demand, you will need to update the serviceable demand after merging the two coverages.