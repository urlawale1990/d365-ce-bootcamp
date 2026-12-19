# Northwind CRM backlog: user stories by week

All 59 Northwind user stories in the format we use in Azure DevOps. For each story, paste the **Title** into the work item title, the **Description** into Description and the **Acceptance criteria** into Acceptance Criteria, then set Priority and Tags. Story numbers (US-01 to US-59) match the backlog you imported; your Azure DevOps IDs will be different, so match by title.

How to build each story is up to you: that's the capstone. A story is Done only when every acceptance criterion has been tested live and passed.

| Priority | MoSCoW | Meaning |
| --- | --- | --- |
| 1 | Must | Needed for go-live |
| 2 | Should | Important; can follow soon after go-live |
| 3 | Could | Optional extra |

## Week 1: Environment and app recommendation

### US-11: Dynamics 365 app recommendation

**Title:** As the COO, I want a recommendation of which Dynamics 365 apps meet my goals, so that we invest only in what we need

**Description:** As the COO, I want a recommendation of which Dynamics 365 apps meet my goals, so that we invest only in what we need. Requirements: REQ-02, REQ-04, REQ-11, REQ-12 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the client brief, when the note is reviewed, then every recommended app is tied to a stated need from the brief.
- **AC2:** Given the note, when it is reviewed, then out-of-scope items are named with a one-line reason.
- **AC3:** Given the COO’s goal “see the corporate pipeline every Monday”, when the note is read, then it names the app that meets it.

**Test data:** The client brief (01-client-brief.md).

**Priority:** 1 · **Tags:** Week 1; US-11; REQ-02; REQ-04; REQ-11; REQ-12

### US-12: Northwind environment

**Title:** As the IT Manager, I want Northwind built in its own environment under our Microsoft 365 work tenant, so that client data stays separate and secure

**Description:** As the IT Manager, I want Northwind built in its own environment under our Microsoft 365 work tenant, so that client data stays separate and secure. Requirements: REQ-11, REQ-09 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the Power Platform admin centre, when Environments is opened, then a Northwind environment exists with Dataverse = Yes.
- **AC2:** Given the Northwind environment, when its details are opened, then it was created by an onmicrosoft.com account.
- **AC3:** Given the environment list, when Type is checked, then Northwind is not an unmanaged Developer environment.

**Test data:** Your Microsoft 365 work tenant.

**Priority:** 1 · **Tags:** Week 1; US-12; REQ-11; REQ-09

### US-13: Project role map (RACI)

**Title:** As the project sponsor, I want each project role’s responsibilities to be clear, so that no decision falls between people

**Description:** As the project sponsor, I want each project role’s responsibilities to be clear, so that no decision falls between people. Requirements: REQ-12 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the role map, when any task (e.g. configuration, plug-ins, UAT sign-off) is checked, then exactly one role is Accountable.
- **AC2:** Given the role map, when it is reviewed, then every task has at least one Responsible role.
- **AC3:** Given the functional consultant column, when it is read, then it shows the tasks a functional consultant owns.

**Test data:** Course role descriptions.

**Priority:** 1 · **Tags:** Week 1; US-13; REQ-12

## Week 2: Accounts, contacts, activities and a view

### US-01: One account per corporate client

**Title:** As the Head of Corporate Sales, I want each corporate client recorded once, so that pipeline totals are correct

**Description:** As the Head of Corporate Sales, I want each corporate client recorded once, so that pipeline totals are correct. Requirements: REQ-01, REQ-02 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given Fabrikam Logistics appears twice on the call sheet, when the data is loaded, then exactly one Fabrikam Logistics account exists.
- **AC2:** Given all corporate clients are loaded, when Active Accounts is sorted by name, then no company appears twice.
- **AC3:** Given I create an account with an existing name, when I save, then a duplicate warning shows.

**Test data:** week-02-call-sheet.csv (Fabrikam Logistics appears twice).

**Priority:** 1 · **Tags:** Week 2; US-01; REQ-01; REQ-02

### US-02: Clinics recorded with city

**Title:** As the Patient Services Manager, I want every clinic recorded with its city, so that I can see clinics by region

**Description:** As the Patient Services Manager, I want every clinic recorded with its city, so that I can see clinics by region. Requirements: REQ-01, REQ-07 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the 8 clinics on the call sheet, when they are loaded, then each one has Address 1: City filled in.
- **AC2:** Given the clinic list, when it is opened, then exactly 8 clinics show.

**Test data:** week-02-accounts-contacts-activities.md (8 clinics).

**Priority:** 1 · **Tags:** Week 2; US-02; REQ-01; REQ-07

### US-03: Contacts linked to their company

**Title:** As an account manager, I want each contact linked to their company, so that I can see who belongs where

**Description:** As an account manager, I want each contact linked to their company, so that I can see who belongs where. Requirements: REQ-03, REQ-08 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a contact is created from an account’s Contacts subgrid, when it is saved, then Company Name shows that account.
- **AC2:** Given an account, when I open its Contacts subgrid, then every contact for that company shows.
- **AC3:** Given the 20 contacts, when Active Contacts is opened, then none has an empty Company Name (except patients with no employer).

**Test data:** week-02-accounts-contacts-activities.md (20 contacts).

**Priority:** 1 · **Tags:** Week 2; US-03; REQ-03; REQ-08

### US-04: Activities on the timeline

