One of my main concerns when I started working with mateu-ui was about components.

I wanted a framework which should support components, so I should be able to reuse them along my app.

Also I wanted them to be extensible so I could create new components by extending already created ones and overriding something.

By using java to define our app all this came out of the box.

When you define your app with mateu-ui you are continuously extending already created components.

For instance, I can create a component for selecting a customer by extending a SqlComboBoxField:

```java

package com.sample.helloWorld;

import io.mateu.ui.core.client.components.fields.SqlComboBoxField;

/**
 * Created by miguel on 13/6/17.
 */
public class CustomerField extends SqlComboBoxField {
    public CustomerField(String id, String label) {
        super(id, label, "select id, name from customer order by name");
    }

}

```

So, every time a want my user to select a customer, I only have to use my own CustomerField.

If later I think it would be better to use an autocomplete field to select a customer I only need to change my CustomerField and it will be updated wherever I use it in my whole app.

```java
package com.sample.helloWorld;

import io.mateu.ui.core.client.components.fields.SqlAutocompleteField;

/**
 * Created by miguel on 13/6/17.
 */
public class CustomerField extends SqlAutocompleteField {
    public CustomerField(String id, String label) {
        super(id, label, "select id, name from customer order by name");
    }

}
```


I can even extend a whole app

```java
package com.sample.helloWorld;

import io.mateu.ui.core.client.app.AbstractArea;
import io.mateu.ui.core.client.app.AbstractModule;

import java.util.List;

/**
 * Created by miguel on 13/6/17.
 */
public class PMApp extends ERPApp {

    @Override
    public String getName() {
        return "My PMS";
    }

    @Override
    public List<AbstractArea> getAreas() {
        List<AbstractArea> areas = super.getAreas();
        
        // add a new area for my vertical solution
        // with its own menus, etc...        
        areas.add(new PMSArea());
        return null;
    }
    
}
```
  