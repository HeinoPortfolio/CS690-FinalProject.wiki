# Welcome to Ava's Personal Finance Application Wiki!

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


> Develop a user-friendly personal finance management application that automates expense tracking, provides real-time savings goal monitoring, and offers, intuitive, actionable insights to improve financial habits


<br>

-----------

<br>


# Use Cases

## Summary Of The Use Cases and Requirements ##


:memo: **Note:** Click the link next to the requirement to be taken to the issue.  You will be able to see the priority associated with each of the requirements.

> To view all issues at once click [here](https://github.com/HeinoPortfolio/CS690-FinalProject/issues).  :bulb: **Tip:** It may be helpful to use the sort option based on desired priority label (high, medium, or low) to view the issues. <br><br>
> To view prioritization of the use cases and the functional and non-functional requirements please see $`\textcolor{blue}{\text{Prioritization}}`$ section by clicking [here](#Prioritization).

> :memo: **Note:** The login use case **UC1A** and the associated functional and non-functional requirements were added after feedback from other students. 

**Notation Used:**

- **UC** - Use case

- **FR** - Functional requirement

- **NF** - Non-functional requirement


|| Use Case | Reason for Use Case |Functional Requirements | Non-Functional Requirements |
|:----:|:---|:--- |:--- |:--- |
|**1A**|**UC1A:** User shall login |Security of the system.|<ul> <br> <li> User must create an account in the system [FR27](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/50)</li><li>User must login to the system before use [FR28](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/51)</li><li>User's savings goals will be loaded [FR29](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/52)</li><br> </ul>. | Privacy of the user shall be maintained [NF21](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/49).|
|**1**| **UC1:** Establish a vacation goal|The "small sticky note" on her desk that reads: "Save $500 for vacation." Supports the idea that an application "sticky note" would be useful in this situation.  |<ul> <br> <li>System must provide a UI for entering a goal name, a target amount, and a desired completion date [FR1](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/1)</li><br><li> Based on the entered target and deadline must automatically calculate and display the required periodic contribution [FR2](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/5)</li> <br> </ul>|<ul> <br><li> Creation of the goal must be completed in about five or fewer steps [NF1](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/27)</li> <br><li>The system must save the goal once the information is completed [NF2](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/28) </li><br></ul>|
|**2**|**UC2:** Monitor progress toward the goal| Ava isn’t sure how much progress she’s made toward her vacation fund and really needs to track her savings better. |<ul> <br><li>System must generate a visual that updates whenever there is a new contribution [FR3](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/4)</li> <br> <li> System must calculate and display the amount left to the goal [FR4](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/6) </li><br> </ul>|<ul><br> <li>Goal progress must be shown visually on the screen  [NF3](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/29)</li> <br> <li>Calculations must be 100% accurate [NF4](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/30)</li> <br> </ul>|
|**3**|**UC3:** Log daily transactions| Ava jots down a quick note to track spending categories after looking at a receipt. | <ul> <br> <li>System must provide fields that are for the transaction's data (e.g., amount, date, etc.) [FR5](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/2) </li> <br> <li>Look for and notify the user if duplicate entries are in the application [FR6](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/7)</li><br></ul>|<ul><br> <li>System must be available without an internet connection [NF5](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/31)</li> </ul>|
|**4**|**UC4:** Track weekly savings consistency | Ava meant to put aside something each week and is inspired by the coworker who does set savings goals.  |<ul> <br> <li> System needs to compare the total savings logged during a seven day period against the weekly target [FR7](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/8) </li> <br> <li> System must provide a list of that labels each of the past weeks as "met" or "missed" [FR8](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/9)</li> <br> </ul>|<ul> <br><li>System shall make the display easy to view and understand by using correct visuals and information [NF6](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/32)</li><br></ul>|
|**5**|**UC5:** Analyze spending proportions| Ava’s main question/problem while looking at her balance is where did the money go this month.|<ul><br><li> System must sum all manual transactions based on the transactions assigned category [FR9](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/10)</li><br><li> System must generate the appropriate visual to show each category's percentage as a part of overall expenditure [FR10](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/11)</li><br></ul>|<ul> <br> <li>System must ensure that the data is accurately summing the amounts and reported for all categories [NF7](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/33)</li><br><li> Colors in the visual should be chosen to help identify the categories easily [NF8](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/34)</li><br> </ul>|
|**6**|**UC6:** Evaluate purchase impact | After impulse buying shoes that were **not** in her budget Ava worries about the impact on the vacation fund.  |<ul> <br> <li>System must provide a dedicated UI where the user can enter a purchase amount and category to preview how it reduces the budget [FR11](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/12)</li> <br> <li> System needs to calculate and show an updated completion date for the savings goal (e.g., vacation fund) [FR12](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/13)</li> <br> </ul>|<ul> <br> <li>The evaluation must be completed within 300 ms [NF9](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/35)</li> <br> <li>System shall present a message to the user that expresses the impact of the purchase on the user's saving goals [NF10](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/36)</li> <br></ul>|
|**7**|**UC7:** Receive savings prompts | Ava had intended to put money aside but was distracted. This indicates she needs a reminder to stay on track.  |<ul> <br><li> System must allow the user to set specific periods to notify of the need to transfer funds to the savings goal [FR13](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/15)</li> <br> <li>System must provide controls like a "log contribution" option to record the amount transferred to the savings goal [FR14](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/14)</li> <br></ul> |<ul> <br> <li>Any notification must be delivered within one minute of the scheduled saving prompt [NF11](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/37)</li> <br><li>System should allow the suspension of the notification [NF12](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/38)</li> <br> </ul>|
|**8**|**UC8:** Review monthly financial performance | Ava is saddened by her monthly statement because she cannot easily see her expenditures.  |<ul> <br> <li> System shall generate a monthly cash flow view that shows total expenses subtracted from the user's monthly income [FR15](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/16)</li> <br><li> System should provide a visual that clearly shows the current months saving compared to previous months [FR16](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/17)</li> <br> </ul>|<ul> <br> <li>The summary must be easily readable form [NF13](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/39)</li> <br> <li>System must be 100% accurate in calculating and displaying the results of the months calculations [NF14](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/40)</li> <br></ul>|
|**9**|**UC9:** View organized spending | Ava finds flipping through her statements "tedious" leading to the need for an application to keep track of her expenditures and savings. |<ul> <br> <li> Manual category assignment must be provided by a UI that allows the user to select predefined categories [FR17](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/3) </li> <br> <li>Spending summary dashboard must aggregate all transactions and display a summary [FR18](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/18)</li> <br> <li>Transaction history filtering based on date range [FR19](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/19)</li> <br> <li>Spending search to search by specific transaction [FR20](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/20)</li> <br></ul> | <ul> <br> <li>The application should allow the user to manually enter and categorize a transaction in under 10 seconds [NF15](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/41)</li> <br> <li>The summary categorize by filter and must load in less than 3 seconds [NF16](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/42)</li> <br> </ul>|
|**10**|**UC10:** Review specific category spending | Ava wonders if she’s overspending on events like eating out and remembers thinking same thought last month. |<ul> <br> <li>System shall provide a filter that allows the user to select a category and date range to view a list of transactions [FR21](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/21)</li> <br> <li>System must calculate and show all transactions based on the selected category [FR22](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/22)</li> <br> </ul>|<ul> <br> <li>The results of the filter shall be returned in under one second [NF17](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/43)</li> <br> <li>Interface should be intuitive and uses prompts that are familiar [NF18](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/44)</li> <br> </ul>|
|**11**|**UC11:** Predict when future spending savings milestones will be accomplished | Ava is uncertain about her current rate of spending and saving. This implies a need to know if at her current pace will she actually reach the savings target. |<ul> <br> <li> System shall calculate a predicted completion date based on remaining balance and the contribution rate of the user [FR23](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/23)</li> <br> <li> System shall re-calculate the savings rate to meet the goal [FR24](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/26) </li> <br> </ul>| <ul> <br> <li> Forecast must be presented to the use in under one second [NF19](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/45)</li> <br> </ul>|
|**12**|**UC12:** Identify spending triggers| Ava buys shoes on impulse and then questions this purchase as to its impact on her savings goal.  This implies a need to track her savings in a better and more interactive way. |<ul> <br> <li> System must provide a set of customizable tags that describe the behavior or emotion at the time of the transaction [FR25](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/24) </li> <br> <li> System aggregates the tags and reports the totals based on these tags [FR26](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/25)</li> <br> </ul>|<ul> <br> <li> Triggers need to be integrated into the log transaction UI [NF20](https://github.com/HeinoPortfolio/CS690-FinalProject/issues/46)</li> <br> </ul>|


---------


# Constraints

- The UI will be console-based.
- You have to use .Net latest version (currently 10 or .NET 10)

------------------------------------------


# Prototype

- To view the prototype click [here](https://github.com/HeinoPortfolio/CS690-FinalProject/wiki/Prototype-Page)

--------

# Prioritization

> This section prioritizes the functional requirements.  Please note that functional requirements can be distributed among the use cases.  Some functionality is needed from an assortment of use cases and cannot be derived from just a single instance of a use case. 

$`\textcolor{red}{\text{**High Priority Requirements**}}`$

|| Requirement| Use Case | Priority | Explanation|
|:----:|:---|:--- |:---: | :--- |
|**1**|<br> **FR 27:** User must create an account in the system |**UC1A:** User shall login  <br><br>| High| Security of the system|
|**2**|<br> **FR 28:** User must login to the system before use |**UC1A:** User shall login  <br><br>| High| Security of the system|
|**3**|<br> **FR 29:** User's savings goals will be loaded.|**UC1A:** User shall login  <br><br>| High| Security of the system|
|**4**|<br> **NF21** Privacy of the user shall be maintained|**UC1A:** User shall login  <br><br>| High| Security of the system|
|**5**|<br> **FR 1:** System must provide a UI for entering a goal name, a target amount, and a desired completion date <br><br>| **UC1:** Establish a vacation goal| High| Establishes the foundational framework for the savings goal (e.g. vacation). It will help conceptualize the goal and will encompass all the information that the user currently stores on a sticky note. <br>|
|**6**|<br> **NF1** Creation of the goal must be completed in about five or fewer steps.  <br><br>| **UC1:** Establish a vacation goal|High|**Usability**  - Prevents the user from putting off the goal recording because of distractions. <br>|
|**7**|<br> **NF2** The system must save the goal once the information is completed <br><br>|**UC1:** Establish a vacation goal|High| **Reliability** - Essential to the user's feeling of progress towards the goal and does not lose progress. Any loss of progress may lead to further frustration and abandonment of the goal. <br>|
|**8**|<br> **FR 5:** System must provide fields that are for the transaction's data (e.g., amount, date, etc.)<br><br>| **UC3:** Log daily transactions|High|This requirement helps to organize user’s unorganized data. Saving this data will make it easier to understand the flow of money and how it is spent. Each field will contain information that is vital to the understanding of the user’s expenditures. <br>|
|**9**|<br> **FR 17:** Manual category assignment must be provided by a UI that allows the user to select predefined categories <br><br> |**UC9:** View organized spending|High|Allows the user to track the spending categories like “dining out” and will allow for more granular breakdown of the user’s expenses. <br> |
|**10**|<br> **FR 4:** System must calculate and display the amount left to the goal <br><br>|**UC2:** Monitor progress toward the goal|High| <br>User is looking for a way to automate the calculation of how much the user has to their goal. Visual and textual aides will help make the process more efficient and reduce the mental math that the user is currently doing. <br> <br>|
|**11**|<br>**NF3** Goal progress must be shown visually on the screen. <br><br>|**UC2:** Monitor progress toward the goal. |High|**Usability** - Directly solves user problem of not being certain of the progress the user has made towards their goal.  <br>|
|**12**|<br>**NF4** Calculations must be 100% accurate. <br><br>|**UC2:** Monitor progress toward the goal. |High| **Integrity** - When numbers don't add up the user loses trust in the application.  <br>|
|**13**|<br> **FR 9:** System must sum all manual transactions based on the transactions assigned category <br><br>|**UC5:** Analyze spending proportions|High|<br> User will be able to see where they are spending the most about of money by category. User can see where the user has spent the most money.  User will be able to validate any suspicions on what categories are the biggest drain on their budget. <br><br> |
|**14**|<br> **NF7** System must ensure that the data is accurately summing the amounts and reported for all categories. <br><br>|**UC5:** Analyze spending proportions|High| **Integrity** - Ensures user's spending categories data is actually useful. It is accurately recording the expense and its attributed to the right category.   <br>|
|**15**| <br> **FR 14:** System must provide controls like a log contribution option to record the amount transferred to the savings goal <br><br> | **UC7:** Receive savings prompts |High| The use of a log contribution makes the action of contributing more concrete and fosters a sense of accomplishing the savings goal by eliciting a deliberate act on the user's part. <br>|
|**16**| <br> **FR 18:** Spending summary dashboard must aggregate all transactions and display a summary <br><br>|**UC9:** View organized spending| High | <br> This will provide visual clarity into what the user is spending and allow the user to view the “Big Picture” of their expenditures.   Will allow for better informed decisions and reduce the frustration of keeping track of them money physically. Using a simple visual display of relevant information will aid in this. <br><br>|
|**17**|<br>**NF15** The application should allow the user to manually enter and categorize a transaction in under 10 seconds. <br><br>|**UC9:** View organized spending|High| **Efficiency** -  If the user is busy with other tasks; if it's not fast, the user will not do it. The task of saving should be streamlined and efficient.  There should be only a minimal amount of work on the user's part. <br>|
|**18**|<br> **FR 2:** Based on the entered target and deadline must automatically calculate and display the required periodic contribution <br><br>|**UC1:** Establish a vacation goal| High | Will make it easier for the user to have a plan of action to help conceptualize their schedule of saving for their goal.  Will give the user a daily plan that will help them achieve the savings goal. <br>|
|**19**|<br> **NF6** System shall make the display easy to view and understand by using correct visuals and information. <br><br>|**UC4:** Track weekly savings consistency|High|**Usability** - Directly addresses the "tedious" bank statements the user currently hates. User needs to be able see status quickly and easily. The interface should be intuitive. <br>|
|**20**|<br> **NF10** System shall present a message to the user that expresses the impact of the purchase on the user's saving goals. <br><br>|**UC6:** Evaluate purchase impact|High|**Usability** - Needs for stopping "impulse buys" like the shoes at the mall. Making the user aware of the purchase's effect on the savings goal is imperative to making sure the user stays on track to the goal. <br>|
|**21**|<br> **NF13** The summary must be easily readable form. <br> <br> |**UC8:** Review monthly financial performance| High |<br> **Usability** - Essential to replace the "tedious" laptop sessions. Displaying the information in the application should be easier to view than viewing the same information on a laptop screen.  <br><br>|
|**22**|<br> **NF14**  System must be 100% accurate in calculating and displaying the results of the months calculations. <br><br>|**UC8:** Review monthly financial performance. | High |<br>**Integrity** - Validation of the user "monthly statement" anxiety. Accurate information will make it easier for the user to understand where they are on the path to the goal. <br><br>|
|**23**|<br> **NF18** Interface should be intuitive and uses prompts that are familiar. <br><br>|**UC10:** Review specific category spending. |High|<br> **Usability** - Reduces the "tedious" feeling that makes the user close the laptop. If the task is tedious then the user will be less likely to do or to complete. Making the interface intuitive will foster a sense of ease when interacting with application, and will encourage the user to complete the task.   <br><br>|


$`\textcolor{green}{\text{**Medium Priority Requirements**}}`$


|| Functional Requirement| Use Case | Priority | Explanation|
|:---:|:---|:--- |:---: | :--- |
|**1**|<br> **FR 3:** System must generate a visual that updates whenever there is a new contribution <br><br>|**UC2:** Monitor progress toward the goal | Medium| <br> It is an a nice-to-have feature, but does not increase the core functionality of the system.  It serves to only improve the user experience. This will increase the engagement of the user in using the software. <br><br>|
|**2**|<br> **FR 7:** System needs to compare the total savings logged during a seven day period against the weekly target <br><br>|**UC4:** Track weekly savings consistency | Medium | It is feature that can be done manually. Adding this feature at a later date will improve the user experience. <br>|
|**3**|<br> **FR 8:** System must provide a list of that labels each of the past weeks as "met" or "missed" <br><br>| **UC4:** Track weekly savings consistency | Medium | Useful for tracking the spending habits.  Adding this feature will have a greater impact on the user experience in meeting the savings goal,e.g, vacation fund. <br>|
|**4**|<br> **FR 10:** System must generate the appropriate visual to show each category's percentage as a part of overall expenditure <br><br>|**UC5:** Analyze spending proportions | Medium | Can be added later since it depends on requirements that are of a higher priority.  It is a next step to improving the visual experience and make the application more engaging for the user. <br>|
|**5**|<br> **NF8** Colors in the visual should be chosen to to help identify the categories easily. <br><br>|**UC5:** Analyze spending proportions.|Medium|**Usability** A nice-to-have that enhances the high-priority visual requirements. <br>|
|**6**|<br> **FR 12:** System needs to calculate and show an updated completion date for the savings goal (e.g., vacation fund) <br><br>|**UC6:** Evaluate purchase impact| Medium |A requirement that can be added at a later date.  It is not a core requirement of functionality. It is an extra that will provide the user with more insight into the progress towards their goal. <br>|
|**7**|<br> **FR 13:** System must allow the user to set specific periods to notify of the need to transfer funds to the savings goal <br><br> | **UC7:** Receive savings prompts| Medium| A feature that is a nice-to-have to build long term savings habits. It is not essential to the core functionality of the application. <br>|
|**8**|<br>**NF11** Any notification must be delivered within one minute of the scheduled saving prompt. <br><br>|**UC7:** Receive savings prompts | Medium | Helps build the habit she discussed admirably about her coworker. <br>|
|**9**|<br> **FR 15:** System shall generate a monthly cash flow view that shows total expenses subtracted from the user's monthly income <br><br>| **UC8:** Review monthly financial performance | Medium |A behavioral feature that will help the user see the effects of expenditures on the goal.  It is a requirement that is best added after the core functionality is completed. <br>|
|**10**|<br> **NF16** The summary categorize by filter and must load in less than 3 seconds <br><br>|**UC8:** Review monthly financial performance.|Medium|<br> **Performance** - Important for a smooth and responsive user experience, but does not add to the ability for the application to meet the core requirement of assisting the user make or track progress in obtaining their savings goal.  <br><br>|
|**11**|<br> **FR 24:** System shall re-calculate the savings rate to meet the goal <br><br>|**UC11:** Predict when future spending savings milestones will be accomplished | Medium | <br>Needs to be implemented after the core functionality that is found in the high priority requirements. This requirement needs the data that will be found when the high priority requirements are implemented. <br><br>|
|**12**|<br> **NF5** System must be available without an internet connection. <br><br> |**UC3:** Log daily transactions. | Medium| **Availability** - Important for the mall or café scenarios, but the user can log the transaction later if needed.|
|**13**|<br>**NF17** The results of the filter shall be returned in under one second. <br><br>|**UC10:** Review specific category spending.| Medium |**Performance**  - Accuracy/visuals are the user's real pain points. <br>|
|**14**|<br> **NF20** Triggers need to be integrated into the log transaction UI. <br><br> | **UC12:** Identify spending triggers | Medium |**Usability**  - Useful for habit-building.  This non-functional requirement is secondary to the core tracking features of the application. <br>|


$`\textcolor{blue}{\text{**Low Priority Requirements**}}`$


|| Functional Requirement| Use Case | Priority | Explanation|
|:--:|:---|:--- |:---: | :--- |
|**1**|<br> **FR 6:** Look for and notify the user if duplicate entries are in the application <br><br>|**UC3:** Log daily transactions| Low | Fixes a data error that does not improve the core functionality or offer a significant improvement in the user experience or functionality. <br>|
|**2**|<br> **FR 11:** System must provide a dedicated UI where the user can enter a purchase amount and category to preview how it reduces the budget <br><br>|**UC6:** Evaluate purchase impact| Low | This requirement does align with the primary objective of the software. The primary objective is to help the user save for an expenditure like a vacation. While this requirement may be useful it does not aid in the primary objective which is to save. <br>|
|**3**|<br> **NF9** The evaluation must be completed within 300 ms. <br><br>|**UC6:** Evaluate purchase impact. | Low |**Performance** - User is frustrated by complexity of the user's current process not the speed of processing. <br>|
|**4**|**NF12** System should allow the suspension of the notification. <br><br>|**UC7:** Receive savings prompts.| Low |**Usability** - Strictly a convenience feature that doesn't solve the core savings problem. <br>|
|**5**|<br> **FR 16:** System should provide a visual that clearly shows the current months saving compared to previous months <br><br>|**UC8:** Review monthly financial performance| Low |The requirement focuses on trends that may not help user save for the current goal. It is not specific to the problem at hand which is to save and not look at historical data, which will not aid in the future success of the goal. <br>|
|**6**|<br> **FR 19:** Transaction history filtering based on date range|**UC9:** View organized spending <br><br>| Low| It is a minor requirement that does not add significant improvement to the core functionality or increase the usability for the user. <br>|
|**7**|<br> **FR 20:** Spending search to search by specific transaction <br><br>|**UC9:** View organized spending| Low | Need to have access to historical data and the user’s major problem is being able to analyze the data to help the user save for a future goal.|
|**8**|**FR 21:** System shall provide a filter that allows the user to select a category and date range to view a list of transactions |**UC10:** Review specific category spending| Low |<br> This requirement does not immediately address any of the user’s urgent needs or behavioral needs.  It would need to address the user's motivation to save and provide a mechanism to help to save towards the goal. <br><br>|
|**9**|<br> **FR 22:** System must calculate and show all transactions based on the selected category. <br><br> |**UC10:** Review specific category spending| Low|It is a nice to-have feature, but does not immediately help with the progress towards the savings goal. <br>|
|**10**|<br> **FR 23:** System shall calculate a predicted completion date based on remaining balance and the contribution rate of the user. <br><br>|**UC10:** Review specific category spending| Low | Requires other higher-order requirements to be completed, so the calculations can be done. It does not add to the core functionality in the immediate future. <br>|
|**11**|<br>**NF19** Forecast must be presented to the use in under one second. <br>|**UC11:** Predict when future spending savings milestones will be accomplished.| Low| **Performance** - Speed of its delivery is secondary to its accuracy.  Accuracy should be prioritized ahead of speed.<br>|
|**12**|<br> **FR 25:** System must provide a set of customizable tags that describe the behavior or emotion at the time of the transaction. <br><br>|**UC12:** Identify spending triggers| Low | This is a nice-to-have requirement.  Not needed for the core functionality or with its inclusion improve the user experience in a significant manner. <br>|
|**13**|<br> **FR 26:** System aggregates the tags and reports the totals based on these tags. <br><br>|**UC12:** Identify spending triggers| Low |Feature depends on other higher-order requirements to be implemented. <br>|