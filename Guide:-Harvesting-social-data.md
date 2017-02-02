At present, most journalists treat social sources like they would any other — individual anecdotes and single points of contact. But to do so with a handful of tweets and Instagram posts is to ignore the potential of hundreds of millions of others.

Many stories lay dormant in the vast amounts of data produced by everyday consumers. Here's a guide and tool box that may help you. 

## How to get the data

### What data you can get with the scripts from the Open Lab

This is a growing list of scripts we've put together to make social scraping easier. 

* [tweet_dumper.py](https://github.com/buzzfeed-openlab/big-picture/blob/master/scripts/tweet_dumper.py): Up to 3200 tweets from an individual account (includes tweet id, time stamp, location, text, retweet count, favorite count (though the favorite count is inaccurate for retweets), whether something was a manual retweet, how it was tweeted (tweetdek, android, etc.)).
* [twitter_bio_info_compiler.py](https://github.com/buzzfeed-openlab/big-picture/blob/master/scripts/twitter_bio_info_compiler.py): Twitter user bios (name, display name, bio, followers count (at time of scraping),  following count (at time of scraping), when the account was created, location given in the bio)
* [twitter_searcher.py](https://github.com/buzzfeed-openlab/big-picture/blob/master/scripts/twitter_searcher.py): You can search Twitter via its search API going back 7 days and grab tweets (id, author name, timestamp when it was created, favorites (again, unreliable), retweets, text)

### Using Twitter's API

#### Setup to tap into the Twitter API
1. Start by getting developer oauth credentials from Twitter: [https://apps.twitter.com/] (https://apps.twitter.com/)
If you don’t already have Python installed, start by getting [Python up and running](http://docs.python-guide.org/en/latest/starting/installation/).
2. Also, if you don’t already have a favorite package manager, [you should also make sure you have](https://pip.pypa.io/en/stable/installing/) `pip`.
3. Install tweepy: `pip install tweepy`

#### How to run each script
1. Copy the script you want to use to wherever you keep your scripts and fill in your credentials.
![](https://github.com/buzzfeed-openlab/big-picture/blob/master/assets/oauth-credentials.png)
2. Follow the instructions in the comments to customize the script to your needs. 
3. Run it with run `python scriptname.py` to generate a csv of tweets.

## What stories you can tell

More soon..!