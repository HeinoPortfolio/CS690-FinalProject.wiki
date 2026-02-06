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


- **UC1:** Establish a vacation goal
   - **FR1:** The application must provide an UI for entering a goal name, a target amount, and a desired completion date
   - **FR2:** Based on the entered target and deadline must automatically calculate and display the required periodic contribution
   - **NFR1:** Creation of the goal must be completed in about five or fewer steps
   - **NFR2:**        
- **UC2:** Monitor progress toward the vacation
- **UC3:** Log daily transactions
- **UC4:** Track weekly savings consistency
- **UC5:** Analyze spending proportions
- **UC6:** Evaluate purchase impact
- **UC7:** Receive savings prompts
- **UC8:** Review monthly financial performance
- **UC9:** View organized spending
    - **FR1:** Manual category assignment must be provided by a UI that allows the user to select predefined categories 
    - **FR2:** Spending summary dashboard must aggregate all transactions and display a summary
    - **FR3:** Transaction history filtering based on date range
    - **FR4:** Spending search to search by specific transaction
    - **NFR1:** The application should allow the user to manually enter and categorize a transaction in under 10 seconds
    - **NFR2:** The summary should and category filters must load in less than 3 seconds
- **UC10:** Review specific category spending
- **UC11:** Predict when future spending savings milestones will be accomplished
- **UC12:** Identify spending triggers



---------

# Constraints

- The UI will be console-based.
- You have to use dotnet latest version (10 currently or .NET 10)
