# Grouping repeated reports at each site leaves the convex-hull area unchanged when each site keeps a report

## Objective

This paper asks when repeated newspaper reports can change an estimate of the area where people felt an earthquake. We study a specific estimate. It uses one map point for each site with at least one report of felt shaking. Its boundary is the convex hull, the smallest convex region that contains all these points.

We first prove what happens to this estimate when an analyst groups repeated reports. We then use the 17 May 1906 California aftershock to test whether grouping similar accounts removes Salinas from a sample of three sites.

This study addresses the [Sciscape campaign on historical newspaper earthquake reports](https://sciscape.io/p/1d033f6cef04f4074875c53884f4cdad40e04a6075c34f7781cdb95eca24bbfd). Its SCI ID is `sci:sha256:1d033f6cef04f4074875c53884f4cdad40e04a6075c34f7781cdb95eca24bbfd`.

## Proof

**Claim 1. Grouping repeats at each site leaves the area unchanged.**

1. Let the original point set contain one point for each site with at least one eligible report of felt shaking.
2. Group the reports at each site. Replace each group with one eligible report at the same site. Keep at least one eligible report at each original site. Keep the map coordinates fixed.
3. Every original site still has a point. Grouping adds no sites. The point sets before and after grouping are therefore equal.
4. Equal point sets have the same convex hull and the same hull area.

**Claim 2. Removing a site can decrease the area.**

If a correction only removes sites, every point that remains was in the original set. The original hull contains all remaining points. Because it is convex, it also contains their hull. The area can therefore decrease or stay the same. For example, start with the four corners of a square. Remove one corner. The three remaining corners form a triangle with half the area of the square. If the removed point is inside the hull of the remaining points, the area stays the same.

A rule that requires three reports at a site can remove that site when three copies become one report. A rule that requires one report can remove a site when a source correction takes away its last report. Claim 1 applies only when each site keeps a report and the map uses a threshold of one.

## Historical test

**Prediction.** If three similar Salinas items came from one source, grouping them will reduce the count from five to at most three. Salinas will still have at least one report if the shared source is assigned elsewhere.

We tested this prediction with [USGS Open-File Report 02-37](https://doi.org/10.3133/ofr0237). We selected the case after reading the report. Table 1 links three Salinas items to a Menlo Park item with similar text. All four report about 8:15 p.m., a duration of 21 seconds, motion from northeast to southwest, and a rumble. The two selected local Salinas items report 8:25 p.m. As a check on our counting method, we included two Oakland printings that the USGS lists under one report. The sample contains 12 printed items across three sites.

We counted each printed item first. We then counted the similar texts once at each site where they appeared. Finally, we tested what happens if the shared report describes only Menlo Park, only Salinas, or an unknown site. The USGS preferred the Menlo Park account and kept evidence of felt shaking in Salinas. We used that decision as the reference for the main comparison.

## Results

| Counting rule | Salinas | Menlo Park | Oakland | Sites with at least one unit | Sites with at least three units |
|---|---:|---:|---:|---:|---:|
| Count each printed item | 5 | 1 | 6 | 3 | 2 |
| Group similar items at each site | 3 | 1 | 5 | 3 | 2 |
| Assign the shared report to Menlo Park | 2 | 1 | 5 | 3 | 1 |
| Assign the shared report to Salinas | 3 | 0 | 5 | 2 | 2 |
| Leave the site of the shared report unknown | 2 | 0 | 5 | 2 | 1 |

Salinas kept two or three report units in all four grouping tests. Under the USGS assignment, the two local items still supported felt shaking in Salinas. None of the remaining Salinas items gave the 21-second duration. In Oakland, grouping two printings of one report reduced the count from six to five.

Under the USGS assignment, the same three sites met the threshold of one report. Claim 1 explains why these three points give the same hull area. At the threshold of three reports, Salinas dropped out, and only Oakland met the threshold. The tests that assigned the shared report to Salinas or left its site unknown removed Menlo Park at the threshold of one. These tests show when the assumptions of Claim 1 fail. They give no estimate of the full aftershock area.

## Limits and reproduction

This test uses the text in the USGS tables. We did not check the original newspaper page images. The text matches support the grouping assumption. They do not prove which report came first, which site the common source described, or whether the local Salinas items came from independent witnesses.

See the [source locations and reproduction steps](files/provenance.md), [coded records](files/records.csv), [analysis code](files/analyze.py), and [results](files/results.csv). An AI research assistant searched the sources, coded the records, ran the analysis, and prepared the draft.
