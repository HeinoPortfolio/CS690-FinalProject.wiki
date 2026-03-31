# Savings Goal Application User Documentation (v2.0.0)


**Table of Contents:**

[1. Introduction](#1-introduction)<br>
[2. System Requirements](#2-system-requirements)<br>
[3. Getting Started ](#3-getting-started)<br>
[4. Create An Account](#4-create-an-account)<br>
[5. Login](#5-login)<br>
[6. Create Savings Goal](#6-create-savings-goal)<br>
[7. Log a contribution](#7-log-a-contribution)<br>
[8. Monitor Progress Toward Goal](#8-monitor-progress-toward-goal)<br>
[9. Predict milestones](#9-predict-milestones)<br>
[10. Log daily transactions](#10-log-daily-transactions)<br>
[11. View organized spending](#11-view-organized-spending)<br>
[12. Review specific category spending](#12-review-specific-category-spending)<br>
[13. Identify spending triggers](#13-identify-spending-triggers)<br>
[15. Track weekly savings consistency](#15-track-weekly-savings-consistency)<br>
[16. Analyze spending proportions](#16-analyze-spending-proportions)<br>
[17. Evaluate purchase impact](#17-evaluate-purchase-impact)<br>
[18. Review monthly financial performance](#18-review-monthly-financial-performance)<br>
[19. Receive savings prompts](#19-receive-savings-prompts)<br>
[20. Quit the Application](#20-quit-the-application)<br>



<br>


-------

<br>

:memo: **Note:**  Click the arrow in each section to see the details for each feature of the application.  This was added to make it easier to navigate the page.

## 1. Introduction

<details>

<br>

> This software application will help a user keep track of a savings goal.  The application will allow the user to track the <u>**one**</u> goal in the application's current iteration.  Features of this application are the following: 
>  - the ability to create a new savings goal
>  - delete the goal when the goal is reached
>  - track the progress towards the goal
>  - log a contribution to the goal.  

> The application relies on the use of .NET 10 CLI. <br>
> :warning: **WARNING**   The following menu items are not currently implemented!

<br>

:memo: **Note:** 

> The following are features that may be implemented in future iterations of the software. They are currently only implemented as “menu” choices and do not have any functionality.

$\color{red}{\text{Menu items not currently implemented:}}$

| Analysis Options|
| :--- |
| Track weekly savings consistency |
| Analyze spending proportions |
| Evaluate purchase impact |
| Review monthly financial performance|
|Receive savings prompts|


--------

<br>

</details>

--------

<br>

## 2. System Requirements

<details>

<br>

> * **OS:** Windows 10 or 11 
>   -  :memo: **Note:**  This program has not been tested in other operating systems.  This includes Linux and Apple operating systems.
>* **Dependencies:** Latest Windows Terminal 7 and  .NET10  

-------
<br>

</details>

-------

<br>

## 3. Getting Started

<details>

<br>

> Please follow the instructions in the [Deployment](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Deployment-Documentation) guide. After that navigate to the main folder of the application. 
>* The program can be run from a terminal.
>* While in the unzipped folder of the application:
>     - **Navigate** to the folder :arrow_right: **net10.0**
>     - **Right click** in the folder and in the pop-up menu choose **Open in Terminal**: 

<img width="240" height="256" alt="Screenshot 2026-03-07 140327" src="https://github.com/user-attachments/assets/63609cdb-1199-4bd2-9cdb-9cde01b46bda" />

<br>
<br>

>  💡  **Helpful Hint** It is suggested to maximize the Window terminal to make viewing the application and its output easier.  Otherwise you may be forced to scroll to view some output that may not appear on the screen. 

> This will open a terminal window. The terminal window will look like the following:

<br>

<img width="800" height="120" alt="Terminal Screen" src="https://github.com/user-attachments/assets/e35e4347-adb7-4b9f-9d04-d5ebd6bac2c4" />


<br>
<br>

> The end of the command file path should end in **\net10.0** as shown above.

>  To run the program you will need to **Enter** the following command:  $\color{green}{\text{dotnet SavingsTracker.dll}}$  As shown in the screenshot below.

<br>

<img width="716" height="100" alt="dotnet command" src="https://github.com/user-attachments/assets/f44dfa4b-6943-43fa-a87c-2b967f8fb803" />

<br>
<br>

> This will take you back to the login screen.  ⚠️   **You will need to create a user account**.  See the following step: [4.Create An Account](#4-account-registration) to create an account. 


</details>

----------

<br>
     
## 4. Create An Account

<details>

<br>

> Before you are able to use the application you will **need to create a user account**.  To create the user account access the main **Dashboard** screen and then select **Create an Account**. 

<br>

<img width="652" height="121" alt="Create an Account" src="https://github.com/user-attachments/assets/4d9c2a52-b997-4737-a237-8483c37b3b0e" />

<br>
<br>


> After the selection the **Account Registration** screen will load.  On this screen you be prompted for the name of the user and a password.


<br>


<img width="340" height="68" alt="Account Registration screen" src="https://github.com/user-attachments/assets/a377a61c-4738-41b8-afdc-cad4f0410615" />

<br>
<br>

> The user will be presented with a confirmation screen.  The user will be presented with the screen shown below.

<br>

<img width="250" height="200" alt="Account Registration confirmation screen" src="https://github.com/user-attachments/assets/1551c316-19f4-4aef-8a11-d23355d4a473" />


<br>
<br>

> You can either **type** **'y'** to confirm the information is correct or **type** **'n'** to re-enter user account information.

>  ⚠️   **You will need to login before you can use the full functionality of the application**. 

> After creating your user account you will be taken back to main screen.  :memo: **Note:** You will still need to login to makes use of the other features of the application. To **login** see [5. Login](#5-login)<br>

</details>  

--------

<br>

## 5. Login

<br>

<details>

> After creating your user account you will be taken back to main screen.  :memo: **Note:** You will still need to login to makes use of the other features of the application.

<br>
<img width="600" height="100" alt="Login" src="https://github.com/user-attachments/assets/4baaf372-45c1-4b13-a332-417da814369c" />

<br>
<br>

> Select this option  **Login** by hitting **Enter**
> This will take you to the Login screen.  Here you will enter your login credentials.

<br>


<img width="300" height="65" alt="Login screen" src="https://github.com/user-attachments/assets/9f998126-b82e-4526-be89-4ced5df1ef2b" />

<br>
<br>

> Upon successful authentication you will be taken to the **Main Dashboard**.

<br>

<img width="600" height="300" alt="Main Operations screen" src="https://github.com/user-attachments/assets/0ba77bb7-86e2-4f6e-9f6e-7fb2f807c061" />

<br>
<br>

> You will need to create a goal after you login.  Follow the steps in [6. Create Savings Goal](#6-create-savings-goal).

</details>

---------

<br>


## 6. Create Savings Goal

<br>

<details>

<br>

> :memo: **Note:** Please note the yellow text from the **Login** section.  You will need to create your initial goal. 

> From the screen shown below **Select** the list item **Create a new savings goal** 


<br>


<img width="352" height="236" alt="Create a new Savings Goal" src="https://github.com/user-attachments/assets/c190c175-ef67-4252-8de3-7b5f1d53de98" />


<br>
<br>

> This will load the following screen.  You will be able to give the savings goal a name, the amount to be saved, and time frame. These prompts will be shown one at a time after the information is entered and **Enter** is pressed.

> :warning: **WARNING**   The feature only handles days, months, weeks, and years.  Numbers that contain fractions (e.g, 2.5) are not yet implemented.

<br>

<img width="670" height="90" alt="Goal Creation Screen" src="https://github.com/user-attachments/assets/3d9f3ff7-beb1-4441-8e75-f3f686b89644" />

<br>
<br>

> After the last piece of information is entered.  You will be presented with a confirmation screen.  As shown below:

<br>

<img width="470" height="270" alt="Goal Confirmation screen" src="https://github.com/user-attachments/assets/c5e47d6a-2d7b-407d-a10a-97ca659532cd" />

<br>
<br>

> You can either **type** **'y'** to confirm the information is correct or **type** **'n'** to re-enter goal information.
> After confirming the information in the screen is correct you will see the following screen:

<br>


<img width="945" height="325" alt="After Goal creation Screen" src="https://github.com/user-attachments/assets/e07da3b6-9254-448d-838a-5bcdc3af49d8" />

<br>
<br>

> The screen will present you the choices to perform other operations. From this screen you can choose the [7. Log a contribution](#7-log-a-contribution) to make a contribution to your savings goal.


### Already Have A Savings Goal

>  :warning: **WARNING**  If you already have a savings goal you will presented with the following screen:  

<br>

<img width="800" height="400" alt="Already Have a savings goal" src="https://github.com/user-attachments/assets/4598d78d-536a-46bd-9824-7aefad57127d" />

<br>
<br>

> Here you can choose to keep the current savings goal or create a brand new goal.  **Type 'n'**  to keep the current savings goal or **Type 'y'** to create a new savings goal. Choosing not to create a new goal will take you back the to main options screen where can make another choice.



</details>

-----

<br>


## 7. Log a Contribution

<br>

<details>

<br>

>  To log a contribution **Select** the **Log a contribution** option from the menu. 


<br>


<img width="441" height="200" alt="Log Contribution Choice screen" src="https://github.com/user-attachments/assets/334d8b12-5196-496f-9a5a-90cad3e61096" />

<br>
<br>

> You will be greeted with this screen.  You will be able to enter the dollar amount of the contribution.

<br>
  
<img width="600" height="50" alt="Log Contribution screen" src="https://github.com/user-attachments/assets/28c4b75c-5ed3-4494-a6c2-81c06e933ea0" />

<br>
<br>

> If you have not achieved the goal with the contribution you will be taken to the **Main** selection screen.

<br>

<img width="800" height="400" alt="Main Selection screen" src="https://github.com/user-attachments/assets/bdfbcba2-7403-4373-b625-96d664204921" />>

<br>
<br>


### Goal Achieved

> If you achieve your savings goal you will be greeted with the following screen.

<br>

<img width="900" height="150" alt="Savings Goal Achieved" src="https://github.com/user-attachments/assets/d34d4466-6454-4cac-b9cc-7cfb3e36a3ac" />


<br>
<br>

> Yow will be presented with the following prompt. This is asking you to delete the old goal and you will then create a new one:

<br>

<img width="858" height="51" alt="Savings Goal reached with prompt" src="https://github.com/user-attachments/assets/2646c89f-7980-45d1-871f-a134fa7ad189" />

<br>
<br>

> If you **type** **'y'** you will follow the steps in [6. Create Savings Goal](#6-create-savings-goal).  If you  **type** **'n'**
> You will be taken back to the main screen.  You should see a screen like the one below.

> :warning: **WARNING** If you choose not to delete and create a new goal.  Any future  contributions will be added to the achieved goal. It is advised to create a new goal when prompted.


<br>


<img width="700" height="350" alt="Back To Main  no Goal Deletion" src="https://github.com/user-attachments/assets/8d5e2f81-7ef6-44e5-a258-6c9597f364ac" />

<br>


### Monitor Goal


<br>

> To monitor goal progress go to this step: [8. Monitor Progress Toward Goal](#8-monitor-progress-toward-goal).


</details>


-------

<br>

## 8. Monitor Progress Toward Goal

<br>

<details>

> To monitor progress towards you savings goals choose the **Monitor progress toward savings goal option** from the following screen.

<br>


<img width="265" height="152" alt="Monitor Progress Choice screen" src="https://github.com/user-attachments/assets/263e80d5-fcbc-4725-9c58-6bb8dbcd09b3" />


<br>
<br>

>  You will be shown with your progress towards your savings goal.  You will see information about the goal.  You will total amount saved, goal dates, and a contribution history. 

<br>

<img width="944" height="250" alt="Monitor Progress screen" src="https://github.com/user-attachments/assets/0f6ac332-0384-4905-9706-6a097a7ee1e6" />

<br>
<br>

> Pressing **Enter** will take take you back to the option screen.

<br>
 
</details>

----

<br>

## 9. Predict milestones

<br>

<details>

<br>

> To view the dates when the a goal will reach 25%, 50%, 75%, and 90% of the goal **select** the following option from the main option screen.

<br>

<img width="381" height="277" alt="Predict milestone" src="https://github.com/user-attachments/assets/85d7f866-6534-417b-82ad-a7d49510fd4f" />

<br>
<br>

> When you select this option you will be presented with the following screen:


<br>


<img width="700" height="501" alt="Predict milestone info screen" src="https://github.com/user-attachments/assets/74b638de-ca5a-47f4-8a5c-cc5904c502c1" />


<br><br>

> This will present the projected dates of milestone completion. As milestones are completed the "Projected date" will be changed to "Achieved."

> Press any key to be taken back to the main option menu/screen.


<br>


</details>


------

<br>

## 10. Log daily transactions

<br>

<details>

<br>

> To log a daily transaction select the following option from the main option screen.

<br>

 
<img width="360" height="257" alt="Log daily transaction option screen" src="https://github.com/user-attachments/assets/1c75bc60-c114-4ef5-89f3-543300b3c655" />


<br>
<br>


> To log the information for the daily transaction enter the following information: 
> - Name of the transaction
> - The amount
> - **Choose** a category for the transaction. Your options are the following: 
>    - Housing (rent or mortgage)
>    - Utilities
>    - Groceries
>    - Transportation
>    - Dining Out
>    - Entertainment
>    - Healthcare
>    - Insurance
>    - Shopping
>    - Other

<br>
<br>

> In the screen shown below is an example of how to input the information for the transaction.  
> :memo: **Note:** These transaction are not added to the contributions to the savings this action is handled in previous section of the this document.  See the [7. Log a contribution](#7-log-a-contribution) section to log a contribution towards your goal.

<br>

<img width="260" height="377" alt="Log the daily transaction input screen" src="https://github.com/user-attachments/assets/d59dfdeb-ac7f-429b-a8ab-f005d1885c8b" />


<br>
<br>

> After **selecting** the appropriate category for the transaction you will be presented with the following screen.  To accept the information **type y** if you are not satisfied with the information **type n** to start the process all over again.

<br>

<img width="391" height="341" alt="Log the daily transaction confirmation screen" src="https://github.com/user-attachments/assets/0afea321-261f-433f-a670-969c2a4a595b" />

<br>
<br>


</details>


----

<br>

## 11. View organized spending

<br>

<details>

<br>

> View organized spending that shows the amount spend per categories that are currently stored in the application.  If there isn't information about a category it will not show up in the display
> **Select** the following option from the main option screen below.

<br>

<img width="358" height="264" alt="View Organized spending menu screen" src="https://github.com/user-attachments/assets/fd90164d-88f7-47d6-8a32-c59ba767c4ee" />

<br>
<br>

> In the screen shown below is an example of the information for all the categories.


<br>


<img width="1812" height="500" alt="View Organized spending by category info screen" src="https://github.com/user-attachments/assets/e699351c-8f0d-4fcf-97bc-b1af682f8fad" />


<br>
<br>


> Press any key to be taken to the main options screen.


</details>



-----



<br>


## 12. Review specific category spending

<br>

<details>

<br><br>


> Review information by specific categories that you have spent money on.  You can select the category to show the how much you have spent in that particular category.

> To see this option select the option from the menu that is shown below.
  

<br>


<img width="352" height="264" alt="Review specific category spending menu option" src="https://github.com/user-attachments/assets/6d602492-5617-4e98-8ee4-390293ec3530" />


<br>
<br>


> The **select** a category that you would like to view the information about. 


<br>



<img width="259" height="105" alt="Category Select screen" src="https://github.com/user-attachments/assets/beb0918e-adb2-4587-a337-a49d99e1c725" />


<br>
<br>


> You will presented with the information about the category.


<br>


<img width="439" height="295" alt="Category information screen" src="https://github.com/user-attachments/assets/9dd6490e-ab75-46d9-99c4-44918313cc98" />


<br>
<br>


> You will be presented with the option to look at other information in depth for other spending categories by **typing y** if you do not want to see other categories' information just **type n** .


<br>


</details>




-------

<br>


## 13. Identify spending triggers

<details>


<br>


> To view and identify triggers that may be lead to spending.  You can choose the option from the menu below.  **Note:** You will need to have some transactions entered into the application.  Once you categorize the transaction in the system you will no longer that options available to add. 


<br> 


<img width="373" height="268" alt="Identify  spending triggers screen" src="https://github.com/user-attachments/assets/69779537-14d9-4362-904a-1e2d92f8a47b" />


<br>
<br>

> Once you select the above option you will be presented with the following option screen:


<br>


<img width="297" height="129" alt="Identify Spending trigger option screen" src="https://github.com/user-attachments/assets/862b054e-be20-4764-84e6-3c8bd0146dd3" />


<br>
<br>


> To log a new trigger **select** the first option on the screen **Log New Triggered Transaction**. The screen will look like the one below.


<br>


<img width="221" height="103" alt="Entry Mode screen" src="https://github.com/user-attachments/assets/2846ae33-2d82-40c6-93c6-f447babc5c27" />


<br>
<br>


> This will take you to a new screen where you can select the spending transaction that was entered previously, as shown below.


<br>


<img width="315" height="125" alt="Select an transaction option screen" src="https://github.com/user-attachments/assets/7c566581-9adf-4321-acad-20a5f525824f" />


<br>
<br>

> Next you can select a pre-defined tag or you will have the option to create a "custom" tag. If you would like to use the the pre-defined tag just select the appropriate tag from the list as shown below. 


<br>


<img width="306" height="207" alt="Select category" src="https://github.com/user-attachments/assets/a461d10f-9de0-4f2c-9a43-ef45a00eaac5" />


<br>
<br>


> You will be taken back to the **IDENTIFY SPENDING TRIGGERS** screen. 


<br>
<br>


**Creating A Pre-Defined Tag**

<br>


> To create your own customized select the menu option as shown below:


<br>
<br>


<img width="293" height="190" alt="User defined tab" src="https://github.com/user-attachments/assets/a3f35a27-a67c-4500-b6f2-92040a862e22" />


<br>
<br>


> In this screen you will be able to create your own tag by entering the information in the prompt below:


<br>
<br>

<img width="309" height="53" alt="Tag info" src="https://github.com/user-attachments/assets/cf97e4ad-6e71-41a0-9afb-aad577b599f0" />



<br><br><br>



**See Spending Report**


<br>
<br>


> To view the spending report that takes into account of the spending triggers **select** the following option screen. 


<br>
<br>


<img width="289" height="85" alt="See Spending report" src="https://github.com/user-attachments/assets/071fa1cb-4a1d-4dd6-bb55-27fd519a3178" />


<br>
<br>

> Selecting the option will present you with the following informational screen.


<img width="580" height="387" alt="Spending report by trigger" src="https://github.com/user-attachments/assets/e9ff4f35-fbb3-461c-bfe8-db09526cdcf0" />


<br>
<br>


> Selecting the option below will take you back to the main options menu.  

<br>
<br>

<img width="281" height="114" alt="Return to Main menu" src="https://github.com/user-attachments/assets/cf1ad5a9-9c4f-4501-b22e-155448203553" />



</details>


<br>

------

<br>
<br>


## 15. Track weekly savings consistency

<br>

<details>

<br>

> To track you weekly savings goal amount choose the menu options below. 


<br>


<img width="372" height="263" alt="Weekly Savings consist" src="https://github.com/user-attachments/assets/0af63221-7e60-4420-9a37-81adce891e1c" />


<br>
<br>

> It will show you if you have missed the past week's savings goals.  You will be presented with the following informational screen


<br> 


<img width="900" height="400" alt="Weekly Savings consist info screen" src="https://github.com/user-attachments/assets/f9368918-fbe4-4584-8c3b-fbf7100a0be7" />



<br>
<br>


> **Press** any key to be taken back to the main option screen.  


<br>
<br>

</details>


-------


<br>
<br>


## 16. Analyze spending proportions

<br>

<details>

<br>

> This menu option will allow you to see how the you are spending money in the various categories.  **Select** the option that is shown below.

<br>

 
<img width="370" height="264" alt="Analyze spending proportions option screen" src="https://github.com/user-attachments/assets/9850e44b-5e4f-495b-8e73-317500b1dbba" />

<br>
<br>

>  You will be presented with the following informational screen.  You will see all the categories that you have spent money in.

<br>
 

<img width="711" height="300" alt="Analyze spending proportions info screen" src="https://github.com/user-attachments/assets/f766d90a-02de-4df9-a2bd-91dca55afca8" />


<br>
<br>

> **Press** any key to be taken back to the main options screen.

<br> 
<br>

</details>


--------

## 17 Evaluate purchase impact. 

<br>

<details>

<br>

> This feature will allow you to see the effect a future may have on your savings goal. ⚠️ **Warning:** You will not be able to add this purchase to your list of purchases/transactions or to contributions towards your goal. To view this option **select** the following option from the screen shown below.


<br>
<br>


<img width="385" height="298" alt="Evaluate purchase impact option screen" src="https://github.com/user-attachments/assets/56ad9a03-89f2-48f6-a0b8-3ed33fb95310" />



<br>
<br>

> You will be able to enter information about the purchase in the following screens. The first screen will ask you for the amount of the future purchase.

<br>
<br> 

<img width="334" height="49" alt="Evaluate" src="https://github.com/user-attachments/assets/a7a3256e-69d4-48b6-a4df-e90361d2165c" />


<br>
<br>

> The next will ask you for the category that the purchase will fall into which category.  **Select** the appropriate option from the menu below.

<br>
<br>

<img width="315" height="267" alt="Evaluate category options screen" src="https://github.com/user-attachments/assets/1e8e7fe1-670c-42f2-b39b-aec6eaeeabfb" />


<br>
<br>

> You will then be presented with the following information about  how the purchase will impact your savings goal time frame.

<br>
<br>

<img width="749" height="323" alt="Evaluate info screen" src="https://github.com/user-attachments/assets/f68ce744-36bf-493f-aa66-3487dc47c842" />



<br>
<br>


> **Press** any key to be taken back to the main options screen.


</details>


<br>
<br>


--------

## 18. Review monthly financial performance

<br>

<details>

<br>

> This feature will allow you to track your monthly savings progress.  **Select** the menu option that is shown below.


<br>
<br>

<img width="414" height="294" alt="Review Monthly financial performance  screen" src="https://github.com/user-attachments/assets/c8196dc8-45d6-4a19-80fb-1ec4ec615ed0" />



<br>
<br>

> It will ask you for monthly income. This will be used to gauge how much income   You will be presented with the following informational screen

<br>
<br> 


<img width="330" height="53" alt="Monthly  Income input screen  png" src="https://github.com/user-attachments/assets/dbb70127-f89f-489b-a29a-96c2add4707f" />


<br>


> A information screen like the following will be presented to you. 

<br>
<br>

<img width="882" height="384" alt="Monthly information screen " src="https://github.com/user-attachments/assets/72ebdb62-b444-4a0a-a44b-fc1b7df84079" />


<br>
<br>


> **Press** any key to be taken back to the main options screen. 



</details>


<br>
<br>


--------

## 19. Receive savings prompts

<br>

<details>

<br>

>  This feature will let you set a **daily** reminder for contributing to your savings goal.  **Select** the menu option that is shown below.

> :warning: **WARNING**   This feature may not work properly on all systems or may not display properly.

<br>
<br>


<img width="403" height="251" alt="Receive saving prompt" src="https://github.com/user-attachments/assets/b23e5aae-03ba-4bef-b432-8b0a2372be0b" />



<br>
<br>

> You will be presented by the following screen.  This is the default screen for this feature.  :memo: **Note:** By default there is no time set for this feature. The feature is enabled by default.  You will need to set a reminder by choosing the following option from the menu.  

<br>
<br> 


<img width="242" height="157" alt="Receive Savings prompt set notification" src="https://github.com/user-attachments/assets/ff64cba0-45af-4d92-be11-b2c6d4d0fa25" />


<br>

> On the screen below enter a the time in 12 hr format (non-military time).  This is the time the notification will be sent to you.


<br>
<br>

 
<img width="446" height="27" alt="Receive Savings prompt set time " src="https://github.com/user-attachments/assets/f5badb52-380c-4dec-be83-cc8266ec2b21" />



<br>
<br>


>  You will be presented with the following screen


<br>
<br> 


<img width="260" height="210" alt="Receive Savings prompt set information screen" src="https://github.com/user-attachments/assets/e9414da9-dd6c-4ffa-bd63-dd4181c0f461" />


<br>
<br>


> When the prompt successfully triggers you will see a header at the top of the main options screen.  The header will look like this.
 

<br>
<br>

<img width="795" height="133" alt="Receive Savings prompt header screen" src="https://github.com/user-attachments/assets/39681aed-bf6b-4c97-8c1c-22cfd117df26" />


<br>
<br>

> To clear the active savings prompt notification follow the instructions shown below.  This will remove the notification from your main options screen.


<br>


**Clear Active Notice**

> To clear a notice from your screen **select** the following option from the menu shown below.  


<br>
<br>

<img width="233" height="100" alt="Receive Savings prompt clear notification" src="https://github.com/user-attachments/assets/f6092c2f-aaae-4762-9c37-d6ea1251bb4d" />

<br>
<br>

**Toggle Enable/Suspend**

> To **toggle** or suspend **select** the following option from the menu shown below.  


<br>
<br>

<img width="247" height="120" alt="Receive Savings toggle screen" src="https://github.com/user-attachments/assets/772c1b0f-7aff-4120-a2ad-6c7a981f55de" />


<br>
<br>


**Test Trigger**

> To **test** the trigger choose the following option from the menu shown below.  


<br>
<br>


<img width="227" height="135" alt="Receive Savings test screen" src="https://github.com/user-attachments/assets/a81a49a6-498a-4920-a15e-fc7fa1c6f74e" />


<br>
<br>

> To return the the main options screen **select** **Return to Menu** 


</details>


<br>
<br>


--------



## 20. Quit the Application

<br>

<details>

<br>

> First select **Logout** from the options screen  as shown below.


<br>


<img width="160" height="140" alt="Logout" src="https://github.com/user-attachments/assets/09bb1323-4923-499a-ba69-d4e204851516" />

<br>


> To quit application **select** the **Quit the application** option from the **Dashboard** screen.

<br>

<img width="350" height="70" alt="Quit Application" src="https://github.com/user-attachments/assets/af124e10-dd2c-41ee-9b5a-e498122b021d" />

<br>
<br>

> Quitting the application will end the program.  You will need to follow the instructions in [3. Getting Started ](#3-getting-started) to run the application again.

> You can close the terminal or type the following command **exit** in the terminal to close the terminal window, as shown below,

<br>

<img width="434" height="52" alt="Terminal Window Close command" src="https://github.com/user-attachments/assets/9516405d-2e50-44ba-9c54-6e4894cddf4c" />

<br>
<br>

</details>