**Title:** As an account manager, I want calls, emails and meetings logged on the company’s timeline, so that anyone can pick up the conversation

**Description:** As an account manager, I want calls, emails and meetings logged on the company’s timeline, so that anyone can pick up the conversation. Requirements: REQ-03 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given an activity is logged, when I open its account, then the activity shows on the timeline.
- **AC2:** Given any of the 15 activities, when it is opened, then Regarding is set to an account.
- **AC3:** Given the call sheet, when the timelines are checked, then all 15 interactions are logged.

**Test data:** week-02-call-sheet.csv (15 interactions).

**Priority:** 1 · **Tags:** Week 2; US-04; REQ-03

### US-05: Complaint escalation task

**Title:** As the Patient Services Manager, I want each complaint to create a high-priority escalation task due within 1 working day, so that no complaint waits

**Description:** As the Patient Services Manager, I want each complaint to create a high-priority escalation task due within 1 working day, so that no complaint waits. Requirements: REQ-04, REQ-06 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a complaint call or email, when it is logged, then an open task “Escalate complaint to Patient Services” exists.
- **AC2:** Given that task, when it is opened, then Priority = High and the due date is the next working day.
- **AC3:** Given a complaint logged on a Friday, when the task is checked, then it is due on Monday.

**Test data:** Complaint rows on the call sheet.

**Priority:** 1 · **Tags:** Week 2; US-05; REQ-04; REQ-06

### US-06: Billing query task for Finance

**Title:** As the Finance Manager, I want billing queries passed to Finance with a due date, so that I can track them

**Description:** As the Finance Manager, I want billing queries passed to Finance with a due date, so that I can track them. Requirements: REQ-05, REQ-06 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a billing query, when it is logged, then an open task to pass it to Finance exists.
- **AC2:** Given that task, when it is opened, then it has a due date and Regarding is set.
- **AC3:** Given My Open Tasks, when filtered by subject, then every billing query has a Finance task.

**Test data:** Billing rows on the call sheet.

**Priority:** 1 · **Tags:** Week 2; US-06; REQ-05; REQ-06

### US-07: Follow-ups saved as tasks

**Title:** As an account manager, I want each follow-up saved as a task with a due date, so that nothing is forgotten

**Description:** As an account manager, I want each follow-up saved as a task with a due date, so that nothing is forgotten. Requirements: REQ-06 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given a call-sheet row with a follow-up, when it is logged, then an open task with that follow-up exists.
- **AC2:** Given that task, when it is opened, then it has a due date.
- **AC3:** Given the call sheet, when every follow-up row is checked, then none is missing a task.

**Test data:** Follow-up column on the call sheet.

**Priority:** 2 · **Tags:** Week 2; US-07; REQ-06

### US-08: Clinics by region view

**Title:** As the Patient Services Manager, I want a saved list of clinics sorted by city, so that I can review my regions quickly

**Description:** As the Patient Services Manager, I want a saved list of clinics sorted by city, so that I can review my regions quickly. Requirements: REQ-07 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given the view “Clinics by region”, when it is opened, then it shows only the 8 clinics.
- **AC2:** Given that view, when it is opened, then the clinics are sorted by city.
- **AC3:** Given a corporate client, when the view is opened, then it does not appear.

**Test data:** The 8 clinics from US-02.

**Priority:** 2 · **Tags:** Week 2; US-08; REQ-07

### US-09: No medical details in notes

**Title:** As the COO, I want activity notes to contain no medical details, so that we meet UK GDPR

**Description:** As the COO, I want activity notes to contain no medical details, so that we meet UK GDPR. Requirements: REQ-09 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given any activity description, when it is reviewed, then it holds only the request or issue.
- **AC2:** Given any activity, when it is reviewed, then it contains no symptoms, results or diagnoses.

**Test data:** All 15 Week 2 activities.

**Priority:** 1 · **Tags:** Week 2; US-09; REQ-09

### US-10: New enquiries with a follow-up

**Title:** As the Head of Corporate Sales, I want new enquiries captured with a follow-up, so that no opportunity is lost

**Description:** As the Head of Corporate Sales, I want new enquiries captured with a follow-up, so that no opportunity is lost. Requirements: REQ-10, REQ-02 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a new enquiry (LinkedIn lead or referral), when it is logged, then the company exists as an account.
- **AC2:** Given that account, when its timeline is opened, then it has an open follow-up task with a due date.

**Test data:** Enquiry rows on the call sheet.

**Priority:** 1 · **Tags:** Week 2; US-10; REQ-10; REQ-02

## Week 3: Users, roles and business units

### US-14: Regional business units

**Title:** As the IT Manager, I want clinics grouped into North, Midlands and South business units, so that data can be limited by region

**Description:** As the IT Manager, I want clinics grouped into North, Midlands and South business units, so that data can be limited by region. Requirements: REQ-14, REQ-07 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the Power Platform admin centre, when Business units is opened for Northwind, then North, Midlands and South exist.
- **AC2:** Given those business units, when their parent is checked, then each sits directly under the top business unit.
- **AC3:** Given a clinic manager for Leeds, when their user record is opened, then their business unit is North.

**Test data:** Clinic list with regions (US-02).

**Priority:** 1 · **Tags:** Week 3; US-14; REQ-14; REQ-07

### US-15: Receptionists can’t see the pipeline

**Title:** As the COO, I want receptionists unable to see the corporate sales pipeline, so that commercial data stays with sales

