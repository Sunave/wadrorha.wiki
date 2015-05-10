# Latr
Simple web application for saving your links or other tasks, so you can get back to them later. First you create an user account, after that a list for your items, and finally add the items. Lists and items support tags. 

**NOTE:** *Project is currently in the middle of implementation, so the source doesn't yet support all these features.*

## UML
![UML](http://yuml.me/dec91e83)

## Board
Trello board of project [in here](https://trello.com/b/glLezLDV).

## Testing
Tests are written mainly for signed in users, and concentrate on how units should work, not so much on how they shouldn’t. Mainly unit tests for controllers, most of the views, routing, and item and list validations. Not many integration tests. Community controller tests are not implemented.

## Hours
Hours used for the project. 

|Date|Hours|Tasks|
|---|---|---|
|6.3.|4h|Started project, database design and initial UML, picking Gems, getting to know Devise, CanCan and user authentication in general.|
|13.3.|10min|Fixed UML, learning MD markdown format, updating README.md.|
|16.3.|3h|Added Bootswatch theme, added and configured Devise, added User model and Lists, modified layouts.|
|17.3.|3h|Continued with configuring Devise, reading and learning Devise documentation, started writing tests, researched compatibility issues between Devise and tests.|
|18.3.|5h|Wrote tests, which appeared to be very slow, when you don't yet know if the test fails because of the test itself or a failure in the target of test. Configured Simplecov, Codeclimate, Heroku and Travis.|
|19.3.|4h|Added Item, designed and implemented how views should work.|
|8.4.|15min|Wrote (this) initial wiki. |
|9.4.|2h|Continued designing and implemented views, made controller changes to support new views, research on how to configure DNS records for custom domain.|
|21.4.|1h|Implementing tags.|
|23.4.|4h|Implementing tags and CanCanCan|
|26.4.|2h|Implementing Community, saving last seen list to session|
|27.4.|6h|Tag autocomplete, item priority, list privacy, access control for community management, UI changes|
|8.5.|6h|Writing and debugging tests.|