Dialogs are views but, instead than being shown our app's main window, they are shown as a popup.

Also, their actions are shown in a footer instead of being shown on top of our view.

Here you have an example:

```java
        MateuUI.openView(new AbstractDialog() {
            @Override
            public void onOk(Data data) {
                MateuUI.alert("Your name is " 
                        + data.get("name") + "!");
            }

            @Override
            public String getTitle() {
                return "My first dialog";
            }

            @Override
            public void build() {
                add(new TextField("name", "Name"));
            }
        });
```

And this will be the result:

![Dialog example](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/pantallazox8.png?raw=true)