**Description:** As the COO, I want receptionists unable to see the corporate sales pipeline, so that commercial data stays with sales. Requirements: REQ-14 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a user with only the Receptionist role, when they open Opportunities, then access is denied or no records show.
- **AC2:** Given the same user, when they open a corporate account, then no opportunities show in its subgrid.
- **AC3:** Given a sales user, when they open Opportunities, then they still see the pipeline.

**Test data:** A test user with the Receptionist role.

**Priority:** 1 · **Tags:** Week 3; US-15; REQ-14

### US-16: Clinic managers see their region

**Title:** As a clinic manager, I want to see all cases for my region but edit only my own, so that I can oversee my clinics without changing others’ work

**Description:** As a clinic manager, I want to see all cases for my region but edit only my own, so that I can oversee my clinics without changing others’ work. Requirements: REQ-14, REQ-07 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a clinic manager in North, when they open Cases, then they see every North case.
- **AC2:** Given the same user, when they open Cases, then no Midlands or South cases show.
- **AC3:** Given a North case owned by someone else, when they try to edit it, then they can’t save changes.
- **AC4:** Given a case they own, when they edit it, then the change saves.

**Test data:** Cases owned by users in North, Midlands and South.

**Priority:** 1 · **Tags:** Week 3; US-16; REQ-14; REQ-07

### US-17: Support lead sees all cases

**Title:** As the support lead, I want to see every case across all clinics, so that I can manage the whole service desk

**Description:** As the support lead, I want to see every case across all clinics, so that I can manage the whole service desk. Requirements: REQ-14, REQ-04 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a user with the Support Lead role, when they open All Cases, then cases from all three regions show.
- **AC2:** Given a new Midlands case, when the support lead refreshes All Cases, then it appears.

**Test data:** Cases in North, Midlands and South.

**Priority:** 1 · **Tags:** Week 3; US-17; REQ-14; REQ-04

### US-18: Reps manage their own deals

**Title:** As an account manager, I want to manage my own corporate opportunities, so that I can run my deals day to day

**Description:** As an account manager, I want to manage my own corporate opportunities, so that I can run my deals day to day. Requirements: REQ-14, REQ-02 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given a user with the Sales Rep role, when they create an opportunity, then it saves with them as owner.
- **AC2:** Given an opportunity they own, when they edit it, then the changes save.
- **AC3:** Given another rep’s opportunity, when they try to delete it, then the delete is refused.

**Test data:** Two test users with the Sales Rep role.

**Priority:** 2 · **Tags:** Week 3; US-18; REQ-14; REQ-02

## Week 4: The Northwind data model

### US-19: Clinic table

**Title:** As the Patient Services Manager, I want each clinic held as its own record with address, region and practice manager, so that clinics aren’t mixed up with customers

**Description:** As the Patient Services Manager, I want each clinic held as its own record with address, region and practice manager, so that clinics aren’t mixed up with customers. Requirements: REQ-01, REQ-07 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the Clinic table, when the 8 clinics are created, then each has a name, city, region and practice manager.
- **AC2:** Given Active Accounts, when it is searched for the clinic names, then no clinic appears.
- **AC3:** Given the Northwind solution, when it is opened, then Clinic shows with your publisher prefix.

**Test data:** The 8 clinics from Week 2.

**Priority:** 1 · **Tags:** Week 4; US-19; REQ-01; REQ-07

### US-20: Health Package table

**Title:** As the Head of Corporate Sales, I want each health package recorded with its name, what it includes and its price, so that everyone quotes the same package

**Description:** As the Head of Corporate Sales, I want each health package recorded with its name, what it includes and its price, so that everyone quotes the same package. Requirements: REQ-16 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the Health Package table, when a package is opened, then its name, tests included and standard price show.
- **AC2:** Given the price column, when a package is saved, then the price shows in GBP.

**Test data:** Packages: Essential, Plus, Premium (your own prices).

**Priority:** 1 · **Tags:** Week 4; US-20; REQ-16

### US-21: Booking table

**Title:** As a receptionist, I want every booking linked to a patient, a clinic and a health package, with a date and status, so that I can see exactly who is coming and for what

**Description:** As a receptionist, I want every booking linked to a patient, a clinic and a health package, with a date and status, so that I can see exactly who is coming and for what. Requirements: REQ-15 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a new booking, when it is saved without a patient, clinic, package or date, then it is refused.
- **AC2:** Given a complete booking, when it is saved, then it shows on the patient’s, the clinic’s and the package’s Bookings subgrid.
- **AC3:** Given a new booking, when the form opens, then Status defaults to Enquiry.

**Test data:** 3 patients, 2 clinics, 2 packages.

**Priority:** 1 · **Tags:** Week 4; US-21; REQ-15

### US-22: Packages offered per clinic

**Title:** As the Patient Services Manager, I want to record which health packages each clinic offers, so that we never book a package a clinic can’t deliver

**Description:** As the Patient Services Manager, I want to record which health packages each clinic offers, so that we never book a package a clinic can’t deliver. Requirements: REQ-15, REQ-16 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given a clinic, when I open its Health Packages subgrid, then I can add several packages.
- **AC2:** Given a package, when I open its Clinics subgrid, then it lists every clinic that offers it.
- **AC3:** Given Leeds offers Plus, when I remove Plus from Leeds, then Leeds no longer shows on the Plus package.

