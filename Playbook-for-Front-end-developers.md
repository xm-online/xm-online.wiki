# Playbook for Front-end developers

## Prerequisites:
* Git - [https://git-scm.com/downloads](https://git-scm.com/downloads)
* NPM - [https://www.npmjs.com/get-npm](https://www.npmjs.com/get-npm)
* Idea (optional)
  * please check Settings | Editor | Code Style | TypeScript | Spaces | Within | ES6 import/export braces

## How to start
* Checkout code from the repository:
```
git clone https://github.com/xm-online/xm-webapp
cd xm-webapp/
git checkout feature/modularity
```
* Add extensions (optional):
```
cd src/app/ext/
git clone <repo with extension>
```
* Change API endpoint in the file `proxy.conf.js` (optional):
value for the parameter `target`
* Install all dependencies:
```
npm install
```
* Build i18n resources and register extensions (optional):
```
npm run prebuild
```
* Start web application:
```
npm start
```

## Theses
* each microservice has its own module (for example, `xm-entity`,` xm-balance`)
* microservice module contains a `shared` folder with all common services and models
* components, pipes, etc. should be generated via angular CLI. An example:
```
ng g c xm-entity/avatar-dialog -m xm-entity/xm-entity.module --style=scss --spec false -d
```
* generate services and models using the jhipster generator, if jh file (jhipster model) is present
* lint should be used to check the modules for warnings and errors - we fix all
* for each module there is a localization file by the module name (for example, `xm-entity.json` and minimum for en, uk and ru) with the structure:
  * module name `xm-entity`
    * common for the entire module `common`
    * the name of the component (go in alphabetical order)
    * internal structure of translations for the component
* modules localization should not use translations from the another modules (even if the same)
* modules of the microservices should not depend and use parts from other microservice modules - this requires special modules (extensions)
* components name convention
  * if the component displays the content as a completed card, then its name is `* -card`
  * if the component displays the content in the form of a set of cards, then its name is `* -list`
  * if the component displays the content as a block for the card, then its name is `* -section`
  * if the component displays the widget, then its name is `* -widget`
* use the file `import.ts` in the root of each module for the registry of all components, services, models …
* import / export / declaration / ... in the module taking into account the real need to use
* use the recommendations for the code: [https://angular.io/guide/styleguide](https://angular.io/guide/styleguide)
* use the recommendations for expression guidelines: [https://angular.io/guide/template-syntax#expression-guidelines](https://angular.io/guide/template-syntax#expression-guidelines)
* communication between components could be realized with event manager `JhiEventManager` from `ng-jhipster`.

## Theme
[http://md-pro-angular2.creative-tim.com/](http://md-pro-angular2.creative-tim.com/)

### Custom themes
create `<tenant-name>.css` in `src/assets/css/tenant`

## Project structure with extensions
<img src="https://github.com/xm-online/xm-online/blob/master/assets/img/wiki/XM2-xm-webapp-project-structure.png" width="400">

`src/app/ext` - folder content ignored in `xm-weapp` project and should place extensions from another repostiories.

### How to add new extension project (that will be lazy loaded)
* create new git repository with follow structure:
  * `assets` - folder for images, css and other extension specific assets.
  * `i18n` - folder for translation files.
  * `module`- thr Angular module folder.
  * `README.md` - extension information file.
* create module in `module` folder
* module should minimum contain imports: `CommonModule` and `XmSharedModule`
* registration of the new module into `angular.json` at the `lazyModules` will be made automatically after `npm run prebuild` command execution:
* register new widgets into module alphabetically at array `providers`:
```
{ provide: '<widget-name>-widget', useValue: <widget-name>WidgetComponent }
```
