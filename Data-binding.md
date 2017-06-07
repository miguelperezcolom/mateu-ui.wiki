In mateu-ui you do not access field values directly.

Instead, you access the data model which is automatically created and binded to your view fields.

So, each view has its own data model and you will use it both for updating your view and for reading the values that have been entered in your fields.

This is the big picture:



This way of work is quite useful as you can easily interchange with the server all the view data, or serialize it.

> NOTA: añadir utilidad para ver data serializado, insertar json data

```java
```
 

You can also use it to reproduce a concrete state of your app or for doing unit testing.


## Reading field values

Here follows an example

```java
```

## Modifying field values
    
Here follows an example

```java
```
