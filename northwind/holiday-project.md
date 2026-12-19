# Holiday project: build your own CRM

**Released:** Sat 19 December · **Demo:** Sat 9 or Sun 10 January (5 minutes each)

Over the break, use everything from the last two months to build a small CRM for a business you choose, from the brief to a working app. Aim for 3–4 hours a week, so nothing is forgotten by January.

## Pick a business

Choose one of these, or your own idea of a similar size. Keep it fictional: no real names or personal data.

| Idea | What they track |
| --- | --- |
| Lakeside Vets | Pet owners (contacts), pets, appointments, vaccinations due |
| Northgate Gym | Members (contacts), memberships, classes, class bookings |
| Bright Tutors | Parents (contacts), students, tutoring sessions, invoices due |
| Your own idea | Something from a job you've had, with 2 things to track besides people |

## Week 1 (21–24 December): design, no system needed

1. **One-page brief:** who the business is, its problem, who will use the system, and what's out of scope.
2. **8 user stories** in the format we use in Azure DevOps: a title (*As a… I want… so that…*), a description, and 2–3 Given/When/Then acceptance criteria each. Use a new Azure DevOps project or the [user story template](../templates/03-user-story-backlog.md).
3. **ERD:** your tables, their key columns and the relationships (1:N or N:N). Use the [ERD template](../templates/06-erd-and-data-dictionary.md), paper, PowerPoint or draw.io.

## Week 2 (27–30 December): build, in your current trial

Create a new solution called **Holiday Project** with your own publisher and prefix. Then build:

| # | Build |
| --- | --- |
| 1 | 2 custom tables with a 1:N relationship (the lookup goes on the child table) |
| 2 | A choice column for status, and one required column |
| 3 | A main form with a subgrid of the child table, and a quick create form |
| 4 | 2 views, one with a relative date filter (for example *Next 7 days*) |
| 5 | A chart and a classic dashboard (build the dashboard in Firefox) |
| 6 | A business rule with both a true and a false branch |
| 7 | A Power Fx command button that changes a status |
| 8 | A model-driven app with only your tables and your dashboard |
| 9 | 10 test records |

**On 30 December:** export Holiday Project as unmanaged and managed, and export your records to Excel, into your `D365 bootcamp backup` folder. Your trial ends by 31 December.

## Week 3 (9–10 January): demo

Import the unmanaged zip into your new trial. Then, in 5 minutes:

1. Read one user story out loud.
2. Show what you built for it.
3. Test each acceptance criterion live.

## Checklist

- [ ] Brief, 8 stories with acceptance criteria, ERD
- [ ] Holiday Project solution with your own prefix; nothing in the Default solution
- [ ] Tables, forms, views, dashboard, business rule, button and app
- [ ] Managed and unmanaged zips and Excel exports saved by 30 December
- [ ] One story ready to demo

**Stuck?** Post a screenshot and the exact error in the class chat. Explaining a problem clearly is half the consultant skill.
