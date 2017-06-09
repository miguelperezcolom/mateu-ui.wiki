The usual development flow is explained here:

![development flow activity diagram](http://yuml.me/f4734aba.svg)

http://yuml.me/edit/6ec59219


Once you have created your project add your own menus, views, etc to the app and run / debug as many times as needed (locally, using the javafx port) using the provided plugin.

    mvn test -P run-locally


Then create the war and, optionally, deploy it to a servlet container.

    mvn deploy  

