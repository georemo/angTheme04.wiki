### Initial loading of desktop area:
index.html <br>
-> app.component.ts<br>
-> templateUrl: './app.component.html'<br>
  which include structure of the page<br>
- different components serve different sections of the page<br>
-> main page is served by `<app-maincontainer></app-maincontainer>` from 
/app/skin01/maincontainer<br>
Initial content for the main container is loaded via<br>
`MaincontainerComponent::ngOnInit()`
desktop is always loaded by `DesktopComponent::load(menuItem);`<br>
Where menu item is an object with elements that forms a page.<br>
### menuItem Structure:<br>
`const menuData = {`
      `title: 'Home',`
      `href: '#',`
      `icon: 'fa fa-home',`
      `id: 'm0',`
      `module: 'user', controller: 'user', action: 'action1',`
      `d: {`
        `title: 'Home',`
        `subTitle: 'user setting',`
        `breadcrumb: ['Home'],`
        `component: 'dashboard',`
        `docType: 'Demo1'`
      `},`
      `children: []`
    `};`<br>
Note that it may be nested using ‘children’ property. <br>
