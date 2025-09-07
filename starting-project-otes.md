//signal -28, 32,35

main.ts runs first

index.html body has app-root element

**bootstrapApplication** replaces the app-root element in index.html with the markup defined in the custom component.
So app.component.ts with selector app-root is exported as AppComponent and imported into main.ts where it is used by bootstrapApplication.

so for each component, we export it in .ts file as a class and import it in main.ts file.

**@Component**
@Component is the decorator which adds metadata to the class. import it from the angular/core
selector:'app-root' -- tells angular which element to look for in the html code to replace with the component and markup.
markup is stored in templateUrl(component.html file) and style in styleUrl(.css file)


**new .component.ts file**
start with exporting  a class
then import component and add component decorator
->any property added to the class is available to the template of the component
->public property is available to template, private is avaialble to only class
-> for any imported values , to use it in the template of component, create a property in the class whose component template you want to use the value in.

**String interpolation**
->to print public property in template ie .html file, {{property_name}} is used known as string interpolation.
-> used between tags
**property binding**
->used for attributes
->wrap the name of the propery with square brackets. eg. <img [src]=""/>
->can also add dynamic path like <img [src]="'assets/users/'+selectedUser.avatar">
-> use get method to compute the dynamic path in .ts class and than use it in .html
-> get methodname(){return...}


Angular does not know of new components. bootstrapApplication tell angular of the component. but we dont add all to main.ts.
instead angular follows the architecture of app component as root component and other components inside it.
So now we add the header.component.ts selector app-header to app.component.html and also import the HeaderComponent class in app.component.ts

`Angular` cli-ng generate component user(name of component) or ng g c componentname


**event listeners** 
-> declarative coding so next to the html element , (eventlistenername)="code to run or function"
->eg: <button (click)=""></button>


**state**
->simply assign a new value to the property if we want to change its value after an event.

**change detection**
-> angular uses zone.js for automatically detectgin changes


**signal**
->import signal in angular/core
->`syntax` porperty=signal(value)
->change value using set method `syntax` this.property.set(value)
->call signal as a function using `()` ie read function
->when calling signal using (), so angular sets up a subscription behind the scenes so that the template where the value is used will be reevaluated whenever the signal value changes.
->so using signals, no need of zone.js
->instead of get method , use computed function imported from angular/core
->`syntax` property=computed(()=>value/dynamic value)
->angular sets up subscription so recomputed  only when one og the signal value inside it changes

**Input decorator**
->import from angular/core
->`syntax` @Input()! property_name:type  -- this will set the property as settable from outside.
->in another.html file ,while using this @Input property, [propertyname] ="value" is the syntax
->in same.html, `syntax` for output is {{property_name}}
->@Input({required:true}) so it shows error when value is not passed

**Output decorator**
->used for creating custom element
->import from angular/core
->`syntax` @Output() property_name=new EventEmitter<type>;
->`syntax` property_name.emit(input_property)
-> in parent.html, `syntax` (property_name)="function_name in parent.ts file"($event)
->$event will hold the data emitted by the event we are lsitening to

->on clicking event in child.html, parent.html send input to child.ts. then child.ts emits the output to parent.html which will then send the value to parent.ts