


![api-execute](https://cloud.githubusercontent.com/assets/5199995/11243702/cdc33f1a-8e09-11e5-877c-42fd6651837f.jpg)

All algorithms are [listed in the schema](http://infolis.gesis.org/infolink/schema/algorithm). They can be called from the [api/execute](http://infolis.gesis.org/infolink/api#!/helper/post_api_execute) endpoint. In this interface you have to input some JSON for the required parameter `execution`. The Model Schema on the right can be useful, but normally only a fraction of the parameters must be specified for a specific algorithm. We show here some examples how this can to be done. (Note that the example URIs might not exist anymore.)

* [Utility: Assigning Tags](#assigning-tags)
* [TextExtractor](#textextractor)
* [BibliographyExtractor](#bibliographyextractor)
* [LuceneSearcher](#lucenesearcher)
* [InfolisPatternSearcher](#infolispatternsearcher)
* [SearchPatternsAndCreateLinks](#searchpatternsandcreatelinks)
* [FrequencyBasedBootstrapping](#frequencybasedbootstrapping)
* [ReliabilityBasedBootstrapping](#reliabilitybasedbootstrapping)
* [DoiExtractor](#doiextractor)
* [SearchDoisAndCreateLinks](#searchdoisandcreatelinks)
* [Utility: Using Tags](#using-tags)
* [TagSearcher](#tagsearcher)



## Assigning Tags
For each call, you can specify a set of tags to assign to all database entries resulting from this call. These tags can later be used to select [InfolisFile](http://infolis.gesis.org/infolink/schema/InfolisFile)s or [InfolisPattern](http://infolis.gesis.org/infolink/schema/InfolisPattern)s. You should always specify tags when posting an execution. Pleaser refer to our [best practices for using tags](https://github.com/infolis/infolis-web/wiki/Best-practices-for-using-tags). Simply add a line specifying a list of tags to the json call:
```js
{
  ...
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  ...
}
```

## TextExtractor

The TextExtractor extracts text from pdf files. It needs a list of [InfolisFile URIs](http://infolis.gesis.org/infolink/api/infolisFile) which reference the pdf files. Example value for `execution`

```js
{
  "algorithm": "io.github.infolis.algorithm.TextExtractor",
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/69de70e0-8d6f-11e5-868b-577996a3fa4b"
  ]
}
```

If you like to remove the bibliography sections during text extraction, you can add the "removeBib" property (see also: [BibliographyExtractor](#bibliographyextractor)). This can improve the performance of the Bootstrapping learning algorithms.

```js
{
  "algorithm": "io.github.infolis.algorithm.TextExtractor",
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/69de70e0-8d6f-11e5-868b-577996a3fa4b"
  ],
  "removeBib": "true"
}
```

## BibliographyExtractor

The BibliographyExtractor can also be applied on existing text files. It needs a list of [InfolisFile URIs](http://infolis.gesis.org/infolink/api/infolisFile) referencing the input text files. It will try to remove the bibliographies and create new text files. Please note that BibliographyExtractor uses a heuristic to identify bibliography sections and may occasionally remove too little or too much text.

```js
{
  "algorithm": "io.github.infolis.algorithm.BibliographyExtractor",
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/0160df00-8e03-11e5-a685-9558fb1aafbd"
  ]
}
```

## LuceneSearcher
LuceneSearcher searches for lucene queries specified in the luceneQuery field of [InfolisPattern](http://infolis.gesis.org/infolink/api/infolisPattern)s in input text files. It outputs a list of [TextualReference](http://infolis.gesis.org/infolink/api/textualReference)s. 
```js
{
  "algorithm": "io.github.infolis.algorithm.LuceneSearcher",
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/ac472af0-8df4-11e5-99dc-bdf72f9f3c6f"
  ],
  "patterns": [
    "http://infolis.gesis.org/infolink/api/infolisPattern/c7ae8850-2be8-11e6-99d2-9f0b0e882f15"
  ]
}
```


## InfolisPatternSearcher
InfolisPatternSearcher can be used to search for [InfolisPattern](http://infolis.gesis.org/infolink/api/infolisPattern)s in input text files. It outputs a list of [TextualReference](http://infolis.gesis.org/infolink/api/textualReference)s and uses both the luceneQuery and patternRegex fields.

```js
{
  "algorithm": "io.github.infolis.algorithm.InfolisPatternSearcher",
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/ac472af0-8df4-11e5-99dc-bdf72f9f3c6f"
  ],
  "infolisPatternTags": [
    "ssoar", "en"
  ]
}
```

## SearchPatternsAndCreateLinks

This algorithm searches selected [InfolisPattern](http://infolis.gesis.org/infolink/api/infolisPattern)s in given inputFiles to extract [TextualReference](http://infolis.gesis.org/infolink/api/textualReference)s. In a second step, these references are mapped to datasets and a list of [EntityLink](http://infolis.gesis.org/infolink/api/entityLink)s is returned. It requires a list of [InfolisFile URIs](http://infolis.gesis.org/infolink/api/infolisFile) as inputFiles, a list of [InfolisPattern URIs](http://infolis.gesis.org/infolink/api/infolisPattern) and a list of [queryServiceClasses](http://infolis.gesis.org/infolink/schema/queryServiceClasses). Currently, each [TextualReference](http://infolis.gesis.org/infolink/api/textualReference) is either mapped to precisely one dataset being the top-ranked candidate returned by the queried repository (when BestMatchLinker is used) or to all fitting datasets in the queried repository (when MultiMatchesLinker is used). In the near future, we will enhance this approach by [linking to entities in a research data ontology](http://infolis.github.io/goals/).

```js
{
  "algorithm": "io.github.infolis.algorithm.SearchPatternsAndCreateLinks",
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/ac472af0-8df4-11e5-99dc-bdf72f9f3c6f"
  ],
  "patterns": [
    "http://infolis.gesis.org/infolink/api/infolisPattern/c7ae8850-2be8-11e6-99d2-9f0b0e882f15"
  ],
  "queryServiceClasses": [
    "io.github.infolis.infolink.querying.DaraHTMLQueryService"
  ],
  "searchResultLinkerClass": "io.github.infolis.algorithm.BestMatchLinker"
}
```



## FrequencyBasedBootstrapping
This algorithm requires a set of inputFiles, a set of seeds to learn patterns on the data and the information, whether the input files have to be tokenized prior to execution (they have to be tokenized unless the input files already are in tokenized form). The fields `maxIterations`, `upperCaseConstraint`, `bootstrapStrategy`, `removeBib`, `tokenizeNLs` and `ptb3Escaping` are optional. If not specified, default values will be used. 

```js
{
  "algorithm": "io.github.infolis.algorithm.FrequencyBasedBootstrapping",
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/ac472af0-8df4-11e5-99dc-bdf72f9f3c6f"
  ],
  "seeds": [
    "ALLBUS"
  ],
  "tokenize": true,
  "tokenizeNLs": false,
  "ptb3Escaping": true,
  "bootstrapStrategy":"mergeAll",
  "upperCaseConstraint":"true",
  "maxIterations": 5,
  "removeBib":"true",
  "reliabilityThreshold": 0.6
}
```

`seeds`: names of dataset titles that are likely to occur in the input documents

`upperCaseConstraint`: if set to _true_, references are only accepted if they contain at least one upper-case character. Recommended: `true`

`bootstrapStrategy`: Strategy for inducing patterns. Possible values: `mergeAll`, `mergeCurrent`, `mergeNew`, `separate`. Recommended: `mergeAll`

`maxIterations`: maximum number of iterations for the algorithm. Recommended: `5`

`removeBib`: if set to true, bibliography sections will be removed from the input files. Recommended: `true`

`reliabilityThreshold`: threshold for accepting new patterns. Recommended: `0.6`

.............
...........


### ReliabilityBasedBootstrapping
This algorithm is called just like the FrequencyBasedBootstrapping algorithm. Only the values for `algorithm` and `bootstrapStrategy` have to be changed. 

```js
{
  "algorithm": "io.github.infolis.algorithm.ReliabilityBasedBootstrapping",
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/ac472af0-8df4-11e5-99dc-bdf72f9f3c6f"
  ],
  "seeds": [
    "ALLBUS"
  ],
  "tokenize": true,
  "tokenizeNLs": false,
  "ptb3Escaping": true,
  "bootstrapStrategy":"reliability",
  "upperCaseConstraint":"false",
  "maxIterations": 2,
  "removeBib":"true",
  "reliabilityThreshold": 0.0
}
```

## DoiExtractor
This algorithm detects DOIs in texts and returns them as [TextualReference](http://infolis.gesis.org/infolink/api/textualReference)s.

```js
{
    "algorithm":"io.github.infolis.algorithm.DoiExtractor",
    "inputFiles": [
      "http://infolis.gesis.org/infolink/api/infolisFile/5330f700-8eb9-11e5-9210-d725aa06fef6"
    ]
}
```

## SearchDoisAndCreateLinks
This algorithm detects DOIs in texts and links them to datasets in the repositories queried by the given queryServiceClasses.

```js
{
    "algorithm":"io.github.infolis.algorithm.SearchDoisAndCreateLinks",
    "inputFiles": [
      "http://infolis.gesis.org/infolink/api/infolisFile/f4d84380-3213-11e6-a79d-fd4261354fe5"
    ],
    "queryServiceClasses": [
      "io.github.infolis.infolink.querying.DaraHTMLQueryService"
    ]
}
```

## Using Tags
Whenever a list of uris of [InfolisFile](http://infolis.gesis.org/infolink/schema/InfolisFile), [Entity](http://infolis.gesis.org/infolink/schema/Entity)  or [InfolisPattern](http://infolis.gesis.org/infolink/schema/InfolisPattern) instances is required as parameter, you may alternatively specify `infolisFileTags`, `infolisEntityTags` or `infolisPatternTags` listing their tags. This will fill in the uris of all corresponding items in the database having each of the specified tags. 

Selecting [InfolisPattern](http://infolis.gesis.org/infolink/schema/InfolisPattern)s:
```js
{
  "algorithm": "io.github.infolis.algorithm.InfolisPatternSearcher",
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/03631dd0-8de6-11e5-8a3a-bd26f41067ab"
  ],
  "infolisPatternTags": [
    "tag1",
    "tag2"
  ],
  "queryServiceClasses": [
    "io.github.infolis.infolink.querying.DaraHTMLQueryService"
  ]
}
```

Selecting [InfolisFile](http://infolis.gesis.org/infolink/schema/InfolisFile)s:
```js
{
  "algorithm": "io.github.infolis.algorithm.BibliographyExtractor",
  "infolisFileTags": ["tag1"]
}
```
The resulting execution will be linked directly to the corresponding patterns or infolis files.

## TagSearcher
To find InfolisFiles or InfolisPatterns having specific tags without linking them to an execution, you can call the TagSearcher algorithm.

```js
{
  "algorithm": "io.github.infolis.algorithm.TagSearcher",
  "infolisPatternTags": ["needle"]
}
```
