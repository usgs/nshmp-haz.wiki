To build and run nshmp-haz programs, clone the repository:
```bash
git clone https://github.com/pmpowers-usgs/nshmp-haz.git
```
and follow the instructions below. The repository is configured as an [Eclipse](http://www.eclipse.org/) project. See [this page](Developer-Basics) for basic guidance on Java, Git, GitHub, and Eclipse.

#### Building
The following assumes that a Java 7 JDK (or higher) has been installed and the JAVA_HOME environment variable has been set. [Huh?](Developer-Basics)

To build nshmp-haz, navigate to the root of the repository and issue the following command:

```bash
java -cp "lib/*" org.apache.tools.ant.Main
```

This creates a single `dist/nshmp-haz.jar` with no dependencies for use in hazard calculations.

#### Hazard Curves
The [HazardCurve](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha/programs/HazardCurve.html) program can be used to compute hazard curves at one or more sites for a variety of periods. Computing hazard curves requires at least 1, and at most 3, arguments. For example:

```bash
java -cp nshmp-haz.jar org.opensha.programs.HazardCurve model [config [sites]]
```

At a minimum, the path to a [source model](Source-Models) zip file or directory must be specified. If only a model is supplied, model initialization and calculation configuration settings are drawn from the [configuration file](Configuration) that *must* reside at the root of the model directory. 

Alternatively, the path to a [configuration file](Configuration) may also be supplied. It may be used to override any calculation settings, but not any model initialization settings.

A configuration file, whether included with a model or supplied independently, is assumed to contain the sites of interest for a calculation. For long lists of sites, it may be easier to supply a third argument: the path to a comma-delimited file of site data. The [example sites file](/pmpowers-usgs/nshmp-haz/tree/etc/examples) details the expected format. Under all approaches, if the name of a site is supplied, it will be included in the first column of any results that get created.




