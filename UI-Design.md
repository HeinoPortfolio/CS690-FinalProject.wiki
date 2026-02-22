# UI Design

> The UI designs found on this page are based on the activity diagrams that are found in a previous section of this wiki.  To view the activity diagrams associated with this project please click [here](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Activity-Diagram).

## UI Design 

:memo: **Note:** The UI for this project is console based and will not be using any graphical components.


***


### 1. Application Launch

1. Start up of application user will be met with a screen offers simple instructions and the beneath will be a list of choices to the user.
    * Choices will be: 
        1. Create an account
        2. Login
        3. Quit the application 
    * If <mark>**Create an account**</mark>: 
        1. Prompt asking for username
        2. Prompt asking for password
        3. Present user entered information to the user. [**Note**: Spectre Table to display]
        4. Ask for confirmation of the information from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
        5. If correct create the user otherwise go back to step (1)
    * A. If <mark>**Login**</mark>: 
        1. prompt user asking for username
        2. Prompt user for password <br>

        * Check to see if the username and password exist:
            * If the user exists:
               * Display the goals to the user (**Note**: Spectre table) 
               * Continue to step 2 (Present the user with a menu of operations - below)
            * If user does **not** exist go to (A).

***


### 2. Present the user with a menu of operations
* Choices will be:

   >   1. Create a new savings goal
   >   2. Log a contribution
   >   3. Monitor progress toward the goal
   >   4. Log daily transactions 
   >   5. Track weekly savings consistency
   >   6. Analyze spending proportions
   >   7. Quit the application 

    * If <mark>**Create a new savings goal**</mark>: 
        1. Continue to 3 **Create a new savings goal**
    * If <mark>**Log a contribution**</mark>: 
        1. Continue to 4 **Log a contribution**
    * If <mark>**Monitor progress toward the goal**</mark>: 
        1. Continue to 5 **Monitor progress toward the goal**
    * If <mark>**Log daily transactions**</mark>: 
        1. Continue to 6 **Log daily transactions**  
    * If <mark>**Track weekly savings consistency**</mark>: 
        1. Continue to 7 **Track weekly savings consistency** 
    * If <mark>**Analyze spending proportions**</mark>: 
        1. Continue to 8 **Analyze spending proportions**   


***

### 3. Create a new savings goal [UC 1]
* Choices will be:

   1. Prompt asking for name of new savings goal
   2. Prompt asking for amount for goal 
   3. Prompt asking for time frame for the goal 
        * :memo: **Note:** System will get current date from the system 
   4. Ask for confirmation of the information from user  [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
   5. If correct create the goal otherwise go back to step (**Create a new savings goal**) otherwise return to step 1
   6. Return to **step 2** (**Present the user with a menu of operations**) 


***

### 4. Log a contribution [UC3]
* Choices will be:

   1. Prompt asking for name of new contribution amount
   2. Prompt asking for amount for contribution amount
   3. Prompt asking for time frame for the goal 
        * :memo: **Note:** System will get current date from the system 
   4. Ask for confirmation of the information from user  [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
   5. If correct create the goal otherwise go back to step (**Log a contribution**) otherwise return to step 1
   6. Return to **step 2** (**Present the user with a menu of operations**) 
 

### 5. Monitor progress toward the goal [UC2]
* Display progress to user:
    * Use Specter Spectre $`\textcolor{blue}{\text{BreakdownChart Widget}}`$
    * :memo: **Note:** Will display information such as current amount saved and amount to savings goal
    * Get keystroke from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
    * Return to **step 2** (**Present the user with a menu of operations**) 
        
***

### 6. Log daily transactions [UC3]
* Prompt actions will be:

   1. Prompt asking for name of transaction
   2. Prompt asking for amount of transaction
   3. Ask for confirmation of the information from user  [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
   4. If correct create the transaction otherwise go back to step (**Log daily transactions**)
   5. Return to **step 2** (**Present the user with a menu of operations**) 



***



### 7. Track weekly savings consistency [UC4]
* Display progress to user:

   1. Use Specter Spectre $`\textcolor{blue}{\text{BreakdownChart Widget}}`$
    * :memo: **Note:** Will display information such as current amount saved and amount to savings goal
   2. Get keystroke from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
   3. Return to **step 2** (**Present the user with a menu of operations**) 
   
***



### 8. Analyze spending proportions [UC5]
* Display progress to user:

   1. Use Specter Spectre $`\textcolor{blue}{\text{BreakdownChart Widget}}`$
    * :memo: **Note:** Will display information such as current amount saved and amount to savings goal
   2. Get keystroke from user [**Note**: Spectre $`\textcolor{blue}{\text{Confirm}}`$ prompt]
   3. Return to **step 2** (**Present the user with a menu of operations**) 
   