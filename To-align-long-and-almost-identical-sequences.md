In order to align very long and almost identical sequences (e.g., assembled sequences to reference), you may try the following options: 

* ___-minMatch 15___: almost identical sequences allow longer seeds

* ___-maxMatch 20___: always set a maxMatch regardless

* ___-advanceHalf___: a trick for speeding up alignments at the cost of sensitivity. 

* ___-advanceExactMatches 10___: a trick for speeding up alignments with (match - E) fewer anchors. Use this to align assembled sequences to reference.

* ___-fastMaxInterval___: search for maximal increasing intervals as alignment candidates using a fast but not as exhaustive way.

* ___-fastSDP___: use a fast heuristic algorithm to speed up sparse dynamic programming

* ___-aggressiveIntervalCut___: agressively filter out non-promising alignment candidates if there exists at least one promising candidate. When this is turned on, blasr is likely to ignore short alignments of ALU elements.
