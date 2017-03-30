#### Cross-quests and inter-quests
The task of optimising all possible interactions between all jotes, on each timestep, requires group-graphing them all in an addressable structure which helps distinguish between distant and close pairs. An implementation of this is fairly well begun and is tested in the solar system figment where groups of objects (ie each planetary system) can be so far separated from the others, that very little accuracy is lost by applying gravitation influence between the groups instead of accounting each individual member.

Here the graphs groups (aka nodes) are called 'spots' as they correspond to *measured spots in space* which all their child spots and jotes are guaranteed to fit within. 

The proceedure to search out collisions or significant forces between all jotes is called a 'quest'. Without a spotmap to optimise such quests there is essentially one spot containing all jotes. The number of pairings between jotes is set by the 'triangular' relations/loop of n*(n+1)/2

With a spotmap of recursively nested spots, quest can be divided into two subproceedures: 'interquest' and 'crossquest'
Crossquests purpose is to investigate all pairings of members *between* 
two spots ie: members_of_A * members_of_b (rectangular)
Interquest purpose is to investigate all pairings *within* a single spot
(the triangular situation). Interquest can do this by (re)interquesting
and crossquesting all of its members and pairs...

To clarify, in figment/spotcollide.js this scheme takes the form: 

```javascript
function questallspots() { interquestspot(rootspot) }

function interquestspot(parent){ 
  
  if(isLeaf(parent)) { concludeLeaf(parent); return }
  
  foreachKidOfParent(kid of parent) //(pseudosyntax here)
  { interquestspot(kid) }
  
  foreachPairsOfKidsInParent(kida,kidb of parent)
  { if(spotsHit(kida,kidb)) 
    { crossquestspots(kida,kidb) } 
  }
}
   
function crossquestspots(para,parb){ 
  
  if(isLeaf(para,parb)) { concludeLeaf(para,parb); return }
  
  foreachPairsOfKidsInParent(kidofa,kidofb of para,parb)
  { if(spotsHit(kidofa,kidofb)) 
    { crossquestspots(kidofa,kidofb) } 
  }
}

```

This basic scheme comprehensively covers all necessary spot-to-spot pairings 
in the spotmap from root spot to every leaf spot (spot containing only jotes). 
`spotsHit()` shows the process can test and conclude suitable spot pairings 
instead of recursing into their members (economising the quest). 
The real code labours more, involving testing and the conclusion of leaf spots, 
also crossquesting can involve calculation for whether to split just one or both of the up-spots.
