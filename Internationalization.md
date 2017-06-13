If you intend to deliver your application to users from different countries perhaps you will be interested on mateu-uis's internationalization support.

These are the methods that you need to override to use mateu-ui's internationlization support:

```java
package com.sample.helloWorld;

import io.mateu.ui.core.client.app.AbstractApplication;
import io.mateu.ui.core.client.app.AbstractArea;

import java.util.Arrays;
import java.util.List;
import java.util.Map;

/**
 * Created by miguel on 13/6/17.
 */
public class ERPApp extends AbstractApplication {

    ...

    // load on app startup
    private static Map<String, Map<String, String>> translations = null;

    @Override
    public List<String> getSupportedLanguages() {
        return Arrays.asList("es", "en", "fr", "de");
    }

    @Override
    public String getOriginLanguage() {
        return "es";
    }

    @Override
    public String translate(String text, String toLanguage) {
        String translation = translations.get(toLanguage).get(text);
        if (translation == null) {
            askForTranslation(text, getOriginLanguage(), toLanguage);
            return null;
        } else
        return translation;
    }

    @Override
    public void askForTranslation(String text, String fromLanguage, 
                                                    String toLanguage) {
        // do whatever to solve this pending translation for next app executions
    }
}
``` 


You can solve translations the way you want (e.g by storing translations in a database, by using java's property's files or by calling google's translator api).

In general all labels, column titles, menu options and view titles will be translated. 

You can translate simple texts or you can use keys. You can easily support both options, but it's up to you how you solve it. 

By default mateu-ui will use the browser language but when the user authenticates the UI will switch to user's preferred language. To allow this you will need to say which is the preferred language for a user when he authenticates:

```java
/**
 * Created by miguel on 1/1/17.
 */
public class SampleApp extends BaseServerSideApp implements ServerSideApp {
    
    ...

    @Override
    public UserData authenticate(String login, String password) throws Exception {
            ...
            UserData d = new UserData();
            ...
            d.setPreferredLanguage("es");
            return d;
        }
    }


    ...

}
```

