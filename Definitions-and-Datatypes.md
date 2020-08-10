# Foundational Elements

The foundational elements include vertices, edges, uses, and ordered
collections.

## Vertex

In network flow theory, a **vertex** is simply a constraint that
enforces flow conservation and enables flow to enter and leave the
network:

*Flow on inbound links + Incoming flow = Flow on outbound links +
Outgoing flow*

In GMNS, a vertex optionally has a physical location, expressed as:

  - X,Y (latitude, longitude) and optionally, Z (altitude) coordinates,
    or

  - A linear reference along an edge

Two types of vertices are used in GMNS:

  - Nodes, which connect links

  - Locations, which are defined via linear references along a link.

## Edge

An **edge** is a linear object that may be directed or undirected, and
normally connects two vertices. It may have physical characteristics,
such as:

  - Width

  - Shapepoints that place the edge on a map.

In GMNS, links are edges that may be either or undirected. Directed links are used for roads (one link for each direction) while undirected links are used for pedestrian facilities. The geometry of an edge may be stored directly on the link, or in a separate Geometry table.

An edge may also have operational characteristics:

  - Uses (e.g., auto travel, walking, parking)

  - Directionality

  - Number of lanes

  - Speed

  - Capacity

Types of edges used in GMNS include

  - Links, which run between nodes

  - Segments, which are portions of a Road\_Link, defined by
    linear references along the link

  - Lanes

  - Movements, which connect inbound and outbound links/lanes at
    intersections

## Use

A **use** defines the services that may occur along an edge. Uses may be
time-of-day or day-of-week specific. Currently defined uses include
AUTO, BIKE, WALK, PARKING, TRUCK, HOV, but others may also be easily
defined.

## Ordered collection

An **ordered collection** contains a group of things that belong
together and have some relation that orders them. For example, a set of
segments on a link may belong to an ordered collection, with their
ordering defined by each segment’s distance to the A node.

# Datatypes

In addition to the usual data types of Integer, Double and Text (text
string), the following datatypes are proposed:

  - Vertex\_ID is used for uniquely identifying nodes and locations. A
    128-bit key may be used, for compatibility with [SharedStreets](https://sharedstreets.io)

  - Edge\_ID is used for uniquely identifying links. A 128-bit key may
    be used, for compatibility with SharedStreets

  - For the other entities, Lane, Lane\_Use and Movement, the datatype
    of the identifier has not yet been specified. Following the example
    of TRANSIMS, it might be an integer.

  - Geometry is the (sequence of) coordinate(s), given a coordinate
    system, that defines a shape associated with a point, polyline, or
    polygon. There are many ways to represent geometries, e.g.,
    Well-Known Text (WKT), GeoJSON, Shapefile, etc.

  - Use\_Set is the set of allowed uses on a link or lane. For links and
    travel lanes, this includes the allowed vehicle types; for
    non-travel lanes, this is a description of the lane’s purpose, for
    example, parking. It corresponds to the USE field in TRANSIMS. It is
    a bit-map of allowed uses, which may include SHOULDER, PARKING,
    WALK, ALL, BIKE, AUTO, HOV2, HOV3, TRUCK, BUS, plus some user
    defined uses. See the Use\_Definition file.

  - TimeDay\_Set is a set of times and days of the week. For example,
    the PM Peak period might be defined as 15:00 – 19:00, Monday to
    Friday.  
	Possible format for TimeDay\_Set: XXXXXXXX\_HHMM\_HHMM, where
    XXXXXXXX is a bitmap of days of the week, Sunday-Saturday, Holiday.
    The HHMM are the start and end times. This is adapted from the
    Synchro Universal Traffic Data Format (UTDF) TimeOfDay table
    structure. For example, Monday-Friday 0700-0900 would be
    01111100\_0700\_0900.

  - ControlType\_Set includes unknown, no control, yield, 4-way stop,
    signal, 2-way stop, roundabout (values adapted from DynusT and DTALite).

# Abbreviations

The following abbreviations are used in data field names. 

Abbreviation | Meaning
---|---
coord | coordinate or coordination
ctrl | control
dir | direction or directed
gtfs | General Transit Feed Specification
hov | high-occupancy vehicle
ib | inbound
ID | Identifier
l | Left
loc | location
lr | linear reference
max | maximum
min | minimum
mv | motor vehicle
mvmt | movement
num | number
ob | outbound
ped | pedestrian
pce | passenger car equivalent
r | Right
row | right-of-way
tod | time of day (includes day of week)
wkt | well-known text

