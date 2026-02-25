# UI Design

> The UI designs found on this page are based on the activity diagrams that are found in a previous section of this wiki.  To view the activity diagrams associated with this project please click [here](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Activity-Diagram).


:memo: **Note:** The UI for this project is console based and will not be using any graphical components.

:memo: **Note:** The diagrams were added based on feedback from a student.

***


### 1. Application Launch

<img width="465" height="320" alt="Main UI" src="https://github.com/user-attachments/assets/85bc8cc0-5e5b-47b2-973a-6367c1732fa0" />
<br>
<br>
<img width="600" height="200" alt="Create Account" src="https://github.com/user-attachments/assets/90922a79-5231-4b1c-8cac-defd339dd32c" />
<br>
<br>
<img width="800" height="100" alt="Login UI" src="https://github.com/user-attachments/assets/07f1d26d-b787-48be-8359-87499d3a1cc3" />

<br>

>   1. Start up of application user will be met with a screen offers simple instructions and the beneath will be a list of choices to the user.
>        * Choices will be: 
>            1. Create an account
>             2. Login
>             3. Quit the application 
>        * If <mark>**Create an account**</mark>: 
>             1. Prompt asking for username              
>             2. Prompt asking for password
>             3. Present user entered information to the user. [**Note**: Uses Spectre $`\textcolor{blue}{\text{Table Widget}}`$ to display menu]
>             4. Ask for confirmation of the information from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>             5. If correct create the user otherwise go back to step (1)
>        * A. If <mark>**Login**</mark>: 
>             1. prompt user asking for username
>             2. Prompt user for password <br>
>        * Check to see if the username and password exist:
>            * If the user exists:
>                * Display the goals to the user [**Note**: Uses Spectre $`\textcolor{blue}{\text{Table Widget}}`$]
>                  * Continue to step 2 (Present the user with a menu of operations - below)
>            * If user does **not** exist go to (A).


***



### 2. Present the user with a menu of operations

<img width="356" height="246" alt="Menu Of Operations" src="https://github.com/user-attachments/assets/605b0037-00ca-4b57-8560-6322527bf9a0" />


* Choices will be:

   >   1. Create a new savings goal
   >   2. Log a contribution
   >   3. Monitor progress toward the goal
   >   4. Log daily transactions 
   >   5. Track weekly savings consistency
   >   6. Analyze spending proportions
   >   7. Evaluate purchase impact
   >   8. Receive savings prompts
   >   9. Review monthly financial performance
   >  10. View organized spending
   >  11. Review specific category spending
   >  12. Predict when future spending savings milestones will be accomplished
   >  13. Identify spending triggers (UC12)
   >   A. Quit the application 

<br>

> If <mark>**Create a new savings goal**</mark>: 
>    1. Continue to 3 **Create a new savings goal**

> If <mark>**Log a contribution**</mark>: 
>    1. Continue to 4 **Log a contribution**

> If <mark>**Monitor progress toward the goal**</mark>: 
>    1. Continue to 5 **Monitor progress toward the goal**

> If <mark>**Log daily transactions**</mark>: 
>    1. Continue to 6 **Log daily transactions**  

> If <mark>**Track weekly savings consistency**</mark>: 
>    1. Continue to 7 **Track weekly savings consistency** 

> If <mark>**Analyze spending proportions**</mark>: 
>    1. Continue to 8 **Analyze spending proportions**

> If <mark>**Evaluate purchase impact**</mark>: 
>    1. Continue to 9 **Evaluate purchase impact**

> If <mark>**Receive savings prompts**</mark>: 
>    1. Continue to 10 **Receive savings prompts**    

> If <mark>**Review monthly financial performance**</mark>:
>    1. Continue to 11 **Review monthly financial performance**

> If <mark>**View organized spending**</mark>: 
>    1. Continue to 12 **View organized spending**

> If <mark>**Review specific category spending**</mark>:
>    1. Continue to 13 **Review specific category spending**

> If <mark>**Predict when future spending savings milestones will be accomplished**</mark>: 
>    1. Continue to 14 **Predict when future spending savings milestones will be accomplished**

> If <mark>**Identify spending triggers**</mark>: 
>    1. Continue to 15 **Identify spending triggers**     

