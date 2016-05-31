A one-time configuration to reduce the manual configuration steps needed to be done on each newly created (or checked out) projects.

* From the **Welcome** dialog, select `Configure` > `Project Defaults`.

[[https://github.com/choonchernlim/app-dev-survival-guide/blob/master/intellij-idea/welcome-dialog.png|alt=Welcome Dialog]]

## Project Defaults > Settings

### Code Style

Prerequisites
* Visit [intellij-config](https://github.com/choonchernlim/intellij-config) and follow the instructions to install the code styles, file templates and live templates.

Steps
* `Editor` > `Code Style`
* Set **Scheme** to `AppDev`.

### Maven

Prerequisites
* Go to [choonchernlim-archetype-webapp's pom.xml](https://github.com/choonchernlim/choonchernlim-archetype-webapp/blob/master/pom.xml).
* Remember `maven.min.version` value.
* If your Maven version is earlier than `maven.min.version`, install the latest version from [Apache Maven](https://maven.apache.org/download.cgi) or [Homebrew](http://brew.sh/) it.

Steps
* `Build, Execution, Deployment` > `Build Tools` > `Maven`.
* Check **Always update snapshots**.
* Set **Maven home directory**.

### Maven > Runner

Prerequisites
* Go to [choonchernlim-archetype-webapp's pom.xml](https://github.com/choonchernlim/choonchernlim-archetype-webapp/blob/master/pom.xml).
* Remember `jdk.version` value.

Steps
* `Build, Execution, Deployment` > `Build Tools` > `Maven` > `Runner`.
* Check **Run in background**.
* Set **VM Options** to `-Xms2048m -Xmx2048m -XX:PermSize=256m -XX:MaxPermSize=512m`.
* Set **JRE** to `jdk.version`.

