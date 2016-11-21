[[Checklist|Pull Request Checklists]] to include on Pull Requests on scrapers:

---
## [Scraper Change checklist](https://github.com/everypolitician/everypolitician/wiki/Scraper-Change-checklist)
* [ ] 1. scraper is on Morph.io under the "everypolitician-scrapers" group?
* [ ] 2. scraper's GitHub "Website" link points at morph.io page?
* [ ] 3. scraper is set to auto-run?
* [ ] 4. scraper is configured for archiving?
* [ ] 5. legislature has a scraper webhook set?

---

Notes:

1: If a scraper is not in the everypolitician-scrapers group yet we need to decide whether to move it or not. That will depend on a lot of different factors, including how likely it is that we would need to migrate data. If it's easy to move, we should do so (and explicitly note here that it was moved). If not, we can decide on a case by case basis whether it's worthwhile.

2: This should always be checked, and set if it's not already (or is set to the wrong location)

3: Not all scrapers need to auto-run, but we sometimes overlook configuring this for ones that should. If this is not set, and you're not sure whether it should be, ask. If you need someone else to set this (e.g. if the scraper isn't in a morph account you have permissions to set it on), you should reference the owner here to let them know they should set it.

4: Not all sources require this — e.g. if it's a site that already provides history (e.g. Wikipedia). But if you're working with a scraper for a site where we would lose data if pages disappear, you should probably be adding archiving first. 

5:  This usually happens on Wikidata person-data scrapers, but not every legislature has one of those, so we should check that at least one source will trigger updates. A good check for this is whether the bot is opening PRs regularly (e.g. https://github.com/everypolitician/everypolitician-data/pulls?utf8=%E2%9C%93&q=Denmark%20is%3Apr%20author%3Aeverypoliticianbot%20). 

