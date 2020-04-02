**NgModule** is a decorator function that takes metadata objects whose properties describe the module. The properties are:

declarations: The classes that are related to views and they belong to this module. There are three classes of Angular that can contain view: components, directives, and pipes. We will talk about them in a while.

exports: The classes that should be accessible to the components of other modules.

imports: Modules whose classes are needed by the component of this module.

providers: Services present in one of the modules which are to be used in the other modules or components. Once a service is included in the providers it becomes accessible in all parts of that application

bootstrap: The root component which is the main view of the application. This root module only has this property and it indicates the component that is to be bootstrapped.

import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
 
import { AppComponent } from './app.component';
 
@NgModule({
  declarations: [
    AppComponent
  ],
  imports: [
    BrowserModule
  ],
  providers: [],
  bootstrap: [AppComponent]
})
export class AppModule { }