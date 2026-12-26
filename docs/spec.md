# Spec: the Accountable MVP

The requirements and the design for what `docs/intent.md` describes, using the stack in `docs/TECH_STACK.md` and the brand skill.

## Concerns

### Decisions

All seven were agreed on Dec 26, 2026, and the rest of this spec follows them.

| # | Concern | Decision | Decided against |
|---|---|---|---|
| 1 | **Reopening a won or lost deal.** The intent left open what happens to its close date. | Put back the expected close date it had before it closed. A card dropped on Won by mistake can then be dragged straight back. If that date has passed, the deal shows as late. A contact who became a customer stays one until you change it. | Ask for a new close date each time. |
| 2 | **Lost deals in the sales funnel.** The intent left this open too. | A lost deal counts in every stage up to the last open one it was in. The funnel covers deals that are open now or closed in the last 12 months, so its Won figure equals the 12 months of revenue on the line chart. | Leave lost deals out, which hides where value is lost. |
| 3 | **The reset and empty commands wipe your own records**, and nothing in the intent protects against running one by mistake. | Both commands first save a copy of the database and print where it is. | Ask "Are you sure?" in the terminal, or accept the risk. |
| 4 | **This repo is in a OneDrive folder.** OneDrive can lock a database file while it syncs, or put back an older copy, which could lose a change. | Keep the database outside the repo, in the computer's usual folder for app data. The app prints the location when it starts. | Keep it in the repo and pause OneDrive, or move the repo. |
| 5 | **Six pipeline stages, five brand colors.** The brand gives an order for five. | New, Qualified, Proposal and Negotiation take the first four, Lost takes the fifth (Raspberry) and Won takes Midnight. | Sea Green for Won and a neutral gray for New, which departs from the brand's order. |
| 6 | **White text on two brand colors is too faint when it's small.** It measures 3.96:1 on Cerulean and 3.62:1 on Raspberry. The usual minimum is 4.5:1. | Use the exact brand colors for icons, chart marks and large text. Behind small white text, such as on the Delete button, use slightly darker shades that measure about 5:1. | Use the exact colors everywhere and accept the lower contrast. |
| 7 | **Small rules the intent doesn't mention.** | Values are whole dollars. A won or lost deal's close date can't be in the future. A new deal's timeline starts with an entry such as "Added at New". The empty command is `npm run empty`. | Nothing: these fill gaps. |

### Risks

- **Setup needs the internet once.** Node.js and uv have to be installed first, and the first `npm run dev` downloads the libraries. After that everything works offline, including the fonts.
- **The drag-and-drop library is stable but quiet.** `@hello-pangea/dnd` is made for boards like this one and works from the keyboard, but its last release was in February 2025. It also can't scroll a column inside a scrolling board, so all six columns have to fit side by side on a 1280 pixel screen and the page itself scrolls. Build the board early, to find any problem while there's time to change.
- **Marigold and Coral look alike**, and Sea Green, Marigold and Coral are pale on white. Color is never the only sign of a stage: its name is always beside it, and chart bars carry their figures.
- **Sample data ages.** Its dates are set around the day it's created, so after some weeks most of its open deals are late. `npm run seed` makes it fresh again.

## Words and rules

These rules live in the backend, in one place, and every screen uses them.

### Stages

| Stage | Kind | Usual probability |
|---|---|---|
| New | Open | 10% |
| Qualified | Open | 25% |
| Proposal | Open | 50% |
| Negotiation | Open | 75% |
| Won | Closed | 100%, fixed |
| Lost | Closed | 0%, fixed |

### Figures

- **Today** is the date on the computer Accountable runs on.
- **Expected revenue** of a deal is its value times its probability, rounded to the nearest dollar, with half a dollar rounded up. Every total adds up these rounded amounts, so the totals always equal the sum of the cards.
- **Open pipeline** is the total value of the deals in the four open stages.
- **Late** means open, with a close date before today. A deal due today isn't late.
- **Revenue won** in a month is the total value of the won deals whose close date is in that month.
- **The last 12 months** are this calendar month and the 11 before it.
- **The last 90 days** means a close date no more than 90 days before today.
- **Overdue** means a follow-up that isn't done and whose date is before today. One due today or later is upcoming.

### Changing a deal's stage

The same rules apply whether the stage changes on the board, in the edit form, or because a new deal is added at that stage.

1. The deal takes the new stage's usual probability. A probability set by hand is kept until the next change of stage. In the form, choosing a stage fills in its probability, and what you save is what counts.
2. **To Won or Lost:** the close date becomes today. In the form, you can change it before saving. The expected close date from before is remembered.
3. **To Won:** the main contact becomes a customer if they were a lead or qualified. This happens only at that moment, so a contact added to the deal later isn't changed.
4. **To Lost:** the app asks for a reason, which can be skipped.
5. **From Won or Lost back to an open stage:** the remembered close date comes back. A deal that was added as Won or Lost has none, so it keeps its date. Moving between Won and Lost keeps the remembered date.
6. The change is recorded with its time, the stage before, the stage after and any reason. These entries can't be edited or deleted on their own.

