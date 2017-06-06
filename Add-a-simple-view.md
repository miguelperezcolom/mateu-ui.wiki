Ok. Now let's add a simple view.

To do so, we will create a new class called MyFirstView:

```java
package com.sample.helloWorld;

import io.mateu.ui.core.client.components.fields.TextField;
import io.mateu.ui.core.client.views.AbstractForm;
import io.mateu.ui.core.client.views.AbstractView;
import io.mateu.ui.core.client.views.ViewForm;

/**
 * Created by miguel on 6/6/17.
 */
public class MyFirstView extends AbstractView {
    @Override
    public String getTitle() {
        return "My first view";
    }

    @Override
    public AbstractForm createForm() {
        return new ViewForm(this).add(new TextField("name", "Name"));
    }
}

```

And then we will modify one of the menu options to open our view:


```java
    , new AbstractAction("Open my first view") {
        @Override
        public void run() {
            MateuUI.openView(new MyFirstView());
        }
    });
````

When we choose the menu option we will see our view opened:

![My first view](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/pantallazox4.png?raw=true)
