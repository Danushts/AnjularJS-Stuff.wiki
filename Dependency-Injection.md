1. Dependency Injection (DI) is a way to create objects that depend upon other objects.
2. For Example: https://blog.sstorie.com/experimenting-with-angular-2-dependency-injection/
***


**Syntax:**

**Step 1** − Create a separate class which has the injectable decorator. The injectable decorator allows the functionality of this class to be injected and used in any Angular JS module.

@Injectable() 
export class classname { 
}

**Step 2** − Next in your appComponent module or the module in which you want to use the service, you need to define it as a provider in the @Component decorator.

@Component ({ 
providers : [classname] 
})


**Example :**

1. Create a ts file for the service called app.service.ts.**

import { 
Injectable 
} from '@angular/core'; 

@Injectable() 
export class appService { 
getApp(): string { 
return "Hello world"; 
} 
}

**2. In the app.component.ts file place the following code.**

import { 
Component 
} from '@angular/core'; 

import { 
appService 
} from './app.service'; 

@Component({ 
selector: 'my-app', 
template: '<div>{{value}}</div>', 
providers: [appService] 
}) 

export class AppComponent { 
value: string = ""; 
constructor(private _appService: appService) { } 
ngOnInit(): void { 
this.value = this._appService.getApp(); 
} 
}

**Output:** in http://localhost/3000

_Hello world_