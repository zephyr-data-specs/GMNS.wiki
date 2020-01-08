# Example: Lima Network

This network is included with the [DynusT](https://www.dynust.com) software package. It has the following appearance in a GIS:

![Lima network (Basemap: Google Maps)](https://github.com/VolpeUSDOT/network_data_specification/raw/master/Images/lima.png)  
_Lima network (Basemap: Google Maps)_ 

The network was converted with an [R script](https://github.com/VolpeUSDOT/network_data_specification/blob/master/Conversion_Tools/DynusT_to_GMNS.R) that uses the following DynusT input files (located [here](../../tree/master/Small_Network_Examples/Lima/DynusT)):
 - linkname.dat
 - linkxy.dat
 - movement.dat
 - network.dat
 - parameter.dat
 - xy.dat
 
The script outputs the following files in GMNS format (located [here](../../tree/master/Small_Network_Examples/Lima/GMNS)):
 - NODE.csv
 - LINK_GEOMETRY.csv
 - ROAD_LINK.csv
 - SEGMENT.csv
 - LANE.csv
 - MOVEMENT.csv
 
Note the following limitations observed during the conversion:
 - DynusT allows one default length for pocket lanes to be specified for the entire network -- in this example, it was specified as 200 feet. However, there were several links in the dataset where pocket lanes were present but the length of the link was less than 200 feet long. The result is several segments where the `start_lr` is negative.
 - The movement.dat file does not include detail at the lane level about which turning movements are allowed at each lane, so the following behavior was assumed when filling in the lane fields in the MOVEMENT table:
	- To reduce the number of records, multiple lanes may be present for each movement, separated by `|`. 
	- Thru movements: Inbound -- all non-pocket lanes; outbound -- all non-pocket lanes.
	- Left- or U-turn movements: Inbound -- any lefthand pocket lanes, or the leftmost lane if no pocket lanes present; outbound -- leftmost lane.
	- Right-turn movements: Inbound -- any right-hand pocket lanes, or the rightmost lane if no pocket lanes present; outbound -- rightmost lane. 

    Another option would be to exclude lane information from the movement table (leave the `ib_lane` and `ob_lane` fields blank).
 - The [validation scripts](https://github.com/VolpeUSDOT/network_data_specification/blob/master/NetworkX_Validation_Tools/Validation/Description.md) used for the other test networks do not handle networks of this size well, but they do indicate that the network could be cleaned up further (particularly, there are a number of degree-2 nodes, which suggests that some links could be combined).