# About
Twitter widget to replace the pretty bad native sitefinity one based on Linq2Twitter.

This widget uses TweepSharp


# Features
* Fully cached (configurable cache) will help prevent throttle limits
* Get home timeline, mentions, single tweet, or usertimeline
* Servicestack Exposed for custom implimentations

# Installation
* Create an app on [twitter](https://developer.twitter.com/en/apps)
* Visit /Sitefinity/Administration/Settings/Advanced/SitefinitySteveMvc
* Click Twitter in the left sidebar
* Add the keys from step 1
* Done, enjoy

# [Servicestack routes](https://github.com/sitefinitysteve/RandomSiteControlsMVC/blob/master/Services/TwitterApiService.cs#L212-L281)
* /RestApi/sfs/twitter/hello
* /RestApi/sfs/twitter/list/home?take=10&format=json
* /RestApi/sfs/twitter/tweet/{id}?format=json
* /RestApi/sfs/twitter/list/retweets?take=10&format=json
* /RestApi/sfs/twitter/list/user/{ScreenName}?take=10&format=json
* /RestApi/sfs/twitter/list/mentions?take=10&format=json

## Live preview
[[https://github.com/sitefinitysteve/RandomSiteControlsMVC/blob/master/MVC/Views/Twitter/Demo/TweetWidget%20-%20Live%20Page.PNG|alt=live]]

## Designtime
[[https://github.com/sitefinitysteve/RandomSiteControlsMVC/blob/master/MVC/Views/Twitter/Demo/TweetWidget%20-%20DesignMode.PNG|alt=design]]