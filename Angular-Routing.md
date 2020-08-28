In app.module.ts, a variable of type Routes need to created.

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


use simple object to be passed. if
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
_`RouterLink `is capable of knowing which component it is currently on._
Relative path always tries to append the router Link to the current path.
Current path depends on the component you are currently on.
Relative path can also be added as `./servers` which means current route/servers,
 => `localhost:4200/servers/servers`
or `../servers`, this takes the route one component above. => `localhost:4200/servers`

But if the router link is such that:
`<a routerLink="/servers">Reload page</a> `=> _This is an absolute path_
This will create a route `localhost:4200/servers`. Using absolute path , takes the route to the `root_component/new_component`.

_**Styling Router Active Links**_
`Bootstrap` has a class '`active`' to make a tab active when clicked. Angular also has a an attribute called `routerLinkActive` which can take a value as any css class.
This can be added either to the wrapper element on <a> tag, or on <a> tag itself.
```
  <ul 
      class="nav nav-tabs">
        <li role="presentation" routerLinkActive="active" >
          <a routerLink="/" >Home</a></li>
        <li role="presentation">
          <a routerLink="/servers" routerLinkActive="active" >Servers</a></li>
        <li role="presentation">
          <a [routerLink]="['/users']" routerLinkActive="active" >Users</a></li>
  </ul>
```
![Both Home and selected tab are active](https://github.com/ansumiriam/notes/blob/master/imgs/active_and_home.png)
`routerLinkActive` Attribute looks for a match for the route when selecting a tab , and applies the css properties on it.

_Routes:_
`Home` has route `localhost:4200/`
`Servers` have route `localhost:4200/servers`
`Users` have route `localhost:4200/users`

Since `localhost:4200/` is always part of the route , Home tab is always active.
To avoid this `[routerLinkActiveOptions]="{exact:true}"` to the home route. This can only be added to the wrapper tag. When this is used `routerLinkActive` attribute should also be used on the wrapper.
```
<ul class="nav nav-tabs">
        <li role="presentation" routerLinkActive="active" [routerLinkActiveOptions]= "{exact:true}">
          <a routerLink="/" >Home</a></li>
        <li role="presentation"
        routerLinkActive="active"
        >
          <a routerLink="/servers">Servers</a></li>
        <li role="presentation"
        routerLinkActive="active"
        ><a [routerLink]="['/users']">Users</a></li>
      </ul>
```
![Only Selected Tab is active.](https://github.com/ansumiriam/notes/blob/master/imgs/only_active_tab.png)

_**Navigate Programatically**_
Till now, Navigation to routes were done from HTML, now it will be done programmatically.
Add a button to `Home.component.html` with an click method.
`<button class="btn btn-solid" (click)="onClick()">Load Server</button>`

In `home.component.ts`, take a router variable as an argument in the constructor. `Router` variable is imported from `Router module`. Also add onclick method to navigate to servers component. Here the navigate method is similar to `[routerLink]="['\users']"`

```
import { Component, OnInit } from '@angular/core';
import { Router } from '@angular/router';

@Component({
  selector: 'app-home',
  templateUrl: './home.component.html',
  styleUrls: ['./home.component.css']
})
export class HomeComponent implements OnInit {

  constructor(private router:Router) { 
  }

  ngOnInit() {
  }
  onClick() {
    this.router.navigate(['/servers']);
  }
}
```
_**Using Relative Paths in Programmatic Navigation**_
***

Lets add a button on servers component to navigate to servers component.
`Servers.component.html`
`<button (click)="onReload()">Reload Servers </button>

`Servers.component.ts`
```
import { Component, OnInit } from '@angular/core';
import { ServersService } from './servers.service';
import { Router, ActivatedRoute } from '@angular/router';

@Component({
  selector: 'app-servers',
  templateUrl: './servers.component.html',
  styleUrls: ['./servers.component.css']
})
export class ServersComponent implements OnInit {
  public servers: {id: number, name: string, status: string}[] = [];

  constructor(private serversService: ServersService,
    private router:Router,
    private route: ActivatedRoute) { }

  ngOnInit() {
    this.servers = this.serversService.getServers();
  }

  onReload() {
    this.router.navigate(['servers']);
  }

}
```
Here a relative path has been provided to `router.navigate`, but the route does not change to `localhost:4200/servers/servers`, because router.navigate does not know unlike routerLink, the current component it is on. This has be specified as a second parameter to router.navigate.

```
onReload() {
    this.router.navigate(['servers'], {relativeTo: this.route});
  }
```
Now the route becomes `localhost:4200/servers/servers`

_**Fetching route parameters**_

Activated Route is the currently loaded route and it can provide values of route parameters.

Adding a new route:
{path: "users/:id/:name" component: UserComponent}

_user.component.html_
```
<p>User with ID {{user.id}} loaded.</p>
<p>User name is {{user.name}}</p>

```
_In the user.component.ts_
```
export class UserComponent {
user ={id:number, name:string}
constructor(private router:ActivatedRoute){}
this.user = {
      id: this.router.snapshot.params['id'],
      name: this.router.snapshot.params['name']
    }
}

the UI response will be
![max](https://github.com/ansumiriam/notes/blob/master/imgs/max.png)
```
if user.component.html has a routerLink to load another user
<button [routerLink]="['/users', 10, 'Anna']"> Reload User </button> 

clicking the button will change the route..but the component does not reload with name Anna. This happens because , we are currently on the user component, hence angular does not again load the same component.
![loaded Anna, but displaying max](https://github.com/ansumiriam/notes/blob/master/imgs/anna_but_max.png)

To do this we must subscribe to router.params (router is of type ActivatedRoute).

```
ngOnInit() {
    this.user = {
      id: this.router.snapshot.params['id'],
      name: this.router.snapshot.params['name']
    }
    this.router.params
    .subscribe((param: Params) => {
      this.user.id = param['id'];
      this.user.name = param['name'];
    });
  }
```

On clicking Reload User, the route will get updated to localhost:4200/users/10/Anna,
![Anna](https://github.com/ansumiriam/notes/blob/master/imgs/anna.png)

You can use below function to pass parameters:

`this.router.navigate(['/somePage'], {queryParams: {'name': 'Emon'}, skipLocationChange: true});`

queryParams here is an object that can be passed to the new component. using this alone, loads the entire obj on the url as a query param. using skipLocationChange: true, does not load it on url.
Can receive the value in the component as:
```
ngOnInit() {
    this.route
        .queryParams
        .subscribe(params => {
            let code = params['code'];
            let userEmail = params['email'];
        });
}
```
use simple object to be passed through route. if using nested obj , use JSON.stringify:
`this.router.navigate(['/somePage'], {queryParams: {'name': 'Emon', 'address': JSON.stringify({'door':'123', 'street':'street'})}, skipLocationChange: true});`
