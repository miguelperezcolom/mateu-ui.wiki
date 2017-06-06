The first thing that you guess is how to add your own options to the app menu.

Quite easy, just modify the getMenu() method of your app:

```java
    @Override
    public List<MenuEntry> getMenu() {
        return Lists.newArrayList(new AbstractAction("Say hello") {
            @Override
            public void run() {
                MateuUI.alert("Hello!");
            }
        }
        , new AbstractAction("Say 2") {
            @Override
            public void run() {
                MateuUI.alert("2!");
            }
        });
    }
``` 

And, if you want to add a submenu:

```java
@Override
    public List<MenuEntry> getMenu() {
        return Lists.newArrayList(new AbstractAction("Say hello") {
                                      @Override
                                      public void run() {
                                          MateuUI.alert("Hello!");
                                      }
                                  }
                , new AbstractMenu("My first submenu") {
                    @Override
                    public List<MenuEntry> getEntries() {
                        return Lists.newArrayList(
                                new AbstractAction("Say 3") {
                                    @Override
                                    public void run() {
                                        MateuUI.alert("3!");
                                    }
                                }
                                , new AbstractAction("Say 4") {
                                    @Override
                                    public void run() {
                                        MateuUI.alert("4!");
                                    }
                                });
                    }
                }
                , new AbstractAction("Say 2") {
                    @Override
                    public void run() {
                        MateuUI.alert("2!");
                    }
                });
    }
```

This is the result:


![New menu options added](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/pantallazox3.png?raw=true)
