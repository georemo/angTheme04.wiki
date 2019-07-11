Review loadDesktop() Strategy
        - loadDesktop() depends on jquery replacement of desktop html 
        - this means we cannot take full advantage of angular libraries working with angular templates
        - consider if worthwhile to create a branch that has a different strategy
    - Example of lost opportunity:
        - Note: we are currently having issues with select2
        - Angular module for multiselect is available that can be used to replace select2 
    - Option 1: https://medium.com/@swarnakishore/angular-safe-pipe-implementation-to-bypass-domsanitizer-stripping-out-content-c1bf0f1cc36b
        - this method implements a class that is used to allow a script or html text to be passed to a component html.
        - any attempt to pass text or script to component is dissallowed by angular security.
        - the above method would have been useful if it can work with component selector eg: dynamically loading <app-dashboard1></app-dashboard1>
    - Option 2: https://angular.io/guide/dynamic-component-loader
        - this uses directive and component factory which allows developer to dynamically insert compoinet html to another component
        - the above strategy works only when the component is registered with the module file. Otherwise it is a worthwhile strategy.
    - Option 3: https://blog.bitsrc.io/how-to-build-dynamic-components-in-angular-6-41f50abddc64
        - source code: git clone https://github.com/rajatgeekyants/hero.git
    - checkout https://bit.dev how is sharable components done?
    - working plugin architecture examples: 
        1. <comp>/Documents/angular/plugins/stakoverflow discussion/dynamic-module-loading-master/
        2. <comp>/Documents/angular/plugins/stakoverflow discussion/angular-plugin-example-master/