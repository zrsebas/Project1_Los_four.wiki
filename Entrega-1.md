# 3. Specific requirements

This section defines the specific functional, usability, logical database, and constraint requirements for the personal finance mobile application, following the **Mazo & Jaramillo semi-structured natural language template** guidelines mandated for the software requirements specification (SRS)[cite: 1].

## 3.0. Requirements Syntax & Template Structure

To ensure that every requirement is necessary, implementation-free, unambiguous, and verifiable, each requirement statement has been structured following the Mazo & Jaramillo template flow, utilizing conditional triggers (*WHILE*, *AFTER*, *DURING*, *IF*), system identifiers (*THE* mobile application / database), modal verbs (*SHALL*), and unique identification codes (`FRxx`, `URxx`, `DBxx`, `COxx`)[cite: 1].

---

## 3.1. Functions

Functional requirements describe the system behaviors, inputs, and outputs processed by the mobile application. Each team must define at least 20 functional requirements[cite: 1].

* **FR01:** *WHILE* the user is unauthenticated, *THE* mobile application *SHALL* provide a registration interface allowing new users to sign up using a unique email address and a secure password.
* **FR02:** *WHILE* the user provides valid credentials, *THE* mobile application *SHALL* authenticate the user and grant access to their private financial dashboard.
* **FR03:** *AFTER* successful authentication, *THE* mobile application *SHALL* allow the user to record a new income indicating an amount, source description, and date.
* **FR04:** *AFTER* successful authentication, *THE* mobile application *SHALL* allow the user to record a new expense indicating category, amount, and date.
* **FR05:** *DURING* the financial overview view, *THE* mobile application *SHALL* calculate and display a summary of total incomes, total expenses, and current available balance.
* **FR06:** *IF* a transaction contains errors, *THE* mobile application *SHALL* allow the user to edit or delete existing income and expense records.
* **FR07:** *WHILE* managing transactions, *THE* mobile application *SHALL* enable users to classify their expenses by specific categories (such as food, transport, entertainment, etc.) to monitor spending habits.
* **FR08:** *AFTER* analyzing registered expenses, *THE* mobile application *SHALL* generate and provide a basic AI-driven savings recommendation based on the user's spending patterns.
* **FR09:** *WHILE* managing personal financial goals, *THE* mobile application *SHALL* allow the user to establish a savings target and track their financial progress dynamically.
* **FR10:** *DURING* data analysis, *THE* mobile application *SHALL* display visual charts of expenses grouped by category to help users interpret their consumption habits.
* **FR11:** *WHILE* configured by the user, *THE* mobile application *SHALL* send daily notifications or reminders prompting the user to record their daily expenses.
* **FR12:** *AFTER* receiving authorization credentials, *THE* mobile application *SHALL* connect to the user's external bank account to automatically import financial movements.
* **FR13:** *THE* mobile application *SHALL* validate that all monetary input fields accept exclusively positive numerical values before saving transactions.
* **FR14:** *THE* mobile application *SHALL* sort transaction history lists chronologically in descending order by default.
* **FR15:** *THE* mobile application *SHALL* provide a password recovery mechanism via registered email verification.
* **FR16:** *THE* mobile application *SHALL* allow users to filter transaction history by custom date ranges and specific categories.
* **FR17:** *THE* mobile application *SHALL* update the available balance in real time whenever an income or expense is added, edited, or deleted.
* **FR18:** *THE* mobile application *SHALL* display a confirmation alert prior to permanently deleting any transaction record.
* **FR19:** *THE* mobile application *SHALL* provide a settings menu enabling users to manage their profile details and notification preferences.
* **FR20:** *THE* mobile application *SHALL* render responsive graphical UI components adapted for standard mobile device screen sizes.

---

## 3.2. Usability requirements

Usability requirements define measurable effectiveness, efficiency, and satisfaction objectives for the mobile application users. Each team must define at least 5 usability requirements[cite: 1].

* **UR01:** *THE* mobile application *SHALL* allow an authenticated user to complete the process of recording a new expense in 15 seconds or less, measured from the home screen action button.
* **UR02:** *THE* mobile application *SHALL* achieve a System Usability Scale (SUS) score of at least 80 points during user acceptance testing sessions with students.
* **UR03:** *THE* mobile application *SHALL* render all primary navigation screens in under 2 seconds under standard mobile network conditions.
* **UR04:** *THE* mobile application *SHALL* provide clear inline error messages and visual indicators for invalid form inputs (such as missing categories or negative amounts) within 100ms of submission attempt.
* **UR05:** *THE* mobile application *SHALL* support accessible text sizing and high-contrast color pairings that meet WCAG 2.1 AA accessibility standards for mobile viewports.

---

## 3.3. Logical database requirements

Logical database requirements specify data persistence, entities, relationships, constraints, and structural integrity rules. Each team must define at least 5 logical database requirements[cite: 1].

* **DB01:** *THE* database *SHALL* store core entities including *User*, *Income*, *Expense*, *Category*, *SavingsGoal*, and *BankConnection*, maintaining a strict one-to-many relationship between a *User* and their respective financial records.
* **DB02:** *THE* database *SHALL* enforce referential integrity constraints requiring every *Expense* and *Income* record to be linked to a valid parent *User* ID and an existing *Category* ID.
* **DB03:** *THE* database *SHALL* ensure data persistence for automatically imported bank movements with an indefinite retention policy unless explicitly requested for deletion by the authenticated account owner.
* **DB04:** *THE* database *SHALL* maintain transaction isolation levels (ACID compliance) during concurrent income and expense write operations to prevent race conditions in balance calculations.
* **DB05:** *THE* database *SHALL* index foreign key columns and date attributes to ensure query retrieval times for monthly summaries remain under 500 milliseconds.

---

## 3.4. Constraints

Constraints impose immutable boundaries and external limitations on the software solution design.

* **CO01:** *THE* mobile application *SHALL* be developed targeting cross-platform mobile environments compatible with modern Android and iOS devices.
* **CO02:** *THE* system *SHALL* comply with data privacy regulations regarding the secure handling of personal financial records and encrypted user credentials at rest and in transit.
* **CO03:** *THE* external bank connection feature *SHALL* rely on standardized secure third-party financial API protocols and token-based authentication standards (OAuth 2.0).