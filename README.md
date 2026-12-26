# Expense-tracker
My Money Tracker
A planned Android app for tracking personal earnings, savings and expenses, with a shared bill for group trips. A shift worker can record a day’s pay, a salaried worker can see their daily equivalent, and a trip organiser can show friends exactly how a bill was split.

Project status — requirements and design. This README describes the intended behaviour. The planned deliverables are an Android APK, Flutter source and separate trip-server source. Publishing the server is a later decision.
Personal tracker
The first screen asks “How do you get paid?” Users choose a method and set their own rates. They can add another income source later.
Income method	What the user records
Daily or shift	Work date, half day, full day, custom earnings or leave
Hourly	Hourly rate and hours worked
Monthly salary	Salary, month, days worked, leave and weekly days off
Other payment methods	Weekly pay, per task, freelance project or commission
Custom method	A name such as “Event work” and the amount received
Monthly users can choose calendar days or days worked to calculate their daily equivalent. A ₹30,000 salary over 25 worked days gives ₹1,200 per worked day. Reports count the ₹30,000 salary once. A recorded leave day shows ₹0 and has a different status from a day with no entry.
Accounts and allocations
Users choose how many accounts to track, name them and set their own split. For example, someone earning ₹150 for a half day and ₹300 for a full day might choose these three accounts and a 70:50:30 ratio.
Earnings	Primary Account	Secondary Account	Savings Account
₹150.00	₹70.00	₹50.00	₹30.00
₹300.00	₹140.00	₹100.00	₹60.00
₹350.00	₹163.33	₹116.67	₹70.00
Calculations use integer paise so every split adds up to the original income. Each entry keeps its own allocation, including manual overrides. Changing a preset affects future entries. A planned allocation becomes a confirmed transfer only when the user records that they moved the money themselves.
Daily use
- Dashboard shows today’s income, monthly income, expenses, planned savings and confirmed savings.
- Transactions and history support dated entries, notes, edits, deletion, duplicate-income checks and a calendar of work and leave days.
- Expense Diary lets users find a purchase by its name, category, date or note. A ₹80 notebook recorded for a lab assignment appears in both the diary and reports from the same entry.
- Goals and reports cover savings targets, planned purchases, user-entered debt or EMI due dates, and weekly, monthly and yearly charts.
Group trips
Only the organiser needs the Android app. To create a trip, the organiser enters the trip name, number of people and member names. Each expense records the item, date, amount, payer and people who shared it. Bus tickets, train tickets, food and accommodation appear as separate entries in one trip list. A lunch can be split among just the people who ate it.

Example: Five friends share ₹5,000 of expenses equally. One person pays the entire bill. Each person’s share is ₹1,000, including the payer’s own share. The other four each owe the payer ₹1,000, so the payer needs to collect ₹4,000. Repayments reduce the outstanding balance.
QR access and corrections
1. The organiser shares one group QR. Scanning it opens the live trip bill in a phone browser, including the expense list, member shares and outstanding amounts.
2. The group page shows each member’s individual QR beside their name. On the same phone, tapping the name opens that member’s breakdown.
3. A member who spots a mistake selects the expense and submits a proposed correction with a reason. For example, “I didn’t join this lunch. Please remove me from the split.”
4. The organiser sees the pending request in the app. The official bill changes only after approval. An approved participant change recalculates the affected shares. The member can check the outcome.
Member verification is an open design decision. Everyone viewing the group page can see the individual QRs. A member-specific PIN before submitting a correction is proposed. Selecting a member’s name alone does not establish identity.
Privacy and recovery
- Personal income, savings, account balances, goals and the Expense Diary stay on the user’s phone in SQLite. The app requires no bank login, account numbers or payment credentials.
- A trip invite is scoped to that trip. The browser view contains only shared trip records. Personal entries and other trips remain private.
- Personal tracking works offline. Live browser updates and correction requests require internet access and a running trip server.
- Before uninstalling, users can export a local backup to a folder they control. After reinstalling, Restore Previous Data imports the selected file. Recovery covers entries saved up to the backup time. The design calls for excluding personal records from automatic Android cloud backups and device transfers where supported.
Planned implementation and checks
The Android app will use Flutter, Dart and SQLite, with a navy and burgundy interface and light and dark themes. The trip service will provide the mobile browser view and enforce viewing, correction and organiser permissions.

Planned tests cover paise rounding, zero-income leave, duplicate prevention, edited entries, persistence, backup restoration and report totals. Trip tests cover partial participation, repayments, QR access scope and the rule that a pending correction cannot change the official bill. Test fixtures will use synthetic data.
