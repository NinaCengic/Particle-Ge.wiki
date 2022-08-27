Explore Gorman treebanks with Xquery for frequency and function of particle γε

## Statistics on Gorman treebank collection  
[GrcTBStatsGeneral.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/GrcTBStatsGeneral.xq) - **Neven Jovanović**

Statistics on Vanessa Gorman's Greek treebank collection, 

**2022-08-24+02:00**

Texts (documents): 166

Sentences: 29547

Words: 692547

Words excluding punctuation marks: 632926

Ellipses (words originally omitted, added for analysis): 9564

Words with missing or undefined annotations: 276


## Statistics on individual relations


Specifies which part of speech takes on a specific relation (syntactic layer)
Here, for AuxZ, emphasizing particle

Script by **Neven Jovanović** with modification by Nina Čengić

[FindPOStag.xq](https://github.com/NinaCengic/Particle-Ge/wiki/XQuery-for-individual-relations-of-AuxZ)

## Retrieve individual relations of AuxZ 
FindPOStag.xq

Xquery based on [FindPOStag.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/FindPOStag.xq) by **Neven Jovanović**. Modified by Nina Čengić to look for relations of AuxZ instead of SBJ

line 24 modified from
let$relation := "SBJ" 

line 24 modified to

let$relation := "AuxZ"



