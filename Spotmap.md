### spotmap.js

[Live view](https://strainer.github.io/fancy#09pau_spots "Demo")

![Nested boxes](https://github.com/strainer/fancy/blob/gh-pages/wiki/spotmapsm.jpg)

The 'spotmap' is an example of a "B-tree" class data structure which 
indexes items, groups and subgroups of items, by their relations in multiple dimensions.

* The combination of references allows fast querying of all the items within some distance of another item or location.

* It allows fast discovery of the particular 'spots' (nodes/groups) which particular items are present in. (All items are present in the root spot, in 'trunk' and 'branch' spots and in a final 'leaf' spot)

* Spotmap allows fast traversal of the hierarchy of all spots 
(each spots parent_spot and child_spots can be quickly discerned)

#### Structure of Arrays

The lookup options are implemented with: 
 1. One sorted list of all items:
  * `delineation_sequence[item_ix]      //a list of item indices`
 2. One collection of spot records:

  * `spot.dln_anchor[spot_ix] //start of spots items in delin_seq`
  * `spot.dln_span[spot_ix]   //number of spots items (optional) `
  * `spot.parent[spot_ix]     //ix of parent spot                `
  * `spot.firstchild[spot_ix] //ix of first child spot           `
	 
These 5 arrays of fixed size are enough to conveniently encode
any viable hierarchy of spots -any spot can link any number of
child spots and items.

Each spot also has computed and stored spatial bounds (high and low)
and total mass and center of mass. These details are computed
after 'loading' the Tree (creating a fresh hierarchy) and need refreshed
in use.

#### Visualisation of Spot index hierarchy

Small debug chart of the order of spot indices, printed as chars
'1' to 'G', horizontally along the delineation_sequence and 
down through spot-nesting-level, pertaining to 50 items (across) 
in 43 spots ("1" to "G").
```
<-----length of delin_seq (& total items)------->
1111111111111111111111111111111111111111111111111
2222222222222222333334444444444444445555555555555
6667777777778888jjjjknooooopppppppqqxxxxxyzzzzABC
   999aaaaaahhhilllm  rrssstttttuu  DDEEE FGGG   
      bccccc               vvvww                 
       dddde                                     
       fffg                                      
```
Notes
* In practice 1000s items may be packed into 1000s spots
* The Root spot '1' includes all items.
* The indices of the spots *under* any 'trunk' form *usefuly* a single unbroken sequence that starts with the trunks firstchild index, ends on the last spot which does not have trunk as an ancestor - (or on the last spot whose parent is a sibling of the trunk, or with some other quick trick...)

#### Partial reloading

With knowing the unbroken index-range under any spot, it is possible to 'reload' spots in place with up to the same number child spots.

* If less spot_indices are used, the parent and child ix of unused can be invalidated.
* If more spot_indices are necessary, a sufficient gap in the ix-sequence can be made with a simple back-travelling shift of all spots elements and adjustment of their child and parent values which are past the gap range.

Partial spotmap reloading is not implemented yet. Bulk loading is fairly quick to go on.

#### Standard Bulk Loading

'Bulk loading' iirc is the general term for initialising physical metadata like this in a simulation program.

1. Spotmap currently does a sweep of all 'jotes' (particles) to create the root spot and also to intialise an unsorted list of jotes, which becomes the `delineation_sequence` once it is sorted into the order which the spots are nested in.
2. The root spot (and every following spot) is then surveyed to split it into 'child spots'.
3. The jote-indices in the delineation-sequence are sorted into the series of the child-spots.
4. Each child-spots records include its "dln_anchor" and span.
5. Every spot is surveyed and sorted into childs in the dln_sequence, and every spots 
details are recursively written in the spot record to point to their dln_span. Until spot is small enough to stop subdividing, these are 'leaf' nodes.

#### Refinements

Spots do not all need subdivided by the same critera. The first division of the root spot
may be done by jote speed, creating fast changing spots and isolating slow changing or nearly static spots. The fast changing spots then can be reloaded (resurveyed) in place more often than slow changing spots, increasing maintenance efficiency. 
A scheme to combine cyclic reloading of top 'trunk' spots is designed...

In the normal run of things, spots do not need reloaded/resurveyed very often.
They do need *remeasured* every model update cycle...