Lisa tasked me with creating a model for storing NYTimes news story headlines and associated metadata, so I figured I'd start brainstorming.

### Sources
Starting off with the NYTimes is a good start, but since a lot of -gate scandals [listed on Wikipedia](http://en.wikipedia.org/wiki/List_of_scandals_with_%22-gate%22_suffix) (not that this is a definitive source) weren't cited in a NYTimes article I've kicked off a search for more resources.

* [NYTimes](http://developer.nytimes.com/docs/read/article_search_api_v2)
* [USA Today](http://developer.usatoday.com)
* [The Guardian](http://open-platform.theguardian.com)
    * it might be interesting to see how scandals proliferate outside the beltway
        * Abu Ghraib
            * [not a U.S. addressed issue until roughly 2 years after initial reports](http://ajrarchive.org/Article.asp?id=3716)
            * while the American media were slow to discover the abuse at Abu Ghraib, a number of news organizations published stories on the mistreatment of American-held prisoners in Afghanistan and Guantanamo Bay as far back as 2002
        * Spy-gate
            * [reports surfaced from AT&T engineers at least 7 years before the Snowden leaks](http://arstechnica.com/uncategorized/2006/04/6585-2/)
            * I remember the news.ycombinator.com community being concerned a decade before


### Querying
An initial thought is potentially querying and storing headlines with '-gate' daily with a scheduled process.