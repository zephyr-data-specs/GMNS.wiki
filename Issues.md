#	Issues	

##	Use of locations to indicate the start and end of pocket lanes	

In a previous version (0.6) of the specification, a location had several purposes.  It represented a point of entry to the network (e.g., a driveway), or where the characteristics of a link changed.  The disadvantage of this approach is that a join of elements in several tables (2 locations and a segment) would be required to understand the characteristics of a pocket lane.   

In the current version of GMNS (starting in 0.8) segment objects located through linear referencing are used to represent the starts and ends of lane transitions. This allows for linear attributes to be associated with these linear objects, rather than attributing them to point features. 

##	Pedestrian facilities

GMNS supports two approaches for modeling pedestrian facilities:
* As attributes of a Link
* As their own Link

With very few exceptions (e.g., an escalator), pedestrian facilities have bi-directional flow.  Therefore, an undirected link is used to model them.  They can also simply be noted in the `ped_facility` field of a link.
	
##	Handling overlapping segments	

A proposal is presented in [Segment](https://github.com/zephyr-data-specs/GMNS/blob/master/Specification/Segment.md):

"If segments overlap, but one is contained within the other, the smaller segment’s characteristics should prevail. 
Partial overlap of segments is more complicated; validation tools should throw a warning in this scenario."

However, other options are possible; including:
-	Requiring that no overlapping segments exist (where overlap occurs, break into multiple segments)
-	Using segments for “additional” information rather than “overriding” information (e.g., have NumberOfLanes be the number of additional lanes the segment adds)
