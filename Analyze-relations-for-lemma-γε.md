### Analyze relations for lemma γε

[analyzeSpecificLemmaRelation.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/analyzeSpecificLemmaRelation.xq) - **Neven Jovanović**

Modified by Nina Čengić in line 15 from

let $lemma := ("γάρ", "γε")  to let $lemma := ("γε")


### Statistics on Vanessa Gorman's Greek treebank collection: relations of lemma γε 
**2022-08-24+02:00**

Script name: analyzeSpecificLemmaRelation.xq

__Relation | Count__

ADV | 1

ATR | 2

AuxX | 1

AuxY | 20

AuxZ | 1071

### Analysis of Vanessa Gorman's Greek treebank collection: relations of the lemma γε with less than 100 occurrences

2022-08-24+02:00

Script name: analyzeSpecificLemmaRelationIndex.xq

[analyzeSpecificLemmaRelationIndex.xq](https://github.com/nevenjovanovic/explore-treebanks-xquery/blob/master/xq/analyzeSpecificLemmaRelationIndex.xq) - **Neven Jovanović**

Modified by Nina Čengić in 

line 08 from 
 "# Analysis of Vanessa Gorman's Greek treebank collection: relations of the lemma " || $query || " with less than 100 occurrences, " || fn:current-date()  || "

to  "# Analysis of Vanessa Gorman's Greek treebank collection: relations of the lemma " || $query || " with less than 1000 occurrences, " || fn:current-date()  || "

line 16 from 

let $lemma := ("γάρ", "γε")  
to let $lemma := ("γε")

line 26 from

return  if ( count($w) < 100 ) then ( $r || " | " || count($w) || " | " || string-join($p, "; ") )  else()
to
return  if ( count($w) < 1000 ) then ( $r || " | " || count($w) || " | " || string-join($p, "; ") )  else()
 
# Analysis of Vanessa Gorman's Greek treebank collection: relations of the lemma γε with less than 1000 occurrences, 2022-08-29+02:00
Script name: analyzeSpecificLemmaRelationIndex.xq - **Neven Jovanović**
Relation | Count | Documents
---- | ---- | ---- 
ADV | 1 | Greek-Dependency-Trees-master/xml versions/Antiphon 5 bu2.xml
ATR | 2 | Greek-Dependency-Trees-master/xml versions/antiphon 6 bu2.xml; Greek-Dependency-Trees-master/xml versions/Appian BC 1.11-14 bu1.xml
AuxX | 1 | Greek-Dependency-Trees-master/xml versions/demosthenes 18 1-50 bu2.xml
AuxY | 20 | Greek-Dependency-Trees-master/xml versions/Antiphon 5 bu2.xml; Greek-Dependency-Trees-master/xml versions/athen12 1-9 2019.xml; Greek-Dependency-Trees-master/xml versions/athen12 40-49 2019.xml; Greek-Dependency-Trees-master/xml versions/athen12 40-49 2019.xml; Greek-Dependency-Trees-master/xml versions/athen12 70-81 2019.xml; Greek-Dependency-Trees-master/xml versions/athen13 1-9 2019.xml; Greek-Dependency-Trees-master/xml versions/athen13 1-9 2019.xml; Greek-Dependency-Trees-master/xml versions/athen13 1-9 2019.xml; Greek-Dependency-Trees-master/xml versions/athen13 10-19 2019.xml; Greek-Dependency-Trees-master/xml versions/athen13 10-19 2019.xml; Greek-Dependency-Trees-master/xml versions/athen13 20-29 2019.xml; Greek-Dependency-Trees-master/xml versions/dion hal 1.76-90 bu1.xml; Greek-Dependency-Trees-master/xml versions/hdt 1 1-19 bu3 2019.xml; Greek-Dependency-Trees-master/xml versions/hdt 1 100-119 bu3 2019.xml; Greek-Dependency-Trees-master/xml versions/hdt 1 100-119 bu3 2019.xml; Greek-Dependency-Trees-master/xml versions/Plut Alcib 1-17 bu1.xml; Greek-Dependency-Trees-master/xml versions/plutarch lycurgus 1-15 bu4.xml; Greek-Dependency-Trees-master/xml versions/Polybius 21_31-47 bu1.xml; Greek-Dependency-Trees-master/xml versions/polybius 9_34-45 bu1.xml; Greek-Dependency-Trees-master/xml versions/xen hell 2 bu1.xml