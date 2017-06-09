A mateu-UI app has:

- public content
- private content
- a menu, which guides us to our app content

By content I mean a set of views and actions.

As soon as you declare private content mateu-ui will provide authentication.

The user will only see the public content until he authenticates. Since then he will be able to see the private content.

## Areas and modules

Our **content** will be organized in **areas** and **modules**, so an app will provide a list of areas, and each area will provide a name and a list of modules and each module provides a list of menu options. 


![App topology](http://yuml.me/c07265c0.svg)

http://yuml.me/edit/c07265c0



When running the web version of our app the user will only work inside an area at a moment and he will only see the menus of that area.

The user is able to switch between areas by using the app menu.

Each area and module tells if it is public, private or both. Inside each module, we can decide which menu entries are shown according to the session data or whatever(remember this is an imperative user interface).

This organization allows us to have a modular development, so we can share areas or modules among different applications. We can also extend and override areas and modules, even the whole app. Remember we are in java ;)

## Additional functionalities for free

Mateu-ui provides you some added functionalities for free:

- recently opened views
- last searches
- forgotten password

> revisar que hay que hacer para que sean permanentes (por usuario)




