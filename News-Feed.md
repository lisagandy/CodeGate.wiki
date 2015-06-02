Lisa tasked me with creating a model for storing NYTimes news story headlines and associated metadata, so I figured I'd start brainstorming.

### Sources
Starting off with the NYTimes is a good start, but since a lot of -gate scandals [listed on Wikipedia](http://en.wikipedia.org/wiki/List_of_scandals_with_%22-gate%22_suffix) (not that this is a definitive source) weren't cited in a NYTimes article I've kicked off a search for more resources.

* [NYTimes](http://developer.nytimes.com/docs/read/article_search_api_v2)
* [USA Today](http://developer.usatoday.com)
* [The Guardian](http://open-platform.theguardian.com)


### Querying
An initial thought is potentially querying and storing headlines with '-gate' daily with a scheduled process.

* [Django-CronTab](https://github.com/kraiz/django-crontab)
    * minimalist Django Job Scheduling App
    * decent documentation