[[Checklist|Pull Request Checklists]] to include on Pull Requests that are importing data for a new Term:

* [ ] new term added to [[terms.csv]]
* [ ] new term start date is correct, and source credited in commit message
* [ ] previous term end date is set (and, if added here, source is credited in commit message)
* [ ] members share IDs with previous terms, or are reconciled
* [ ] number of members in the term seems correct
* [ ] Wikidata scraper updated (if appropriate), and members reconciled
* [ ] new parties/groups added to [[group_wikidata.csv]] and rebuilt
* [ ] countries.json updated
* [ ] PR information set
    * [ ] PR title includes country + legislature name
    * [ ] PR is tagged "New term"
    * [ ] Screenshots added of party groupings on staged EP.org vs Wikipedia[1]
    * [ ] "Notes to Reviewer" includes information on any non-trivial Reconciliation decisions
    * [ ] If any scrapers have moved, "Notes to Merger" includes reminder to delete the old scraper


[1] The hemicycle or equivalent from the main page for the legislature. For example, for [the Croatian Parliament](https://en.wikipedia.org/wiki/Croatian_Parliament): 

![Hemicycle for Croatia](http://i.imgur.com/mP8z0RV.png)
----




