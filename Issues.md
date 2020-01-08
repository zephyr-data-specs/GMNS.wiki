#	Issues	
##	Handling of multiple lanes with identical characteristics	

An example might be three through lanes entering an intersection.  They may be either represented as three lane objects, or as one lane object.   The advantages of having each lane record correspond to a single lane include
-	Simple and clear representation in the lane table
-	Easy to represent pocket lanes that start in differing locations
-	The lane number is an integer, rather than a range of integers

The disadvantage is that there will be a larger number of records in the lane table. 

##	Use of locations to indicate the start and end of pocket lanes	

In a previous version (0.6) of the specification, a location had several purposes.  It represented a point of entry to the network (e.g., a driveway), or where the characteristics of a link changed.  The disadvantage of this approach is that a join of elements in several tables (2 locations and a segment) would be required to understand the characteristics of a pocket lane.   

In the current version of GMNS (starting in 0.8) locations for points of entry/exit, and segment objects are used to represent the starts and ends of lane transitions. This allows for linear attributes to be associated with these linear objects, rather than attributing them to point features. 

##	Pedestrian facilities

GMNS supports two approaches for modeling pedestrian facilities:
* As attributes of a Road_Link
* As Offroad_links

With very few exceptions (e.g., an escalator), pedestrian facilities have bi-directional flow.  Therefore, a bi-directional link type (Offroad_link) is used to model them.  
	
##	Handling overlapping segments	

A proposal is presented in [Segments](segment). However, other options are possible; including:
-	Requiring that no overlapping segments exist (where overlap occurs, break into multiple segments)
-	Using segments for “additional” information rather than “overriding” information (e.g., have NumberOfLanes be the number of additional lanes the segment adds)
