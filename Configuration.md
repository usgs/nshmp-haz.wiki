A `config.json` file resides at the root of every [source model](Source-Models).

This file supplies model initialization and default calculation configuration parameters; see the [examples](/usgs/nshmp-haz/tree/master/etc/examples) directory, or any [USGS model](USGS-models), for examples.

The file must be composed of well-formed [JSON](http://json.org). [Why JSON?](#why-use-json)

### Model Initialization Parameters

Model initialization parameters *must* be supplied; there are no default values. In addition, these parameters may *not* be overridden once a model has been initialized in memory. However, one can configure parts of a model differently, [for example](/usgs/nshmp-model-cous-2014/blob/master/Western%20US/Interface/config.json).

Parameter | Type | Notes |
--------- | ---- | ----- |
__`model`__ |
`.name`               |String  |
`.surfaceSpacing`     |Double  |(in km)
`.ruptureFloating`    |String  |[RuptureFloating](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/eq/fault/surface/RuptureFloating.html)
`.ruptureVariability` |Boolean |
`.pointSourceType`    |String  |[PointSourceType](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/eq/model/PointSourceType.html)
`.areaGridScaling`    |String  |[AreaSource.GridScaling](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/eq/model/AreaSource.GridScaling.html)

### Calculation Configuration Parameters

Calculation configuration parameters are optional (i.e. defaults are used for missing values) and overridable. Please see [building and running](Building-&-Running) for details on how to override a calculation configuration.

Parameter | Type | Default | Notes |
--------- | ---- | ------- | ----- |
__`curve`__ |
`.exceedanceModel`       |String   | `TRUNCATION_UPPER_ONLY`  |[ExceedanceModel](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/calc/ExceedanceModel.html)
`.truncationLevel`       |Double   | `3.0`
`.imts`                  |String[] | `[ PGA, SAOP2, SA1P0 ]`  |[Imt](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/gmm/Imt.html)
`.defaultImls`           |Double[] | `[ 0.0025, 0.0045, 0.0075, 0.0113, 0.0169, 0.0253, 0.0380, 0.0570, 0.0854, 0.128, 0.192, 0.288, 0.432, 0.649, 0.973, 1.46, 2.19, 3.28, 4.92, 7.38 ]`
`.customImls`            |Map<String, Double[]>  | *empty*    |[example](/usgs/nshmp-haz/blob/master/etc/examples/2-custom-config/config.json)
`.gmmUncertainty`        |Boolean  | `false`                  |[:one:](#one-gmmuncertainty)
`.valueType`             |String   | `ANNUAL_RATE`            |[CurveValue](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/calc/CurveValue.html)
__`siteDefaults`__  |
`.vs30`             |Double   | `760.0`          | [Site](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/calc/Site.html)
`.vsInferred`       |Boolean  | `true`           | 
`.z1p0`             |Double   | `null` or `NaN`  | [:two:](#two-z1p0-z2p5)
`.z2p5`             |Double   | `null` or `NaN`  | [:two:](#two-z1p0-z2p5)
__`performance`__   |
`.optimizeGrids`    |Boolean  | `true`      |[:three:](#three-optimizegrids)
`.collapseMfds`     |Boolean  | `true`      |[:four:](#four-collapsemfds)
`.systemPartition`  |Integer  | `1000`      |[:five:](#five-systempartition)
`.threadCount`      |String   | `ALL`       |[ThreadCount](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/calc/ThreadCount.html)
__`output`__        |
`.directory`        |String   | `curves/` (in working directory)
`.curveTypes`       |String[] | `[ TOTAL ]` |[CurveType](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/calc/CurveType.html)
`.flushLimit`       |Integer  | `5`         |[:six:](#six-flushlimit)
__`deagg`__         |Object   |             |[:seven:](#seven-deagg)

###### :one: `gmmUncertainty`

If values for additional epistemic uncertainty on ground motion have been defined, this value en/disables this feature.

###### :two: `z1p0`, `z2p5`

Basin terms may be specified as `null` or `NaN` (both unquoted). `null` is preferred as `NaN` does not conform to the JSON spec. When trying to override default values, however, a `null` term will be ignored whereas `NaN` will override any existing value.

###### :three: `optimizeGrids`

Grid optimizations are currently implemented for any non-fixed strike grid source. For any site, rates across all azimuths are aggregated in tables of distance and magnitude. 

###### :four: `collapseMfds`

Some magnitude-frequency distribution logic-trees can be combined. This is currently always `true`.

###### :five: `systemPartition`

The number of ruptures in a fault-system source to process concurrently.

###### :six: `flushLimit`

The number of results to write at a time. More memory is required for higher limits.

###### :seven: `deagg`

The `deagg` field is mapped to a data container that specifies the following default values:

``` JSON
"deagg": {
    "rMin": 0.0,
    "rMax": 100.0,
    "Δr": 10.0,
    "mMin": 5.0,
    "mMax": 7.0,
    "Δm": 0.1,
    "εMin": -3.0,
    "εMax": 3.0,
    "Δε": 0.5
  }
```

### Why Use JSON?
Whereas sources are defined using XML, configuration files use JSON. Although one or the other formats could be used exclusively, each has unique characteristics and benefits. For instance, for long files, XML is somewhat more readable than JSON. It also permits comments inline, whereas JSON does not. Java  has a built in support for writing highly performant XML parsers, and as there is not a 1:1 relationship between source model XML and resultant Java objects in nshmp-haz, it is a bit easier to work with. XML also permits a formal structure to be imposed, and although XML schema are not presently used, they may be in the future.

JSON, on the other hand, is a very simple data exchange format designed with the web in mind. The values that govern calculation settings are most likely to be exposed via web services and the job of exchanging such data is much more straightforward using a format that maps natively to Javascript objects.

### Next: [Site Specification](Sites)




