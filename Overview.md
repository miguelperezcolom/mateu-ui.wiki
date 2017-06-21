Mateu-UI is a framework for easily writing apps, mainly backoffice apps, and something more.

I think the following image can give you a quick view of what matu-ui is about.

![big picture](https://github.com/miguelperezcolom/mateu-ui/blob/master/doc/images/diagrama1.png?raw=true)


In fact, mateu-ui is part of a bigger framework (mateu-app) which includes:

- mateu-ui: a framework for building UIs
- mateu-mdd: a framework for building apps by annotating our entities



## Mateu-ui's apps

An app usually has public and private content, a menu, authentication mechanism, etc.

Why not having tool which lets me describe my app in those terms? A way to just say which will be our app menu, etc.

And more over, why must I bother about UI? I just want to build an app which satisfies my business requirements. In XXI century I should be able to do it in an easy way and get a decent UI.

That's one of the points that mateu-ui aims to address.   

By means of java classes and interfaces mateu-ui is giving you a way for describing your app at a high level, so you do not have to build each component of your app if you do not want to.

In addition usual app functionalities like "recently opened views", "last searches" or "forgot password" are already there for you. You do not even have to declare them.  

## Develop in desktop, deploy to web

Mateu-ui is positioned on top of low level frameworks and libraries, allowing us to write our apps without dealing with the particularities of each UI technology.

![Mateu-ui on top of other technologies](http://yuml.me/ce313b38.svg)

http://yuml.me/edit/ce313b38

Mateu-ui aims to protect us against all these new awesome technologies both making easier and speeding up our development.

With mateu-ui we can develop our app in an agnostic way in term of UI technology and, if a new wonderful UI technology or framework arises, we can just add a new port and deploy our app using this new port.

Presently you will develop in desktop with the javafx port and deploy to web using the vaadin port.

![Develop in desktop, deploy anywhere](http://yuml.me/66de0afc.svg)

http://yuml.me/edit/66de0afc

## java, kotlin and scala

All of the ports consume the compiled bytecode so you can write your code in your preferred language: java, kotlin or scala.

## Features and goals

Here some features:

- it is intended for building business applications (not for building websites. In order to do that please check mateu-cms)
- it is for developers
- you only need to know basic java (not html, no javascript, no ...)
- define your screens using fluent style, plain java
- take advantage of java (inheritance, polymorphism, anonymous classes, ...) when building your ui


It aims to reach several goals:

- protect you against technology trends
- let you focus on business problems, not on ui
- hide client-server communication implementation
- limit developer freedom (yes, I know it does not sound nice, but it is very important) by forcing good practices

As a summary, I would say that I get a lot of good things from other awesome frameworks and I put them together in the same place.

I hope you like it ;)
