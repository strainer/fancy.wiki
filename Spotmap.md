#### [Live View](https://strainer.github.io/fancy#09pau_spots "Demo")

![Nested boxes](https://github.com/strainer/fancy/blob/gh-pages/wiki/spotmapsm.jpg)

'Spotmap' is a spatial indexing data structure which was developed from scratch for this project. In technical terms spotmap seems to be an "R-Tree class" structure, but this author does not know if its 'indexing scheme' has been described before.


### Common basic terms to describe 'data trees':

* **tree** - A data structure which is essentially like a linked list, except items can have *multiple links* able to branch out in one direction to create a tree like graph, with a single root and multiple ends or 'leaf nodes'. 

* **node** - The records in a 'tree' which are each linked to a parent record and can each link to multiple child records.

* **key** - As well as linking to each other, nodes link to external targets (which their trees purpose is to index) These can be anything: files, particles, readings etc. These references (which are distinct from internal node links) can be called 'keys'.

* **degree** - the links of nodes to their child nodes, can be known as their 'degrees'.


### The indexing scheme

Details of how in practice 'nodes, keys and degrees' are stored or encoded , could be said to describe the *indexing scheme* of a tree. eg. the keys of each node could be stored in flat arrays of fixed size or in dynamically sized linked lists, they could be linked only to leaf nodes, or to every node -there are many possibilities.  

### The Metadata

Additional information can be calculated and attached to nodes, such as the cost of all the 'keys' of each node, the heaviest key in a node, or the 'bounding box' of each node in space. Such *metadata* relates to the trees purpose and often to how it is named, but it is rather detatchable from the trees essential framework. For example, spotmap's nodes each store 'bounding box values' ( for informing spatial queries ) which seems to make it generally an "R-tree", however its indexing scheme and core implementation could be just as suitable for indexing other, non-spatial objects, like files and directories. 

It may be confusing that adhoc named types of data trees (eg. B-,B+,B*,R-,R+,R*,S-,etc..) are associated with their metadata/purpose besides their essential referencing framework. Anyhow, so... 

## Characteristics of Spotmap's indexing scheme:

* It has no constraints on number of node degrees or keys or depth, due to 'implicit encoding' of these properties. 

* Node relations and content (degrees and keys) are defined by about 5 pointers per node, and by one sorted-list shared between all nodes.

* Nodes keys are always 100% packed (implied).

* Node 'degrees' (children) are also implied, but can be padded to allow insertions without record shifting. 

* It is not inherently 'self balancing'. 


### Spotmaps tree as an SOC (Structure of Arrays)

The following 6 flat arrays are enough to conveniently encode 
any viable hierarchy of spots:

One sorted-list of all items
```c
  delineation_sequence[item_ix]  //a list of key indices
```
One collection of spot records
```c
  spot.dln_anchor[spot_ix] //start of keys in delin_sequence
  spot.dln_span[spot_ix]   //number of spots keys (optional) 
  spot.parent[spot_ix]     //index of parent spot                
  spot.firstchild[spot_ix] //index of *first child* spot           
  spot.depth[spot_ix]      //used in maintenance              
```	 
Any spot can link any number of child spots and items. Each spot also 
has computed and stored spatial bounds (high and low)
and total mass and center of mass. These details are computed after 
initial 'loading' of the Tree (creating a fresh hierarchy) and they need 
to be refreshed in use. spot.depth of each spot is recorded to assist
the recurrent task of refreshing spots measurements.

## Visualising Spotmaps node index hierarchy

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
* Also a *single unbroken sequence* in the 'delineation_sequence' is what defines the individual items of each spot: from spot.dln_anchor to there+spot.dln_span ( or to spot.dln_anchor[i+1] ... )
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


### Tail Notes...

* Sourcefile: [figment/spotmap.js](https://github.com/strainer/fancy/blob/master/figment/spotmap.js) (sorry this file is currently very messy)

* Spots do not all need subdivided by the same critera. The first division of the root spot may be ordered by 'keys' velocity, thus creating fast changing spots and isolating slow changing or nearly static spots. The fast changing spots then can be reloaded (resurveyed) in place more often than slow changing spots, increasing maintenance efficiency. 
A scheme to combine cyclic reloading of top 'trunk' spots is designed...

* In the normal run of things, spots do not need reloaded/resurveyed very often.
They do need *remeasured* every model update cycle...