As our app grows we will need to organize it somehow.

Mateu-ui provides **areas** and **modules** for doing that.

Areas have a name and they appear at the main app menu, so the user can easily switch between areas.

You are at every moment inside a concrete area.

When you are working at an area, only the menus for this area (besides the main app menu) are visible.

Area's menu is provided by modules.

An area can have a list of modules and each module provides a list of menu options.

![areas and modules](http://yuml.me/2a773e1f.svg)

http://yuml.me/edit/2a773e1f

Obviously areas and modules can reside in different projects, distributed in separate artifacts or whatever. Remember we are in java ;)