A deal whose stage changes in the form, or that is added from anywhere, goes to the top of its column. Moving a card within its own column changes only its place.

### The sales funnel

It covers the deals that are open now, or that closed in the last 12 months. Each deal counts at its full value in every stage up to the one it reached:

- An open deal reaches the stage it's in now.
- A won deal reaches Won.
- A lost deal reaches the last open stage it was in. One that was added as Lost reaches New.

### Deleting

| Deleting | Also deleted | Kept, with the link left blank |
|---|---|---|
| Organization | Nothing | Its contacts and deals |
| Contact | Activities logged on the contact | Deals where they're the main contact |
| Deal | Activities logged on the deal, and its stage changes | Nothing is linked to it |
| Activity | Nothing | Nothing is linked to it |

Each delete happens completely or not at all.

## Data

Every record also has an `id`, and the times it was created and last changed.

| Record | Fields (required ones in bold) |
|---|---|
| Organization | **name**, website, industry, notes |
| Contact | **name**, email, phone, job title, organization, **status** (lead, qualified or customer; starts as lead) |
| Deal | **name**, organization, main contact, **stage** (starts as New), **value**, **probability**, **close date**, remembered close date, place in its column |
| Activity | **type** (note, call or email), **the contact or the deal it's about** (exactly one), **description**, **when it happened** (starts as now), follow-up date, done |
| Stage change | **deal**, stage before (blank when the deal was added), **stage after**, reason, **when** |

- Values are whole US dollars, from 0 to 1,000,000,000. Probability is a whole number from 0 to 100.
- Close dates and follow-up dates are plain dates. Times are stored in UTC and shown in the computer's own time.
- A closed deal's close date, and the time an activity happened, can't be in the future.
- "Done" applies only to an activity with a follow-up date. Removing the date clears it.
- An email address has to look like one. A website gets `https://` if it has no prefix, and only web addresses are accepted.
- Names can have up to 200 characters. Notes, descriptions and reasons can have up to 5,000.
- Spaces at either end are removed, and a name made only of spaces counts as missing.
- A deal's main contact can belong to a different organization, or to none.

## Screens

A sidebar on every screen shows the Accountable name and links to Dashboard, Organizations, Contacts, Deals and Pipeline, with the current section marked. Each screen and each record has its own address, so the browser's back button and refresh work.

### Dashboard

| Panel | What it shows |
|---|---|
| Headline figures | Open pipeline with the number of deals; expected revenue; revenue won this month with the number of deals; revenue won in the last 12 months |
| Revenue won (line chart) | Revenue won in each of the last 12 months |
| Deals won (bar chart) | Number of deals won in each of the same 12 months |
| Open pipeline by stage (bars) | For each open stage, the total value with the expected revenue as the solid part of the same bar |
| Sales funnel | Value and number of deals reaching each stage from New to Won, and the share of the value at New |
| Follow-ups | Every follow-up that isn't done: overdue first, then upcoming, the earliest date first. Each shows its description, its contact or deal, its date and a way to mark it done |
| Recent activity | The 10 latest activities and stage changes, each linked to its contact or deal |

- A month with nothing won shows as zero. The month in progress is labelled "so far".
- Hovering over a chart shows the exact figures.
- Revenue and number of deals are two charts, because one chart with two scales misleads.
- The follow-ups list scrolls inside its panel when it's long.

### Organizations, Contacts and Deals

Each table has a title with the number of records, a search box and an Add button.

| Table | Columns | Search looks in | Sorted at first by |
|---|---|---|---|
| Organizations | Name, industry, website, contacts, open deals, open value | Name, industry, website | Name |
| Contacts | Name, status, organization, job title, email, phone | All of these except status | Name |
| Deals | Name, organization, main contact, stage, value, probability, expected revenue, close date | Name, organization, main contact, stage | Close date, latest first |

- Search ignores capitals and updates as you type. If nothing matches, the table says so and offers to clear the search.
- Clicking a heading sorts by that column, and clicking again reverses it. Stages sort in pipeline order, numbers and dates by value, and blanks go last.
- Contacts has a status filter: All, Lead, Qualified or Customer, each with its number.
- Clicking a name opens the record. Each row has Edit and Delete.
- A late deal's close date is marked "Late" with an icon.
- Tables show 50 rows at a time.
- Going back from a record returns to the table as you left it: same search, sort and filter.

### Record pages

Each page shows all the record's fields, with Edit and Delete.

