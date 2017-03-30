#### [Live View](https://strainer.github.io/fancy#09pau_spots "Demo")

![Nested boxes](https://github.com/strainer/fancy/blob/gh-pages/wiki/spotmapsm.jpg)

This 'spotmap' is an example of a "B-tree class" data structure which 
indexes items, groups and subgroups of items, by their relations in multiple dimensions
such as space and/or velocity,acceleration,etc.

* It is a combination of references to enable fast discovery of all the items within some measure of another item or 'spot'.

* It enables fast discovery of the particular 'spots' (nodes/groups) which particular items are present in. (All items are present in the root spot, fewer in 'trunk' and 'branch' spots and least items in terminating 'leaf' spots)

* Spotmap allows quick traversal of the hierarchy of all spots 
( quick discerning of each spots parent_spot and child_spots )

### Spotmap as an SOC (Structure of Arrays)

The following 6 flat arrays are enough to conveniently encode 
any viable hierarchy of spots in:

One sorted-list of all items:
```javascript
  delineation_sequence[item_ix]  //a list of item indices
```
One collection of spot records:
```javascript
  spot.dln_anchor[spot_ix] //start of items in delin_sequence
  spot.dln_span[spot_ix]   //number of spots items (optional) 
  spot.parent[spot_ix]     //ix of parent spot                
  spot.firstchild[spot_ix] //ix of first child spot           
  spot.depth[spot_ix]      //used in maintenance              
```	 
Any spot can link any number of child spots and items. Each spot also 
has computed and stored spatial bounds (high and low)
and total mass and center of mass. These details are computed after 
initial 'loading' of the Tree (creating a fresh hierarchy) and they need 
to be refreshed in use. spot.depth of each spot is recorded to assist
the recurrent task of refreshing spots measurements.

### Visualising Spotmaps index hierarchy

A debug logging function was made to examine spotmaps
referencing. Here Spots indices are printed as chars '1' to 'G', 
horizontally along the order of delineation_sequence and 
down through spot-nesting-level, pertaining to 50 items (across) 
in 43 spot records ("1" to "G").
```
<--length of delineation_seq (or total items)--->
1111111111111111111111111111111111111111111111111
2222222222222222333334444444444444445555555555555
6667777777778888jjjjknooooopppppppqqxxxxxyzzzzABC
   999aaaaaahhhilllm  rrssstttttuu  DDEEE FGGG   
      bccccc               vvvww                 
       dddde                                     
       fffg                                      
```
#### Notes
* The Root spot '1' includes all items.
* In practice 1000s of items may be packed into 1000s of spots
* The indices of the spots *under* any 'trunk' form a single unbroken sequence that starts with the trunks firstchild index, and ends on the last spot which does not have trunk as an ancestor - (or on the spot before the next spot whose parent is a sibling of the trunk, {next cousin?} or with some other quick trick...)
* Also a *single unbroken sequence* in the 'delineation_sequence' is what defines the individual items of each spot: from spot.dln_anchor to there+spot.dln_span ( or to spot.dln_anchor[i+1] )
* Fast memory efficent operations are possible by this implicit ordering of spots relationships by spots index, and of items relationships to multiple spots via pointers to the 'sorted-by-spot-nest' delineation_sequence.


### Partial reloading

With knowing the unbroken index-range under any spot, it is possible to 'reload' spots in place with up to the same number of child spots.

* If less spot_indices are used, the parent and child ix of unused can be invalidated.
* If more spot_indices are necessary, a sufficient gap in the ix-sequence can be made with a simple back-travelling shift of all spots elements and adjustment of their child and parent values which are past the gap range.

Partial spotmap reloading is not implemented yet. Bulk loading is adequately quick to go on.


### Standard Bulk Loading

'Bulk loading' iirc is the general term for initialising physical metadata like this in a simulation program.

1. Spotmap currently does a sweep of all 'jotes' (particles) to create the root spot and to intialise an unsorted list of jotes, which becomes the `delineation_sequence` once it is sorted into the order which the spots are nested in.
2. The root spot (and every following spot) is then surveyed to split it into 'child spots'.
3. The jote-indices in the delineation-sequence are sorted into the series of the child-spots.
4. Each child-spot's records include its "dln_anchor" and span.
5. Spots are surveyed and sorted into 'kid spots' in the dln_sequence, and every spots details are recursively written in the spot record to point to their dln_span. When a kid spot is small enough, it is not further divided, these last spots are 'leaf' nodes.


### Uses of spotmap

[**Spotquest notes**](./spotquest) describes a use of spotmap.

#### Tail Notes...

* Sourcefile: [figment/spotmap.js](https://github.com/strainer/fancy/blob/master/figment/spotmap.js)

* Spots do not all need subdivided by the same critera. The first division of the root spot
may be ordered by speed, thus creating fast changing spots and isolating slow changing or nearly static spots. The fast changing spots then can be reloaded (resurveyed) in place more often than slow changing spots, increasing maintenance efficiency. 
A scheme to combine cyclic reloading of top 'trunk' spots is designed...

* In the normal run of things, spots do not need reloaded/resurveyed very often.
They do need *remeasured* every model update cycle...