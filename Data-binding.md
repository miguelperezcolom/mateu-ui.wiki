In mateu-ui you do not access field values directly.

Instead, you access the data model which is automatically created and binded to your view fields.

So, each view has its own data model and you will use it both for updating your view and for reading the values that have been entered in your fields.

This is the big picture:

![Data binding](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/databinding1.png?raw=true)


For each view's field there will be a matching property in the view's datastore identified by the field id.

Please note that the data model is just a key-value map with some extras, so it can easily be serialized as json, sent to the server or whatever.

This way of work is quite useful as you can easily interchange with the server all the view data, or serialize it.


> NOTA: añadir utilidad para ver data serializado, insertar json data

```java
```
 

You can also use it to reproduce a concrete state of your app or for doing unit testing.


## Reading and modifying field values

As we have just seen, in mateu-ui you do not use fields to read / write values from / to our fields. Instead, we use the binded properties in our view's datastore.

Here follows an example

```java

package com.sample.helloWorld;

import com.google.common.collect.Lists;
import io.mateu.ui.core.client.app.AbstractAction;
import io.mateu.ui.core.client.app.MateuUI;
import io.mateu.ui.core.client.components.fields.TextField;
import io.mateu.ui.core.client.views.AbstractView;

import java.util.List;

/**
 * Created by miguel on 12/6/17.
 */
public class MyFirstView extends AbstractView {
    @Override
    public String getTitle() {
        return "My first view";
    }

    @Override
    public List<AbstractAction> createActions() {
        return Lists.newArrayList(
                new AbstractAction("Show") {
                    @Override
                    public void run() {
                        MateuUI.alert(getData().get("field1"));
                    }
                }
                , new AbstractAction("Set") {
                    @Override
                    public void run() {
                        getData().set("field1", "Hola!");
                    }
                }
        );
    }

    @Override
    public void build() {
        add(new TextField("field1", "Field 1"));
        add(new TextField("field2", "Field 2"));
        add(new TextField("field1", "Field 1 again"));
    }
}


```


## Listeners

We can attach listeners to our view so we can fire some logic when a value changes.

This can be useful for instance to show/hide some content depending on a field's value.

You will usually attach them during the build phase, as follows:

```java

    @Override
    public void build() {
        add(new TextField("field1", "Field 1"));
        add(new TextField("field2", "Field 2"));
        add(new TextField("field1", "Field 1 again"));
        
        addPropertyListener("field1", new ChangeListener() {
            @Override
            public void changed(Object oldValue, Object newValue) {
                MateuUI.alert("field1 changed from " + oldValue 
                              + " to " + newValue);    
            }
        });
    }
```

> atributo <--> atributo

> conversor

> serialización

> binding unidirecional vs bidirecional
