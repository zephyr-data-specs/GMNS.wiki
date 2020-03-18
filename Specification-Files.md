# Files in the specification 

## Basic Data Elements

The files and data elements that are used in a static model.

| File            | Definition                                                                                                                                                                                   |
| --------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| configuration   | Small file with information that applies across the entire network.                                                                                                                          |
| use\_definition | Define the characteristics of each use (vehicle type or non-travel purpose), and the items in a use set.                                                                                     |
| node            | Locates vertices on a map                                                                                                                                                                    |
| link_geometry  | the link_geometry is a foundational object that contains the physical characteristics of the links used in GMNS.                                                                            |
| road\_link      | Each road\_link is an edge that connects two nodes, and has attributes (e.g., length, capacity) to enable routing on a static network. Each direction of traffic flow has its own road link. |


## Basic and Advanced Data Elements

The advanced data elements provide information needed by dynamic
models. They include the basic data elements, plus locations, segments
and lanes within a link, movements within an intersection, and traffic
controls.

| File                       | Required for static model? | Required for dynamic model? | Definition                                                                                     |
| -------------------------- | -------------------------- | --------------------------- | ---------------------------------------------------------------------------------------------- |
| configuration              | Required                   | Required                    | Defined in Basic Elements                                                                         |
| use\_definition            | Required                   | Required                    | Defined in Basic Elements                                                                         |
| node                       | Required                   | Required                    | Defined in Basic Elements                                                                         |
| link_geometry             | Optional                   | Optional                    | Defined in Basic Elements                                                                         |
| road\_link                 | Required                   | Required                    | Defined in Basic Elements                                                                         |
| offroad\_link              | Optional                   | Optional                    | A simplified link, used for footways                                                           |
| segment                    | Optional                   | Optional                    | A portion of a link, going in one direction                                                    |
| location                   | Optional                   | Optional                    | A vertex that is associated with a specific point along a single link, via a linear reference. |
| lane                       | Not used                   | Required                    | Allocates portions of the link or segment that might be used for travel.                       |
| link_tod                  | Not used                   | Optional                    | Handles tolls, and day-of-week and time-of-day restrictions on links and lanes.                          |
| movement                 | Not used                   | Required                    | Describes how inbound and outbound lanes connect at an intersection                            |
| movement_tod          | Not used                   | Optional                    | Handles day-of-week and time-of-day restrictions on movements                                |
| signal\_phase              | Not used                   | Optional                    | For signalized nodes, associates movements with signal phases.                               |
| signal\_phase\_concurrency | Not used                   | Optional                    | Establishes which signal phases may run concurrently                                           |
| signal\_coordination       | Not used                   | Optional                    | For signalized nodes, establishes timing plans and coordination                                |
| signal\_timing\_phase      | Not used                   | Optional                    | Associates movements with signal phases and timing plans.                                    |

## Entity relationships

The relationships between the various tables in the specification are described in the following entity-relationship diagram.

![Entity-relationship diagram for full specification](https://github.com/zephyr-data-specs/GMNS/raw/master/Images/ER_diagrams/full_diagram.png)