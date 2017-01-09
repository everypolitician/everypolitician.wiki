[[Checklist|Pull Request Checklists]] for importing data for a new Term. (Note that these don't all have to be done in a single PR, but if you're splitting them up, make sure there's an Issue for doing anything missing).

* [ ] 1. new term added to terms.csv
* [ ] 2. new term start date is correct, and source credited in commit message
* [ ] 3. previous term end date is set (and, if added here, source is credited in commit message)
* [ ] 4. previous term data is archived off if required
* [ ] 5. members share IDs with previous terms, or are reconciled
* [ ] 6. number of members in the term seems correct
* [ ] 7. Wikidata scraper updated (if appropriate), and members reconciled
* [ ] 8. new parties/groups added to group_wikidata.csv and rebuilt
* [ ] 9. countries.json updated
* [ ] 10. PR information set
    * [ ] PR title includes country + legislature name
    * [ ] PR is tagged "New term"
    * [ ] Screenshots added of party groupings on staged EP.org vs Wikipedia
    * [ ] "Notes to Reviewer" includes information on any non-trivial Reconciliation decisions
    * [ ] If any scrapers have moved, "Notes to Merger" includes reminder to delete the old scraper


----

Notes: 

1. see [[terms.csv]]
2. [[Parline]] is usually a good source for these
3. (ditto)
4. Scrapers should be cleaning out their database between runs, so unless the site being scraped includes historic data, the previous term info will disappear from morph. In so, you'll need to archive off the old source file. 
5. Some legislatures maintain the IDs given to members. Many, unfortunately, don't.
6. Wikipedia is usually good at giving seat counts. 
7. Wikidata scrapers will often need to be extended to either scraper a new term page, or look in a new Category. Usually this should be an addition, rather than a replacement.
8. see [[group_wikidata.csv]]
9. as always, but it's easy to forget here. 
10. If you've forgotten to do #9, it should become obvious here.



