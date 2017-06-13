If you intend to deliver your application to users from different countries perhaps you will be iterested on mateu-uis's internationalization support.

To make your app multilanguage you first need to say which languages will be supported:

```java
```

And then you must override the translate method in your app:

```java
```

You can do it the way you want (e.g by storing translations in a database, by using java's property's files or by calling google's translator api).

In general all labels, column titles, menu options and view titles will be translated. 

You can translate simple texts or you can use keys


> nuevas traducciones!


By default mateu-ui will use the browser language but when the user authenticates the UI will switch to user's preferred language. To allow this you will need to say which is the preferred language for a user when he authenticates:

```java
```

