Ground motion models (GMMs) forecast the range of ground motions that may be observed conditioned on the occurrence of various earthquakes. Internally, every earthquake in a `HazardModel` is parameterized as a `GMM_Input`, for which ground motions can be calculated.

### Ground Motion Model File Structure

```XML
<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
<GroundMotionModels>
  <ModelSet maxDistance="150.0">
    <Model name="BA_08" weight="0.3333"/>
    <Model name="CB_08" weight="0.3333"/>
    <Model name="CY_08" weight="0.3334"/>
  </ModelSet>
</GroundMotionModels>
```
Ground motion model files also provide limited support for additional epistemic uncertainty on ground motion ([example](https://github.com/usgs/nshmp-model-cous-2008/blob/master/Western%20US/Fault/gmm.xml)) and will likley support uncertainty on ground motion sigma with the anticipated implementation of [NGA-East](http://peer.berkeley.edu/ngaeast/). The format for these uncertainty models is subject to change at any point in the future.

A second distance cutoff is also supported ([example](https://github.com/usgs/nshmp-model-cous-2014/blob/master/Central%20%26%20Eastern%20US/Fault/gmm.xml)). The models specified at the greater distance must be a subset of the near-distance models, but may have different weights. This feature may be removed in future updates.

The weights in any set of ground motion models need not sum to 1.0, but this may be enforced in the future.

#### Next: [Configuration Files](Configuration)