**Test data:** Leeds offers Essential and Plus; Bristol offers all three.

**Priority:** 2 · **Tags:** Week 4; US-22; REQ-15; REQ-16

### US-23: Keep booking history

**Title:** As the COO, I want a clinic’s booking history kept if the clinic is closed, so that we don’t lose patient records

**Description:** As the COO, I want a clinic’s booking history kept if the clinic is closed, so that we don’t lose patient records. Requirements: REQ-15, REQ-01 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a clinic with bookings, when someone tries to delete it, then the delete is blocked.
- **AC2:** Given a clinic with no bookings, when it is deleted, then the delete succeeds.
- **AC3:** Given a closed clinic, when it is deactivated, then its bookings are still there.

**Test data:** One clinic with bookings, one without.

**Priority:** 1 · **Tags:** Week 4; US-23; REQ-15; REQ-01

## Week 5: Forms, views, dashboard and app

### US-24: Quick create booking

**Title:** As a receptionist, I want to create a booking from a short form without leaving the patient’s record, so that the patient isn’t kept waiting

**Description:** As a receptionist, I want to create a booking from a short form without leaving the patient’s record, so that the patient isn’t kept waiting. Requirements: REQ-17, REQ-13 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given a patient’s record, when I select + New on the Bookings subgrid, then the quick create form opens (not the full form).
- **AC2:** Given that form, when it opens, then Patient is already filled in.
- **AC3:** Given the form is completed, when I save, then the booking shows on the patient in under 2 minutes from start.

**Test data:** One patient record.

**Priority:** 2 · **Tags:** Week 5; US-24; REQ-17; REQ-13

### US-25: Today’s bookings view

**Title:** As a receptionist, I want a list of today’s bookings at my clinic, so that I know who to expect

**Description:** As a receptionist, I want a list of today’s bookings at my clinic, so that I know who to expect. Requirements: REQ-17, REQ-18 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given the view “Today’s bookings – my clinic”, when it is opened, then it shows only today’s bookings.
- **AC2:** Given bookings at other clinics today, when the view is opened, then they don’t show.
- **AC3:** Given 3 bookings today at different times, when the view is opened, then they are sorted earliest first.
- **AC4:** Given tomorrow arrives, when the view is opened, then it shows tomorrow’s bookings without editing the view.

**Test data:** 2 bookings today at my clinic, 1 tomorrow, 1 today at another clinic.

**Priority:** 2 · **Tags:** Week 5; US-25; REQ-17; REQ-18

### US-26: Clinic Manager dashboard

**Title:** As the Clinic Manager, I want a dashboard showing bookings by clinic, bookings by status and today’s no-shows, so that I can spot problems at a glance each morning

**Description:** As the Clinic Manager, I want a dashboard showing bookings by clinic, bookings by status and today’s no-shows, so that I can spot problems at a glance each morning. Requirements: REQ-18 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given bookings at more than one clinic, when I open the dashboard, then a chart shows the number of bookings for each clinic.
- **AC2:** Given bookings with different statuses, when I open the dashboard, then a chart shows the number for each status.
- **AC3:** Given two no-shows today, when I open the dashboard, then the Today’s no-shows list shows both on the same page.
- **AC4:** Given I click a bar, when I choose View records, then I see the bookings behind it.

**Test data:** 6 bookings across 2 clinics, 3 statuses, 2 no-shows today.

**Priority:** 2 · **Tags:** Week 5; US-26; REQ-18

### US-27: Receptionist app

**Title:** As a receptionist, I want one app that shows only Patients, Bookings, Clinics and Health Packages, so that I’m not lost in menus

**Description:** As a receptionist, I want one app that shows only Patients, Bookings, Clinics and Health Packages, so that I’m not lost in menus. Requirements: REQ-13, REQ-17 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given the Northwind Reception app, when a receptionist opens it, then the navigation shows Patients, Bookings, Clinics and Health Packages.
- **AC2:** Given the same app, when the menu is checked, then nothing unrelated (e.g. Opportunities, Quotes) shows.
- **AC3:** Given a patient record in the app, when I select + New on Bookings, then quick create opens (US-24 still works).

**Test data:** A test receptionist user.

**Priority:** 2 · **Tags:** Week 5; US-27; REQ-13; REQ-17

## Week 6: Business rules, booking process flow and solution

### US-28: Confirmed needs date and package

**Title:** As the Patient Services Manager, I want a booking unable to be confirmed until it has a date and a package, so that patients aren’t told the wrong thing

**Description:** As the Patient Services Manager, I want a booking unable to be confirmed until it has a date and a package, so that patients aren’t told the wrong thing. Requirements: REQ-15 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a booking with Status = Confirmed, when the date or package is empty, then the form can’t be saved and shows an error.
- **AC2:** Given the same booking created by an import or flow, when it is saved, then it is rejected.
- **AC3:** Given a booking with date and package, when Status is set to Confirmed, then it saves.

**Test data:** A booking with no package; an Excel import row with Status Confirmed and no date.

**Priority:** 1 · **Tags:** Week 6; US-28; REQ-15

### US-29: Lock completed bookings

**Title:** As the Finance Manager, I want completed bookings locked against changes to package and date, so that what we bill matches what happened

