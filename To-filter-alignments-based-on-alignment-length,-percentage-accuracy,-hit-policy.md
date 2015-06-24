Blasr now provides options to filter alignments based on alignment length, percentage accuracy, hit policy and etc.

```
-minReadLength l
    Skip reads that have a full length less than l. Subreads may be shorter.

-minSubreadLength l
    Do not align subreads of length less than l.

-minRawSubreadScore m
    Do not align subreads whose quality score in region table is less than m (quality scores should be in range [0, 1000]).

-maxScore m
    Maximum score to output an alignment (high is bad, negative good).

-minAlnLength l 
    Report alignments only if their lengths are greater than l.

-minPctSimilarity p
    Report alignments only if their percentage similarity is greater than p.

-minPctAccuracy
    Report alignments only if their percentage accuray is greater than p.

-hitPolicy
    Specify a policy to treat multiple hits from [all, allbest, random, randombest, leftmost]
    all       : report all alignments.
    allbest   : report all equally top scoring alignments.
    random    : report a random alignment.
    randombest: report a random alignment from multiple equally top scoring alignments.
    leftmost  : report an alignment which has the best alignmentscore and has the smallest mapping coordinate in any reference.
```

Note that:
- Option -placeRepeatsRandomly is deprecated and replaced by -hitPolicy randombest
- Percentage similarity and percentage accuracy are defined as:
    - Percentage similarity  = 100 * num_matches / alignment_length
    - Percentage accuracy    = 100 * num_matches / (num_mimatches + num_matches + num_insertions + num_deletions)