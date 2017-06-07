Mateu-UI is a framework for easily writing apps, mainly backoffice apps.

It positions itself on top of the lower level frameworks and libraries, allowing us to write our apps without dealing with the particularities of each UI technology.

![big picture](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/diagrama1.png?raw=true)



It is born as an answer to 2 needs: protect us against all these new awesome technologies and easy and speed up our development.

It also provides a set of high level classes and interfaces to easily create our app components (like CRUDs, editors, etc).

So, we will develop our app in a UI technology agnostic way and, if a new awesome UI technology or framework arises, we will just add a new port and deploy our app using this new port.

Here some features:

- it is for building bussiness applications (not for building websites. For doing that please check mateu-cms)
- it is for developers
- you only need to know basic java (not html, no javascript, no ...)
- define your screens using fluent style, plain java
- take advantage of java (inheritance, polymorphism, anonymous classes, ...) when building your ui


It aims to reach several goals:

- protect you against technologies trends
- let you focus on bussiness problems, not on ui
- hide client-server communication implementation
- limit developer freedom (yes, I know it does not sound nice, but it is very important) by forcing good practices

As a summary, I would say that I get a lot of good things from other awesome frameworks and I put them together in the same place.

I hope you like it ;)