***

### 3. Create a new savings goal [UC 1]

<img width="500" height="200" alt="Create Savings Goal" src="https://github.com/user-attachments/assets/6091ecce-1925-47fc-bc52-115da9819d1f" />

> Prompts will be:

>   1. Prompt asking for name of new savings goal
>   2. Prompt asking for amount for goal 
>   3. Prompt asking for time frame for the goal 
>        * :memo: **Note:** System will get current date from the system 
>   4. Ask for confirmation of the information from user  [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>   5. If correct create the goal otherwise go back to step (**Create a new savings goal**) otherwise return to step 1
>   6. Return to **step 2** (**Present the user with a menu of operations**) 


***

### 4. Log a contribution [UC3]

<img width="216" height="617" alt="Log Contribution UI" src="https://github.com/user-attachments/assets/2a2c42b7-8524-44e0-b745-447072fa4467" />


> Prompts will be:

>   1. Prompt asking for name of new contribution amount
>   2. Prompt asking for amount for contribution amount
>   3. Prompt asking for time frame for the goal 
>        * :memo: **Note:** System will get current date from the system 
>   4. Ask for confirmation of the information from user  [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>   5. If correct create the goal otherwise go back to step (**Log a contribution**) otherwise return to step 1
>   6. Return to **step 2** (**Present the user with a menu of operations**) 
 

***


### 5. Monitor progress toward the goal [UC2]
<img width="323" height="455" alt="Monitor Progress" src="https://github.com/user-attachments/assets/9e976202-ef42-477a-a27f-f8a029bcdd9d" />


> Display progress to user:

> * Uses Spectre $`\textcolor{blue}{\text{BreakdownChart Widget}}`$
> * :memo: **Note:** Will display information such as current amount saved and amount to savings goal
> * Get keystroke from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
> * Return to **step 2** (**Present the user with a menu of operations**) 
        
***

### 6. Log daily transactions [UC3]

<img width="218" height="533" alt="Log Daily Transaction UI" src="https://github.com/user-attachments/assets/b76703cf-a11b-4aa9-bb21-55ccbcd80388" />


> Prompt actions will be:

>   1. Prompt asking for name of transaction
>   2. Prompt asking for amount of transaction
>   3. Ask for confirmation of the information from user  [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>   4. If correct create the transaction otherwise go back to step (**Log daily transactions**)
>   5. Return to **step 2** (**Present the user with a menu of operations**) 


***


### 7. Track weekly savings consistency [UC4]


<img width="291" height="564" alt="Track Weekly savings goals" src="https://github.com/user-attachments/assets/84a4fd67-0fa2-4e78-a96f-d4cfe745cdcb" />




> Display progress to user:

>   1. Uses Spectre $`\textcolor{blue}{\text{BreakdownChart Widget}}`$
>    * :memo: **Note:** Will display information such as current amount saved and amount to savings goal
>   2. Get keystroke from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>   3. Return to **step 2** (**Present the user with a menu of operations**) 
   
***

### 8. Analyze spending proportions [UC5]

<img width="291" height="533" alt="Analyzing spending proportions" src="https://github.com/user-attachments/assets/3b011516-8331-4b0d-93b6-6c17d201463a" />


> Display progress to user:

>   1. Uses Specter Spectre $`\textcolor{blue}{\text{BreakdownChart Widget}}`$
>    * :memo: **Note:** Will display information such as current amount saved and amount to savings goal
>   2. Get keystroke from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>   3. Return to **step 2** (**Present the user with a menu of operations**)


***

### 9. Evaluate purchase impact [UC6]

<img width="245" height="607" alt="Evaluate Purchase" src="https://github.com/user-attachments/assets/47d144bf-b42e-4ddf-a972-9b2c0d56db43" />


>   Prompt actions will be:

>   1. Prompt asking for name of transaction
>   2. Prompt asking for amount of transaction
>   3. Ask for confirmation of the information from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt] 
>      * :memo: **Note:** Actual computations will be handled behind the scenes
>   4. Display a calendar with new date of goal completion  [**Note**: Spectre $`\textcolor{blue}{\text{Calendar Widget}}`$ prompt] 

***

### 10. Receive savings prompts [UC7]

<img width="331" height="453" alt="Receive savings prompts" src="https://github.com/user-attachments/assets/daec7c04-a559-499c-a1da-fb9f5ca45a58" />

> Actions will be:* :memo: **Note:** All functionality will be handled by the system to determine the time lapse

>   1. Display savings notification to the user to ask user if they want to make contribution
>   2. Ask for confirmation of the information from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>      * If yes:
>           * Go to Step 4 **Log a contribution**
>       * If no:
>           * Continue with current task
>   3. Ask for confirmation of the information from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt] 


***

### 11. Review monthly financial performance [UC8]

<img width="289" height="533" alt="Review monthly financial performance" src="https://github.com/user-attachments/assets/dff03741-c9d7-4dd0-b9bf-7757d1e1dd18" />


> Display progress to user:

>    * Use Specter Spectre $`\textcolor{blue}{\text{BreakdownChart Widget}}`$
>    * :memo: **Note:** Will display information such as current amount saved and amount to savings goal
>    * Get keystroke from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>    * Return to **step 2** (**Present the user with a menu of operations**)


***

### 12. View organized spending [UC9]

<img width="288" height="453" alt="View organized spending" src="https://github.com/user-attachments/assets/cf41d1ed-2e87-4faa-be80-d5b366284c60" />


> Display menu choices will be:

>  1. Search by Keyword
>  2. Filter by date
>  3. Search by category/tag  
>  4. Return to main

> * Uses Specter Spectre $`\textcolor{blue}{\text{SelectionPrompt option}}`$
>* Display results based on filter selection to the user using $`\textcolor{blue}{\text{Table Widget}}`$
>* Get keystroke from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>* Return to **step 2** (**Present the user with a menu of operations**)

***

### 13.  Review specific category spending [UC10]

<img width="291" height="543" alt="Review specific category spending" src="https://github.com/user-attachments/assets/d981a5c6-84b2-4b0c-886a-40406c0b49ee" />


> Display choices will be:
>   1. Search by category/tag  
    
> * Uses Specter Spectre $`\textcolor{blue}{\text{SelectionPrompt option}}`$
> * Display results based on filter selection to the user $`\textcolor{blue}{\text{Table Widget}}`$
> * Get keystroke from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
> * Return to **step 2** (**Present the user with a menu of operations**)

***

### 14. Predict when future spending savings milestones will be accomplished [UC11]

<img width="285" height="670" alt="Predict when future spending savings milestones will be accomplished" src="https://github.com/user-attachments/assets/20e6d84d-edb3-4ab2-b134-0a42e15d8d6b" />


> Prompt actions will be:

>   1. Prompt asking for name of transaction
>   2. Prompt asking for amount of transaction
>   3. Ask for confirmation of the information from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt] 
>      * :memo: **Note:** Actual computations will be handled behind the scenes
>   4. Display a calendar with new date of goal completion  [**Note**: Spectre $`\textcolor{blue}{\text{Calendar Widget}}`$ prompt]
>   5. Display results based on filter selection to the user  
>   6. Get keystroke from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>   7. Return to **step 2** (**Present the user with a menu of operations**)


***

### 15.  Identify spending triggers [UC12]

<img width="429" height="522" alt="Identify spending triggers" src="https://github.com/user-attachments/assets/4ba7d4c7-7a57-4b79-9992-6b10da5338c6" />


> Prompt actions will be:

>  1. Prompt asking for name of transaction
>  2. Prompt asking for amount of transaction

> * Check to see if the behavior tag exist:
> * If No:
>     * Create a new tag
>     * Prompt asking for name of behavior tag
>     * Display new behavior tag information to the user 
>     * Ask for confirmation of the information from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>     * Continue to **yes** below
> * If yes:
>     * Store current transaction with the tag
> * Display choices will be:

>      1. See Spending reports based on tags
>      2. Return to main menu

> * If <mark>**See Spending reports based on tags**</mark>:
>    * Display results based on filter selection to the user $`\textcolor{blue}{\text{Table Widget}}`$
>    * Get keystroke from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
>    * Return to **step 2** (**Present the user with a menu of operations**)
> * If <mark>**Return to main menu**</mark>:
>    * Return to **step 2** (**Present the user with a menu of operations**)

***
