 ### Angular cli

new project downloads a new project with installed packages

`npm install --save bootstrap`  installs bootstrap into node_modules folder.

include bootstrap.min.css into `styles[“ ../node_modules/bootstrap/dist/css/bootstrap.min.css”, “styles.css”]` of `angular-cli.json `file of project 



### how the page loads

viewing the source code of ur page in angular,shows bundle of  JS files etc that is loaded, even though u don’t c it.

one of it is `main.ts`. there exists a line 
` platformBrowserDynamic().bootstrapModule();`
 with this u provide a reference to` AppModule.ts`

in `AppModule.ts` there exists `bootstrap: [AppComponent]`
..so it looks for  files with names `app.component` . It finds app.component.ts where there is a selector call `<app-root>`. it looks in `index.html` and finds `<app-root>Loading…</app-root>`


### creating a component (manually)

`@Component({})` —> pass a js object to the component `(selector ,template)`
 export class class_name{}. 
Also update the component name in `app.module.ts` under declarations array.
Eg:

```
@Component({
selector:’app-server’,
templateUrl:’./server/server.component.html’
})
export class ServerComponent{}
```

### (automatically)
let ng serve be running, make a new tab, while being inside the folder of the project, type command ng generate component component_name   or ng g c component_name. Eg: `ng g c servers`.

this automatically generates a component with html, ts file etc. also automatically updates the declarations array with new component.

To create component in another module.ts: eg: `ng g c credential-create-master-account --module ../cb-credential-service-ui.module`

To create a nested component, go to `app.component.html` and change the directive to `<app-servers></app-servers> `instead of `app-server`.
Then go to `servers/servers.component.html`
and add the directive `<app-server></app-server>`

so now within `<app-servers>` there exists `<app-server>`

It is mandatory that a component has either a template or a template URL. but not necessarily a selector or the styles. `StyleUrl` takes an array cz multiple style sheets can be referenced here. Instead of an external style sheet, we can also use internal styles. Styles also uses an array.
 both styles and template should not wrap text, hence use `backticks`.
selector in component:
 It is similar to css, where we can give css for any `app-server`, or `[app-server] =attribute`, or `.app-server` class.
e.g.: `<p app-server>`, here `app-server` is an attribute `<app-server>`, `<p class=‘app-server’>`

### String interpolation

Any value that is a string or that can be easily converted to a string can be interpolated. can pass a string itself into `{{ }}` or even a ternary operation, but not multilines like if block etc.
Eg:
_app.component.ts_
```
@Component{
selector:’app-servers
template:
 The {{ ‘server ‘ }}  of {{ serverId }} is {{ getServerStatus() }}
}
export class ServersComponent{
serverId:number:10
serverStatus:offline

getServerStatus(){
return this.serverStatus
}
}
```

### Property Binding

Html has some property for each html tag, like 
`<button disabled></button>` or `<p innerText></p>` 
These properties when put in between [], it becomes bound.
_example:_
```
@Component(){
template:<button [disabled]=“!allowNewServer”>Allow New Server </button>
 
}
class ServersComponent{

allowNewServer=false;
constructor{
setTimeout(()=>{ this.allowNewServer=true;},2000)
}
}
```

Here `allowNewServer` is a property of the class which is false by default.
There exists a predefined method called `setTimeout()`. To this method we pass `2000ms(2sec)` and also a function
```
(arg)=>{this.var=arg} ,which is similar to 
function(arg){
this.var=arg;
}
```  
 Then in the Template the variable is assigned in a string to the bound property.

_Example where string interpolation can be replaced by property binding:_
```
<button class="btn btn-primary"[disabled]="!allowNewServer">Add Server</button>
<p>{{allowNewServer}}</p> //prints true  after 2 sec  
<p [innerText]=“!allowNewServer”></p>
```

### Event Binding

events are specified between `()`. all html events like `onclick,onMouseEnter`, etc can be used after removing the on from them.

_Eg:_

```
@Component({
  selector: 'app-servers',
  template:
  
<button class="btn btn-primary"[disabled]="!allowNewServer"(click)="onServerCreation()">Add Server</button>
<p>{{serverCreationStatus}}</p>  //Before: No Server Was Created
						   // 2 sec later: Server was created
   ,
  styleUrls: ['./servers.component.css']
  
})
export class ServersComponent {
allowNewServer=false;
serverCreationStatus="No Server Was Created."
  constructor() {
    setTimeout(()=>{
      this.allowNewServer=true;
    },2000)
   }
onServerCreation(){
  this.serverCreationStatus="Server was created";
}
}
```


_[(ngModel)]  Used for 2 way binding._
```
username=“hello”
<button [disabled]=“!username”> will check if username is empty or not.

*ngIf ==> restructures DOM. based on an if condition.
```
_if else_

```

<p *ngIf="serverPresent; else noServer">{{serverCreationStatus}}</p>
<ng-template #noServer>
p>No server was created!!</p>
</ng-template>

serverPresent=false;
serverCreationStatus="No Server Was Created."

onSubmit(){
this.serverPresent=true;
this.serverCreationStatus="Server was created";
}
```

### ngStyle 

Attribute directives don’t change the DOM, they only change the element they were placed on. It takes a json obj

```
export class ServerComponent{
serverId:number=10
serverStatus:string=Math.random()>0.5? 'online':'offline';

getColor(){
  return this.serverStatus === 'online'? 'Green':'Red';
}
getServerStatus(){
  return this.serverStatus
}
}
```

 ```
<p [ngStyle]="{backgroundColor:getColor()}">The {{ 'Server '}} of ID {{ serverId }} is {{ getServerStatus() }}</p>
```
![ng-style](https://github.com/ansumiriam/notes/blob/master/imgs/ng-style.png)

### ngClass

This is also an attribute directive. it is used to add or remove a css class based on a condition. It takes a Json object .
```
key value pair=>{ css class : condition }
```

```
@Component({
selector: 'app-server',
template:
<div class='container'>
<div class='row'>
    <div class='col-xs-6'>
        <p [ngStyle]="{backgroundColor:getColor()}"
           [ngClass]="{online:serverStatus==='online'}">
           The {{ 'Server '}} of ID {{ serverId }} is {{ getServerStatus() }}
        </p>
    </div>
</div>
</div>
,
styles:[
   
.online{
    color:white;
  }
]
})
```
![ng-class](https://github.com/ansumiriam/notes/blob/master/imgs/ng-class.png)
_*ngFor_

```
servers=[];

onSubmit(){=
servers.push(this.serverName)
}
<app-server *ngFor="let server of servers"></app-server>
```
![ng-for](https://github.com/ansumiriam/notes/blob/master/imgs/ng-for_ng-class.png)

_index_

```
<div *ngFor="let click of clicks;let i=index;"
   [ngStyle]="{backgroundColor: i >= 4?'blue':'transparent'}"
    [ngClass]="{'row-text': i >= 4}">
    {{click}}</div>
```

we must create a class called rowText in css file

```
.row-text {
cooler: white
} 
```

when condition `i>=4` is true, row text will be used.
we can also use the css property `background-colour`, if we use single quotations
`[ngStyle]=“{‘background-color’: i >= 4?'blue':'transparent'}"`

![conditional bg](https://github.com/ansumiriam/notes/blob/master/imgs/conditional-bg.png)


***
