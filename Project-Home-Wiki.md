# Welcome to the SOEN 341 - TEAM F wiki! #

## TEAM MEMBERS ##

40060118 - Arnav Bhardwaj **(Team Lead)**  
26902138 - Sebastien Ong Tone  
27010273 - Joshua Kukulsky  
40007087 - Nicholas Gattuso  
40016804 - Mario Bastiampillai  
27771959 - Darrin Fong  
27875053 - Mohamad Ghalayini  
27502303 - Siamak Samie  

## TEAM WEBPAGE  

[MakerHub](https://makerhub-ssamie.c9users.io) 

## BACKLOGS  

[Product and Sprint Backlogs](https://github.com/Songtone/SOEN341TEAMF/projects/1?)  

## CODING STYLE  

* The single responsibility principle was used, meaning that every class within the project has responsibility over one functionality. This was used to ensure the maintainability of the code, making it more modular and efficient.

* The principle of code reuse was utilized throughout the project, previous or existing code was used upon which changes were made to meet the requirements of the task to be fulfilled. 

* Camel casing was used extensively throughout the project in order to follow proper programming practice.

* Routing should all be done in routes page. If you want to route something on an event in it's own js file, use flowrouter. go to specifiy new link and then complete route in routes.js. All blaze layouts renders should be done in the same place.

* All Templates should have its own page and be put in the templates folder.

* All events triggered at a specific page should be handled in that page's own js file. ex: all events that occur in the post template should be in post.js. All these js files should be placed in a js folder inside of client. (This is not currently the case for some of the code and it should be fixed).

* Every template should have its own css file. Also not currently the case but it should be.

* All new collections need to be specified in the collections.js file inside of the lib folder.

*issue [#125](https://github.com/Songtone/SOEN341TEAMF/issues/125)

## ARCHITECTURE 

* The software architecture pattern of Model-View-Controller(MVC) was followed in order to improve code reuse.

* Model: Control the data, logic, and different rules for our software application.

* View: The type of output information for the logged in user

* Controller: Responsible for collecting the input from the user. 

* The software architecture code quality guidelines of functionality, extensibility, maintainability and efficiency were followed.

* issue [#136](https://github.com/Songtone/SOEN341TEAMF/issues/136)

## ISSUE FORMAT 

**Creating Issues:**

- User-Feature    (Issue 1)  "As a user, I would like a profile page"
  - Sub-Feature   (Issue 2)  "Implement profile picture upload"
  - Sub-Feature   (Issue 3)  "Implement editing of Username"
  - ...

**Closing Issues:**
Sub-Features close when their code has been implemented/merged into master.
User-Features close when all related Sub-Features close.

**Labeling Issues:**
Tag each Issue with one of each of the following Tags:
**type,  feature,  info,  priority,  risk**

* issue [#60](https://github.com/Songtone/SOEN341TEAMF/issues/60)

## IMPORTANT DOCUMENTS  

[How to post an Ad](https://github.com/Songtone/SOEN341TEAMF/blob/master/Project%20Management/Product%20Backlog/How%20to%20post%20an%20Ad)  

## MEETINGS ##

[Meeting Wiki Page](https://github.com/Songtone/SOEN341TEAMF/wiki/Meetings-Wiki)