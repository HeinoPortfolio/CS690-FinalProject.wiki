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
   - **FR1:** System must provide an UI for entering a goal name, a target amount, and a desired completion date
   - **FR2:** Based on the entered target and deadline must automatically calculate and display the required periodic contribution
   - **NFR1:** Creation of the goal must be completed in about five or fewer steps
   - **NFR2:** The system must save the goal once the information is completed        
- **UC2:** Monitor progress toward the goal
   - **FR1:** System must generate a visual that updates whenever there is a new savings contribution 
   - **FR2:** System must calculate and display the amount to the goal
   - **NFR1:** Goal progress must be shown visually on the screen
   - **NFR2:** The calculation must be 100% accurate
- **UC3:** Log daily transactions
  - **FR1:** System must provide fields that are for the transaction data (e.g., amount, date, etc.)
  - **FR2:** Look for and notify the user if duplicate entries are in the application
  - **NFR1:** System must be available with an interconnection 
- **UC4:** Track weekly savings consistency
  - **FR1:** System needs to compare the total savings logged during a seven day period against the weekly target
  - **FR2:** System must provide a list of that labels  each of the past weeks as "met" or "missed" 
  - **NFR1:** System shall make the display easy to view and understand by using correct visuals and information
- **UC5:** Analyze spending proportions
  - **FR1:** System must sum all manual transactions based on the transactions assigned category
  - **FR2:** System must generate the appropriate visual to show each category's percentage as a percentage of overall expenditure
  - **NFR1:** System must ensure that the data is accurately sum and reported for all categories
  - **NFR2:** Colors should be chosen to to help identify the categories in the visual more easily
- **UC6:** Evaluate purchase impact
  - **FR1:** 
  - **FR2:**
  - **NFR1:** 
  - **NFR2:** 
- **UC7:** Receive savings prompts
  - **FR1:** 
  - **FR2:**
  - **NFR1:** 
  - **NFR2:** 
- **UC8:** Review monthly financial performance
  - **FR1:** 
  - **FR2:**
  - **NFR1:** 
  - **NFR2:** 
- **UC9:** View organized spending
    - **FR1:** Manual category assignment must be provided by a UI that allows the user to select predefined categories 
    - **FR2:** Spending summary dashboard must aggregate all transactions and display a summary
    - **FR3:** Transaction history filtering based on date range
    - **FR4:** Spending search to search by specific transaction
    - **NFR1:** The application should allow the user to manually enter and categorize a transaction in under 10 seconds
    - **NFR2:** The summary should and category filters must load in less than 3 seconds
- **UC10:** Review specific category spending
  - **FR1:** 
  - **FR2:**
  - **NFR1:** 
  - **NFR2:** 
- **UC11:** Predict when future spending savings milestones will be accomplished
  - **FR1:** 
  - **FR2:**
  - **NFR1:** 
  - **NFR2:** 
- **UC12:** Identify spending triggers
    - **FR1:** 
   - **FR2:**
   - **NFR1:** 
   - **NFR2:** 



---------

# Constraints

- The UI will be console-based.
- You have to use dotnet latest version (10 currently or .NET 10)
