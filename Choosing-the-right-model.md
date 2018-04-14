## Choosing the right model

This section of the wiki briefly explains what each model does and what it could be used for.

----

#### Backup Coverage Location Problem (BCLP)

Hogan, Kathleen, and Charles Revelle. 1986. Concepts and Applications of Backup Coverage. Management Science 32 (11):1434-1444

This model aims to cover every demand unit at least once, while trying to increase the amount backup/secondary coverage. For example, you want to implement a new bus system and ensure that every neighborhood has access to at least one bus. You also want to maximize the number of neighborhoods that have 2 buses. You could apply the BCLP to solve this problem.

**When to use this model:**
 * You want to cover 100% of the demand and increase the demand units that are covered twice
 * You have point (or polygon) demand

**This model only support binary coverage configurations**

----

#### Location Set Covering Problem (LSCP)

Toregas, Constantine, et al. "The location of emergency service facilities." Operations Research 19.6 (1971): 1363-1373.

This is one of the earliest spatial optimization models. It aims to minimize the total number of facilities while ensuring that every demand unit is covered once. For example, you want to implement a new bus system and ensure that every neighborhood has access to at least one bus.

**When to use this model:**
 * You need to cover every demand unit
 * You have point (or polygon) demand

**This model only supports binary coverage configurations**

----

#### Maximum Coverage Location Model (MCLP)

Church, Richard, and Charles R. Velle. "The maximal covering location problem." Papers in regional science 32.1 (1974): 101-118.

This model is designed to maximize the total amount of demand serviced using a pre-determined number of facilities. To be considered covered, demand units must be completely covered. It is common for polygon demand to be simplified to centroids for this model. Polygons can also be considered covered however, if the entire polygon covered. For example, suppose your local town has funding to build 5 new libraries. Some GIS analysts perform a site suitability analysis and there are 200 possible locations to choose from. We can use the MCLP to find the 5 locations provide the most service to the population (centroids of Census block groups).

**Use this model when:**
 * You have a pre-determined number of facilities
 * You do not need to cover 100% of the demand
 * You have point (or polygon) demand units and don't need to do areal interpolation

**This model only supports binary coverage configurations**

----

#### Maximum Coverage Location Problem with Complementary Coverage (MCLPCC)

Tong, D. (2012). Regional coverage maximization: a new model to account implicitly for complementary coverage. Geographical Analysis, 44(1), 1-14.

This model is designed to maximize the total amount of demand serviced using a pre-determined number of facilities. It is very similar to the MCLP except that this model uses complementary coverage so that polygonal demand units can be partial covered. The demand area that is covered is areal interpolated. This model has improved accuracy over the MCLP for polygon demand as there is less over/under coverage when the demand is simplified to points (centroids). For example, suppose your local town has funding to build 5 new libraries. Some GIS analysts perform a site suitability analysis and there are 200 possible locations to choose from. We can use the MCLPCC to find the 5 locations provide the most service to the population (Census block group population).

**Use this model when:**
 * You have a pre-determined number of facilities
 * You do not need to cover 100% of the demand
 * Your demand units are polygons and you want to use areal interpolation

**This model only supports partial coverage configurations**


----

#### Threshold Coverage Problem

Church, Richard, and Alan Murray. 2009. Coverage. In Business Site Selection, Location Analysis, and GIS. Hoboken, New Jersey: Wiley.

This model is designed to site the minimum number of facilities that still meet the required coverage threshold. For example, suppose we want the fire stations to be able to respond to 90% of emergency calls within 5 minutes. We can apply the threshold model to choose the minimum number of stations needed that reach 90% of the houses (points).

**Use this model when:**
 * You have a coverage threshold that you need to meet
 * You do not need to cover 100% of the demand
 * Your demand units are points (or polygons)

**This model only supports binary coverage configurations**

----

#### Threshold Coverage Problem with Complementary Coverage

Church, Richard, and Alan Murray. 2009. Coverage. In Business Site Selection, Location Analysis, and GIS. Hoboken, New Jersey: Wiley.

Tong, D. (2012). Regional coverage maximization: a new model to account implicitly for complementary coverage. Geographical Analysis, 44(1), 1-14.

This model is based on the Threshold Coverage Problem with the difference being that polygon demand units can be partially covered. For example, suppose we want the fire stations to be able to respond to 90% of emergency calls within 5 minutes. We can apply the threshold model to choose the minimum number of stations needed that reach 90% of the houses (Census block-group housing data).

**Use this model when:**
 * You have a coverage threshold that you need to meet
 * You do not need to cover 100% of the demand
 * Your demand units are polygons

**This model only supports partial coverage configuration**

----

#### Trauma Resource Allocation Model for Ambulances and Hospitals (TRAUMAH)

Branas, C. C., MacKenzie, E. J., & ReVelle, C. S. (2000). A trauma resource allocation model for ambulances and hospitals. Health Services Research, 35(2), 489.

This model is a specific model designed to allocate air depots (helicopter launch pads) and trauma centers in order to maximize the total number of people covered. People (points) can be responded to by either a ground ambulance or by a helicopter which flies from the depot, to the incident, then to hospital. In order for a demand point to be covered it must be within a certain drive time of at least one trauma center or it must be within a certain fly time of an air depot and trauma center pair.

**Use this model when:**
  * You are locating Air Depots and Trauma Centers
  * You do not need to cover 100% of the demand
  * Your demand units are polygons

----

#### Backup Coverage Location Problem with Complementary Coverage

This model is a hybrid of the BCLP and MCLP-CC. It combines partial coverage and backup coverage to provide a model that results in more accurate coverage when dealing with polygon demand. For example, suppose we want to cover 90% of the population within 5 minutes and have significant backup coverage. We can apploy the BCLPCC using census tracts, fire stations, and a chosen backup weight (say 20%). Results will have many more overlapping areas than the MCLP-CC model.

**Use this model when:**
  * You have a pre-determined number of facilities
  * You need significant backup coverage
  * Your demand units are polygons