To build and run nshmp-haz programs, clone the repository:
```bash
git clone https://github.com/pmpowers-usgs/nshmp-haz.git
```
and follow the instructions below. The repository is configured as an [Eclipse](http://www.eclipse.org/) project but may also be built and run from the command line. For basic guidance on Java, Git, GitHub, and Eclipse, see [this page](Developer-Basics).

#### Building
The following assumes that a Java 7 JDK (or higher) has been installed and the JAVA_HOME, ANT_HOME, and PATH environment variables have been set. [Huh?](Developer-Basics)

To build nshmp-haz, navigate to the root of the repository and issue the following command:

```bash
java -cp "lib/*" org.apache.tools.ant.Main
```

This creates a single `dist/nshmp-haz.jar` with no dependencies for use in hazard calculations.

#### Hazard Curves
The [HazardCurve](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/programs/HazardCurve.html) program can be used to compute hazard curves at one or more sites for a variety of periods. Computing hazard curves requires at least 1, and at most 3, arguments. For example:

```bash
java -cp nshmp-haz.jar org.opensha2.programs.HazardCurve model [config [sites]]
```

At a minimum, the path to a [source model](Source-Models) zip file or directory must be specified. If only a model is supplied, model initialization and calculation configuration settings are drawn from the [configuration file](Configuration) that *must* reside at the root of the model directory. 

Alternatively, the path to a configuration file may also be supplied. It can be used to override any calculation settings, but not model initialization settings. A configuration file, whether included with a model or supplied independently, is assumed to contain the sites of interest for a calculation.

For long lists of sites, it may be easier to supply a third argument: the path to a comma-delimited file of site data. See the [examples](/usgs/nshmp-haz/tree/master/etc/examples) directory for more details.

#### Matlab Access
One convenient way to access the models outside this platform is via Matlab. A [sample script](/pmpowers-usgs/nshmp-haz/blob/master/etc/matlab/gmmExample.m) contains all the necessary instruction to get started.




