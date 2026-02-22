## Domain Model

> This page contains a domain model that is composed of the use cases and the associated requirements for the use case. <br>
> To view the original use cases click [here](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki#Use-Cases) to be taken to the Wiki page.<br>
> There will be thirteen (13) use cases displayed.  Each one will be represented as an entity in the diagram. Following the diagram will be a description to help understand the diagram.

<br>


***


**All Use Cases Viewed Together**

<br>



    
<img width="1264" height="910" alt="Ava Domain Model 2" src="https://github.com/user-attachments/assets/4a5846ba-3054-4481-a808-0c66b1ad3369" />


***

**Description of the Classes**

- The following table will show how the classes that are depicted in the above diagram relate the use cases and the requirements.
- :bulb: **Tip:** May Need to use the scroll bar at the bottom to see the whole table.

<br>

|Diagram Element| Description | Maps to Use Case| Data Members | Methods| Additional Information|
|:---:|:---|:---|:---|:---|:---|
| $`\textcolor{blue}{\text{UserAccount}}`$ | Holds information about the user and the activities that the class can perform. |**UC1A**: User shall login|<ul> <br><li>username</li> <li>password</li></ul> <br>|<ul><br><li>createAccount</li><li>login</li><li>logout</li><br></ul>| None |
| $`\textcolor{blue}{\text{SessionManager}}`$ |Holds information about a user session|**UC1A**: User shall login|<ul><br><li>sessionId</li><li>loginTime</li><br></ul>|<ul><br><li>loadUserData</li> <br></ul>| May not be fully implemented in the current application|
| $`\textcolor{blue}{\text{Transaction}}`$ |Holds information about a purchase|**UC3**: Log daily transactions|<ul><br><li>amount</li><li>date</li><li>category</li><li>date</li><li></li><br></ul>|<ul> <br><li>getTransactionDetails</li><li>getAmount</li><br></ul>|None|
|$`\textcolor{blue}{\text{NotificationService}}`$ | Service to send notifications of upcoming scheduled contribution |**UC7**: Receive savings prompt|<ul> <br><li>None</li><br></ul>|<ul><br><li>notifySavingsPropmt</li><li>notifyDuplicate</li><li>SendMilestoneMessage</li><br></ul>|Used to notify the user that it is time to make a contributions to the savings goal.  May not be implemented in this application.|
|$`\textcolor{blue}{\text{FinancialReport}}`$| Generates the monthly, and weekly financial progress to the goal|**UC5**: Analyze spending proportions <br><br> **UC8**: Review monthly financial performance <br><br> **UC4**: Track weekly savings consistency|<ul> <br><li>reportMonth</li><li>totalMonthlySpending</li><br></ul>|<ul> <br><li>generateMonthlyReview</li><li>summarizeWeeklyConsistency</li><li>analyzeSpendingProportions</li><br></ul>|Not all functionality may be implemented in this application.|
|$`\textcolor{blue}{\text{Goal}}`$ |Stores the savings goal|**UC1**: Establish a vacation goal|<ul><br><li>goalName</li><li>targetAmount</li><li>currentProgress</li><li>completionDate</li></ul>|<ul> <br><li>calculateAmountLeft</li><li>updateProgress</li><br></ul>| Setters and getters will be handled in the code|
| $`\textcolor{blue}{\text{PurchaseAnalyzer}}`$| To determine the impact that a purchase will have on a savings goal |**UC6**: Evaluate purchase impact|<ul> <br><li>purchaseAmount</li></ul>|<ul><br><li>calcDaysOfDelay</li><li>displayImpactMessage</li><br></ul>| None |
| $`\textcolor{blue}{\text{CategoriesAggregate}}`$ |Aggregate spending into categories for analysis |**UC9**: View organized spending <br><br> **UC10**: Review specific category spending|<ul> <br><li>categoryName</li><li>totalExpenditure</li><br></ul>|<ul> <br><li>sumCategorySpending</li><br></ul>|Setters and getters will be handled in the code|
| $`\textcolor{blue}{\text{WeeklyTracker}}`$ |Track saving progress over a period of a week |**UC2**: Monitor progress toward the goal <br><br> **UC4**: Track weekly savings consistency |<ul> <br><li>weeklyTarget</li><li>actualSaved</li><li>status</li><br></ul>|<ul> <br><li>evaluateGoalConsistency</li><li>getWeeklyStatus</li><br></ul>| None|
| $`\textcolor{blue}{\text{Forecasting}}`$ | Used to predict when a savings milestone would be completed|**UC2**: Monitor progress toward the goal <br><br> **UC6**: Evaluate purchase impact|<ul> <br><li>averageWeeklySaving</li><br></ul>|<ul> <br><li>predictMilestone</li><li>forecastCompletionDate</li><br></ul>|None|
| $`\textcolor{blue}{\text{ProgressDisplay}}`$ | Display the percentage complete |**UC2**: Monitor progress toward the goal <br><br> **UC5**: Analyze spending proportions|<ul> <br><li>percentageComplete</li><li>visualType</li><br></ul>|<ul><br><li>renderDisplay</li><br></ul>| May not need visualType|
| $`\textcolor{blue}{\text{TriggerIdentifier}}`$|Used to ascertain what triggers impulse spending by the user|**UC12**: Identify spending triggers|<ul> <br><li>locationTrends</li><li>timeTrends</li><br></ul>|<ul> <br><li>identifyTriggers</li><li>analyzeSpendingPatterns</li><br></ul>| May not be fully implemented in this project|
| $`\textcolor{blue}{\text{Spending Reports}}`$ |To display reports on spending after analysis|**UC8**: Review monthly financial performance|<ul> <br><li>totalMonthlySpend</li><li>categoryPercentages</li><br></ul>|<ul> <br><li>calculatePercentages</li><li>generate Percentages</li><br></ul>| May have functions and data members added over the course of development|
 
