There are 2 ways of building your mateu-ui app

- as a server side app
- as a client side app

In server side apps all of your mateu-ui app runs inside the server, and the client side UI is updated when needed.

For client side apps all of your mateu-ui app is transpiled to javascript and run in the browser.

There is a chapter of this user manual dedicated to server side vs client side apps.

## Server side apps

For server side apps there is no need to communicate with the server, as your code is in fact already running inside the server.

![server side app](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/serversideapp.png?raw=true)

This means that you can access your server side resources (e.g. database, file system, ...) directly from your UI code.


## Client side apps

In client side apps you need to create a communication layer to call server side code from you mateu-ui app.

![client side app](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/clientsideapp.png?raw=true)


You will create the communication layer by publishing web services.

To publish a web services you should always follow this list:

- create the interface which defines your service
- create the implementation class on your server side code
- consume the web service from your client side code

To define your web service you only need to create a java interface and annotate it with the @Service annotation

```java
package com.sample.shared;

import io.mateu.ui.core.communication.Service;

/**
 * Created by miguel on 7/6/17.
 */
@Service
public interface MyFirstService {

    public String echo(String msg);

}
```

> path automático, sobreescribible utilizando los atributos de la anotación @Service si queremos atacar una url concreta

Remember this interface must be accesible from both the client side and the server side code. I usually create a client, a shared and a server module. The I add the shared module as a dependency for both the client and the server modules.

To create the server side implementation you only need to create a java class that implements your service interface.

```java
package com.sample.server;

import com.sample.shared.MyFirstService;

/**
 * Created by miguel on 7/6/17.
 */
public class MyFirstServiceImpl implements MyFirstService {
    @Override
    public String echo(String msg) {
        System.out.println("This happens in the server");
        return msg;
    }
}

```

This class would be placed in the server module.

To consume this service from your client side code you would follow this pattern:

```java
    ((MyFirstServiceAsync)MateuUI.create(MyFirstService.class)).echo("Eco eco!", 
      new Callback<String>() {
        @Override
        public void onSuccess(String result) {
            MateuUI.alert("Server returned " + result);
        }
    });
```

Please note that you must consume the web service in an asynchronous way. This is so as this code will be transpiled to javascript and will run in a browser, so it is better to .

> añadir método T MateuUI.getInstance(T) para instanciar el cliente asíncrono

> considerar cliente síncrono

> considerar auto discovery vs package and classes names convention

The good point is that mateu-ui will create the asynchronous client for us, so we only need to use it.


   


  
