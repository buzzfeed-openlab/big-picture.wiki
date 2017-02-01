# Guide: Harvesting social data

At present, most journalists treat social sources like they would any other — individual anecdotes and single points of contact. But to do so with a handful of tweets and Instagram posts is to ignore the potential of hundreds of millions of others.

Many stories lay dormant in the vast amounts of data produced by everyday consumers. Here's a guide and tool box that may help you. 

## What you can harvest


### Dissecting a data point

### Looking at data around lists, groups and pages 


## Ethical Issues


## Technology 

### Scraping the web

(To come soon)

### Using APIs

1. Start by getting developer oauth credentials from Twitter: [https://apps.twitter.com/] (https://apps.twitter.com/)
If you don’t already have Python installed, start by getting [Python up and running](http://docs.python-guide.org/en/latest/starting/installation/).
2. Also, if you don’t already have a favorite package manager, you should also make sure you have pip.
3. Install tweepy: `pip install tweepy`
4. Copy tweet_dumper.py to wherever you keep your scripts. Edit it to include your developer oauth credentials at the top and the username you want to scrape at the bottom. (Thank you to Quartz Things reporter David Yanofsky for the original script.)
5. Run it with run `python scrapername.py` to generate a csv of tweets.