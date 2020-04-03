The Angular  folder structure −

main.ts :  This is the file where we start the project , this contains info abt bootstrap module i.e., app module and there will be index.html which will be loaded when u create projet first time .

We use angular.json to provide confguration information to be used when building th project wrt rnvironment and abt index.html and src folder .

Where has root component is embedded inside index.html <app-root></app-root>

package.json − The package.json file tells which libraries will be installed into node_modules when you run npm install.

e2e − end to end test folder. Mainly e2e is used for integration testing and helps ensure the application works fine.

node_modules − The npm package installed is node_modules. You can open the folder and see the packages available.

src − This folder is where we will work on the project using Angular .

The Angular app folder has the following file structure −

.angular-cli.json − It basically holds the project name, version of cli, etc.

.editorconfig − This is the config file for the editor.

.gitignore − A .gitignore file should be committed into the repository, in order to share the ignore rules with any other users that clone the repository.

karma.conf.js − This is used for unit testing via the protractor. All the information required for the project is provided in karma.conf.js file.

