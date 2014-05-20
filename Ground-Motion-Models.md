Ground motion models (GMMs) forecast the range of ground motions that may be observed conditioned on the occurrence of various earthquakes. Internally, every earthquake in a `Forecast` is parameterized as a `GMM_Source`, for which ground motions can be calculated. See the source [javadocs](http://pmpowers-usgs.github.io/nshmp-sha/docs/) for implementation details.

### Ground Motion Model File Structure
Like source models, GMMs are described in a simple `gmm.xml` file. As noted in the [Earthquake Source Models](Earthquake-Source-Models) section, every _source type_ folder will have a `gmm.xml` file which will be paired with the sources therein. The `maxDistance` attribute specifies the maximum distance for which hazard should be calculated using the supplied model set. Although most sources will be paired with one set of GMMs, to accomodate reweightings or distance applicability limits, additional model sets may be included, as in the example below. Note that GMM weights must sum to 1.

```XML
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<GroundMotionModels>
  <ModelSet maxDistance="150.0">
    <Model name="BA_08" weight="0.3333"/>
    <Model name="CB_08" weight="0.3333"/>
    <Model name="CY_08" weight="0.3334"/>
  </ModelSet>
  <ModelSet maxDistance="300.0">
    <Model name="BA_08" weight="0.5"/>
    <Model name="CB_08" weight="0.5"/>
  </ModelSet>
</GroundMotionModels>
```
### Matlab Access
One convenient way to access the models outside this platform is via Matlab. A [sample script](/pmpowers-usgs/nshmp-sha/blob/master/etc/matlab/gmmExample.m) contains all the necessary instruction to get started.

