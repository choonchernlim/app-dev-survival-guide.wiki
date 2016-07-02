A one-time configuration to reduce the manual configuration steps needed to be done on each newly created (or checked out) projects.

* From the **Welcome** dialog, select `Configure` > `Project Defaults`.
* 2 things are covered here: **Settings** and **Project Structure**.

[[https://github.com/choonchernlim/app-dev-survival-guide/blob/master/intellij-idea/welcome-dialog.png|alt=Welcome Dialog]]


## Project Defaults > Settings

### Code Style

Prerequisites
* Visit [intellij-config](https://github.com/choonchernlim/intellij-config) and follow the instructions to install the code styles, file templates and live templates.

Steps
* `Editor` > `Code Style`
* Set **Scheme** to `AppDev`.

[[https://github.com/choonchernlim/app-dev-survival-guide/blob/master/intellij-idea/defaults-code-style.png|alt=Code Style]]

### Maven

Prerequisites
* Go to [choonchernlim-archetype-webapp's pom.xml](https://github.com/choonchernlim/choonchernlim-archetype-webapp/blob/master/pom.xml).
* Remember `maven.min.version` value.
* If your Maven version is earlier than `maven.min.version`, install the latest version using [Homebrew](http://brew.sh/) (preferred) or from [Apache Maven](https://maven.apache.org/download.cgi).

Steps
* `Build, Execution, Deployment` > `Build Tools` > `Maven`.
* Check **Always update snapshots**.
* Set **Maven home directory**.

[[https://github.com/choonchernlim/app-dev-survival-guide/blob/master/intellij-idea/defaults-maven.png|alt=Maven]]

### Maven - Runner

Prerequisites
* Go to [choonchernlim-archetype-webapp's pom.xml](https://github.com/choonchernlim/choonchernlim-archetype-webapp/blob/master/pom.xml).
* Remember `jdk.version` value.

Steps
* `Build, Execution, Deployment` > `Build Tools` > `Maven` > `Runner`.
* Check **Run in background**.
* Set **VM Options** to `-Xms2048m -Xmx2048m -XX:PermSize=256m -XX:MaxPermSize=512m`.
* Set **JRE** to match `jdk.version`.

[[https://github.com/choonchernlim/app-dev-survival-guide/blob/master/intellij-idea/defaults-maven-runner.png|alt=Maven - Runner]]

### JavaScript

Steps
* `Languages & Frameworks` > `JavaScript`
* Set **JavaScript language version** to `JXS Harmony`.

[[https://github.com/choonchernlim/app-dev-survival-guide/blob/master/intellij-idea/defaults-javascript.png|alt=JavaScript]]

### JavaScript - ESLint

Prerequisites
* Go to [choonchernlim-archetype-webapp's WAR pom.xml](https://github.com/choonchernlim/choonchernlim-archetype-webapp/blob/master/choonchernlim-archetype-webapp-webapp/choonchernlim-archetype-webapp-webapp-war/pom.xml).
* Remember `nodeVersion` value under `frontend-maven-plugin`.
* If your Node.js version is earlier than `nodeVersion`, install the specific version using [Node Version Manager](https://github.com/creationix/nvm) (preferred) or from [Node.js](https://nodejs.org/).

Steps
* `Languages & Frameworks` > `JavaScript` > `Code Quality Tools` > `ESLint`.
* Check **Enable**.
* Set **Node interpreter** to the installed Node.js.
* Check **Search for .eslintrc**.

Postrequisites
* Leave **ESLint package** blank. This value will be set per project once `mvn install` is executed.

[[https://github.com/choonchernlim/app-dev-survival-guide/blob/master/intellij-idea/defaults-javascript-eslint.png|alt=JavaScript - ESLint]]

### Node.js and NPM

Prerequisites
* Go to [choonchernlim-archetype-webapp's WAR pom.xml](https://github.com/choonchernlim/choonchernlim-archetype-webapp/blob/master/choonchernlim-archetype-webapp-webapp/choonchernlim-archetype-webapp-webapp-war/pom.xml).
* Remember `nodeVersion` value under `frontend-maven-plugin`.
* If your Node.js version is earlier than `nodeVersion`, install the specific version using [Node Version Manager](https://github.com/creationix/nvm) (preferred) or from [Node.js](https://nodejs.org/).

Steps
* `Languages & Frameworks` > `Node.js and NPM`.
 * Note: If this menu item does not exist, go to `Plugins` > `Browse repositories...` > Search for `NodeJS` and install it first.

[[https://github.com/choonchernlim/app-dev-survival-guide/blob/master/intellij-idea/defaults-nodejs-and-npm-install-plugin.png|alt=Node.js and NPM - Installing Plugin]]
 
* Set **Node interpreter** to the installed Node.js.
* Click **Enable** button to enable Node.js Core library for the whole project.

[[https://github.com/choonchernlim/app-dev-survival-guide/blob/master/intellij-idea/defaults-nodejs-and-npm-enable-plugin.png|alt=Node.js and NPM - Enabling Plugin]]

## Project Defaults > Project Structure

### Project

Prerequisites
* Go to [choonchernlim-archetype-webapp's pom.xml](https://github.com/choonchernlim/choonchernlim-archetype-webapp/blob/master/pom.xml).
* Remember `jdk.version` value.

Steps
* `Project Settings` > `Project`.
* Set **Project SDK** to match `jdk.version`.
* Set **Project language level** to match `jdk.version`.

[[https://github.com/choonchernlim/app-dev-survival-guide/blob/master/intellij-idea/defaults-project.png|alt=Project]]