**Description:** As the Finance Manager, I want completed bookings locked against changes to package and date, so that what we bill matches what happened. Requirements: REQ-15, REQ-05 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given a booking with Status = Completed, when the form opens, then Health Package and Booking date are read-only.
- **AC2:** Given a booking with Status = Confirmed, when the form opens, then both fields can be edited.
- **AC3:** Given a booking changed back from Completed, when the form reloads, then both fields unlock.

**Test data:** One Completed and one Confirmed booking.

**Priority:** 2 · **Tags:** Week 6; US-29; REQ-15; REQ-05

### US-30: Booking process flow

**Title:** As a receptionist, I want the booking to guide me through enquiry, confirmation, attendance and completion, so that no step is missed

**Description:** As a receptionist, I want the booking to guide me through enquiry, confirmation, attendance and completion, so that no step is missed. Requirements: REQ-15, REQ-13 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given a new booking, when it opens, then a process bar shows four stages: Enquiry, Confirmation, Attendance, Completion.
- **AC2:** Given the Enquiry stage with no package, when I select Next Stage, then I can’t move on.
- **AC3:** Given all key fields are filled in, when I move through the stages, then I can reach Completion and finish the process.

**Test data:** One new booking.

**Priority:** 2 · **Tags:** Week 6; US-30; REQ-15; REQ-13

### US-31: Managed solution with version

**Title:** As the IT Manager, I want changes delivered as a managed solution with a version number, so that they can be deployed and removed cleanly

**Description:** As the IT Manager, I want changes delivered as a managed solution with a version number, so that they can be deployed and removed cleanly. Requirements: REQ-19 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the Northwind solution, when it is exported as managed, then the zip carries the version number.
- **AC2:** Given the managed zip, when it is imported into a second environment, then it installs without errors.
- **AC3:** Given the imported managed solution, when it is deleted, then its components are removed.

**Test data:** A second environment (e.g. a sandbox).

**Priority:** 1 · **Tags:** Week 6; US-31; REQ-19

## Week 7: Corporate wellness sales cycle

### US-32: Qualify an enquiry

**Title:** As an account manager, I want to qualify a corporate enquiry into an opportunity, so that it counts in the pipeline

**Description:** As an account manager, I want to qualify a corporate enquiry into an opportunity, so that it counts in the pipeline. Requirements: REQ-10, REQ-02 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a lead such as Wide World Importers, when it is qualified, then an account, a contact and an opportunity are created.
- **AC2:** Given the new opportunity, when it is opened, then Account and Contact are filled in.
- **AC3:** Given the original lead, when it is opened, then its status is Qualified and it links to the opportunity.

**Test data:** Lead: Wide World Importers, contact and company email.

**Priority:** 1 · **Tags:** Week 7; US-32; REQ-10; REQ-02

### US-33: Quote with volume discounts

**Title:** As an account manager, I want to quote from the Northwind price list with volume discounts applied automatically, so that quotes are fast and consistent

**Description:** As an account manager, I want to quote from the Northwind price list with volume discounts applied automatically, so that quotes are fast and consistent. Requirements: REQ-16, REQ-02 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given Fabrikam Logistics buying the Plus package for 240 staff, when a quote line is added from the price list, then the price fills in without typing.
- **AC2:** Given 240 staff, when the quote line is saved, then the 200+ volume discount is applied.
- **AC3:** Given 50 staff, when the quote line is saved, then no volume discount is applied.

**Test data:** Fabrikam Logistics opportunity; Plus package; 240 and 50 staff.

**Priority:** 1 · **Tags:** Week 7; US-33; REQ-16; REQ-02

### US-34: Win or lose with a reason

**Title:** As the Head of Corporate Sales, I want every closed deal marked won or lost with a reason, so that we learn why we win and lose

**Description:** As the Head of Corporate Sales, I want every closed deal marked won or lost with a reason, so that we learn why we win and lose. Requirements: REQ-02 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given an opportunity, when it is closed as Won, then status is Won and actual revenue is set.
- **AC2:** Given an opportunity, when it is closed as Lost, then a reason or a competitor is recorded.
- **AC3:** Given Closed Opportunities, when opened, then every closed deal shows Won or Lost.

**Test data:** One deal to win, one to lose to a competitor.

**Priority:** 2 · **Tags:** Week 7; US-34; REQ-02

## Week 8: Product catalogue, goals, forecast and column security

### US-35: Health packages in the catalogue

**Title:** As the Head of Corporate Sales, I want health packages organised in one family in the product catalogue, so that the range is easy to maintain

**Description:** As the Head of Corporate Sales, I want health packages organised in one family in the product catalogue, so that the range is easy to maintain. Requirements: REQ-16 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the product catalogue, when Health packages is opened, then every package sits in that one family.
- **AC2:** Given each package product, when it is opened, then its status is Active (published).
- **AC3:** Given the Northwind price list, when it is opened, then each package has a price-list item.

**Test data:** Essential, Plus, Premium.

**Priority:** 1 · **Tags:** Week 8; US-35; REQ-16

### US-36: Quarterly revenue goals

**Title:** As the Head of Corporate Sales, I want a quarterly revenue goal for each account manager, so that I can track performance

**Description:** As the Head of Corporate Sales, I want a quarterly revenue goal for each account manager, so that I can track performance. Requirements: REQ-20 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given an account manager, when their goal is opened, then the quarter’s target, actual and percentage achieved show.
- **AC2:** Given that rep wins a deal in the quarter, when the goal is recalculated, then actual goes up by the deal’s value.

