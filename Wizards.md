Imagine that, in order to launch a process, you need to gather quite a lot of information from the user.

Also imagine that some of the fields are required (or not) depending on on the value entered on previous fields.

If this is the situation, perhaps you would like to use a wizard.

In fact, everyone knows what a wizard is ;)
  
Here you have an example of wizard using mateu-ui:

```java
        MateuUI.openView(
            new BaseWizard("My first wizard") {
                @Override
                public void onOk() throws Exception {
                    MateuUI.alert("Your name is " + get("name")
                    + " and your address is " + get("address"));
                }
            }
                .addPage(new BaseWizardPageView("Step 1") {
                    @Override
                    public void build() {
                        add(new TextField("name", "Name"));
                    }
                })
                .addPage(new BaseWizardPageView("Step 2") {
                    @Override
                    public void build() {
                        add(new TextField("address", "Address"));
                    }
                })
        );

```

And here you have how it looks like:

> añadir pantallazo