Every legislature needs a `terms.csv` file to provide information on the legislative periods. These get turned into [Popolo Event](http://www.popoloproject.com/specs/event.html)s.

Originally we thought it would be easiest to produce these in the scrapers, but that turned out to not be so useful, except in a few rare cases where we can scrape the information for the current and all historic terms directly from a single site. We also used to add a `source` attribute to these, but again, that doesn't work so well, as often each field is sourced from a different place (particularly the start date and end date). Where possible we now prefer to have a Wikidata reference instead (though not all legislatures have individual pages for this yet. In those cases it's often good to create them ourselves)

Therefore current practice is to:

* have the file live in the `manual/` sources directory
* required fields: `id`, `name`, `start_date`, `end_date`
* preferred field: `wikidata`
* optional fields: `identifier__??` (to tie to some other source)

