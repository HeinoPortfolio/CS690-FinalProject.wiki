# Architecture

This page contains the architecture  for the proposed application.  It will illustrate the high-level design of the proposed software system.  It will briefly discuss some of the high-level components of the system.


***

<img width="1540" height="601" alt="Ava Architecture 2" src="https://github.com/user-attachments/assets/d8c7e1e1-fb3e-4f06-a751-87c13b12720c" />

***

**Description of Icons Used:**

 This description is included to help better understand that image that is shown above. 

**Users**
> These are the actors who will be using this software application.  The user given in the scenario is Ava. Ava will be representing all the users of the system.

**Console Interface**
> This application will be making use of a console and not a graphical interface for interaction with the user. 

**Business Logic**
> Business Logic will compose all the visible and non-visible calculations that will occur to accomplish a given ask.  Some of these calculations will be calculating progress towards the savings goal or calculating the amount of time left before reaching the savings goal. 

**Reporting**
>  System will report both visually and through the use of text to show the progress towards the goal. Responsible for representing the relevant business logic to the user in a graphical manner or through the use of console messages.  

**Interface**
> This is the interface layer.  It is included to provide a layer of abstraction. During later iterations in the design of this application.  It may incorporate a storage strategy that may incorporate a true database or the use of cloud storage. The icon here is to show where in the flow of the architecture storage would be positioned.  This layer would be where the appropriate APIs would be used or implemented to facilitate the storage of the application’s data. 

**Storage**
> This application will make use of simple text files and will not use a database to make sure the user data is persistent.

<br>
<br>

:memo: **Note:** The images used above come from [UXwing](https://uxwing.com) website.  No attribution is required or expected. These icons are free to use for any application.  These images were then used in Excalidraw. 


