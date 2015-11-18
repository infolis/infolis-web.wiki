# API calls to algorithms

![api-execute](https://cloud.githubusercontent.com/assets/5199995/11243702/cdc33f1a-8e09-11e5-877c-42fd6651837f.jpg)

All algorithms are [listed in the schema](http://infolis.gesis.org/infolink/schema/Algorithm). They can be called from the [api/execute](http://infolis.gesis.org/infolink/api#!/helper/post_api_execute) endpoint. In this interface you have to input some JSON for the required parameter `execution`. The Model Schema on the right can be useful, but normally only a fraction of the parameters must be specified for a specific algorithm. We show here some examples, how this can to be done. (Note that the example uris might not exist anymore.)

## TextExtractor

The TextExtractor extracts the text as text from the pdf files. It just needs the uri of an [InfolisFile](http://infolis.gesis.org/infolink/schema/InfolisFile) which references the pdf file. Example value for `execution`
```
{
  "algorithm": "io.github.infolis.algorithm.TextExtractor",
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/69de70e0-8d6f-11e5-868b-577996a3fa4b"
  ]
}
```

## PatternApplier

```
{
  "algorithm": "io.github.infolis.algorithm.PatternApplier",
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/03631dd0-8de6-11e5-8a3a-bd26f41067ab"
  ],
  "patterns": [
    "http://infolis.gesis.org/infolink/api/infolisPattern/1cdf46e0-87a0-11e5-8843-4fc67ab473b4"
  ]
}
```

## FrequencyBasedBootrstrapping

```
{
  "algorithm": "io.github.infolis.algorithm.FrequencyBasedBootstrapping",
  "inputFiles": [
    "http://infolis.gesis.org/infolink/api/infolisFile/ac472af0-8df4-11e5-99dc-bdf72f9f3c6f"
  ],
  "searchTerm": "ALLBUS",
  "seeds": [
    "ALLBUS"
  ],
  "maxIterations": 3,
  "reliabilityThreshold": 0
}
```