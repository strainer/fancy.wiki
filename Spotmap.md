### spotmap.js

[Live view](https://strainer.github.io/fancy#09pau_spots "Demo")
![graph](wiki/img/spotmapsm.jpg)

The 'spotmap' is an example of a "B-tree class" data stucture which 
indexes items (and its own indexes) by nested relations in multiple dimensions.

* The details of the spotmap allow fast query of all items within
some distance of another item or location.

* Spotmap allows fast discovery of the particular 'spots' which particular items 
are present in. (All items are present in the root spot, in trunk
and branch spots and in a final leaf spot)

* Spotmap allows fast traversal of the heirarchy of all spots 
(each spots parent_spot and child_spots can be quickly discerned)

These indexing options (for indexing items and spot-relations by 
space and index) are implemented with: 
 1. One sorted list of all items:
  * `delineation_sequence[item_ix]      //a list of item indexes`
 2. one collection of spot records:

  * `spot.dln_anchor[spot_ix]  //start of spots items in delin_seq`
  * `spot.dln_span[spot_ix]    //number of spots items (optional) `
  * `spot.parent[spot_ix]      //ix of parent spot                `
  * `spot.firstchild[spot_ix]  //ix of first child spot           `
	 
These 5 arrays of fixed size are enough to convieniently encode
any viable heirarchy of spots -any spot can link any number of
child spots and items.

Each spot also has computed and stored spatial bounds (high and low)
and total mass and center of mass. These details are computed
after 'loading' the tree (creating a fresh heirarchy) and are refreshed
in use.

####Visualisation of Spot index heirarchy
Chart of spot indices over the delin_seq and nest-level
pertaining to 75 items (across) indexed by 61 spots
```
/-----------------length of delin_seq and total items---------------------/
111111111111111111111111111111111111111111111111111111111111111111111111111
222223333333333344555555556666666777777777777777777778888889999aaaaaaaaaabb
cddddghhhhhhhiii  opppppppuvvvvwxAAABBBCCCCCCCDDDEFGGLLLLLMRRSSTTTTTTTTUU  
 eeff jjkllll      qqqqqrr yyyz        HHHIIII       NOOOO     VVVVVWWX    
         mmnn      ssstt                  JKKK        PPQQ     YYYZZ       
```
Notes
* Root spot '1' includes all items.
* The indices of the spots *under* any spot (trunk) form a single unbroken 
sequence, starting with the trunks firstchild index, ending on the last spot
which does not have trunk as an ancestor - (or the last whose parent is
a sibling of the trunk or some other quick trick...)

Knowing the unbroken index-range under any spot, it is possible to 'reload' 
spots, with upto the same number child spots.

If less spot_indices are used, the parent and kid si of unused can be invalidated
If more spot_indices are necessary, extra gap in the si-sequence can be made
with a simple back-travelling shift of all spots elements and 
adjustment of their child and parent values which are after the
gap range.

