A `config.json` file resides at the root of every [source model](Source-Models).

This file supplies model initialization and default calculation configuration data; see the [examples directory](https://github.com/pmpowers-usgs/nshmp-haz/tree/master/etc/examples), or any [USGS generated model](https://github.com/pmpowers-usgs/nshmp-model-cous-2008), for examples. THe file must consist of well-formed [JSON](http://json.org).

### Model Initialization Parameters

Parameter | Type | See
--------- | ---- | ---
`name`               |String  
`surfaceSpacing`     |Double 
`ruptureFloating`    |String  |[RuptureFloating](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/eq/fault/surface/RuptureFloating.html)
`ruptureVariability` |Boolean
`pointSourceType`    |String  |[PointSourceType](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/eq/model/PointSourceType.html)
`areaGridScaling`    |String  |[AreaSource.GridScaling](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/eq/model/AreaSource.GridScaling.html)

### Calculation Configuration Parameters

Parameter | Type | See |
--------- | ---- | ---
`exceedanceModel`   |String   |[ExceedanceModel](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/calc/ExceedanceModel.html)
`truncationLevel`   |Double
`imts`  |Boolean
`defaultImls`     |String   |[PointSourceType](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/eq/model/PointSourceType.html)
`customImls`  |Boolean
`deagg`     |String   |[AreaSource.GridScaling](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/eq/model/AreaSource.GridScaling.html)
`sites`    |


