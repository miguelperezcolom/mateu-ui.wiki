With mateu ui you can build client side and server side apps.

## What's the difference?

Mateu-ui apps are finally deployed to web.

Presently I use Vaadin to build the web version of our app, more concretely a vaadin server side web app.

This allows us to create **server side apps** so that we can do from inside our UI code what we would do in our server side code without creating a communication layer, as all our code runs in the server.

![server side app](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/serversideapp.png?raw=true)

So, we can query our database, create a file, or whatever we want from our ui code. We do not need to create separate layers for client side to define the user interface and server side to interact with our server resources (like database, etc).

The whole app state (which views are shown, which values are held by each field, ...) is kept is using the user session in the app server. 

On the other hand, **client side apps** do not interact with server side resources. We use mateu-ui to only define our user interface and we put our server side code in another project. To allow our client side tode to reach our server side code we create a communication layer using mateu-rpc.

![client side app](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/clientsideapp.png?raw=true)


Here the whole app state is kept in the user's browser. There is no session at the server side an so we can restart our app server without affecting already logged in users. 

Client side apps will eventually be transpiled to javascript (using GWT, teavm, kotlinjs) to create awesome web user interfaces, so our client side code will have some restrictions.

## Pros and cons of each option

Not everything that shines is gold ;)

Client Side | Server side
----------- | -----------
weight is at the client | weight is at the server
more scalable | also scalable, but you need more servers
more time to initiate the user interface, less to navigate | starts faster, but slower for every action like opening views
several ports / technologies when deploying | tied to vaadin port
needs a communication tier to talk to server side code | no need to create services to expose our server side logic
less network traffic | more network traffic 


## Why should I choose the server-side mode?

Because you do not want to create services to expose your server side logic.

## Why should I choose the client-side mode?

Because you don't want tie yourself to vaadin's port of mateu-ui, because you want to build more scalable apps by moving the ui code to the client's navigator instead of overloading your server, or to save client-server traffic. 

  