- **Organization:** its contacts and its deals, each linked. A contact or deal can be added from here with the organization filled in.
- **Contact:** their organization, the deals where they're the main contact, and their timeline.
- **Deal:** its organization, main contact, stage, value, probability, expected revenue, close date and timeline. A late deal is marked.

**Timeline.** Newest first, with a Log activity button. Of two entries at the same time, the one recorded later comes first. It mixes activities with stage changes such as "Moved from Proposal to Negotiation". A lost deal's entry includes the reason if one was given. A contact's timeline also includes the activities and stage changes of the deals where they're the main contact now, each labelled with its deal. Activities can be edited, deleted and marked done or not done here.

### Pipeline

- Six columns from New to Lost, side by side without sideways scrolling on a 1280 pixel screen.
- The board's heading shows the total value and expected revenue of the open deals.
- Each column's heading shows its name, number of deals, total value, expected revenue and an Add button. Won and Lost also say "Last 90 days", and their figures cover only those deals.
- A card shows the deal's name, organization, value and close date, and a "Late" mark if it's late. Clicking it opens the deal.
- A card can be dropped anywhere in a column, including an empty one or the space below the last card.
- Every figure changes the moment the card lands, and the change is saved straight away. If saving fails, the card goes back and a message says so.
- Dropping a card on Lost saves the move first, then asks "Why was this deal lost?" with Save reason and Skip. Closing the question is the same as Skip.
- After a drop on Won, a message confirms it, such as "Deal won. Maria Lopez is now a customer."
- Cards can also be moved with the keyboard: Space to pick up, arrows to move, Space to drop.

### Forms and messages

- Add and Edit open over the current screen. Required fields are marked. A problem appears beside its field, in plain words, and nothing typed is lost.
- Closing a form with unsaved changes asks first.
- Organization and main contact are chosen from a list you can search, and can be cleared.
- Choosing Lost in the deal form shows the reason field.
- Delete asks first and says what will happen, with numbers: "Delete Northwind Foods? Its 3 contacts and 2 deals will stay, with no organization." For a won deal it adds that the deal's value will come out of the dashboard's revenue.
- A short message confirms each save and delete. If the backend can't be reached, the screen says so and offers to try again.

### With no data

- **Dashboard:** figures show $0 and 0. Each chart and list says what will appear there, and a button adds the first deal.
- **Tables:** a sentence says what belongs there, with the Add button.
- **Pipeline:** all six columns are there, empty, each with its Add button.
- **Timelines and linked lists:** a line such as "Nothing logged yet".

## Look and feel

The brand skill comes first. The layout of the dashboard and the pipeline is chosen from the mockups, which can arrange the panels above in any order. The rules here apply to all of them.

### Color

| Use | Color |
|---|---|
| Page and panels | `#F0F4F5` page, white panels |
| Text | Midnight `#073B4C`; quieter text `#456C79` |
| Main buttons | Sea Green `#06D6A0` with Midnight text |
| Links and green text | Dark Sea Green `#047F5F` |
| Delete button | Dark Raspberry `#DC1343` with white text |
| Late and overdue | Midnight text on a pale Raspberry `#FCDAE2` label, with a Raspberry icon |
| Information messages | Dark Cerulean `#0F789B` with white text |
| Line chart | Cerulean `#118AB2`, because Sea Green is too pale for a thin line on white |

| Stage | Color |
|---|---|
| New | Sea Green `#06D6A0` |
| Qualified | Marigold `#FFC145` |
| Proposal | Coral `#F78C6B` |
| Negotiation | Cerulean `#118AB2` |
| Won | Midnight `#073B4C` |
| Lost | Raspberry `#EF476F` |

- A stage keeps its color everywhere: board, tables, charts and record pages. It appears as a small mark beside the stage's name in Midnight text.
- Contact statuses are labels in Midnight text on a pale tint: Lead on Sea Green, Qualified on Marigold, Customer on Coral. Qualified looks the same as the stage of that name.
- Fills are flat, with no gradients.

### Type and shape

- Instrument Sans for headings and text, JetBrains Mono for figures and dates, and Instrument Serif for one accent line on the dashboard and on empty screens. The fonts come with the app, so they work offline.
- Panels are white and rounded, with no outline, no colored edge and no line across the top of the page. Spacing and the page color separate them.
- Input boxes keep an outline, so they're easy to find. The item in use from the keyboard has a clear Midnight outline.
- Designed for 1440 by 900 and checked at 1280 by 720.

### Words

- Plain business English, short labels and no exclamation marks or emojis.
- Money is written "$48,500". Charts may shorten it to "$48.5K", with the full amount on hover. Dates are written "Jan 14, 2027".

## Technical design

### How it fits together

`npm run dev` installs anything missing, then starts the FastAPI backend and the Vite frontend. It prints the address to open once both are ready. The browser talks only to the frontend's address, which passes `/api` requests to the backend. Both accept connections only from this computer, because there is no sign-in.

