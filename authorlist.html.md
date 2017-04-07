### authorlist.html
This web page is responsible for displaying the list of articles that contain a word clicked from the wordcloud on the `search.html` page.

### Word Frequency
To detect if a particular word is in the wordcloud, we use the same algorithm from the wordfreq to make both counts consistent. This should get rid of any case sensitive or other formatting issues.

### open_url(url)
The `open_url(url)` function is used to open URLs on a new tab instead of taking over the child iframe.

### Article List
Data is pulled from `localStorage` and javascript is used to dynamically add articles that contain the word clicked on the wordcloud. The `onclick` attribute is defined in order to allow users to click on a particular element in the table (e.g. click to view bibtext).