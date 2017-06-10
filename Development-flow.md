The usual development flow is explained here:

![development flow activity diagram](http://yuml.me/f4734aba.svg)

http://yuml.me/edit/6ec59219


Once you have created your project add your own menus, views, etc to the app and run / debug as many times as needed (locally, using the javafx port) using the provided plugin.

    mvn test -P run-locally

At any moment you can test the web variant of your app by issuing

    mvn jetty:run


And opening the url http://localhost:8080 in your browser.


Finally you will create the war and deploy it to a servlet container.

    mvn deploy  

## Tip

For debugging you app it is faster to do it by running directly the xxxx class.

Also useful when you have your project splitted in several modules.

> completar