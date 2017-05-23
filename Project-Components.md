# How stuff sticks together

## What we have: 

* **Scrapers** - between 500-1000 (using https://morph.io/). 
* **Rebuilder** - This is a service running on Heroku which combines the various input sources for a single legislature into our output formats.
* **Reconciler** - Currently an internal tool. Interface & service to reconcile people from multiple sources. The outputs from this is a mapping file. Currently limited to people. 
* **Bots** - particularly summarising bot which looks at diffs in data - and states in human language the issues.  
Note: There are numerous bots in the ecosystem. Some of these deliver value to the developers working on the system, some to the end user. There is also a bot with personality (see the [Medium posts](https://medium.com/@everypolitician)) users may perceive a more unified service without worrying about the complexity under the hood. 
* **Libraries** - These are used by the developers and usage is also encouraged by the users of the service. There is no API, so the libraries offer a way to quickly query the data and change the output format. 
* **EveryPolitician.org website**


