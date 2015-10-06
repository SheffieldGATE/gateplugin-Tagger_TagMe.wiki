# Tagger_TagMe

A processing resource that annotates documents using the 
<a href="http://tagme.di.unipi.it/tagme_help.html">TagMe Service</a>.

The PR does not have any init parameters.

## Runtime Parameters ##

* `apiKey` (String, required, no default): the service key that must be provided so the service can be used
* `containingAnnotationType` (String, optional, no default): if this is provided, then only text within annotations of that type from the `inputAnnotationSet` are annotated. The service will be invoked for each containing annotation. These annotations should not overlap or duplicate output annotations may be created.
* `epsilon` (Double, required, default=0.3): the epsilon parameter to send to the service, this balances the influence if context and commonness
* `inputAnnotationSet` (String, optional, default is empty): this is only relevant if the `containingAnnotationType` parameter is provided. In that case it specifies the set that contains the containing annotations, if left blank the default annotation set is used.
* `isTweet` (Boolean, required, default=false): the value of the `tweet` parameter to be used for the service.
* `languageCode` (String, required, default=en): the two-letter language code of the language to use. Currently only `en` and `it` are supported.
* `minRho` (Double, optional, default=0.0): the service returns a `rho`-value for all responses and this parameter can be used to only create annotations for responses where the rho value is equal or higher than the specified value
* `outputAnnotationSet` (String, optional, no default): the name of the annotation set in which to create the annotations, if not specified the default annotation set is used
* `outputAnnotationType` (String, required, default=Lookup): the type of the annotations to create 
* `tagMeServiceUrl` (URL, required, default=http://tagme.di.unipi.it/tag): the URL where the service is available

## Service invocation details 

The following service parameters are always set in the same way:
* `long_text`: 0
* `include_abstracts`: false
* `include_categories`: false
* `include_all_spots`: false
