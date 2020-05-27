In node.module.ts, a variable of type Routes need to created.

```
import { Routes, RouterModule } from '@angular/Router';
const appRoutes: Routes = [
{ path: '', component: ExampleComponent1 },
{ path: 'path1', component: PathComponent}]
```

Need to register the routes to be able to use them.
hence in the `app.module.ts` , in the imports section, add `RouterModule.forRoot(appRoutes)`

Add `<router-outlet></router-outlet>` in `app.component.html` at the location where the components need to be displayed.