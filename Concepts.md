Navigate from one route to other
 this.router.navigate(['***']); 

Angular services are Singleton , instantiated once

String interpolation in angular :  {{ **** }} -- used to display component data in html

Use canActivatefor the routes to decide if specific route can be activated or not based on business scenaruio, canActivate has to be provided in app.routing.ts routes
const appRoutes: Routes = [
    {
        path: '',
        component: HomeComponent,
        canActivate: [AuthGuard]
    },

Class AuthGuard implements CanActivate where it has specific method canActivate which returns true or flase

    canActivate(route: ActivatedRouteSnapshot, state: RouterStateSnapshot) {
This serrvice is interppreted to all routes to decide wheter to process th request or not

Interceptor implements HttpInterceptor which has intercept method to provide custom implementation t each request
intercept(request: HttpRequest<any>, next: HttpHandler): Observable<HttpEvent<any>> {

like adding header like jwtauthorization token to backend from frontend


---------------------
Angular is composed of modules , Each module is decorated with  @NgModule decorator to declare it as a module

Decorators : These are functions that modify the behaviour of javascript class , these decorators attach metadata to class which tell classes how to work .

