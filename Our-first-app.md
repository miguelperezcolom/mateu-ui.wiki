First you will have to create a new project using our maven/gradle archetype:

    mvn -B archetype:generate -DarchetypeGroupId=io.mateu.archetypes -DarchetypeArtifactId=serverside-app-quickstart-archetype -DarchetypeVersion=1.0-SNAPSHOT -DgroupId=org.test -DartifactId=mateu-app -Dversion=1.0-SNAPSHOT
    cd mateu-app
    mvn test -P run-locally


This will create your project with a simple app class inside and, finally, it will run the hello world app.

![Hello world running](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/pantallazox1.png?raw=true)

And this is the code which runs this simple application:

```java
package com.sample.helloWorld;

import com.google.common.collect.Lists;
import io.mateu.ui.core.client.app.*;

import java.util.Arrays;
import java.util.List;

/**
 * Hello world!
 *
 */
public class HelloWorldApp extends BaseApplication
{
    public String getName() {
        return "Hello world application";
    }

    @Override
    public List<MenuEntry> getMenu() {
        return Lists.newArrayList(new AbstractAction("Say hello") {
            @Override
            public void run() {
                MateuUI.alert("Hello!");
            }
        });
    }
}

```

Also, you can run the web app version. Just run

    mvn jetty:run

And open your browser at http://localhost:8080

![Web app version](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/pantallazox2.png?raw=true)



The rest of this manual will show us how to create our app using mateu-ui framework.


## Available archetypes

There are several archetypes available.

Group id | Archetype Id | Version | Description
-------- | ------------ | ------- | -----------
io.matey.arhetypes | simple client side | 0.1 | use this when you want to create the simplest mateu-ui app, wit no server side code
io.matey.arhetypes | simple client side | 0.1 | use this when you want to create the simplest mateu-ui app, wit no server side code
io.matey.arhetypes | simple client side | 0.1 | use this when you want to create the simplest mateu-ui app, wit no server side code
io.matey.arhetypes | simple client side | 0.1 | use this when you want to create the simplest mateu-ui app, wit no server side code
 
Use the one that better fits your needs.
