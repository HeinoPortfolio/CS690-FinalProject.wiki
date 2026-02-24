# Activity Diagrams

> The following activity diagrams are composed of the use cases and the functional requirements.  <br>
> The use cases are the following:
> - User shall login (UC1A)
> - Establish a vacation goal (UC1)
> - Monitor progress toward the goal (UC2)
> - Log daily transactions (UC3)
> - Track weekly savings consistency (UC4)
> - Analyze spending proportions (UC5)
> - Evaluate purchase impact (UC6)
> - Receive savings prompts (UC7)
> - Review monthly financial performance (UC8)
> - View organized spending (UC9)
> - Review specific category spending (UC10)
> - Predict when future spending savings milestones will be accomplished (UC11)
> - Identify spending triggers (UC12)

:memo: **Note:** To view all the use cases and other associated information click [here](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki#Use-Cases).


***

<br>

## User shall login (UC1A)

<img width="730" height="674" alt="UC1A activity diagram" src="https://github.com/user-attachments/assets/4a02da70-aaca-4f3c-913d-27d175f0248d" />

<br>
<br>

* **Functional Requirements**: 
    * User must create an account in the system.
    * User must login to the system before use.
    * User's savings goals will be loaded.


***


## Establish a vacation goal (UC1)


<img width="1170" height="308" alt="UC1 updated activity diagram" src="https://github.com/user-attachments/assets/920437e1-0a86-469c-8429-a8de9cea3103" />

<br>
<br>

* **Functional Requirements**: 
    * System must provide a UI for entering a goal name, a target amount, and a desired completion date 
    * Based on the entered target and deadline must automatically calculate and display the required periodic contribution
    


***


## Monitor progress toward the goal (UC2)

<img width="1048" height="317" alt="UC2 Act" src="https://github.com/user-attachments/assets/96458999-010a-4b55-93c8-3290be66b28b" />

<br>
<br>

* **Functional Requirements**: 
    * System must generate a visual that updates whenever there is a new contribution.
    * System must calculate and display the amount left to the goal.


***

## Log daily transactions (UC3)

<img width="652" height="773" alt="UC3  activity diagram" src="https://github.com/user-attachments/assets/48eb15d7-553d-458d-a260-4e10b379f7b7" />


<br>
<br>

* **Functional Requirements**: 
    * System must provide fields that are for the transaction's data (e.g., amount, date, etc.).
    * Look for and notify the user if duplicate entries are in the application.



***

## Track weekly savings consistency (UC4)



<img width="507" height="815" alt="UC4  activity diagram" src="https://github.com/user-attachments/assets/f0e6717c-d744-40f5-b8a3-d4a27e70e475" />

<br>
<br>

* **Functional Requirements**: 
    * System needs to compare the total savings logged during a seven day period against the weekly target.
    * System must provide a list of that labels each of the past weeks as "met" or "missed".



***

## Analyze spending proportions (UC5)


<img width="758" height="393" alt="UC5  activity diagram" src="https://github.com/user-attachments/assets/377606d3-84b6-40ed-9319-a9d4e5a8569e" />

<br>
<br>

* **Functional Requirements**: 
    * System must sum all manual transactions based on the transactions assigned category.
    * System must generate the appropriate visual to show each category's percentage as a part of overall expenditure.



***


## Evaluate purchase impact (UC6)

<img width="1684" height="231" alt="UC6 activity diagram" src="https://github.com/user-attachments/assets/27decc3a-df07-4b60-8be9-85fa20c729d6" />



<br>
<br>

* **Functional Requirements**: 
    * System must provide a dedicated UI where the user can enter a purchase amount and category to preview how it reduces the budget.
    * System needs to calculate and show an updated completion date for the savings goal (e.g., vacation fund).


***


## Receive savings prompts (UC7)


<img width="958" height="632" alt="UC7 activity diagram" src="https://github.com/user-attachments/assets/2da3d807-9f44-49ff-8e63-d96904fb0192" />


<br>
<br>
<br>

* **Functional Requirements**: 
    * System must allow the user to set specific periods to notify of the need to transfer funds to the savings goal.
    * System must provide controls like a "log contribution" option to record the amount transferred to the savings goal.



***

## Review monthly financial performance (UC8)



<img width="1070" height="266" alt="UC8 activity diagram" src="https://github.com/user-attachments/assets/b74b8110-b3c3-4da9-82f2-244c5a085951" />


<br>
<br>

* **Functional Requirements**: 
    *  System shall generate a monthly cash flow view that shows total expenses subtracted from the user's monthly income.
    *  System should provide a visual that clearly shows the current months saving compared to previous months.



***


##  View organized spending (UC9)


<img width="991" height="779" alt="UC9 activity diagram" src="https://github.com/user-attachments/assets/de4a27ff-dade-48b5-96d9-187b910b43ff" />


<br>
<br>

* **Functional Requirements**: 
    * Manual category assignment must be provided by a UI that allows the user to select predefined categories.
    * Spending summary dashboard must aggregate all transactions and display a summary.
    * Transaction history filtering based on date range.
    * Spending search to search by specific transaction.


***

##  Review specific category spending (UC10)


<img width="675" height="650" alt="UC10 activity diagram vpd" src="https://github.com/user-attachments/assets/0252a1bf-3057-4dfb-acd3-78db0c92a269" />


<br>
<br>

* **Functional Requirements**: 
    *  System shall provide a filter that allows the user to select a category and date range to view a list of transactions.
    *  System must calculate and show all transactions based on the selected category.


***

##  Predict when future spending savings milestones will be accomplished (UC11)

<img width="479" height="1227" alt="UC11 activity diagram vpd vpd" src="https://github.com/user-attachments/assets/0fe653d8-67ba-4285-ac6f-54fae3025d71" />


<br>
<br>

* **Functional Requirements**: 
    *  System shall calculate a predicted completion date based on remaining balance and the contribution rate of the user.
    *  System shall re-calculate the savings rate to meet the goal.


***

##  Identify spending triggers (UC12)


<img width="822" height="643" alt="UC12 activity diagram vpd vpd" src="https://github.com/user-attachments/assets/5e4128dd-b08e-4a41-ad9c-5757c85e09c0" />



<br>
<br>

* **Functional Requirements**: 
    *  System must provide a set of customizable tags that describe the behavior or emotion at the time of the transaction.
    *  System aggregates the tags and reports the totals based on these tags.


***