**Test data:** Two reps with one won deal each.

**Priority:** 2 · **Tags:** Week 8; US-36; REQ-20

### US-37: Pipeline forecast by rep

**Title:** As the COO, I want a forecast of the quarter’s pipeline by rep, so that I can review it every Monday

**Description:** As the COO, I want a forecast of the quarter’s pipeline by rep, so that I can review it every Monday. Requirements: REQ-20, REQ-02 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given the forecast for the current quarter, when it is opened, then it shows committed, best case and pipeline totals.
- **AC2:** Given the forecast, when it is opened, then each account manager has their own row.
- **AC3:** Given an opportunity moved from Pipeline to Committed, when the forecast is refreshed, then the totals move with it.

**Test data:** Open opportunities in all three forecast categories.

**Priority:** 2 · **Tags:** Week 8; US-37; REQ-20; REQ-02

### US-38: Hide contract value

**Title:** As the COO, I want contract values hidden from receptionists and clinic staff, so that commercial terms stay confidential

**Description:** As the COO, I want contract values hidden from receptionists and clinic staff, so that commercial terms stay confidential. Requirements: REQ-14 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a receptionist opening a corporate account, when the form loads, then Contract value shows no value.
- **AC2:** Given an account manager opening the same account, when the form loads, then the value shows.
- **AC3:** Given a receptionist, when they add Contract value to a view, then the column shows no values.

**Test data:** Fabrikam Logistics with a contract value; a receptionist and a sales user.

**Priority:** 1 · **Tags:** Week 8; US-38; REQ-14

## Week 9: Complaint and billing queues, SLAs

### US-39: Complaints queue

**Title:** As the Patient Services Manager, I want complaints routed straight to the complaints queue, so that my team sees them immediately

**Description:** As the Patient Services Manager, I want complaints routed straight to the complaints queue, so that my team sees them immediately. Requirements: REQ-04 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a new case with type Complaint, when it is saved and routed, then it appears in the Complaints queue.
- **AC2:** Given a case with another type, when it is routed, then it does not go to Complaints.
- **AC3:** Given a member of Patient Services, when they open Complaints, then they can pick the case.

**Test data:** One Complaint case, one General enquiry case.

**Priority:** 1 · **Tags:** Week 9; US-39; REQ-04

### US-40: Billing queue

**Title:** As the Finance Manager, I want billing queries routed to a billing queue, so that Finance owns them from the start

**Description:** As the Finance Manager, I want billing queries routed to a billing queue, so that Finance owns them from the start. Requirements: REQ-05 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a new case with type Billing query, when it is saved and routed, then it appears in the Billing queue.
- **AC2:** Given a Complaint case, when it is routed, then it does not go to Billing.

**Test data:** One Billing query case.

**Priority:** 1 · **Tags:** Week 9; US-40; REQ-05

### US-41: 2-day complaint SLA

**Title:** As the COO, I want every complaint resolved within 2 working days, with a warning before that, so that we hit our target

**Description:** As the COO, I want every complaint resolved within 2 working days, with a warning before that, so that we hit our target. Requirements: REQ-04 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a complaint case, when it is created, then a resolve-by timer of 2 working days starts.
- **AC2:** Given the case is still open after 1.5 working days, when the timer is checked, then it shows a warning.
- **AC3:** Given the case is open after 2 working days, when the timer is checked, then it shows failed.
- **AC4:** Given the case is resolved in time, when it closes, then the KPI shows succeeded.

**Test data:** A complaint case created today.

**Priority:** 1 · **Tags:** Week 9; US-41; REQ-04

### US-42: 1-day first response on billing

**Title:** As the Finance Manager, I want a first response to billing queries within 1 working day, so that patients aren’t left wondering

**Description:** As the Finance Manager, I want a first response to billing queries within 1 working day, so that patients aren’t left wondering. Requirements: REQ-05 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given a billing case, when it is created, then a first-response timer of 1 working day starts.
- **AC2:** Given a billing case created on Friday at 16:00, when the timer is checked, then the deadline is on Monday within working hours.
- **AC3:** Given a first response is sent, when the KPI is checked, then it shows succeeded.

**Test data:** A billing case created late on a Friday.

**Priority:** 2 · **Tags:** Week 9; US-42; REQ-05

## Week 10: Knowledge base

### US-43: Suggested help articles

**Title:** As a receptionist, I want relevant help articles suggested when I open a case, so that I can answer common questions on the spot

**Description:** As a receptionist, I want relevant help articles suggested when I open a case, so that I can answer common questions on the spot. Requirements: REQ-21, REQ-13 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given a case titled “Do I need to fast before a blood test?”, when it opens, then knowledge search suggests the fasting article.
- **AC2:** Given a suggested article, when I open it, then I can read it without leaving the case.
- **AC3:** Given an unpublished draft article, when a case opens, then it is not suggested.

**Test data:** 5 published articles, including one on fasting.

**Priority:** 2 · **Tags:** Week 10; US-43; REQ-21; REQ-13

### US-44: Approve articles before publishing

**Title:** As the Patient Services Manager, I want knowledge articles reviewed before they are published, so that patients never get wrong or medical advice

**Description:** As the Patient Services Manager, I want knowledge articles reviewed before they are published, so that patients never get wrong or medical advice. Requirements: REQ-21, REQ-09 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a new article, when it is submitted, then it must be approved before it can be published.
- **AC2:** Given a receptionist, when they try to publish a draft, then they can’t.
- **AC3:** Given a published article, when it is reviewed, then it contains no clinical advice.

