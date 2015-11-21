It is possible to use filters in all GET calls of the API. It is possible to directly use this in calls, e.g. http://infolis.gesis.org/infolink/api/infolisFile?q=tags%3Afirst . You can use any (string) property of the object for filtering. Thus, you can also filter out the `infolisFile`s according to a given `fileName`, `md5` value, `fileStatus` or `mediaType`.

Alternatively, you can also use filtering in the graphical swagger interface, e.g. for [GET api/textualReference](http://infolis.gesis.org/infolink/api#!/rest-ld-textualReference/get_api_textualReference) filtering by `term:ALLBUS`:

![filtering](https://cloud.githubusercontent.com/assets/5199995/11318612/13e73116-905a-11e5-8f1a-ff407f0b3b1f.jpg)

Two or more filters can be applied by seperating them with commas. For example in [api/infolisFile](http://infolis.gesis.org/infolink/api#!/rest-ld-infolisFile/get_api_infolisFile) the filter `mediaType:application/pdf,fileStatus:AVAILABLE` will result in the references to all pdf files which are currently available in the datastore.

_Important_: Avoid any additional whitespaces or quotation marks!
