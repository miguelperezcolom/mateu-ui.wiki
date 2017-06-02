A mateu-UI project is composed of 3 subprojects, according to the following diagram:

![Mateu-UI project structure / dependencies](http://yuml.me/0a077156.svg)

http://yuml.me/edit/0a077156

TODO: mejorar diagrama

It is important to note that client side and server side code are not visible among them.

This is so as client side code will perhaps be transpiled to javascript and as server side code will deal with server side resources as database, etc.

You will define your views, menus, etc in the client side project while you will deal with the database inside your server side project. You will use the shared code project to define the services that will allow the client side to communicate with the server side, and to define the classes that will appear as parameters or results of the services methods.

Please note that while services are defined as simple interfaces with simple methods, the client side will use these methods asynchronously. This is so as calls from javascript must be asynchronous and, as we will finally deploy to pure html/javascript, this must be preserved. 
