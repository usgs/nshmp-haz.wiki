This project loosely adheres to [Google Java Style](https://google.github.io/styleguide/javaguide.html) and is informed by [Effective Java](http://en.wikipedia.org/wiki/Joshua_Bloch#Effective_Java). All source files and documentation are encoded using [UTF-8](https://en.wikipedia.org/?title=UTF-8). Code accordingly.

### Additional formatting guidance

* Line lengths:
    * code = __100__, although shorter lines are always prefereable.
    * comments = __80__, for readability.
* Use of unicode representations of mathematical symbols is encouraged, e.g. `double μ = 0.4;`.
* Static methods of common utilities need not be qualified, e.g.:
    * `java.lang.math`
    * `com.google.common.base.Preconditions`

### Dependencies

The following are required to build and run `nshmp-haz`. Additional testing a code coverage dependencies are listed in the [license](/usgs/nshmp-haz/blob/master/LICENSE.md).

1. [Java 7 JDK](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html) (or higher)
2. [Ant](http://ant.apache.org)
3. [Guava](http://code.google.com/p/guava-libraries/)
4. [Gson](https://code.google.com/p/google-gson/)

### Next: [Functional PSHA](Functional PSHA)