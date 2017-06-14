If we have private content inside our app we will need to add authentication behaviour.

It will happen automatically as soon as we declare some of our content (area or module) as private.

Anyway, we can force it by overwriting the isAuthenticationNeeded() method in our app:

```java

public class HelloWorldApp extends BaseApplication
{

    ...

    @Override
    public boolean isAuthenticationNeeded() {
        return true;
    }

    ...

}

```

We can also mark a view as private by using the @PrivateContent annotation.

```java
```

> completar con un ejemplo

## Server side code for authentication

We will need to tell our mateu-ui how to validate a user credentials. To do so, we must just overwrite some methods of our ServerSideApp app which we already show when creating our first sql list view:


```java

/**
 * Created by miguel on 1/1/17.
 */
public class SampleApp extends BaseServerSideApp implements ServerSideApp {
    
    ...

    @Override
    public UserData authenticate(String login, String password) throws Exception {
        if (login == null || "".equals(login.trim())) 
                     throw new Exception("Login can not be empty");
        else if (password == null || "".equals(password.trim())) 
                     throw new Exception("Password can not be empty");
        else if (!password.equalsIgnoreCase(login)) 
                     throw new Exception("Wrong password");
        else {
            UserData d = new UserData();
            d.setLogin(login);
            d.setName("Miguel Pérez");
            d.setEmail("miguelperezcolom@gmail.com");
            d.setPermissions(Arrays.asList(1, 2, 3));
            return d;
        }
    }

    @Override
    public void changePassword(String login, 
                               String oldPassword, 
                               String newPassword) throws Exception {
        if (!login.equals(oldPassword)) 
                  throw new Exception("Present password is wrong");
    }

    public UserData signUp(String login, String name, String email, String password) throws Throwable {
        throw new Exception("Not supported");
    }

    public String recoverPassword(String loginOrPassword) throws Throwable {
        return "We have sent you an email with your password. Please check";
    }

    ...

}


```

## Sign up

You can decide wether a user can sign up (create a new account) or not in your app class.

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

    @Override
    public boolean isSignUpSupported() {
        return true;
    }
}

```

And the you must override the signUp method in your server side app's code to do whatever you have to do (e.g. creating a new database record, ...)

```java
package com.sample.helloWorld;

import io.mateu.ui.core.server.BaseServerSideApp;
import io.mateu.ui.core.shared.UserData;


/**
 * Created by miguel on 10/6/17.
 */
public class MyServerSideApp extends BaseServerSideApp {
    ...

    public UserData signUp(String login, String name, String email, String password) throws Throwable {
        throw new Exception("Not supported");
    }

    ...
}
```


## Google Sign-on as default authentication

> si permitimos que entre cualquiera, o si antes lo hemos dado de alta en nuestro sistema. Algo del tipo validateGoogleUser() que devuelve un UserData con nuestros permisos o lanza una excepción.

> lo completamos con nuestros permisos

> api id utilizando un propiedad de la jvm o en el código, como un fichero mateu-app.properties. También sobreescribiendo un método en nuestra app

## Provide your own authentication logic

From this moment, a "login" option appears so a user can authenticate and access the private side of our app.

To authenticate a user will have to enter a login and password.

A user is also able to recover its password by entering its login or email.

Once we have authenticated we can change our password, edit our profile (name and email) or upload a photo.

## Override the default logic behind authentication

Mateu-ui provides a dummy logic for authentication feature.
 
You will want to provide your our logic to allow user authentication. 



 