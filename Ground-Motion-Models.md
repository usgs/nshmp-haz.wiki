Ground motion models (GMMs) forecast the range of ground motions that might occur conditioned on the occurrence of various earthquakes. Internally, every earthquake in a `Forecast` is parameterized as a `GMM_Source`, for which ground motions can be calculated. See the source [javadocs](http://pmpowers-usgs.github.io/nshmp-sha/docs/) for implementation details.


### Matlab Access
One convenient way to access the models outside this platform is via Matlab. A [sample script](/pmpowers-usgs/nshmp-sha/blob/master/etc/matlab/gmmExample.m) contains all the necessary instruction to get started.

### Ground Motion Model File Structure
Like source models, the corresponding ground motion models are described in a simple `gmm.xml` file.  frmat are that are to be paired with various source models in hazard calculations a
