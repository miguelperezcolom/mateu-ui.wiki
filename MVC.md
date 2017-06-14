Model View Controller (MVC) means that when you ask to open a view the controller checks the model and, according to model's response, one view or another is actually shown.

![mvc basic schema](http://yuml.me/55dcea4c.svg)

http://yuml.me/edit/55dcea4c

I have added some MVC pattern support mainly because of private content.

One clear example of MVC is when you ask for private content: if you are already authenticated you will see the private content but, if you are not authenticated, a login view will be shown.

Here you have a sequence diagram showing how MVC works on mateu-ui:

![mvc sequence diagram](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/mvc_sequence_diagram.png?raw=true)

So, when you call MateuUI.open(view) the port will call the view's method onOpen(UserData) to know which view must actually be opened.

This is the default implementation of the onOpen() method, which you should override if you want to use the mateu-ui's MVC pattern:

```java
public abstract class AbstractView {

    ...

    public AbstractView onOpen(UserData user) {
        return this;
    }

    ...

}
```

> añadir ejemplo de AbstractAuthenticatedView

> añadir ejemplo con @PrivateContent

I must say that I have never used MVC patterns when creating my apps with mateu-ui as private menu options are not visible unless you are already athenticated but there is one case when it's desirable.

This case is when you copy / paste the url of a private view. Here MVC applies and it's desirable to be sure that no one can see that content unless he is authenticated.



   