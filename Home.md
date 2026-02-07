# Welcome to the Ava's personal finance application wiki!

----------


# Scenario

**A Day in the Life of Ava**

**Morning**

> Ava sits down with her morning coffee, scrolling through her banking app. A notification pops up: “Your monthly statement is ready.” She opens it and
 frowns at the balance. Where did all that money go this month?
> She glances at her desk, where a small sticky note reads: “Save $500 for vacation.” Ava had meant to put aside something each week but now isn’t sure how much progress she’s made.


**Late Morning**

> At work, Ava’s coworker shares their excitement about hitting a savings milestone. “I started tracking my spending and set weekly savings goals,” they  explain. Ava nods, thinking that she should try something similar. But she quickly pushes the thought aside, distracted by emails piling up in her inbox.


**Lunch**

> While grabbing lunch at a café, Ava wonders if she’s overspending on eating out. She remembers thinking the same thing last month but never did anything about it. “It’d be nice to know how much I actually spend on this stuff,” she thinks, looking at her receipt.
> She jots down a quick note: “Track spending categories.”

**Afternoon**

> After work, Ava swings by the mall to pick up a gift for a friend. On impulse, she buys a new pair of shoes that weren’t exactly in her budget.
> As she walks out, she thinks about her vacation fund again. “I really need to track my savings better,” she mutters.


**Evening**

> Back home, Ava flips through her bank statements, trying to figure out how much she saved this month. The process feels tedious, and the numbers aren’t    adding up the way she hoped. “I need something simple to keep track of this,” she says, closing the laptop in frustration.

<br>

---------

<br>

# Business Requirement


> Develop a simple, manual-entry personal finance tool that replaces tedious statement reviews with on-demand expense categorization and weekly savings goal monitoring. The system must provide immediate visibility into vacation fund progress, enable pre-purchase budget impact analysis, and offer proactive reminders to ensure consistent weekly contributions and reduce unbudgeted impulse spending

<br>

-----------

<br>


# Use Cases

## Summary Of The Use Cases and Requirements ##


**Note:** Click the link next to the requirement to be taken to the issue

- FR - Functional requirement

- NFR - Non-functional requirement

<br>

| Use Case | Functional Requirements | Non-Functional Requirements |
|:---| :--- | :--- |
| **UC1:** Establish a vacation goal|<ul> <li>System must provide a UI for entering a goal name, a target amount, and a desired completion date [FR1](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li> Based on the entered target and deadline must automatically calculate and display the required periodic contribution [FR2](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li> </ul>|<ul> <li> Creation of the goal must be completed in about five or fewer steps [NFR1](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>The system must save the goal once the information is completed  [NFR2](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit) </li> </ul>|
|**UC2:** Monitor progress toward the goal |<ul> <li>System must generate a visual that updates whenever there is a new contribution [FR3](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>System must calculate and display the amount left to the goal [FR4](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit) </li> </ul>|<ul> <li>Goal progress must be shown visually on the screen  [NFR3](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>The calculation must be 100% accurate [NFR4](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li> </ul>|
|**UC3:** Log daily transactions|<ul><li>System must provide fields that are for the transaction's data (e.g., amount, date, etc.) [FR5](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit) </li><li>Look for and notify the user if duplicate entries are in the application [FR6](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|<ul> <li>System must be available without an internet connection [NFR5](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li> </ul>|
|**UC4:** Track weekly savings consistency|<ul><li> System needs to compare the total savings logged during a seven day period against the weekly target [FR7](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit) </li><li>System must provide a list of that labels each of the past weeks as "met" or "missed" [FR8](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|<ul> <li>System shall make the display easy to view and understand by using correct visuals and information [NFR6](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|
|**UC5:** Analyze spending proportions|<ul><li>System must sum all manual transactions based on the transactions assigned category [FR9](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>System must generate the appropriate visual to show each category's percentage as a part of overall expenditure [FR10](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|<ul> <li>System must ensure that the data is accurately summing the amounts and reported for all categories [NFR7](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li> Colors in the visual should be chosen to to help identify the categories easily [NFR8](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li> </ul>|
|**UC6:** Evaluate purchase impact |<ul><li>System must provide a dedicated UI where the user can enter a purchase amount and category to preview how it reduces the budge [FR11](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>System needs to calculate and show an updated completion date for the savings goal (e.g., vacation fund) [FR12](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li> </ul>|<ul> <li>The evaluation must be completed within 300 ms [NFR9](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>System shall present a message to the user that expresses the impact of the purchase on the user's saving goals [NFR10](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|
|**UC7:** Receive savings prompts |<ul><li>System must allow the user to set specific periods to notify of the need to transfer funds to the savings goal [FR13](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>System must provide controls like a "log contribution" option to record the amount transferred to the savings goal [FR14](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul> |<ul><li>Any notification must be delivered within one minute of the scheduled saving prompt [NFR11](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>System should allow the suspension of the notification [NFR12](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|
|**UC8:** Review monthly financial performance |<ul> <li>System shall generate a monthly cash flow view that shows total expenses subtracted from the user's monthly income [FR15](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>System should provide a visual that clearly shows the current months saving compared to previous months [FR16](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|<ul> <li>The summary must be easily readable form [NFR13](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>System must be 100% accurate in calculating and displaying the results of the months calculations [NFR14](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|
|**UC9:** View organized spending |<ul> <li>Manual category assignment must be provided by a UI that allows the user to select predefined categories [FR17](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit) </li><li>Spending summary dashboard must aggregate all transactions and display a summary [FR18](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>Transaction history filtering based on date range [FR19](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>Spending search to search by specific transaction [FR20](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul> | <ul> <li>The application should allow the user to manually enter and categorize a transaction in under 10 seconds [NFR15](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>The summary should and category filters must load in less than 3 seconds [NFR16](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|
|**UC10:** Review specific category spending |<ul> <li>System shall provide a filter that allows the user to select a category and date range to view a list of transactions [FR21](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>System must calculate and show all transactions based on the selected category [FR22](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li> </ul>|<ul> <li>The results of the filter shall be returned in under one second [NFR17](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>Interface should be intuitive and uses prompts that are familiar [NFR18](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|
|**UC11:** Predict when future spending savings milestones will be accomplished |<ul><li>System shall calculate a predicted completion date based on remaining balance and the contribution rate of the user [FR23](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li><li>System shall re-calculate the savings rate to meet the goal [FR24](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit) </li></ul>| <ul> <li>Forecast must be presented to the use in under one second [NFR19](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|
|**UC12:** Identify spending triggers |<ul> <li>System must provide a set of customizable tags that describe the behavior or emotion at the time of the transaction [FR25](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit) </li><li>System aggregates the tags and reports the totals based on these tags [FR26](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|<ul><li>Triggers need to be integrated into the log transaction UI [NFR20](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Home/_edit)</li></ul>|



---------

# Constraints

- The UI will be console-based.
- You have to use dotnet latest version (10 currently or .NET 10)
