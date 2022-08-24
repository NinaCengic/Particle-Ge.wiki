Explore Gorman treebanks with Xquery for frequency and function of particle γε

## Statistics on Gorman treebank collection  
[GrcTBStatsGeneral.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/GrcTBStatsGeneral.xq) - Neven Jovanović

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

Script by Neven Jovanović with modification by Nina Čengić

[FindPOStag.xq](https://github.com/NinaCengic/Particle-Ge/wiki/XQuery-for-individual-relations-of-AuxZ)

## Analyze relations for lemma γε

[analyzeSpecificLemmaRelation.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/analyzeSpecificLemmaRelation.xq) - Neven Jovanović

Modified by Nina Čengić in line 15 from

let $lemma := ("γάρ", "γε")  to let $lemma := ("γε")

### Statistics on Vanessa Gorman's Greek treebank collection: relations of lemma γε 
**2022-08-24+02:00**

Script name: analyzeSpecificLemmaRelation.xq

Relation | Count

---- | ----

ADV | 1

ATR | 2

AuxX | 1

AuxY | 20

AuxZ | 1071


