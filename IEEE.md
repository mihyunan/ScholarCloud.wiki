### Introduction
The `db/ieee_api.php` file is responsible for pulling data from the [IEEE API](http://ieeexplore.ieee.org/gateway/).

### API
For php files using `db/ieee_api.php`, only the `get($author, $hc)` function should be used where `$author` is the author and `$hc` is the hit count. The returned value will be an array with the results from the IEEE database.

### Inputs
`db/ieee_api.php` only requires an author's name and hit count where hit count is the maximum amount of results to be returned. The actual number of results will vary from 0 to the hit count value. Currently, `$author` must be part of a last name and cannot be used for keywords.

### Outputs
Although the output can be encoded into JSON format, currently, it returns an array of associative arrays. The JSON format in this document is shown for clarity purposes and should not be modified to encode return values as JSON objects within `db/ieee_api.php`. The associative arrays will contain the following elements:
```
$article_elem["title"] = $title;
$article_elem["authors"] = $authors;
$article_elem["article"] = $pdf;
$article_elem["bibtex"] = $bibtex;
$article_elem["text"] = $abstract;
```

The output in JSON format for a single element will therefore be:
```
{  
	"title":"An Empirical Study of the Energy Consumption of Android Applications",
	"authors":"Ding Li; Shuai Hao; Jiaping Gui; William G. J. Halfond",
	"article":"http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6976078",
	"bibtex":"http://ieeexplore.ieee.org/xpl/downloadCitations?citations-format=citation-only&download-format=download-bibtex&x=0&y=0&recordIds=6976078"
}
```

The output in JSON format for a series of elements will be:
```
[  
	{  
		"title":"Detecting and Localizing Internationalization Presentation Failures in Web Applications",
		"authors":"Abdulmajeed Alameer; Sonal Mahajan; William G. J. Halfond",
		"article":"http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=7515472",
		"bibtex":"http://ieeexplore.ieee.org/xpl/downloadCitations?citations-format=citation-only&download-format=download-bibtex&x=0&y=0&recordIds=7515472"
	},
	{  
		"title":"An Empirical Study of Internationalization Failures in the Web",
		"authors":"Abdulmajeed Alameer; William G. J. Halfond",
		"article":"http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=7816457",
		"bibtex":"http://ieeexplore.ieee.org/xpl/downloadCitations?citations-format=citation-only&download-format=download-bibtex&x=0&y=0&recordIds=7816457"
	},
	{  
		"title":"An Empirical Study of the Energy Consumption of Android Applications",
		"authors":"Ding Li; Shuai Hao; Jiaping Gui; William G. J. Halfond",
		"article":"http://ieeexplore.ieee.org/stamp/stamp.jsp?arnumber=6976078",
		"bibtex":"http://ieeexplore.ieee.org/xpl/downloadCitations?citations-format=citation-only&download-format=download-bibtex&x=0&y=0&recordIds=6976078"
	}
]
```