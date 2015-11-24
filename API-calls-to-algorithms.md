


![api-execute](https://cloud.githubusercontent.com/assets/5199995/11243702/cdc33f1a-8e09-11e5-877c-42fd6651837f.jpg)

All algorithms are [listed in the schema](http://infolis.gesis.org/infolink/schema/algorithm). They can be called from the [api/execute](http://infolis.gesis.org/infolink/api#!/helper/post_api_execute) endpoint. In this interface you have to input some JSON for the required parameter `execution`. The Model Schema on the right can be useful, but normally only a fraction of the parameters must be specified for a specific algorithm. We show here some examples how this can to be done. (Note that the example URIs might not exist anymore.)

* [Utility: Assigning Tags](#assigning-tags)
* [TextExtractor](#textextractor)
* [BibliographyExtractor](#bibliographyextractor)
* [SearchTermPosition](#searchtermposition)
* [RegexSearcher](#regexsearcher)
* [PatternApplier](#patternapplier)
* [ApplyPatternAndResolve](#applypatternandresolve)
* [FrequencyBasedBootstrapping](#frequencybasedbootstrapping)
* [Utility: Using Tags](#using-tags)
* [TagResolver](#tagresolver)



## Assigning Tags
For each call, you can specify a set of tags to assign to all database entries resulting from this call. These tags can later be used to select [InfolisFile](http://infolis.gesis.org/infolink/schema/InfolisFile)s or [InfolisPattern](http://infolis.gesis.org/infolink/schema/InfolisPattern)s. You should always specify tags when posting an execution. To do so, simply add a line specifying a list of tags to the json call:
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
  ],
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

## SearchTermPosition
SearchTermPosition searches for *searchQuery* in all *inputFiles* and stores a list of all documents containing the query in *matchingFilenames*.

```js
{
  "algorithm": "io.github.infolis.algorithm.SearchTermPosition",
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/b6453b30-90bc-11e5-a0e4-eb7dca62b932"
  ],
  "searchQuery": "ALLBUS"
}
```

## RegexSearcher
RegexSearcher can be used to search for [InfolisPattern](http://infolis.gesis.org/infolink/api/infolisPattern)s in input text files. It outputs a list of [TextualReference](http://infolis.gesis.org/infolink/api/textualReference)s. It only uses the patternRegex field of an [InfolisPattern URIs](http://infolis.gesis.org/infolink/api/infolisPattern).

```js
{
  "algorithm": "io.github.infolis.algorithm.RegexSearcher",
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/b6453b30-90bc-11e5-a0e4-eb7dca62b932"
  ],
  "patterns": [
    "http://infolis.gesis.org/infolink/api/infolisPattern/73a9ca20-9170-11e5-b766-79e24814c4c9"
  ]
}
```

## PatternApplier

PatternApplier is the optimized version of RegexSearcher. It uses a lucene index and the luceneQuery property of [InfolisPattern](http://infolis.gesis.org/infolink/api/infolisPattern)s to make a pre-selection of documents and then applies the RegexSearcher on them. 

```js
{
  "algorithm": "io.github.infolis.algorithm.PatternApplier",
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/b6453b30-90bc-11e5-a0e4-eb7dca62b932"
  ],
  "patterns": [
    "http://infolis.gesis.org/infolink/api/infolisPattern/73a9ca20-9170-11e5-b766-79e24814c4c9"
  ]
}
```

## ApplyPatternAndResolve

This algorithm applies selected [InfolisPattern](http://infolis.gesis.org/infolink/api/infolisPattern)s on given inputFiles to extract [TextualReference](http://infolis.gesis.org/infolink/api/textualReference)s. In a second step, these references are mapped to datasets and a list of [EntityLink](http://infolis.gesis.org/infolink/api/entityLink)s is returned. It requires a list of [InfolisFile URIs](http://infolis.gesis.org/infolink/api/infolisFile) as inputFiles, a list of [InfolisPattern URIs](http://infolis.gesis.org/infolink/api/infolisPattern) and a list of [queryServiceClasses](http://infolis.gesis.org/infolink/schema/queryServiceClasses). Currently, each [TextualReference](http://infolis.gesis.org/infolink/api/textualReference) is mapped to precisely one dataset being the top-ranked candidate returned by the queried repository. In the near future, we will enhance this approach by [linking to entities in a research data ontology](http://infolis.github.io/goals/).

```js
{
  "algorithm": "io.github.infolis.algorithm.ApplyPatternAndResolve",
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/b3ce30f0-8f6d-11e5-8f69-051f8d3dc8ce"
  ],
  "patterns": [
    "http://infolis.gesis.org/infolink/api/infolisPattern/d2ec7fc0-8f48-11e5-9bfb-37e8acc5d407"
  ],
  "queryServiceClasses": [
    "io.github.infolis.resolve.DaraHTMLQueryService"
  ]
}

```

Alternatively, you can use a list of [queryService](http://infolis.gesis.org/infolink/api/queryService) URIs instead of the QueryServiceClasses, which you can for example create by [POST api/queryService](http://infolis.gesis.org/infolink/api#!/rest-ld-queryService/post_api_queryService)

```js
{
  "algorithm": "io.github.infolis.algorithm.ApplyPatternAndResolve",
  "tags": [
    "socialScience", "ssoar", "en"
  ],
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/03631dd0-8de6-11e5-8a3a-bd26f41067ab"
  ],
  "patterns": [
    "http://infolis.gesis.org/infolink/api/infolisPattern/ebc25f00-910b-11e5-93cc-8fd4c6a22003"
  ],
  "queryServices": [
    "http://infolis.gesis.org/infolink/api/queryService/5ef0fd00-9149-11e5-8932-2965e57e493a"
  ]
}
```

## FrequencyBasedBootstrapping
This algorithm requires a set of inputFiles and a set of seeds to learn patterns on the data. The fields `maxIterations`, `upperCaseConstraint`, `bootstrapStrategy` and `removeBib` or optional. If not specified, default values will be used. 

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


## Using Tags
Whenever a list of uris of [InfolisFile](http://infolis.gesis.org/infolink/schema/InfolisFile), [Entity](http://infolis.gesis.org/infolink/schema/Entity)  or [InfolisPattern](http://infolis.gesis.org/infolink/schema/InfolisPattern) instances is required as parameter, you may alternatively specify `infolisFileTags`, `infolisEntityTags` or `infolisPatternTags` listing their tags. This will fill in the uris of all corresponding items in the database having either of the specified tags. 

Selecting [InfolisPattern](http://infolis.gesis.org/infolink/schema/InfolisPattern)s:
```js
{
  "algorithm": "io.github.infolis.algorithm.ApplyPatternAndResolve",
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/03631dd0-8de6-11e5-8a3a-bd26f41067ab"
  ],
  "infolisPatternTags": [
    "tag1",
    "tag2"
  ],
  "queryServiceClasses": [
    "io.github.infolis.resolve.DaraSolrQueryService"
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

## TagResolver
To find InfolisFiles or InfolisPatterns having specific tags without linking them to an execution, you can call the TagResolver algorithm.

```js
{
  "algorithm": "io.github.infolis.algorithm.TagResolver",
  "infolisPatternTags": ["needle"]
}
```
