# Related Data Models

For transit, selected locations in GMNS (e.g., bus stops) may be
directly linked to [GTFS
stops](https://developers.google.com/transit/gtfs/reference/#stopstxt),
in the General Transit Feed Specification. The GTFS\_Stop\_ID field in
the GMNS location table will match the stop\_id field in the GTFS
stops.txt table.

For detailed curb space regulations, SharedStreets is developing [an
open standard called
CurbLR](https://sharedstreets.io/towards-a-data-standard-for-curb-regulations/).
It makes use of directional segments along a link, similar to our use of
segments. The CurbLR segment refers to a particular street and direction
of travel, and has a start and end point.