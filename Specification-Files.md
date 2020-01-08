# Files in the specification 

## Basic Data Elements

The files and data elements that are used in a static model.

| File            | Definition                                                                                                                                                                                   |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Configuration   | Small file with information that applies across the entire network.                                                                                                                          |
| Use\_Definition | Define the characteristics of each use (vehicle type or non-travel purpose), and the items in a use set.                                                                                     |
| Node            | Locates vertices on a map                                                                                                                                                                    |
| Link_Geometry  | The Link_Geometry is a foundational object that contains the physical characteristics of the links used in GMNS.                                                                            |
| Road\_Link      | Each road\_link is an edge that connects two nodes, and has attributes (e.g., length, capacity) to enable routing on a static network. Each direction of traffic flow has its own road link. |


## Basic and Advanced Data Elements

The advanced data elements provide information needed by dynamic
models. They include the basic data elements, plus locations, segments
and lanes within a link, movements within an intersection, and traffic
controls.

| File                       | Required for static model? | Required for dynamic model? | Definition                                                                                     |
| -------------------------- | -------------------------- | --------------------------- | ---------------------------------------------------------------------------------------------- |
| Configuration              | Required                   | Required                    | Defined in Basic Elements                                                                         |
| Use\_Definition            | Required                   | Required                    | Defined in Basic Elements                                                                         |
| Node                       | Required                   | Required                    | Defined in Basic Elements                                                                         |
| Link_Geometry             | Optional                   | Optional                    | Defined in Basic Elements                                                                         |
| Road\_Link                 | Required                   | Required                    | Defined in Basic Elements                                                                         |
| Offroad\_Link              | Optional                   | Optional                    | A simplified link, used for footways                                                           |
| Segment                    | Optional                   | Optional                    | A portion of a link, going in one direction                                                    |
| Location                   | Optional                   | Optional                    | A vertex that is associated with a specific point along a single link, via a linear reference. |
| Lane                       | Not used                   | Required                    | Allocates portions of the link or segment that might be used for travel.                       |
| Link_TOD                  | Not used                   | Optional                    | Handles tolls, and day-of-week and time-of-day restrictions on links and lanes.                          |
| Movement                 | Not used                   | Required                    | Describes how inbound and outbound lanes connect at an intersection                            |
| Movement_TOD          | Not used                   | Optional                    | Handles day-of-week and time-of-day restrictions on movements                                |
| Signal\_Phase              | Not used                   | Optional                    | For signalized nodes, associates movements with signal phases.                               |
| Signal\_Phase\_Concurrency | Not used                   | Optional                    | Establishes which signal phases may run concurrently                                           |
| Signal\_Coordination       | Not used                   | Optional                    | For signalized nodes, establishes timing plans and coordination                                |
| Signal\_Timing\_Phase      | Not used                   | Optional                    | Associates movements with signal phases and timing plans.                                    |

## Entity relationships

The relationships between the various tables in the specification are described in the following entity-relationship diagram.

![Entity-relationship diagram for full specification](https://github.com/VolpeUSDOT/network_data_specification/raw/master/Images/ER_diagrams/full_diagram.png)