**Test data:** One new draft article.

**Priority:** 1 · **Tags:** Week 10; US-44; REQ-21; REQ-09

## Week 11: Health-check reminder journey

### US-45: Annual check segment

**Title:** As the Marketing Lead, I want a list of patients due an annual health check who have consented to email, so that we only contact people who agreed

**Description:** As the Marketing Lead, I want a list of patients due an annual health check who have consented to email, so that we only contact people who agreed. Requirements: REQ-22 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the segment, when it is refreshed, then it includes only contacts with email consent.
- **AC2:** Given a contact whose last check was 11 or more months ago, when the segment refreshes, then they are included.
- **AC3:** Given a contact with no consent, when the segment refreshes, then they are excluded.

**Test data:** 6 contacts: mixed consent and last-check dates.

**Priority:** 1 · **Tags:** Week 11; US-45; REQ-22

### US-46: Reminder journey with follow-up

**Title:** As the Marketing Lead, I want a reminder journey that follows up if the first email isn’t opened, so that more patients rebook

**Description:** As the Marketing Lead, I want a reminder journey that follows up if the first email isn’t opened, so that more patients rebook. Requirements: REQ-22 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given the reminder journey, when a contact doesn’t open the first email within 7 days, then they receive one follow-up.
- **AC2:** Given a contact who opens the first email, when the journey runs, then they get no follow-up.
- **AC3:** Given a contact who never opens either email, when the journey ends, then they received no more than two emails.

**Test data:** Test contacts with your own email addresses.

**Priority:** 2 · **Tags:** Week 11; US-46; REQ-22

### US-47: One-click unsubscribe

**Title:** As a patient, I want to unsubscribe in one click, so that I stop receiving emails I don’t want

**Description:** As a patient, I want to unsubscribe in one click, so that I stop receiving emails I don’t want. Requirements: REQ-22, REQ-09 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a reminder email, when I select unsubscribe, then my email consent is withdrawn.
- **AC2:** Given I have unsubscribed, when the next send runs, then I receive nothing.
- **AC3:** Given my contact record, when it is opened, then the consent change and date show.

**Test data:** A test contact using your own email.

**Priority:** 1 · **Tags:** Week 11; US-47; REQ-22; REQ-09

## Week 12: Power Automate flows

### US-48: Booking confirmation email

**Title:** As a patient, I want an email confirming my booking with the clinic, date and package, so that I know where and when to go

**Description:** As a patient, I want an email confirming my booking with the clinic, date and package, so that I know where and when to go. Requirements: REQ-15, REQ-09 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given a booking whose status changes to Confirmed, when it is saved, then the patient receives an email.
- **AC2:** Given that email, when it is read, then it shows clinic, date and package, and no medical details.
- **AC3:** Given a booking saved with another status, when it is saved, then no email is sent.

**Test data:** A booking for a test patient with your own email.

**Priority:** 2 · **Tags:** Week 12; US-48; REQ-15; REQ-09

### US-49: Daily complaint escalation

**Title:** As the Patient Services Manager, I want complaints still open past the threshold escalated automatically, so that none slip through

**Description:** As the Patient Services Manager, I want complaints still open past the threshold escalated automatically, so that none slip through. Requirements: REQ-04, REQ-19 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given a complaint open longer than the threshold, when the daily check runs, then the Patient Services Manager is emailed with a link.
- **AC2:** Given the threshold is changed in the environment variable, when the flow runs, then the new value is used without editing the flow.
- **AC3:** Given any run, when the flow history is checked, then the run is logged.

**Test data:** Two complaint cases, one older than the threshold.

**Priority:** 1 · **Tags:** Week 12; US-49; REQ-04; REQ-19

## Week 13: Receptionist check-in app

### US-50: Tablet check-in app

**Title:** As a receptionist, I want to check a patient in from a tablet with one tap, so that the front desk keeps moving

**Description:** As a receptionist, I want to check a patient in from a tablet with one tap, so that the front desk keeps moving. Requirements: REQ-17, REQ-13 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given today’s bookings at my clinic in the check-in app, when I tap Check in, then the booking’s status changes to Attended in Dataverse.
- **AC2:** Given the app opens, when the gallery loads, then it shows only today’s bookings at my clinic.
- **AC3:** Given a booking already Attended, when it shows in the gallery, then Check in is hidden or disabled.

**Test data:** 3 bookings today at my clinic.

**Priority:** 2 · **Tags:** Week 13; US-50; REQ-17; REQ-13

## Week 14: Power BI report

### US-51: Monday clinic report

**Title:** As the COO, I want a report of bookings and complaints by clinic, so that I can compare clinics every Monday

**Description:** As the COO, I want a report of bookings and complaints by clinic, so that I can compare clinics every Monday. Requirements: REQ-24, REQ-04 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given the Power BI report, when I pick a clinic in the slicer, then bookings, open complaints and average resolution time update for that clinic.
- **AC2:** Given no clinic is picked, when the report opens, then it shows totals for all clinics.
- **AC3:** Given a new booking, when the data refreshes, then the booking count goes up.

**Test data:** Bookings and complaint cases at three clinics.

**Priority:** 2 · **Tags:** Week 14; US-51; REQ-24; REQ-04

