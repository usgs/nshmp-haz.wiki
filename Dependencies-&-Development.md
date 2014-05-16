This project loosely adheres to [Google Java Style](http://google-styleguide.googlecode.com/svn/trunk/javaguide.html) and is informed by [Effective Java](http://en.wikipedia.org/wiki/Joshua_Bloch#Effective_Java).  
Code accordingly.

### Dependencies

1. Java (JDK 7)
2. [Guava](http://code.google.com/p/guava-libraries/)
3. [GSON](https://code.google.com/p/google-gson/)
4. [Commons Math](http://commons.apache.org/proper/commons-math/)

Project uses built-in XML handling and Logging facilities.

### Getting Started (USGS)

The instructions below provide guidance on how to set up the tools to use and develop NSHMP codes.

##### [Install the Java 7 Development Kit](http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html)

##### A Note on Git and GitHub
* __Git__ is a distributed version control system. The 'distributed' means that you always work and version code locally.
* __GitHub__ is a public hosting service that facilitates sharing and collaborative development of code and provides a home on the web for documentation and other project resources.
* Git repositories may be created anywhere on your system.
* Git repositories may be created locally and pushed to Github for sharing, or they may be created on GitHub and pulled down to your local system for editing.

##### [Set Up Git](https://help.github.com/articles/set-up-git)
You will land on a system-appropriate page. If on Windows or Mac, it's easiest to use the 'GitHub for Win/Mac' installer. This will install the components your system requires along with a helpful desktop application for interacting with GitHub. Launch the application and perform any configuration steps

##### [Install Eclipse for Java](http://www.eclipse.org/downloads/packages/eclipse-ide-java-ee-developers/keplersr2)
Eclipse is code development application, or integrated development environment (IDE).  Although it supports a variety of languages via a plugin architecture, the version installed here is Java-centric. Eclipse provides automatic compilation, syntax highlighting, and integration with Git, among other useful features.

##### Get a Project
* Copy this url: `https://github.com/pmpowers-usgs/nshmp-sha/`.
* In Eclipse, select `Window > Open Perspective > Other... > Git`.
* In Eclipse, right-click in the `Git Repositories` tab and `Paste repository path...`.
* Next. Next. Make sure the destination on your system is to your liking. Finish
* Right-click on the newly created repository entry and `Import Projects...`.
* Ensure that `Import exisiting projects` is selected. Next. Finish.
* Now, `Window > Open Perspective > Other... > Java`.

There are many (perhaps too many) ways to view and interact with code in Eclipse. The `Java Perspective` should be set up with a `Navigator` on the left, a pane for `Editors` in the middle, and perhaps additional panels to the right and below the editor pane. All panels may be moved around via drag-n-drop. Other panels that are particularly helpful are `Window > Show View > Other...` `Outline` and `Package Explorer` (use the search box in the view selection dialog). It's an incredibly useful tool, but takes some getting used to.

For an alternate view of the project repository (a view that might be more helpful for non-Java projects), launch the GitHub application and `File > Add a local repository'`.

##### Other Ways to Get a Project
The approach above is but one of a myriad of ways to get a project. One can also navigate to [nshmp-sha](https://github.com/pmpowers-usgs/nshmp-sha/) and select `Clone in Desktop` (right side). This will trigger a download via your local GitHub application. The project could then be added to Eclipse by copying the local path of the repository and pasting as in the previous example.

The command line version of Git is also very convenient.
