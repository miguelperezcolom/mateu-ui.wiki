If we have private content inside our app we will need to add authentication behaviour.

It will happen automatically as soon as we declare some of our content as private.

Anyway, we can force if y overwriting the isAuthenticationNeeded() method in our app:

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

## Sign up

You can decide wether a user can sign up (create a new account) or not.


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



 