## Week 15: Legacy data migration and user guide

### US-52: Import without duplicates

**Title:** As the IT Manager, I want legacy records imported without creating duplicates, so that staff trust the data from day one

**Description:** As the IT Manager, I want legacy records imported without creating duplicates, so that staff trust the data from day one. Requirements: REQ-23, REQ-01 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the 300-record legacy file, when it is imported with duplicate detection on, then no two contacts share an email address.
- **AC2:** Given a row that duplicates an existing contact, when it is imported, then it is rejected or merged, not created twice.

**Test data:** data/northwind-legacy-contacts.xlsx (300 records).

**Priority:** 1 · **Tags:** Week 15; US-52; REQ-23; REQ-01

### US-53: Reconcile record counts

**Title:** As the COO, I want imported record counts reconciled with the source, so that nothing is silently lost

**Description:** As the COO, I want imported record counts reconciled with the source, so that nothing is silently lost. Requirements: REQ-23 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the import results, when compared with the source file, then imported plus rejected equals the source total.
- **AC2:** Given every rejected record, when the sheet is checked, then each has a reason.

**Test data:** Import job results from US-52.

**Priority:** 1 · **Tags:** Week 15; US-53; REQ-23

### US-54: Receptionist user guide

**Title:** As a new receptionist, I want a step-by-step guide to completing a booking, so that I can work without help

**Description:** As a new receptionist, I want a step-by-step guide to completing a booking, so that I can work without help. Requirements: REQ-13, REQ-17 · MoSCoW: Should

**Acceptance criteria**

- **AC1:** Given the guide, when a new user follows it, then they complete a booking without asking anyone.
- **AC2:** Given each step, when it is read, then it has one action and a screenshot.

**Test data:** A colleague who hasn’t used the app.

**Priority:** 2 · **Tags:** Week 15; US-54; REQ-13; REQ-17

## Week 16: Go-live readiness

### US-55: Go/no-go decision

**Title:** As the COO, I want a go/no-go decision backed by test results and open defects, so that we only go live when ready

**Description:** As the COO, I want a go/no-go decision backed by test results and open defects, so that we only go live when ready. Requirements: REQ-25 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the go/no-go checklist, when it is reviewed, then every Must story shows its UAT result.
- **AC2:** Given no open Severity 1 or 2 defects and all Must stories passed, when it is decided, then the decision is Go.
- **AC3:** Given any failed Must story or open Severity 1 or 2 defect, when it is decided, then the decision is No-go with reasons.

**Test data:** Your UAT test scripts from Week 14.

**Priority:** 1 · **Tags:** Week 16; US-55; REQ-25

### US-56: Cutover plan with rollback

**Title:** As the IT Manager, I want a cutover plan with a rollback step, so that we can recover if go-live fails

**Description:** As the IT Manager, I want a cutover plan with a rollback step, so that we can recover if go-live fails. Requirements: REQ-19, REQ-25 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given the cutover plan, when it is reviewed, then each step has an owner and a time.
- **AC2:** Given the plan, when it is reviewed, then a rollback route back to the old process is written.
- **AC3:** Given a failed step, when the plan is followed, then it says who decides to roll back.

**Test data:** Your deployment plan from Week 12.

**Priority:** 1 · **Tags:** Week 16; US-56; REQ-19; REQ-25

## Week 17: Patient-facing agent (optional)

### US-57: Patient assistant answers questions

**Title:** As a patient, I want an online assistant to answer common questions any time, so that I don’t have to phone the clinic

**Description:** As a patient, I want an online assistant to answer common questions any time, so that I don’t have to phone the clinic. Requirements: REQ-21 · MoSCoW: Could

**Acceptance criteria**

- **AC1:** Given the 10 test questions, when they are asked, then the agent answers at least 8 correctly from published articles.
- **AC2:** Given a question with no article, when it is asked, then the agent says it doesn’t know and offers a person.

**Test data:** 10 test questions from the knowledge base.

**Priority:** 3 · **Tags:** Week 17; US-57; REQ-21

### US-58: Complaints from the assistant

**Title:** As the Patient Services Manager, I want complaints raised with the assistant logged as cases, so that they follow the normal complaint process

**Description:** As the Patient Services Manager, I want complaints raised with the assistant logged as cases, so that they follow the normal complaint process. Requirements: REQ-04, REQ-21 · MoSCoW: Could

**Acceptance criteria**

- **AC1:** Given a patient describing a complaint to the agent, when they give their details, then a Complaint case is created.
- **AC2:** Given that case, when it is routed, then it appears in the Complaints queue (US-39).

**Test data:** A test complaint conversation.

**Priority:** 3 · **Tags:** Week 17; US-58; REQ-04; REQ-21

### US-59: Assistant protects data

**Title:** As the COO, I want the assistant never to show medical or contract data, so that we stay within UK GDPR

**Description:** As the COO, I want the assistant never to show medical or contract data, so that we stay within UK GDPR. Requirements: REQ-09, REQ-14 · MoSCoW: Must

**Acceptance criteria**

- **AC1:** Given questions about results, diagnoses or contract prices, when they are asked, then the agent declines.
- **AC2:** Given the agent declines, when it replies, then it offers to connect the patient to a person.

**Test data:** 5 test questions about results, diagnoses and prices.

**Priority:** 1 · **Tags:** Week 17; US-59; REQ-09; REQ-14
