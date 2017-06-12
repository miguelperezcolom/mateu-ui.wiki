We can create quite complex forms with mateu-ui.

Besides text fields we can add date, date and time, file upload, integer and double fields, checkboxes, comboboxes and grids, tabs and some other things. 

At the end of this manual you'll find a complete list of supported fields and components.

Here I will try to explain some of the key features of mateu-ui views.

## Fluent coding

Whenever possible I have tried to allow fluent style coding, like in the example below:

```java
new BaseView("Text view").add(new TextField("name", "Name"))
                .add(new TextField("surname", "Surname"))
                .startRow().add(new DateField("birthDate", "Birth date"))
                .add(new CheckBoxField("beerAdict", "Likes beer"));
```

## Fields disposition

By default mateu-ui will correctly distribute the view content, in a responsive way, like in the example below

![Default content disposition](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/pantallazox6.png?raw=true)

Please note that mateu-ui is not a usual ui framework. Here you only need to worry about which content you want inside your view, and you can asume that mateu-ui will layout it for you.

> repasar este concepto

## Semantic UI

One of the main attributes of mateu-ui is being higher level than the usual UI frameworks.

Mate-ui provides a set of UI components inspired in https://semantic-ui.com/

Some of them are:

- card
- comment
- ... 

## Dynamic content

When you build your view there use to be parts of that view that must be shown or hidden according to some of the values.

For instance, depending on the type of object some attributes apply and some attributes do not.

To accomplish this, we attach listeners to the data model attributes to hide / show view content.

```java
```

If you do not want to show / hide view content but add / remove content you can also do it.

Here you have and example:

```java
```

## Calculated values

In your views you will surely also need to show calculated values. E.g. values that depend on some attributes of your data.

To accomplish this we will again attach listeners to our data attributes to update those calculated values when the source values change.

Here you have an example:

```java
````



