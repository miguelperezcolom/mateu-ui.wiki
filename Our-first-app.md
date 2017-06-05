First you will have to create a new project using our maven/gradle archetype:

    mvn -B archetype:generate -DarchetypeGroupId=io.mateu.archetypes -DarchetypeArtifactId=serverside-app-quickstart-archetype -DarchetypeVersion=1.0-SNAPSHOT -DgroupId=org.test -DartifactId=mateu-app -Dversion=1.0-SNAPSHOT
    cd mateu-app
    mvn package mateu-ui:run

This will run the hello world app.

![Hello world running](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/pantallazox1.png?raw=true)

And this is the code which runs this simple application:

```java
package io.mateu;

import io.mateu.ui.core.client.app.*;

import java.util.Arrays;
import java.util.List;

/**
 * Hello world!
 *
 */
@io.mateu.ui.core.client.app.App
public class App extends AbstractApplication
{
    public String getName() {
        return "Test application";
    }

    public List<AbstractArea> getAreas() {
        return Arrays.asList((AbstractArea) new AbstractArea("All") {
            @Override
            public List<AbstractModule> getModules() {
                return Arrays.asList((AbstractModule) new AbstractModule() {
                    @Override
                    public List<MenuEntry> getMenu() {
                        return Arrays.asList((MenuEntry) new AbstractAction("Saludar") {
                            public void run() {
                                MateuUI.alert("Hola!");
                            }
                        }
                        , (MenuEntry) new AbstractAction("Eco") {
                                    public void run() {
                                        ((ServicioAsync)MateuUI.create(Servicio.class)).eco("eco eco...", 
                                        new Callback<String>() {
                                            @Override
                                            public void onSuccess(String result) {
                                                MateuUI.alert("returned " + result);
                                            }
                                        });
                                    }
                                }
                                );
                    }
                });
            }
        });
    }
}
```

From this point you only have to create your own app from it.




