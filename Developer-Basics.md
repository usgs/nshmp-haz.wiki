The following provides basic guidance on how to set up command-line use of nshmp-haz.

### What are Git and GitHub?

* __Git__ is a distributed version control system ([more](https://git-scm.com)).
* __GitHub__ is a public hosting service that facilitates sharing and collaborative development of code and provides a home on the web for documentation and other project resources ([more](https://help.github.com/categories/bootcamp/)).
* Git repositories may be created anywhere on your system. Git repositories may be created locally and pushed to Github for sharing, or they may be created on GitHub and pulled down to your local system for editing.

### Required Software

* Java 8 JDK: [Oracle](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html) or [OpenJDK] (http://openjdk.java.net/install/)
* [Git](https://git-scm.com/downloads)
    - Git is included in the macOS [developer tools](https://developer.apple.com/xcode/).
    - Windows users may want to consider [Git for Windows](https://git-for-windows.github.io) or [GitHub Desktop](https://desktop.github.com), both of which include a linux-like terminal (Git BASH) in which subsequent commands listed here will work.
 
Other dependencies are managed with [Gradle](https://gradle.org/), which does not require a separate installation. Gradle is clever about finding Java, but some users may have to explicitly define a `JAVA_HOME` environment variable. For example, on Unix-like systems with `bash` as the default shell, one would add the following to `~/.bash_profile`:

```bash
# macOS
export JAVA_HOME="$(/usr/libexec/java_home -v 1.8)"
# Linux
export JAVA_HOME=/usr/lib/jvm/jdk1.8.0_144
```

On Windows systems, environment variables are set through the `System Properties > Advanced > Environment Variables...` control panel. Depending on where Java and Ant are installed, the environment variable values might be:

```bash
JAVA_HOME     C:\Program Files\Java\jdk1.8.0_144
```

### Set Up Git

Follow the instructions on [GitHub](https://help.github.com/articles/set-up-git). Some users may find it easier to use [Git for Windows](https://git-for-windows.github.io) or [GitHub Desktop](https://desktop.github.com), respectively. This installs the components your system requires along with a helpful desktop application for managing communication between local repositories and GitHub, and viewing file diffs as you make changes. Launch the application and perform any configuration steps, using your GitHub username and email address.

### Get the Code
```bash
cd /directory/for/code
git clone https://github.com/usgs/nshmp-haz.git
```

### Eclipse Integration (Optional)

Eclipse provides automatic compilation, syntax highlighting, and integration with Git, among other useful features. To build or modify *nshmp-haz* using [Eclipse](http://www.eclipse.org/), install:
* Eclipse IDE for [Java Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-developers/oxygenr) or [Java EE Developers](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/oxygenr), if you plan on developing web services.
* `File > Import > Gradle > Existing Gradle Project` 

### Return to: [Building & Running](building-&-running)
