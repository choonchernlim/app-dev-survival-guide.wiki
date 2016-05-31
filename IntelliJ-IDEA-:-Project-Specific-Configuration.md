
## Creating a JEE Project

* Create a JEE project using [choonchernlim-archetype-webapp](https://github.com/choonchernlim/choonchernlim-archetype-webapp).
* Run `mvn compile`. This command performs the following actions:- 
 * Download any Maven dependencies.
 * Run `npm install` to download NPM dependencies under `[project]-webapp/[project]-webapp-war/src/main/frontend/node_modules` directory.
 * **TIP:** If this is your first time using this archetype, please take a 15-minute break to allow the download process to complete.

## Configuring ESLint

Now that the NPM dependencies are downloaded, it's time to configure ESLint.

* `Preferences` > `Languages & Frameworks` > `JavaScript` > `Code Quality Tools` > `ESLint`.
* Set **ESLint package** to `[PROJECT-WAR-MODULE-DIR]/src/main/frontend/node_modules/eslint`.

[[https://github.com/choonchernlim/app-dev-survival-guide/blob/master/intellij-idea/project-eslint.png|alt=ESLint]]
