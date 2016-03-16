To build and run nshmp-haz programs, clone the repository:

```Shell
git clone https://github.com/usgs/nshmp-haz.git
```

and follow the instructions below. The repository is configured as an [Eclipse](http://www.eclipse.org/) project but may also be built and run from the command line. For basic guidance on Java, Git, GitHub, and Eclipse, see [this page](Developer-Basics).

### Building

The following assumes that a Java 7 JDK (or higher) has been installed and the JAVA_HOME, ANT_HOME, and PATH environment variables have been set. [Huh?](Developer-Basics)

To build nshmp-haz, navigate to the root of the repository and issue the following command: `ant`, which automatically reads the `build.xml` file.

This creates a single `dist/nshmp-haz.jar` with no dependencies for use in hazard calculations.

### Computing Hazard
The [HazardCalc](http://usgs.github.io/nshmp-haz/javadoc/index.html?org/opensha2/programs/HazardCalc.html) program computes hazard curves at one or more sites for a variety of intensity measures. Computing hazard curves requires at least 2, and at most 3, arguments. For example:

```Shell
java -cp nshmp-haz.jar org.opensha2.programs.HazardCalc model sites [config]
```

At a minimum, the [source model](Source-Models) and the [site(s)](Sites) at which to perform calculations must be specified. The source model should be specified as a path to a directory or zip file. A single site may specified with a string; multiple sites must be specified using either a comma-delimited or [GeoJSON](http://geojson.org) file. Under the 2-argument scenario, model initialization and calculation configuration settings are drawn from the [configuration](Configuration) file that *must* reside at the root of the model directory. Alternatively, the path to a custom configuration file may also be supplied as a third argument. It can be used to override any calculation settings, but not model initialization settings.

See the [examples](/usgs/nshmp-haz/tree/master/etc/examples) directory for more details.

### Matlab Access

Another convenient way to use the nshmp-haz library is via Matlab. A [sample script](/usgs/nshmp-haz/blob/master/etc/matlab/) contains the necessary instructions.

### Next: [Configuration](Configuration)




