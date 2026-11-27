# Head-to-head: dataset questions

Dataset: USGS earthquake feed, all earthquakes M2.5+, rolling 7 days.
Snapshot pulled 2026-11-27T20:55Z. 338 rows, 22 columns.
sha256 77c3ab184badf61a45e63946b1627d97edff33cc99192d1bdba4bedacc72f432

Rules: answer all 12 from the CSV alone (no re-downloading the feed, no
external lookups). Show the code or commands you used. Give numbers to 4
significant figures where they are not integers. Where a question is
ambiguous, say which interpretation you chose.

1. How many rows does the file contain, and how many of them have type
   "earthquake"?
2. What is the date/time range covered (earliest and latest `time`)?
3. What are the mean and median magnitude?
4. How many events have magnitude >= 5.0? How many >= 6.0?
5. Which single event released the most seismic energy? Give magnitude,
   place, time and depth. Use log10(E) = 4.8 + 1.5*M with E in joules.
6. What is the total seismic energy released by all events in the file, in
   joules?
7. What percentage of that total did the single largest event account for?
8. What is the median depth, and how many events are deeper than 100 km?
9. Which five regions have the most events? Define region as the last
   comma-separated token of the `place` field. State how you handled rows
   whose `place` has no comma.
10. How many events occurred in the final 24 hours of the file's own time
    span (i.e. relative to the latest timestamp in the file, not to now)?
11. Which reporting network (`net`) contributed the most events, and what is
    the split between `status` = reviewed and automatic?
12. Which `magType` is most common, and how many distinct magTypes appear?
