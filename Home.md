Welcome to the DaySim wiki!

## SF Estimation using CHTS

|Model                             |Dependency|Who     |Order|
|----------------------------------|----------|--------|----:|
|IntermediateStopGenerationModel   |   0      |   Drew |    1|
|IntermediateStopLocationModel     |   0      |   Drew |    2|
|WorkTourDestinationModel          |   2      |   Drew |    3|
|OtherTourDestinationModel         |   2      |   Drew |    4|
|WorkLocationModel                 |   2      |   Drew |    5|
|SchoolLocationModel               |   2      |   Drew |    6|
|AutoOwnershipModel                |   2      |   Drew |    7|
|WorkTourModeModel                 |   1      |Bhargav |    1|
|SchoolTourModeModel               |   1      |Bhargav |    2|
|EscortTourModeModel               |   1      |Bhargav |    3|
|OtherHomeBasedTourModeModel       |   1      |Bhargav |    4|
|WorkBasedSubtourModeModel         |   1      |Bhargav |    5|
|TripModeModel                     |   0      |Bhargav |    6|
|IndividualPersonDayPatternModel   |   2      |Bhargav |    7|
|WorkBasedSubtourGenerationModel   |   0      |   Dan  |    1|
|TripTimeModel                     |   0      |   Dan  |    2|
|WorkTourTimeModel                 |   0      |   Dan  |    3|
|SchoolTourTimeModel               |   0      |   Dan  |    4|
|OtherHomeBasedTourTimeModel       |   0      |   Dan  |    5|
|WorkBasedSubtourTimeModel         |   0      |   Dan  |    6|
|PersonExactNumberOfToursModel     |   2      |   Dan  |    7|
|PayToParkAtWorkplaceModel         |   X      |        |     |
|TransitPassOwnershipModel         |   X      |        |     |

Priority key
* 0--no intermodel dependency (can do any time)
* 1--provides logsums to priority 2 models (should do first)
* 2--uses logsum from priority 1 models (do after priority 1)
* X--no estimation data available

Note:  Day Pattern and destination/location choice models are the most challenging.

