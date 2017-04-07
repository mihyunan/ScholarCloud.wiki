### search.html
This file is responsible for having a search bar and generating a word cloud. The only php file this web page interacts with is the `db/search.php` file that is a wrapper file for the two database files we have (`db/ieee_api.php` and `db/ACM_Parser.php`).

### wordfreq
Once the user submits a search, a jQuery will call `db/search.php` to get information required to generate a word cloud. The text for each article is concatenated into one large string and passed to the `include/wordfreq.js` that will count the frequency for all words of a given string. The format for wordfreq is as follows: `[['foo', 12], ['bar', 6]]`. More information can be read [here](https://github.com/timdream/wordfreq).

### wordcloud2
The word cloud's scaling is a bit odd. To modify the word cloud text's scaling see the `weightFactor` attribute. `weightFactor` defines how much to multiple the text on the wordcloud by. I tried to scale it with the size of the wordcloud.

### document.title
For blackbox testing, it is significantly easier if there is a predicable title for any particular stage the wordcloud is in. For example, upon visiting the website, the title may be "Scholar Cloud". Upon searching for an artist, it may be "Scholar Cloud - <artist>". The `behat` polls for these title changes to know whether or not the page fully loaded. Do not remove this feature if you plan on modifying it in some way.