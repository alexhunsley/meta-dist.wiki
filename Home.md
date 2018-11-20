# Wikipedia data extraction

As [pointed out](https://stackoverflow.com/questions/33628825/how-to-scrape-the-data-from-wikipedia-by-category), using a webcrawler isn't a nice way to access wikipedia; it has an API for use, plus some v useful things like [category tree explorer](https://stackoverflow.com/questions/33628825/how-to-scrape-the-data-from-wikipedia-by-category).

## Libraries for accessing wikipedia API

* ~~[Wikipedia-API](https://github.com/martin-majlis/Wikipedia-API) project~~ - abandoned, it can't fetch links from category pages
* [wikipediaapi](https://github.com/martin-majlis/Wikipedia-API) -- having trouble getting it to output categorymembers (get an empty list)

# General note on using APIs/scrapers

When investigating an API or scraper, use interactive python session (run 'python' and enter commands!) instead of a python script, as that way you'll hit the data source a lot less!
