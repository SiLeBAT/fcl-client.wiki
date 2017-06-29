# Angular CLI

The project has been created with [Angular CLI](https://cli.angular.io/) version 1.0. Most config files have not been modified. The TypeScript programming language is used.

# Package Manager

Dependencies are specified in the **package.json** file. In order to get consistent installs across machines the [Yarn](https://yarnpkg.com) package manager is used ([Install Yarn](https://yarnpkg.com/en/docs/install)). In **yarn.lock** the exact versions of all dependencies are stored. To install the dependencies specified in **yarn.lock** just run **yarn** and to upgrade all dependencies run **yarn upgrade**.

In the **package.json** file **lodash** version 3.10.0 is defined as an dependency. This has only been done, because **cytoscape-dagre** depends on lodash version 3 but is wrongly linked to version 4 (for whatever reason), when the dependency to version 3 is not explicitly defined here.

# Important Dependencies

* **@angular/material**: Used for all standard components (buttons, sliders, sidenavs, title bars, ...).

* **@swimlane/ngx-datatable**: Used for data table in right sidenav, since data table from **@angular/material** is not ready yet.

* **cytoscape**: Used for graph visualization.

* **openlayers**: Used for displaying geographical map in GIS view.

* **d3**: Used for creating custom visualization in **StationPropertiesComponent**.

**openlayers** and **d3** are JavaScript libraries (not TypeScript), but typings are available (**@types/openlayers** and **@types/d3**). **cytoscape** is also a JavaScript library but typings are not available yet. **@angular/material** and **@swimlane/ngx-datatable** are Angular libraries written in TypeScript.

# Scripts

Most relevant scripts are defined in **package.json** under **scripts**.

* **start**: Builds the application and starts a web server. The compiled output is served from memory, not from disk. This means that the application being served is not located on disk in the dist folder.

* **build**: Compiles the application into an output directory (dist folder).

* **test**: Builds the application and then runs units tests via Karma.

* **e2e**: Serves the application and then runs end-to-end tests.

* **gh-pages**: Compiles the application into an output directory (dist folder) in a way that it can be deployed to GitHub Pages. To deploy the dist folder to GitHub Pages switch to the **gh-pages** branch and execute **deploy_dist.sh**.