### Libraries

| Job | Choice | Why |
|---|---|---|
| Pages and addresses | React Router | The usual choice for React |
| Loading and saving data | TanStack Query | Handles refreshing, instant updates and undoing a failed one |
| Tables | TanStack Table | Sorting, search and filters, with our own look |
| Charts | Recharts | A popular React chart library with every chart we need |
| Board | `@hello-pangea/dnd` | Made for boards, with keyboard support. `@dnd-kit/core` is more popular but leaves more to write ourselves |
| Dialogs, menus, searchable lists | Base UI | One accessible set that includes a searchable list, with our own look |
| Forms | React Hook Form | Validation and unsaved changes |
| Styling | Tailwind CSS | Brand colors and fonts defined once |
| Fonts and icons | Fontsource, Lucide | Bundled with the app |
| Starting both servers | concurrently | Works on Mac, Linux and Windows |
| Database location | platformdirs | Finds the app data folder on each system |

Several of these have had recent major versions, so read their current documentation before using them.

### Database

- One SQLite file, `accountable.db`, in the computer's app data folder (on Windows, `%LOCALAPPDATA%\Accountable`). Setting `ACCOUNTABLE_DB` uses a different file, which is how the tests get their own.
- Five tables, one for each record above, and a small one that records that the database has been set up. All access goes through SQLAlchemy Core.
- The database itself enforces the links between records, the required fields and the allowed values. Foreign keys are off by default in SQLite. Python 3.12's `setconfig` turns them on for each connection without raw SQL.
- Each request that changes something is one transaction, so a stage change, its close date, its timeline entry and the contact's new status are saved together or not at all.
- A deal's place in its column is a whole number. A move renumbers the column.

| Command | What it does |
|---|---|
| `npm run dev` | Starts the app. If the database has never been set up, it creates it with the sample data. An emptied database counts as set up, so it stays empty |
| `npm run seed` | Saves a copy, then replaces everything with fresh sample data |
| `npm run empty` | Saves a copy, then removes every record |

The copies go in a `backups` folder beside the database, named by date and time, and the newest 10 are kept. Both commands work while the app is running; refresh the browser to see the result.

### API

JSON under `/api`.

| Address | Methods | Notes |
|---|---|---|
| `/organizations`, `/contacts`, `/deals` | GET, POST | Lists include the names and figures the tables show |
| `/organizations/{id}`, `/contacts/{id}`, `/deals/{id}` | GET, PATCH, DELETE | GET includes the linked records. PATCH changes only the fields it's sent |
| `/organizations/{id}/links`, and the same for contacts and deals | GET | The numbers for the delete question |
| `/contacts/{id}/timeline`, `/deals/{id}/timeline` | GET | Activities and stage changes, newest first |
| `/deals/{id}/move` | POST | The new stage and the card it lands above, or none for the end of the column |
| `/stage-changes/{id}` | PATCH | Adds the reason after a drop on Lost |
| `/activities`, `/activities/{id}` | POST; PATCH, DELETE | |
| `/pipeline` | GET | The six columns with their deals in order and their figures |
| `/dashboard` | GET | Every figure and list on the dashboard |
| `/config` | GET | Today's date, and the stages with their usual probabilities |

- The backend checks every rule, whatever the form has already checked. A rejected save returns a message for each field. A missing record returns 404, and its page says the record no longer exists and links back to the table.
- Totals, late marks and dashboard figures are calculated in the backend. The board repeats only the totals, so that they change at once, and then takes the backend's figures.
- Moves are sent one at a time, in the order they were made, so quick drags can't overtake each other.
- After any change, every screen that shows the affected data reloads it.

### Sample data

- About 15 organizations in at least 6 industries, 40 contacts across the three statuses, 50 deals and 90 activities.
- Deals in every stage: at least one won in each of the last 12 months, several lost with reasons, some closed more than 90 days ago, some expected in each of the next 3 months, and 4 late.
- Follow-ups: 3 overdue, 1 due today and at least 5 in the next two weeks.
- It follows every rule above. A won deal's main contact is a customer, and each deal's stage changes lead to the stage it's in.
- Everything is made up: `example.com` addresses and 555-01xx phone numbers.
- It's the same each time apart from the dates, which are set around today.

### Tests

`docs/plan.md` will list the tests. The design supports them in three ways:

- Tests use their own database file and their own ports, and never open the real one.
- "Today" comes from one function in the backend, so tests can set the date to check month ends, late deals and the 90 day limit.
- The dashboard, the board and the tables use the same rules, so a test can check that their figures agree after each kind of change.

## Not in the MVP

Everything the intent leaves out stays out. This spec also leaves out:

- Undoing a delete.
- Changing the record an activity is about.
- Editing a lost reason after it's saved.
- Upgrading an existing database when its structure changes. The first change after the MVP that alters the structure adds that.
