# Services
This module has some classes for getting data from various services.

## Gravatar
This [class](https://github.com/hermajan/lib/blob/master/src/services/Gravatar.php) is an implementation of getting images from [Gravatar](https://en.gravatar.com/). For example use it like this:
```php
$g = new \Lib\Services\Gravatar("MyEmailAddress@example.com");
$g->createURL(); // returns URL of Gravatar image
$g->createImgTag(); // returns an img tag with Gravatar image
```

## Twitter
This [class](https://github.com/hermajan/lib/blob/master/src/services/Twitter.php) has methods for getting tweets from <a href="https://twitter.com/"><i class="fab fa-twitter" aria-hidden="true"></i> Twitter</a>. For example use it like this:

```php
$t = new \Lib\Services\Twitter();
$t->tweetByID("539790403290271744"); // returns HTML element of tweet specified by ID
$t->tweetByURL("https://twitter.com/jack/status/20"); // returns HTML element of tweet specified by URL
$t->lastTweet("DJohnny"); // returns HTML element of last tweet from specified user
```
