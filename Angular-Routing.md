In node.module.ts, a variable of type Routes need to created.

```
import { Routes, RouterModule } from '@angular/Router';
const appRoutes:Routes = [
  { path: '', component: HomeComponent },
  { path: 'users', component: UsersComponent },
  { path: 'servers', component: ServersComponent}
];
```

Need to register the routes to be able to use them.
hence in the `app.module.ts` , in the imports section, add `RouterModule.forRoot(appRoutes)`

Add `<router-outlet></router-outlet>` in `app.component.html` at the location where the components need to be displayed. 

`app.component.html`
```
<div>
    <div class="row">
    <div class="col-xs-12 col-sm-10 col-md-8 col-sm-offset-1 col-md-offset-2">
      <ul class="nav nav-tabs">
        <li role="presentation" class="active"><a href="/">Home</a></li>
        <li role="presentation"><a href="/servers">Servers</a></li>
        <li role="presentation"><a href="/users">Users</a></li>
      </ul>
    </div>
  </div>
  <router-outlet></router-outlet>
</div>
```

Here on clicking, the links Home, Users or Servers, will load the right component, and the url is generated correctly, but using href, loads the application every time a link is clicked.

Using attribute `routerLink` solves this problem:
```
 <ul class="nav nav-tabs">
   <li role="presentation" class="active"><a routerLink="/">Home</a></li>
   <li role="presentation"><a routerLink="/servers">Servers</a></li>
   <li role="presentation"><a [routerLink]="['/users']">Users</a></li>
 </ul>

```
routerLink can be passed as a simple attribute with a string value, if only a single value needs to be passed.
but if multiple attributes are required for a single route then , it should be passed as an input event.

if we remove the `/` from `routerLink` input it does not matter. The route component sits at `localhost:4200/`. Hence having `/servers` or `servers` takes the user to `localhost:4200/servers`.
`<li role="presentation"><a routerLink="servers">Servers</a></li>`
 as the route will be `localhost:4200/servers`.

But if within the router link component we have one more link that loads the servers component:
`<a routerLink="servers">Reload page</a> `=> _This is an relative path_
This will create a route `localhost:4200/servers/servers`, which does not exist.
Relative path always tries to append the router Link to the current path.
Current path depends on the component you are currently on.
Relative path can also be added as `./servers` which means current route/servers,
 => `localhost:4200/servers/servers`
or `../servers`, this takes the route one component above. => `localhost:4200/servers`

But if the router link is such that:
`<a routerLink="/servers">Reload page</a> `=> _This is an absolute path_
This will create a route `localhost:4200/servers`. Using absolute path , takes the route to the root_component/new_component.
