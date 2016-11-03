This file (almost always called `sources/manual/group_wikidata.csv`) maps our group/party IDs to their Wikidata ids: e.g.

```
id,wikidata
RE,Q738947
KESK,Q928652
SDE,Q913551
IRL,Q163347
EVA,Q19276353
EKRE,Q794028
IND,Q327591
```

All groups represented in a legislature should have an entry here if they have Wikidata pages. (If they don't we often slowly add them there over time.)

It *is* possible that multiple local IDs will map to the same Wikidata ID — we are not yet consolidating groups (https://github.com/everypolitician/everypolitician/issues/428). When we do this file will likely be a key part of that process. 

*NOTE:* — after updating this file you will need to manually delete the Wikidata file generated from it (usually `sources/wikidata/groups.json`) before doing a [[clean build]].