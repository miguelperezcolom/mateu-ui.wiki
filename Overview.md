Mateu-UI is a framework for easily writing apps, mainly backoffice apps.

![big picture](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/diagrama1.png?raw=true)


## Mateu-ui's apps

An app usually has public and private content, a menu, authentication mechanism, etc.

Why not having exactly that? A way to just say which will be our app menu, etc.

That's one of the points that mateu-ui aims to address.   

By means of java classes and interfaces mateu-ui is giving you a way for describing your app at a high level, so you do not have to build each component of your app if you do not want to.

Usual app functionalities like recently opened views, last searches or forgot password are already there for you. You do not even have to declare them.  

## Develop in desktop, deploy to web

Mateu-ui positions itself on top of the lower level frameworks and libraries, allowing us to write our apps without dealing with the particularities of each UI technology.

![Mateu-ui on top of other technologies](http://yuml.me/172645d9.svg)

http://yuml.me/edit/172645d9

Mateu-ui aims to protect us against all these new awesome technologies and easy and speed up our development.

With mateu-ui we will develop our app in a UI technology agnostic way and, if a new awesome UI technology or framework arises, we will just add a new port and deploy our app using this new port.

Presently you will develop in desktop with the javafx port and deploy to web using the vaadin port.

![Develop in desktop, deploy anywhere](http://yuml.me/66de0afc.svg)

http://yuml.me/edit/66de0afc

## java, kotlin and scala

All of the ports consume the compiled bytecode so you can write your code in your preferred language: java, kotlin or scala.

## Features and goals

Here some features:

- it is for building business applications (not for building websites. For doing that please check mateu-cms)
- it is for developers
- you only need to know basic java (not html, no javascript, no ...)
- define your screens using fluent style, plain java
- take advantage of java (inheritance, polymorphism, anonymous classes, ...) when building your ui


It aims to reach several goals:

- protect you against technologies trends
- let you focus on business problems, not on ui
- hide client-server communication implementation
- limit developer freedom (yes, I know it does not sound nice, but it is very important) by forcing good practices

As a summary, I would say that I get a lot of good things from other awesome frameworks and I put them together in the same place.

I hope you like it ;)
