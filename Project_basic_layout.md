# THE DEFINITIVE MASTER PLAN
##Complete Summer Personal Project Blueprint — Final Version

*Mentored for: Aspiring Data Analyst + Data Engineer + Data Scientist*
*Project: Vedic Lifestyle + Habit + Analytics App*
*Duration: 13 Weeks | 2–3 hours/day on weekdays*

---

# HOW TO USE THIS DOCUMENT

This is your single source of truth for the entire summer. Every phase answers five questions without exception: What are you doing, why does it matter for your career, how do you do it concretely, where do you learn it from, and which parts AI builds versus which parts you build. Read each phase fully before starting it. Return to it daily during that phase. Update your Sprint Log every Sunday.

One rule above all others: **never start a phase before finishing the deliverable of the previous one.** The deliverable is not a checkbox — it is a real artifact that exists and works.

---

# PHASE 0 — THE FOUNDATION
## Weeks 1–2 | Thinking Before Building

---

### Significance

Every failed student project shares one cause: building before thinking. The codebase becomes a maze the builder can no longer navigate because there was never a map. Professional software teams spend 20–30% of total project time in documentation and planning before writing code. This is not bureaucracy — it is the difference between a project that ships and one that collapses under its own confusion in Month 2.

For your career specifically: data professionals are hired not just for technical skill but for structured thinking. A candidate who can say "I started by writing a data dictionary and an analytics design document before touching any code" immediately signals professional maturity. You are building that habit now.

---

### What You Are Building

Five documents and a professional working environment. No code. No design (except a design brief). Entirely thinking, writing, and setup.

---

### Document 1 — Product Requirements Document (PRD)

**Where to build it:** Notion. Create a workspace called "Vedic App — Master Project". Create a page called "PRD".

**What to write, section by section:**

*Problem Statement — 4 to 5 sentences.* Answer these three questions in sequence: What specific problem does this solve? Why do existing apps fail? What philosophical insight makes your approach different? Write it yourself before reading the example. Then refine using this example as a benchmark: "People who live intentionally have no tool that categorises their day according to meaning rather than mere output. Existing apps — Notion, Habitica, Streaks — tell you how many tasks you completed. They cannot tell you whether those tasks served your deeper purpose. The Vedic framework of productive, necessary, and unproductive time transforms raw time data into self-knowledge. This app is the first lifestyle tracker built on that philosophical foundation."

*User Personas — 2 personas.* First is you. Write your actual daily routine, the tools you currently use, and the specific moment of frustration that made you want to build this. Second is someone like you — a college student or young professional interested in intentional living. Give them a name. Give them a specific routine. Write the exact sentence they say to themselves that this app solves.

*Feature List with Priority Tags.* Every feature gets one tag. P0: the app does not exist without it. P1: valuable but V1 works without it. P2: future version only. Your P0 list is exactly four things — daily task planner with Vedic category tagging, habit tracker with streak calculation, end-of-day journal with auto-fill from completed tasks, and daily plus weekly analytics dashboard. AI weekly report is P1. Monthly and yearly analytics are P1. Notes/blocks editor is P2. Mobile app is P2. Social features are P2.

*User Stories for every P0 feature.* Format: "As a [user], I want to [action], so that [outcome]." Minimum 2 user stories per P0 feature. These become your acceptance criteria — a feature is done only when its user story is fully satisfied. Example: "As a user, I want my completed tasks to automatically appear in my evening journal with their duration and category, so that I don't re-enter what I already tracked during the day."

*Out of Scope — write this explicitly.* Block editor, mobile app, social sharing, gamification, calendar sync, yearly analytics. Writing what you won't build is a professional discipline. This document is your defence every time you feel tempted to add a feature mid-build.

**Industry standard:** Real PRDs at companies like Notion, Linear, and Figma follow exactly this structure. Yours will be smaller in scope but identical in discipline.

---

### Document 2 — Data Dictionary

**Where to build it:** Notion, as a table.

**Significance:** A data dictionary is a data professional's signature document. It defines every piece of data your system collects, stores, and uses. Most beginners build without one and spend weeks debugging confusion about what a field means, what values are valid, and why a query returns unexpected results. Interviewers at data companies recognise this document immediately.

**What to write:** For every data entity (Task, Habit, HabitLog, JournalEntry, UserPreferences), create a table with these columns: Field Name, Data Type, Valid Values, Can Be Null, Default Value, Description, Business Rule.

Example entry for one field:

| Field | tasks.category |
|---|---|
| Data Type | TEXT |
| Valid Values | 'productive', 'necessary', 'unproductive' only |
| Can Be Null | No |
| Default | None — must be set at creation |
| Description | The Vedic classification of this task |
| Business Rule | Every task must have a category. Invalid values are rejected at database level via CHECK constraint. This field is the primary dimension in all analytics queries. Renaming is stored in user_preferences — the underlying values never change. |

Write this for every field of every table. It forces you to make decisions about data quality before you write a query that breaks because of a null value you didn't expect.

---

### Document 3 — Analytics Design Document

**Where to build it:** Notion.

**Significance:** This is the most career-relevant document you will write. Before any analytics code exists, you define what questions your system answers, what data it needs, what the calculation logic is, and what the output looks like. This is exactly what a data analyst does before writing SQL — they define the metric first. Writing the metric definition before the code prevents you from building a dashboard and then realising you don't know what it's actually measuring.

**What to write for each analytics view:**

For the Daily View:
Questions answered: How did today distribute across the three Vedic categories? What is my intentionality score for today? What did I actually do and for how long?
Data needed: All tasks where is_completed is true and scheduled_date is today, including duration_minutes and category.
Calculation logic in plain English: Sum duration_minutes grouped by category. Divide each category's total by the overall total to get percentage. Intentionality score equals (productive_minutes plus necessary_minutes) divided by total_minutes, multiplied by 100.
Output shape: A JSON object with keys category_breakdown containing three sub-objects each with minutes and percentage, intentionality_score as a number 0 to 100, and total_tracked_minutes.

Write this same structure for Weekly View, Monthly View, and Habit Analytics. These become the exact specifications your Python functions implement later. When you sit down to write the analytics code in Week 5, you will not be guessing what to build — you will be implementing a specification you already wrote.

---

### Document 4 — System Architecture Diagram

**Where to build it:** Excalidraw (excalidraw.com — free, browser-based, no account needed).

**What to draw:** Five boxes connected by labelled arrows. Box 1: User's Browser running React Frontend. Box 2: Vercel (hosts the React app). Box 3: FastAPI Backend running on Google Cloud Run. Box 4: Supabase (PostgreSQL database + Auth). Box 5: Claude API (Anthropic). Draw arrows between them and label each arrow with what travels across it. "HTTP request with Bearer token" from Browser to FastAPI. "Authenticated SQL query via supabase-py" from FastAPI to Supabase. "Structured week summary JSON" from FastAPI to Claude API. "Generated insight text" from Claude API back to FastAPI. "Analytics JSON response" from FastAPI to Browser.

Save this as a PNG and commit it to your GitHub repo. Export it and embed it in your README later. When you're debugging in Week 8 and can't figure out why data isn't appearing, open this diagram and trace which arrow the problem lives in.

---

### Document 5 — Weekly Sprint Log

**Where to build it:** Notion, as a database table.

**Columns:** Week Number, Theme, Planned Goal, What Actually Got Built, Blockers Encountered, What I Learned, Hours Spent. Update it every Sunday for 13 weeks without exception. This log is your project's narrative. In 3 months when you write your case study for LinkedIn or a job application, every sentence comes from this log. Without it, you'll struggle to remember what you built when and why. With it, you have a complete professional record.

---

### Document 6 — Design Brief (Not Figma — Just Decisions)

**Where to build it:** Notion, one page.

Answer these questions in writing. You are making decisions, not executing design yet. Figma comes in Week 7.

Primary colour palette: Deep forest green (#2D5016 or similar) as primary, warm saffron/amber (#D4860A or similar) as accent, aged parchment (#F5F0E8 or similar) as background, deep stone (#1C1917) as primary text.

Typography: Cormorant Garant (Google Fonts, free) for all headings — it has the traditional, elegant quality of Sanskrit manuscripts. Inter (Google Fonts, free) for all body text and UI elements — clean, highly readable, modern. This combination creates the yogic-meets-craft aesthetic you described.

Emotion word: Grounded. Every design decision gets tested against this word. Does this button feel grounded? Does this spacing feel grounded? Does this colour feel grounded?

Three apps whose design you admire: Screenshot 5 UI elements from each. Save them in a Notion gallery. This is your moodboard. Reference it in Week 7 when you open Figma.

---

### Environment Setup — Your Professional Workstation

**VS Code — Install exactly these extensions, nothing else:**

Pylance and Python (Microsoft's official Python support), Prettier — Code formatter (auto-formats every file on save — set this up immediately, it will save you from messy code), ESLint (catches JavaScript errors before you run the code), Thunder Client (test your API endpoints without leaving VS Code — replaces Postman), GitLens (shows who changed what line and when — makes Git history readable), Tailwind CSS IntelliSense (autocompletes Tailwind classes — essential), ES7+ React/Redux/React-Native Snippets (type rafce and get a full React component scaffold), SQLTools with the PostgreSQL/Cockroach Driver (run SQL queries directly inside VS Code against your Supabase database).

**Settings to configure in VS Code immediately:**
Format on save: true. This means Prettier runs every time you press Ctrl+S. Your code is always clean.
Tab size: 2 spaces for JavaScript/React, 4 spaces for Python. These are the actual industry standards.
Auto save: afterDelay, 1000ms. Your code saves every second automatically.

**Git and GitHub — The Non-Negotiable:**

Install Git from git-scm.com. Create a GitHub account if you don't have one. Create a private repository called "vedic-lifestyle-app". Run git init inside your project folder. Create a .gitignore file immediately — this prevents API keys and node_modules from being committed. For your .gitignore, use gitignore.io — type "Python, React, Node, macOS" and it generates the complete file.

Commit discipline: Every single day you work, make at least one commit. The message format matters — use this standard: "[type]: [what changed]". Types are feat (new feature), fix (bug fixed), docs (documentation), style (design/CSS), refactor (code restructured). Example: "feat: add Vedic category breakdown calculation function" or "docs: complete analytics design document". This commit history tells your story to anyone who reads your GitHub.

**Supabase Setup:**

Go to supabase.com. Create a free account. Create a new project — name it "vedic-lifestyle-app", choose the region closest to you (Mumbai/Singapore for India). Wait 2 minutes for provisioning. Then navigate to: Project Settings → API. Copy your Project URL and anon public key. Save them in a text file called credentials.txt — this file goes in .gitignore and NEVER gets committed to GitHub. Spend 30 minutes exploring the Supabase dashboard — the Table Editor, the SQL Editor, the Authentication section, and the API Documentation. Understanding the dashboard now saves hours of confusion later.

**Google Cloud Setup (using your ₹28,444 credits):**

Your GCP account is already created (I can see from your screenshot). You have credits until July 2026 — this covers your entire project. In Week 7 when you deploy your FastAPI backend, you'll use Google Cloud Run. For now, just ensure your project "My First Project" is active and note your Project ID. You'll need it for deployment. Fix the billing payment issue shown in your second screenshot before Week 7 — go to Billing → Payment Overview and update your payment method. This won't charge you — the free credits cover everything — but GCP requires a valid payment method on file even for free tier services.

**Other Tools:**

Figma: Create free account at figma.com. Don't open it until Week 7.
Notion: Your documentation hub. All 5 documents live here.
Excalidraw: excalidraw.com — no account needed. Architecture diagram lives here.
Loom: For recording your app demo later. Free tier is enough.

---

### Phase 0 Deliverable

Five complete documents in Notion. Architecture diagram in Excalidraw saved as PNG. VS Code configured with all extensions and settings. GitHub repository created with .gitignore committed. Supabase project live. GCP billing confirmed working.

**This deliverable is the proof you think like a professional, not a hobbyist.**

---

# PHASE 1 — THE DATA FOUNDATION
## Weeks 3–5 | SQL + Python Analytics Engine

---

### Significance

This is the most important phase of the entire project for your career. Every other phase builds scaffolding. This phase builds the foundation. The database schema you design determines every query you can write. The SQL queries you write become your analytics portfolio. The Python analytics engine you build is a demonstration of data engineering capability that maps directly to professional work.

Understand this deeply: a data analyst at any company spends 60–70% of their time in this layer — defining data models, writing SQL, and building calculation logic. You are not preparing for this work. You are doing this work, on a real system, with real data.

**No AI builds anything in this phase.** AI explains concepts when you're stuck. AI pressure-tests your designs after you've built them. AI does not write your SQL or your Python functions. These are your career artifacts.

---

### Week 3 — Relational Database Design + Schema

**Day 1 — Conceptual Foundations (no code)**

Spend the entire first day on concepts, not code. Draw on paper. Think. Answer these questions in writing before opening Supabase:

What is a table? It is a named collection of related data with a fixed structure — like a spreadsheet tab but with enforced rules about what each column contains.

What is a primary key? A value that uniquely identifies every row in a table. In your schema, every table uses a UUID (universally unique identifier) as its primary key because UUIDs are globally unique — two rows in different tables will never share the same UUID by accident.

What is a foreign key? A column in one table that references the primary key of another table. In your schema, tasks.user_id is a foreign key referencing auth.users.id. This relationship means "this task belongs to this user." The database enforces this — you cannot create a task for a user that doesn't exist.

What is referential integrity? The guarantee that foreign key relationships are always valid. If you delete a user, what happens to their tasks? You define this with ON DELETE CASCADE — "delete the tasks when the user is deleted." This is a data engineering decision with real consequences. Write it in your data dictionary as a business rule.

What is a constraint? A rule enforced by the database on every insert and update. Your category field has a CHECK constraint — the database rejects any value that isn't 'productive', 'necessary', or 'unproductive'. This is data quality enforcement at the storage layer, not the application layer. It is the most robust place to enforce it.

What is normalisation? The principle of storing each piece of data in exactly one place. Your user's name is stored once in the auth.users table — not repeated in every task and habit row. When the user changes their name, one row updates and everything else stays correct automatically.

**Day 2 — Build Your Schema in Supabase**

Open Supabase → SQL Editor. Create a new query. Paste and run this schema — but before you run it, read every line and understand every decision:

```sql
-- Enable UUID extension (needed for gen_random_uuid())
create extension if not exists "uuid-ossp";

-- TASKS TABLE
-- Stores every task a user plans or completes
create table public.tasks (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id) on delete cascade not null,
  title text not null,
  duration_minutes integer not null default 0 
    check (duration_minutes >= 0),
  category text not null 
    check (category in ('productive', 'necessary', 'unproductive')),
  is_completed boolean not null default false,
  scheduled_date date not null,
  completed_at timestamptz,
  created_at timestamptz default now() not null
);

-- HABITS TABLE  
-- Stores the habit definitions (not the daily logs)
create table public.habits (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id) on delete cascade not null,
  title text not null,
  category text not null 
    check (category in ('productive', 'necessary', 'unproductive')),
  frequency text not null default 'daily'
    check (frequency in ('daily', 'weekdays', 'weekends')),
  is_active boolean not null default true,
  created_at timestamptz default now() not null
);

-- HABIT_LOGS TABLE
-- Stores daily completion records for each habit
create table public.habit_logs (
  id uuid default gen_random_uuid() primary key,
  habit_id uuid references public.habits(id) on delete cascade not null,
  user_id uuid references auth.users(id) on delete cascade not null,
  logged_date date not null,
  is_completed boolean not null default false,
  created_at timestamptz default now() not null,
  -- Enforce: one log per habit per day
  unique(habit_id, logged_date)
);

-- JOURNAL_ENTRIES TABLE
-- One entry per user per day
create table public.journal_entries (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id) on delete cascade not null,
  entry_date date not null,
  reflection_text text,
  mood text check (mood in ('excellent', 'good', 'neutral', 'difficult', 'poor')),
  -- time_logs stores manual time blocks as JSON array
  time_logs jsonb not null default '[]'::jsonb,
  created_at timestamptz default now() not null,
  -- Enforce: one journal entry per user per day
  unique(user_id, entry_date)
);

-- USER_PREFERENCES TABLE
-- Stores per-user customisation (renamed categories etc)
create table public.user_preferences (
  id uuid default gen_random_uuid() primary key,
  user_id uuid references auth.users(id) on delete cascade not null unique,
  -- Default labels that users can rename
  productive_label text not null default 'Productive',
  necessary_label text not null default 'Necessary',
  unproductive_label text not null default 'Unproductive',
  timezone text not null default 'Asia/Kolkata',
  created_at timestamptz default now() not null
);
```

After running this, go to the Table Editor in Supabase and verify every table exists with the correct columns. Click on each table and read the column list. Does it match your Data Dictionary? If anything differs, update your Data Dictionary — it should always reflect the ground truth.

**Day 3 — Row Level Security (Data Engineering Work)**

RLS is the most important security concept in this project and it is a data engineering skill, not an application development skill. It means the database enforces data access rules — not your Python code, not your JavaScript code, the database itself.

Why this matters professionally: data breaches often happen because application-level security has a bug. RLS is a defence-in-depth strategy — even if your FastAPI code has a bug that fails to filter by user_id, the database will still refuse to return another user's data. This is how production systems at real companies work.

Run this in the SQL Editor:

```sql
-- Enable RLS on every table
alter table public.tasks enable row level security;
alter table public.habits enable row level security;
alter table public.habit_logs enable row level security;
alter table public.journal_entries enable row level security;
alter table public.user_preferences enable row level security;

-- Tasks policies
create policy "Users can view their own tasks"
  on public.tasks for select
  using (auth.uid() = user_id);

create policy "Users can create their own tasks"
  on public.tasks for insert
  with check (auth.uid() = user_id);

create policy "Users can update their own tasks"
  on public.tasks for update
  using (auth.uid() = user_id);

create policy "Users can delete their own tasks"
  on public.tasks for delete
  using (auth.uid() = user_id);
```

Repeat the four policies for every table (habits, habit_logs, journal_entries, user_preferences). Understand auth.uid() — it reads the UUID of the currently authenticated user from the JWT token in the request. The database evaluates this automatically on every query.

**Day 4 — Database Indexes (Performance Engineering)**

An index is a data structure that makes queries faster by allowing the database to find rows without scanning every row in the table. This is a data engineering concept. Create indexes on the columns your analytics queries filter by most frequently:

```sql
-- Tasks are most frequently queried by user + date
create index idx_tasks_user_date 
  on public.tasks(user_id, scheduled_date);

-- Completed tasks queried frequently for analytics
create index idx_tasks_completed 
  on public.tasks(user_id, is_completed, scheduled_date);

-- Habit logs queried by date range for streak calculation
create index idx_habit_logs_date 
  on public.habit_logs(habit_id, logged_date);

-- Journal entries queried by user + date
create index idx_journal_user_date 
  on public.journal_entries(user_id, entry_date);
```

This is the kind of detail that separates a data engineer from a beginner. Most tutorials never mention indexes. Adding them now means your analytics queries run fast even when the database has thousands of rows.

**Day 5 — Insert Test Data and Verify**

Manually insert 10 tasks, 3 habits, and 10 habit logs using the Supabase Table Editor (not SQL — use the UI to practice understanding the data model). Then run a simple SELECT query to retrieve them. Verify your RLS policies work by checking the Supabase Auth section — create a test user, note their UUID, and verify that querying tasks filtered by that UUID returns only their data.

**Resource for Week 3:** PostgreSQL official documentation for the concepts (postgresql.org/docs). Supabase documentation for the dashboard and client usage (supabase.com/docs). For conceptual understanding of relational databases, "Database Design for Mere Mortals" by Michael Hernandez (the first 4 chapters only — they cover everything you need).

---

### Week 4 — Advanced SQL (Your Analytics Query Library)

This week you write every SQL query that will power your analytics dashboard. Every query gets added to your Analytics Design Document with a plain-English explanation. This query library is a portfolio artifact you can discuss in interviews.

**Industry standard:** Before writing any analytics SQL, data analysts write a "metrics catalogue" — a document listing every metric, its definition, its formula, and the query that computes it. You already started this in your Analytics Design Document. Week 4 is where you write the actual SQL to implement those definitions.

**Day 1 — The Daily Category Breakdown (Core Query)**

This is the most important query in your entire app. Everything else builds on this pattern:

```sql
-- Daily Vedic category breakdown
-- Returns minutes and percentage per category for a given day
select
  category,
  sum(duration_minutes) as total_minutes,
  round(
    sum(duration_minutes) * 100.0 / 
    nullif(sum(sum(duration_minutes)) over (), 0),
    1
  ) as percentage_of_day
from public.tasks
where user_id = auth.uid()
  and scheduled_date = '2024-06-15'  -- parameterised in real queries
  and is_completed = true
group by category
order by total_minutes desc;
```

Understand every clause before moving on. Why SUM() as a window function? Because you need the total across all categories in the same query to calculate percentages — a window function gives you this without a subquery. Why NULLIF(x, 0)? Because dividing by zero crashes — NULLIF converts zero to null and the division returns null instead of crashing. Why ROUND(..., 1)? Because displaying 33.333333% is worse UX than 33.3%. These are small decisions that reflect real data analyst thinking.

Test this query with your test data. Verify the percentages sum to 100. Add it to your Analytics Design Document.

**Day 2 — The Weekly Breakdown Query**

```sql
-- Weekly breakdown: category totals per day
-- Returns one row per day per category for a given week
select
  scheduled_date,
  category,
  sum(duration_minutes) as total_minutes,
  round(
    sum(duration_minutes) * 100.0 /
    nullif(sum(sum(duration_minutes)) over (partition by scheduled_date), 0),
    1
  ) as percentage_of_day
from public.tasks
where user_id = auth.uid()
  and scheduled_date between '2024-06-10' and '2024-06-16'
  and is_completed = true
group by scheduled_date, category
order by scheduled_date, category;
```

Notice the PARTITION BY scheduled_date in the window function — this calculates the total per day (not total for the whole week) so percentages are within each day. This is a subtle but critical detail. Learn what PARTITION BY does — it divides the window function's scope. This is an intermediate SQL concept that appears in most data analyst interviews.

**Day 3 — The Intentionality Score and Calendar Heatmap Query**

```sql
-- Daily intentionality scores for the past 30 days
-- Drives the monthly calendar heatmap
select
  scheduled_date,
  sum(duration_minutes) as total_tracked_minutes,
  sum(case 
    when category in ('productive', 'necessary') 
    then duration_minutes 
    else 0 
  end) as intentional_minutes,
  round(
    sum(case 
      when category in ('productive', 'necessary') 
      then duration_minutes 
      else 0 
    end) * 100.0 / nullif(sum(duration_minutes), 0),
    0
  ) as intentionality_score
from public.tasks
where user_id = auth.uid()
  and is_completed = true
  and scheduled_date >= current_date - interval '30 days'
group by scheduled_date
order by scheduled_date;
```

The CASE WHEN expression is SQL's conditional logic — master it because it appears in virtually every analytics query. Here it conditionally includes duration only for intentional categories. The result drives the colour intensity of every cell in your calendar heatmap.

**Day 4 — Week Over Week Comparison Using CTEs**

CTEs (Common Table Expressions) are one of the most powerful SQL tools for analytics. They let you write complex multi-step queries as readable named blocks:

```sql
-- Week over week category comparison
-- Shows this week vs last week for each category
with this_week as (
  select 
    category, 
    sum(duration_minutes) as minutes
  from public.tasks
  where user_id = auth.uid()
    and scheduled_date >= date_trunc('week', current_date)
    and scheduled_date <= current_date
    and is_completed = true
  group by category
),
last_week as (
  select 
    category, 
    sum(duration_minutes) as minutes
  from public.tasks
  where user_id = auth.uid()
    and scheduled_date >= date_trunc('week', current_date) - interval '7 days'
    and scheduled_date < date_trunc('week', current_date)
    and is_completed = true
  group by category
)
select
  coalesce(t.category, l.category) as category,
  coalesce(t.minutes, 0) as this_week_minutes,
  coalesce(l.minutes, 0) as last_week_minutes,
  coalesce(t.minutes, 0) - coalesce(l.minutes, 0) as delta_minutes,
  case 
    when coalesce(l.minutes, 0) = 0 then null
    else round(
      (coalesce(t.minutes, 0) - coalesce(l.minutes, 0)) * 100.0 / 
      coalesce(l.minutes, 0), 1
    )
  end as delta_percentage
from this_week t
full outer join last_week l using (category);
```

Understand FULL OUTER JOIN — it returns all rows from both tables even when there's no match. COALESCE handles nulls — if a category appears this week but not last week, last_week.minutes is null and COALESCE converts it to 0. This prevents your Python code from crashing on null values. Professional query, professional thinking.

**Day 5 — Habit Analytics Queries**

```sql
-- All completion dates for a specific habit
-- Python will calculate streaks from this list
select logged_date
from public.habit_logs
where habit_id = 'your-habit-uuid'
  and user_id = auth.uid()
  and is_completed = true
order by logged_date desc;

-- Weekly habit completion rate across all habits
select
  h.id,
  h.title,
  h.category,
  count(case when hl.is_completed = true then 1 end) as completed_days,
  7 as total_days,
  round(
    count(case when hl.is_completed = true then 1 end) * 100.0 / 7, 
    0
  ) as completion_rate_pct
from public.habits h
left join public.habit_logs hl 
  on h.id = hl.habit_id
  and hl.logged_date between current_date - 6 and current_date
where h.user_id = auth.uid()
  and h.is_active = true
group by h.id, h.title, h.category
order by completion_rate_pct desc;
```

The LEFT JOIN here is critical — it returns all habits even if they have no logs for this week (because a user might have forgotten to log). COUNT with a CASE inside counts only rows where the condition is true — this is a standard analytics pattern called conditional aggregation.

**Resource for Week 4:** Mode Analytics SQL Tutorial (mode.com/sql-tutorial) — covers all the concepts above with interactive exercises. SQLZoo (sqlzoo.net) for additional practice. Your Supabase SQL Editor for running every query against your real schema.

**Tip:** Save every query from this week as a named query in the Supabase SQL Editor. The editor has a save feature. Your saved queries become a query library you can reuse and share.

---

### Week 5 — Python Analytics Engine

**Where:** Inside your FastAPI project folder. Create a folder called services/. Inside it, create analytics.py. This is the most important Python file in your project.

**How to approach it:** Write every function from scratch without AI. Test each function immediately after writing it using Python's assert statement or a simple test script. Functions that aren't tested aren't finished.

**What to learn this week:**

Python virtual environments — before writing any code, create a virtual environment: python -m venv venv, then activate it (source venv/bin/activate on Mac/Linux, venv\Scripts\activate on Windows). Install dependencies: pip install fastapi uvicorn supabase python-dotenv pandas anthropic. This isolates your project's dependencies from your system Python. Always activate your virtual environment before working on the project.

pandas DataFrames — you'll use pandas for group-by operations on lists of task dictionaries. The mental model: a DataFrame is like a spreadsheet in Python. A list of task dicts becomes a DataFrame, and then you can groupby, sum, filter, and aggregate with clean, readable syntax.

**Day 1 — Category Breakdown and Intentionality Functions**

```python
# services/analytics.py

import pandas as pd
from datetime import date, timedelta
from typing import Optional

def calculate_category_breakdown(tasks: list[dict]) -> dict:
    """
    Core analytics function. Takes list of completed task dicts.
    Returns breakdown by Vedic category with minutes and percentages.
    
    Args:
        tasks: List of dicts with 'category' and 'duration_minutes' keys
    
    Returns:
        Dict with category breakdown and total tracked minutes
    """
    # Always handle the empty case first -- real data is often sparse
    if not tasks:
        return {
            "productive": {"minutes": 0, "percentage": 0.0},
            "necessary": {"minutes": 0, "percentage": 0.0},
            "unproductive": {"minutes": 0, "percentage": 0.0},
            "total_tracked_minutes": 0,
            "has_data": False
        }
    
    df = pd.DataFrame(tasks)
    
    # Validate required columns exist
    required_cols = {'category', 'duration_minutes'}
    if not required_cols.issubset(df.columns):
        raise ValueError(f"Tasks must contain columns: {required_cols}")
    
    total = int(df['duration_minutes'].sum())
    
    if total == 0:
        return {
            "productive": {"minutes": 0, "percentage": 0.0},
            "necessary": {"minutes": 0, "percentage": 0.0},
            "unproductive": {"minutes": 0, "percentage": 0.0},
            "total_tracked_minutes": 0,
            "has_data": False
        }
    
    # Group by category and sum
    breakdown_series = df.groupby('category')['duration_minutes'].sum()
    
    categories = ['productive', 'necessary', 'unproductive']
    result = {}
    
    for cat in categories:
        minutes = int(breakdown_series.get(cat, 0))
        result[cat] = {
            "minutes": minutes,
            "percentage": round((minutes / total * 100), 1)
        }
    
    result["total_tracked_minutes"] = total
    result["has_data"] = True
    
    return result


def calculate_intentionality_score(tasks: list[dict]) -> float:
    """
    Intentionality score: % of tracked time on productive or necessary tasks.
    Range: 0.0 to 100.0
    
    Philosophical note: This score represents alignment with purpose,
    not raw productivity. Necessary tasks (eating, sleeping) are intentional.
    """
    if not tasks:
        return 0.0
    
    df = pd.DataFrame(tasks)
    total = df['duration_minutes'].sum()
    
    if total == 0:
        return 0.0
    
    intentional = df[
        df['category'].isin(['productive', 'necessary'])
    ]['duration_minutes'].sum()
    
    return round(float(intentional / total * 100), 1)
```

Write tests immediately after:

```python
# Test your functions -- run this file directly to verify
if __name__ == "__main__":
    # Test with sample data
    sample_tasks = [
        {"category": "productive", "duration_minutes": 120},
        {"category": "necessary", "duration_minutes": 60},
        {"category": "unproductive", "duration_minutes": 30},
        {"category": "productive", "duration_minutes": 90},
    ]
    
    breakdown = calculate_category_breakdown(sample_tasks)
    assert breakdown["productive"]["minutes"] == 210, "Productive minutes wrong"
    assert breakdown["necessary"]["minutes"] == 60, "Necessary minutes wrong"
    assert breakdown["total_tracked_minutes"] == 300, "Total wrong"
    assert breakdown["productive"]["percentage"] == 70.0, "Percentage wrong"
    
    score = calculate_intentionality_score(sample_tasks)
    assert score == 90.0, f"Score should be 90.0, got {score}"
    
    # Test empty case
    empty_result = calculate_category_breakdown([])
    assert empty_result["has_data"] == False, "Empty case failed"
    
    print("All tests passed.")
```

**Day 2 — Streak Calculation (Algorithmic Thinking)**

```python
def calculate_habit_streak(logged_dates: list[date]) -> dict:
    """
    Calculates habit streak metrics from a list of completion dates.
    
    Current streak: consecutive days ending today (or yesterday if 
    today's log isn't in yet -- grace period of 1 day)
    Longest streak: maximum consecutive days ever
    Completion rate: % of last 30 days completed
    
    Args:
        logged_dates: List of date objects when habit was completed
    
    Returns:
        Dict with current_streak, longest_streak, completion_rate_30d
    """
    if not logged_dates:
        return {
            "current_streak": 0,
            "longest_streak": 0,
            "completion_rate_30d": 0.0,
            "total_completions": 0
        }
    
    # Remove duplicates and sort descending (most recent first)
    unique_dates = sorted(set(logged_dates), reverse=True)
    today = date.today()
    
    # Current streak -- count backwards from today
    # Grace period: if today not logged yet, start from yesterday
    current_streak = 0
    check_date = today
    
    # If most recent log isn't today or yesterday, streak is 0
    if unique_dates[0] < today - timedelta(days=1):
        current_streak = 0
    else:
        for d in unique_dates:
            if d == check_date:
                current_streak += 1
                check_date -= timedelta(days=1)
            elif d == check_date + timedelta(days=1):
                # Handle grace period (today not logged, start from yesterday)
                check_date = d - timedelta(days=1)
                current_streak += 1
            else:
                # Gap found -- streak ends
                break
    
    # Longest streak ever
    if len(unique_dates) == 1:
        longest_streak = 1
    else:
        longest = 1
        current = 1
        # Note: dates sorted descending, so consecutive means diff of 1 day
        for i in range(1, len(unique_dates)):
            diff = (unique_dates[i-1] - unique_dates[i]).days
            if diff == 1:
                current += 1
                longest = max(longest, current)
            else:
                current = 1
        longest_streak = longest
    
    # 30-day completion rate
    thirty_days_ago = today - timedelta(days=29)
    recent_completions = [d for d in unique_dates if d >= thirty_days_ago]
    completion_rate = round(len(recent_completions) / 30 * 100, 1)
    
    return {
        "current_streak": current_streak,
        "longest_streak": longest_streak,
        "completion_rate_30d": completion_rate,
        "total_completions": len(unique_dates)
    }
```

Write tests: a perfect 7-day streak, a broken streak at day 4, a streak of 1, an empty input, a streak from last month with a gap.

**Day 3 — Weekly Trend Analysis**

```python
def calculate_weekly_trend(daily_scores: list[dict]) -> dict:
    """
    Analyses a week of daily data to extract trend insights.
    
    Args:
        daily_scores: List of dicts with 'date', 'intentionality_score',
                     'total_tracked_minutes' keys -- one per day
    
    Returns:
        Dict with best_day, worst_day, average_score, total_hours,
        trend_direction, and days_with_sufficient_data
    """
    if not daily_scores:
        return {"has_data": False}
    
    df = pd.DataFrame(daily_scores)
    
    # Only consider days with meaningful data (at least 30 min tracked)
    meaningful_days = df[df['total_tracked_minutes'] >= 30]
    
    if meaningful_days.empty:
        return {"has_data": False, "reason": "insufficient_tracking"}
    
    best_idx = meaningful_days['intentionality_score'].idxmax()
    worst_idx = meaningful_days['intentionality_score'].idxmin()
    
    # Trend: compare first half of week to second half
    mid = len(meaningful_days) // 2
    first_half_avg = meaningful_days.iloc[:mid]['intentionality_score'].mean() if mid > 0 else 0
    second_half_avg = meaningful_days.iloc[mid:]['intentionality_score'].mean()
    
    trend = "improving" if second_half_avg > first_half_avg + 5 else \
            "declining" if first_half_avg > second_half_avg + 5 else "stable"
    
    return {
        "has_data": True,
        "best_day": {
            "date": str(meaningful_days.loc[best_idx, 'date']),
            "score": float(meaningful_days.loc[best_idx, 'intentionality_score'])
        },
        "worst_day": {
            "date": str(meaningful_days.loc[worst_idx, 'date']),
            "score": float(meaningful_days.loc[worst_idx, 'intentionality_score'])
        },
        "average_intentionality_score": round(
            float(meaningful_days['intentionality_score'].mean()), 1
        ),
        "total_tracked_hours": round(
            float(df['total_tracked_minutes'].sum()) / 60, 1
        ),
        "days_with_data": len(meaningful_days),
        "trend_direction": trend
    }
```

**Day 4 — AI Data Preparation Functions**

```python
def prepare_weekly_summary_for_ai(
    week_breakdown: dict,
    habit_data: list[dict],
    trend_data: dict,
    user_preferences: dict
) -> str:
    """
    Transforms structured analytics data into a readable summary
    for the Claude API. This is feature engineering for LLM input.
    
    The quality of AI output is directly proportional to the clarity
    and structure of this function's output.
    """
    prod_label = user_preferences.get('productive_label', 'Productive')
    nec_label = user_preferences.get('necessary_label', 'Necessary')
    unprod_label = user_preferences.get('unproductive_label', 'Unproductive')
    
    # Format category breakdown
    prod = week_breakdown.get('productive', {})
    nec = week_breakdown.get('necessary', {})
    unprod = week_breakdown.get('unproductive', {})
    total_hours = round(week_breakdown.get('total_tracked_minutes', 0) / 60, 1)
    
    # Format habit data
    habit_lines = []
    for habit in habit_data:
        streak = habit.get('current_streak', 0)
        rate = habit.get('completion_rate_30d', 0)
        habit_lines.append(
            f"  - {habit['title']} ({habit['category']}): "
            f"{rate}% last 30 days, {streak}-day current streak"
        )
    habits_text = '\n'.join(habit_lines) if habit_lines else "  No habits tracked this week"
    
    summary = f"""WEEKLY LIFESTYLE DATA SUMMARY

Time Distribution (Total tracked: {total_hours} hours):
  - {prod_label}: {prod.get('minutes', 0)} min ({prod.get('percentage', 0)}%)
  - {nec_label}: {nec.get('minutes', 0)} min ({nec.get('percentage', 0)}%)
  - {unprod_label}: {unprod.get('minutes', 0)} min ({unprod.get('percentage', 0)}%)

Intentionality Score: {trend_data.get('average_intentionality_score', 0)}%
Week Trend: {trend_data.get('trend_direction', 'unknown')}
Best Day: {trend_data.get('best_day', {}).get('date', 'N/A')} ({trend_data.get('best_day', {}).get('score', 0)}% intentional)
Days with tracked data: {trend_data.get('days_with_data', 0)} of 7

Habit Performance:
{habits_text}"""
    
    return summary.strip()
```

**Day 5 — Integration Testing**

Write a complete test file that simulates a full week of data flowing through your entire analytics pipeline. Create fake task data for 7 days. Run it through calculate_category_breakdown, calculate_intentionality_score, calculate_weekly_trend, and prepare_weekly_summary_for_ai. Print every output. Verify it looks exactly like what your Analytics Design Document specified.

This is integration testing — testing the entire data pipeline, not individual functions in isolation. Both types of testing matter in professional data work.

**Resource for Week 5:** "Python for Data Analysis" by Wes McKinney (the creator of pandas) — chapters 5, 7, and 10 cover DataFrames, groupby, and aggregation. pandas documentation at pandas.pydata.org. For testing: pytest documentation (pytest.org) — install pytest and rewrite your tests as proper pytest functions.

**Phase 1 Deliverable:** A complete Supabase schema with RLS and indexes. A SQL query library of 8+ queries saved in Supabase and documented in your Analytics Design Document. An analytics.py module with 5 functions, all tested. Commit everything.

---

# PHASE 2 — THE BACKEND API
## Weeks 6–7 | FastAPI + Figma Wireframes

---

### Significance

The backend is the transport layer — it takes requests from the frontend, runs your analytics functions, queries Supabase, and returns structured responses. For your data career, understanding API design matters because: data engineers build data APIs, data scientists deploy models as APIs, and knowing how data flows between systems is foundational knowledge for any data role.

You will build the data-heavy endpoints yourself. AI scaffolds the boilerplate project structure.

---

### Week 6 — FastAPI Structure and Core Endpoints

**Day 1 — Project Structure (AI builds this scaffold, you read everything)**

Ask Claude: "Create a FastAPI project structure for a lifestyle analytics app. Include: main.py as entry point with CORS configured, a routers/ folder with separate files for tasks.py, habits.py, journal.py, and analytics.py, a services/ folder (my analytics.py goes here), a models/ folder for Pydantic schemas, a core/ folder with database.py (Supabase client) and auth.py (JWT verification), and a .env.example file listing required environment variables. Use FastAPI best practices. Do not write the route logic — just the structure and empty route stubs."

Read every file Claude creates. Understand the import structure. Ask Claude to explain any line you don't understand. This is the one time AI generates the skeleton — because folder structure is configuration, not logic.

**What to understand about CORS:** When your React app running on localhost:5173 calls your FastAPI app on localhost:8000, the browser blocks it by default — this is called the Same-Origin Policy. CORS (Cross-Origin Resource Sharing) is the mechanism that tells the browser "these external domains are allowed to call this API." In main.py you configure which origins are allowed. In production, you'll allow only your Vercel URL. In development, you allow localhost:5173. This is not optional — your app won't work without it.

**Day 2 — Pydantic Models (You write these)**

Pydantic models define the shape of data entering and leaving your API. FastAPI uses them for automatic validation and documentation:

```python
# models/task.py
from pydantic import BaseModel, Field, validator
from datetime import date, datetime
from typing import Optional
from uuid import UUID

VALID_CATEGORIES = {'productive', 'necessary', 'unproductive'}

class TaskCreate(BaseModel):
    title: str = Field(..., min_length=1, max_length=200)
    duration_minutes: int = Field(..., ge=0, le=1440)  # max 24 hours
    category: str
    scheduled_date: date
    
    @validator('category')
    def category_must_be_valid(cls, v):
        if v not in VALID_CATEGORIES:
            raise ValueError(f'category must be one of {VALID_CATEGORIES}')
        return v

class TaskResponse(BaseModel):
    id: UUID
    title: str
    duration_minutes: int
    category: str
    is_completed: bool
    scheduled_date: date
    completed_at: Optional[datetime]
    created_at: datetime
    
    class Config:
        from_attributes = True

class TaskComplete(BaseModel):
    completed_at: datetime = Field(default_factory=datetime.now)
```

Write equivalent models for Habit, HabitLog, JournalEntry, and UserPreferences. These models are your data contracts — they enforce that bad data never reaches your database.

**Days 3–4 — Task and Habit Endpoints (You write these)**

```python
# routers/tasks.py
from fastapi import APIRouter, Depends, HTTPException, Query
from datetime import date
from models.task import TaskCreate, TaskResponse, TaskComplete
from core.auth import get_current_user
from core.database import get_supabase

router = APIRouter(prefix="/tasks", tags=["tasks"])

@router.get("/today", response_model=list[TaskResponse])
async def get_todays_tasks(
    current_user = Depends(get_current_user),
    supabase = Depends(get_supabase)
):
    """Get all tasks scheduled for today."""
    response = supabase.table('tasks')\
        .select('*')\
        .eq('user_id', str(current_user.id))\
        .eq('scheduled_date', date.today().isoformat())\
        .order('created_at')\
        .execute()
    
    return response.data

@router.post("/", response_model=TaskResponse, status_code=201)
async def create_task(
    task: TaskCreate,
    current_user = Depends(get_current_user),
    supabase = Depends(get_supabase)
):
    """Create a new task."""
    task_data = task.dict()
    task_data['user_id'] = str(current_user.id)
    task_data['scheduled_date'] = task_data['scheduled_date'].isoformat()
    
    response = supabase.table('tasks').insert(task_data).execute()
    
    if not response.data:
        raise HTTPException(status_code=500, detail="Failed to create task")
    
    return response.data[0]

@router.patch("/{task_id}/complete", response_model=TaskResponse)
async def complete_task(
    task_id: str,
    payload: TaskComplete,
    current_user = Depends(get_current_user),
    supabase = Depends(get_supabase)
):
    """Mark a task as complete."""
    response = supabase.table('tasks')\
        .update({
            'is_completed': True,
            'completed_at': payload.completed_at.isoformat()
        })\
        .eq('id', task_id)\
        .eq('user_id', str(current_user.id))\
        .execute()
    
    if not response.data:
        raise HTTPException(status_code=404, detail="Task not found")
    
    return response.data[0]

@router.delete("/{task_id}", status_code=204)
async def delete_task(
    task_id: str,
    current_user = Depends(get_current_user),
    supabase = Depends(get_supabase)
):
    """Delete a task."""
    supabase.table('tasks')\
        .delete()\
        .eq('id', task_id)\
        .eq('user_id', str(current_user.id))\
        .execute()
```

After writing each endpoint, test it immediately in Thunder Client. Don't write all endpoints and then test — test each one as you go. A failing test caught immediately is a 5-minute fix. A failing test caught after writing 10 more endpoints is an hour of archaeology.

**Day 5 — Analytics Endpoints (Your Most Important Backend Work)**

```python
# routers/analytics.py
from fastapi import APIRouter, Depends, Query
from datetime import date, timedelta
from core.auth import get_current_user
from core.database import get_supabase
from services.analytics import (
    calculate_category_breakdown,
    calculate_intentionality_score,
    calculate_weekly_trend,
    calculate_habit_streak
)

router = APIRouter(prefix="/analytics", tags=["analytics"])

@router.get("/daily")
async def get_daily_analytics(
    target_date: date = Query(default_factory=date.today),
    current_user = Depends(get_current_user),
    supabase = Depends(get_supabase)
):
    """Daily Vedic category breakdown and intentionality score."""
    response = supabase.table('tasks')\
        .select('category, duration_minutes')\
        .eq('user_id', str(current_user.id))\
        .eq('scheduled_date', target_date.isoformat())\
        .eq('is_completed', True)\
        .execute()
    
    tasks = response.data
    breakdown = calculate_category_breakdown(tasks)
    score = calculate_intentionality_score(tasks)
    
    return {
        "date": target_date.isoformat(),
        "breakdown": breakdown,
        "intentionality_score": score
    }

@router.get("/weekly")
async def get_weekly_analytics(
    week_start: date = Query(
        default_factory=lambda: date.today() - timedelta(days=date.today().weekday())
    ),
    current_user = Depends(get_current_user),
    supabase = Depends(get_supabase)
):
    """Weekly breakdown with trend analysis."""
    week_end = week_start + timedelta(days=6)
    
    # Get all tasks for the week
    response = supabase.table('tasks')\
        .select('category, duration_minutes, scheduled_date')\
        .eq('user_id', str(current_user.id))\
        .gte('scheduled_date', week_start.isoformat())\
        .lte('scheduled_date', week_end.isoformat())\
        .eq('is_completed', True)\
        .execute()
    
    all_tasks = response.data
    
    # Overall week breakdown
    week_breakdown = calculate_category_breakdown(all_tasks)
    
    # Day-by-day breakdown for chart
    daily_data = []
    for i in range(7):
        day = week_start + timedelta(days=i)
        day_tasks = [t for t in all_tasks if t['scheduled_date'] == day.isoformat()]
        day_breakdown = calculate_category_breakdown(day_tasks)
        daily_data.append({
            "date": day.isoformat(),
            "intentionality_score": calculate_intentionality_score(day_tasks),
            "total_tracked_minutes": day_breakdown['total_tracked_minutes'],
            **day_breakdown
        })
    
    trend = calculate_weekly_trend(daily_data)
    
    return {
        "week_start": week_start.isoformat(),
        "week_end": week_end.isoformat(),
        "overall_breakdown": week_breakdown,
        "daily_breakdown": daily_data,
        "trend_analysis": trend
    }
```

This endpoint is where your entire Phase 1 work pays off. The endpoint itself is clean and simple because the heavy lifting happens in analytics.py — which you already built, tested, and understand completely.

**Resource for Week 6:** FastAPI official documentation (fastapi.tiangolo.com) — read the "First Steps", "Path Parameters", "Request Body", "Dependencies", and "Security" sections. These are the only sections you need right now. "FastAPI — Beyond the Basics" by Sebastian Ramirez on YouTube.

---

### Week 7 — Remaining Endpoints + Figma Wireframes

**Days 1–2 — Habit and Journal Endpoints**

Write habit endpoints (create habit, get all habits, toggle today's completion, get habit analytics with streak data) and journal endpoints (get or create today's entry, update entry, get entry by date). Follow the same pattern as your task endpoints — Pydantic model for input validation, Supabase query, analytics function call, structured response.

For the journal endpoint specifically, implement the auto-fill logic on the backend:

```python
@router.get("/journal/today")
async def get_or_create_today_journal(
    current_user = Depends(get_current_user),
    supabase = Depends(get_supabase)
):
    """
    Get today's journal entry, creating it if it doesn't exist.
    Auto-populates time_logs from today's completed tasks.
    """
    today = date.today().isoformat()
    
    # Check if entry exists
    existing = supabase.table('journal_entries')\
        .select('*')\
        .eq('user_id', str(current_user.id))\
        .eq('entry_date', today)\
        .execute()
    
    # Get today's completed tasks for auto-fill
    tasks_response = supabase.table('tasks')\
        .select('id, title, duration_minutes, category, completed_at')\
        .eq('user_id', str(current_user.id))\
        .eq('scheduled_date', today)\
        .eq('is_completed', True)\
        .execute()
    
    auto_fill_logs = [
        {
            "task_id": t['id'],
            "title": t['title'],
            "duration_minutes": t['duration_minutes'],
            "category": t['category'],
            "source": "auto",  # distinguishes from manual entries
            "completed_at": t['completed_at']
        }
        for t in tasks_response.data
    ]
    
    if existing.data:
        entry = existing.data[0]
        # Merge: keep manual entries, refresh auto entries
        manual_logs = [l for l in entry['time_logs'] if l.get('source') == 'manual']
        entry['time_logs'] = auto_fill_logs + manual_logs
        return entry
    else:
        # Create new entry with auto-filled tasks
        new_entry = {
            "user_id": str(current_user.id),
            "entry_date": today,
            "time_logs": auto_fill_logs
        }
        response = supabase.table('journal_entries').insert(new_entry).execute()
        return response.data[0]
```

**Day 3 — Full API Test in Thunder Client**

Test every single endpoint you've built. Create a Thunder Client collection called "Vedic App API". Write one saved request per endpoint. Test: happy path (correct input, expected output), validation errors (wrong category value, negative duration), authentication (remove the auth header and verify you get 401). Save this collection as a JSON file and commit it to GitHub. This is API documentation that any developer could pick up and use.

**Days 4–5 — Figma Wireframes (Design Work Begins Here)**

**Significance of this timing:** You're building Figma wireframes now — at the end of the backend phase and before starting React — because you now know exactly what data is available from your API. You're not designing hypothetically. You're designing with full knowledge of what each endpoint returns. This prevents building a UI that doesn't match what the data can actually support.

**What to design in Figma — one frame per page, medium fidelity:**

Open Figma. Create a new project called "Vedic App — UI Design". Set up your design system first before designing any screens:

Create a "Design System" page. Add a colour palette using your exact hex codes from the Design Brief — create colour styles in Figma for each one. Add text styles — one for each font variant (Cormorant Garant Bold 32px for H1, Cormorant Garant SemiBold 24px for H2, Inter Medium 15px for body, Inter Regular 13px for caption). These become reusable styles you apply consistently across every screen.

**Ask Claude to generate Figma-ready design specifications for each screen:**

"I'm designing a daily planner screen for a Vedic lifestyle tracking app. The aesthetic is yogic + Craft app inspired. The design system uses: background #F5F0E8 (parchment), primary #2D5016 (forest green), accent #D4860A (saffron), text #1C1917 (deep stone). Fonts: Cormorant Garant for headings, Inter for body. The screen shows: today's date in large serif typography at top, a list of task cards (each showing a circular checkbox, task title, duration, and a category colour badge), an 'Add Task' button, and a compact daily summary showing the three Vedic category percentages as a small bar. Give me detailed specifications for layout, spacing, sizing, and colour application that I can implement in Figma."

Use this specification to build your Figma frames. You're not pixel-perfect designing here — you're creating clear enough wireframes that when you sit down to build in React, you have a visual reference that answers every layout question.

Design these screens: Login/Signup, Today's Planner, Habit Tracker, End-of-Day Journal, Analytics Dashboard (Daily, Weekly, and Monthly views as separate frames).

**Resource for Figma:** "Figma for Beginners" playlist by Figma on YouTube (official, 4 videos, covers everything you need). Don't spend more than 2 days on Figma — medium fidelity wireframes, not pixel-perfect mockups.

**Phase 2 Deliverable:** A running FastAPI backend with 15+ endpoints, all tested in a Thunder Client collection committed to GitHub. A Figma file with wireframe designs for all 6 screens. Your FastAPI app runs locally with uvicorn main:app --reload and all endpoints return correct responses.

---

# PHASE 3 — THE REACT FRONTEND
## Weeks 8–9 | Building the Interface

---

### Significance

React is the industry standard for building web UIs. You're learning it because every web startup, every data product's frontend, and every dashboard tool uses component-based UI frameworks. For your data career specifically: building a frontend teaches you how data consumers (the UI) need data structured — this perspective makes you a better data engineer because you understand what downstream systems actually need.

**Who builds what:** AI generates UI components to your specifications. You write all data-fetching logic, state management, and the integration layer. You read and understand every line AI generates before using it.

---

### Week 8 — Project Setup + Core Pages

**Day 1 — Project Initialization (AI assists with setup)**

Ask Claude: "Set up a React + Vite project with Tailwind CSS and React Router v6. Configure Tailwind with these custom colours: [paste your hex codes]. Set up the Supabase client using the @supabase/supabase-js library. Create a protected route component that checks for a Supabase session and redirects to /login if none exists. Create these routes: /login, /signup, /today, /habits, /journal, /analytics. Use environment variables for the Supabase URL and anon key via Vite's import.meta.env."

Read every file. Understand App.jsx — it's your application's entry point and routing configuration. Understand the ProtectedRoute component — it's the auth guard for every logged-in page. Understand tailwind.config.js — your custom colours live here and get compiled into usable CSS classes.

**Day 2 — The API Service Layer (You write this entirely)**

```javascript
// src/services/api.js
import { supabase } from './supabase';

const API_BASE = import.meta.env.VITE_API_URL;

async function apiCall(endpoint, options = {}) {
    const { data: { session } } = await supabase.auth.getSession();
    
    if (!session) {
        throw new Error('Not authenticated');
    }
    
    const response = await fetch(`${API_BASE}${endpoint}`, {
        headers: {
            'Content-Type': 'application/json',
            'Authorization': `Bearer ${session.access_token}`,
            ...options.headers
        },
        ...options
    });
    
    if (!response.ok) {
        const error = await response.json().catch(() => ({}));
        throw new Error(error.detail || `API error: ${response.status}`);
    }
    
    if (response.status === 204) return null;  // No content
    return response.json();
}

export const tasksApi = {
    getToday: () => apiCall('/tasks/today'),
    getByDate: (date) => apiCall(`/tasks/${date}`),
    create: (task) => apiCall('/tasks/', {
        method: 'POST',
        body: JSON.stringify(task)
    }),
    complete: (taskId) => apiCall(`/tasks/${taskId}/complete`, {
        method: 'PATCH',
        body: JSON.stringify({ completed_at: new Date().toISOString() })
    }),
    delete: (taskId) => apiCall(`/tasks/${taskId}`, { method: 'DELETE' })
};

export const analyticsApi = {
    getDaily: (date) => apiCall(`/analytics/daily?target_date=${date}`),
    getWeekly: (weekStart) => apiCall(`/analytics/weekly?week_start=${weekStart}`),
    getMonthly: (month, year) => apiCall(`/analytics/monthly?month=${month}&year=${year}`)
};

export const habitsApi = {
    getAll: () => apiCall('/habits/'),
    create: (habit) => apiCall('/habits/', {
        method: 'POST',
        body: JSON.stringify(habit)
    }),
    toggleToday: (habitId) => apiCall(`/habits/${habitId}/toggle`, {
        method: 'POST'
    }),
    getAnalytics: (habitId) => apiCall(`/habits/${habitId}/analytics`)
};

export const journalApi = {
    getToday: () => apiCall('/journal/today'),
    update: (entry) => apiCall('/journal/today', {
        method: 'PUT',
        body: JSON.stringify(entry)
    }),
    getByDate: (date) => apiCall(`/journal/${date}`)
};

export const aiApi = {
    suggestCategory: (taskTitle) => apiCall('/ai/suggest-category', {
        method: 'POST',
        body: JSON.stringify({ task_title: taskTitle })
    }),
    generateWeeklyReport: () => apiCall('/ai/weekly-report', {
        method: 'POST'
    })
};
```

This file is the single gateway between your React app and your FastAPI backend. Every component imports from this file — never writes a fetch() call directly. This is the separation of concerns principle. If your backend URL changes, you change one line in this file. If your auth mechanism changes, you change one function.

**Days 3–5 — Core Pages (AI generates UI, you wire data)**

For each page, the process is: write the data-fetching useEffect and state logic yourself first (this is your work), then ask Claude to build the visual component to your Figma specification, then wire Claude's component to your data logic.

Today's Planner page — your data logic:

```javascript
// src/pages/TodayPage.jsx (data logic -- you write this)
import { useState, useEffect } from 'react';
import { tasksApi } from '../services/api';

export default function TodayPage() {
    const [tasks, setTasks] = useState([]);
    const [loading, setLoading] = useState(true);
    const [error, setError] = useState(null);
    
    useEffect(() => {
        loadTodaysTasks();
    }, []);
    
    async function loadTodaysTasks() {
        try {
            setLoading(true);
            const data = await tasksApi.getToday();
            setTasks(data);
        } catch (err) {
            setError(err.message);
        } finally {
            setLoading(false);
        }
    }
    
    async function handleCreateTask(taskData) {
        try {
            const newTask = await tasksApi.create(taskData);
            setTasks(prev => [...prev, newTask]);  // Optimistic update
        } catch (err) {
            setError(err.message);
        }
    }
    
    async function handleCompleteTask(taskId) {
        // Optimistic update -- update UI immediately, sync to backend
        setTasks(prev => 
            prev.map(t => t.id === taskId ? { ...t, is_completed: true } : t)
        );
        try {
            await tasksApi.complete(taskId);
        } catch (err) {
            // Rollback on failure
            setTasks(prev =>
                prev.map(t => t.id === taskId ? { ...t, is_completed: false } : t)
            );
            setError('Failed to complete task');
        }
    }
    
    // Pass state and handlers to Claude-generated UI components
    return (
        <TodayPageUI 
            tasks={tasks}
            loading={loading}
            error={error}
            onCreateTask={handleCreateTask}
            onCompleteTask={handleCompleteTask}
        />
    );
}
```

Then ask Claude: "Build the TodayPageUI React component that receives tasks, loading, error, onCreateTask, and onCompleteTask as props. Reference this Figma specification: [describe your Figma design in detail]. Use Tailwind CSS with our custom colour palette. The component should show a loading skeleton when loading is true, an error message when error is set, a list of TaskCard components, and an AddTaskForm at the top."

Read Claude's output line by line. Ask about anything you don't understand. Wire TodayPageUI into your data-logic component.

---

### Week 9 — Journal Auto-Fill + Full App Integration

**Days 1–2 — Journal Auto-Fill Logic (You write this — it's the most important React logic in the project)**

```javascript
// src/pages/JournalPage.jsx
import { useState, useEffect } from 'react';
import { journalApi } from '../services/api';

export default function JournalPage() {
    const [timeLogs, setTimeLogs] = useState([]);
    const [reflection, setReflection] = useState('');
    const [mood, setMood] = useState('');
    const [loading, setLoading] = useState(true);
    const [saving, setSaving] = useState(false);
    
    useEffect(() => {
        loadJournalData();
    }, []);
    
    async function loadJournalData() {
        try {
            setLoading(true);
            // This endpoint auto-fills from completed tasks on the backend
            const entry = await journalApi.getToday();
            
            setTimeLogs(entry.time_logs || []);
            setReflection(entry.reflection_text || '');
            setMood(entry.mood || '');
        } catch (err) {
            console.error('Failed to load journal:', err);
        } finally {
            setLoading(false);
        }
    }
    
    function handleAddManualEntry(entry) {
        const manualEntry = { ...entry, source: 'manual', id: crypto.randomUUID() };
        setTimeLogs(prev => [...prev, manualEntry]);
    }
    
    function handleRemoveManualEntry(entryId) {
        // Users can only remove manual entries -- auto entries are read-only
        setTimeLogs(prev => prev.filter(log => 
            !(log.id === entryId && log.source === 'manual')
        ));
    }
    
    async function handleSave() {
        try {
            setSaving(true);
            await journalApi.update({
                time_logs: timeLogs,
                reflection_text: reflection,
                mood: mood
            });
        } catch (err) {
            console.error('Failed to save journal:', err);
        } finally {
            setSaving(false);
        }
    }
    
    // Separate auto-filled and manual entries for display
    const autoLogs = timeLogs.filter(log => log.source === 'auto');
    const manualLogs = timeLogs.filter(log => log.source === 'manual');
    
    return (
        <JournalPageUI
            autoLogs={autoLogs}
            manualLogs={manualLogs}
            reflection={reflection}
            mood={mood}
            loading={loading}
            saving={saving}
            onReflectionChange={setReflection}
            onMoodChange={setMood}
            onAddManualEntry={handleAddManualEntry}
            onRemoveManualEntry={handleRemoveManualEntry}
            onSave={handleSave}
        />
    );
}
```

**Days 3–5 — Auth Pages + Full App Wiring**

Ask Claude to build Login and Signup pages using Supabase Auth. Provide the specification: "Build a Login page component that uses supabase.auth.signInWithPassword(). On success, navigate to /today. On failure, show the error message inline below the form. Style with our yogic colour palette — the page should feel calm and welcoming, like opening a journal. Use Cormorant Garant for the app name/heading."

Then go through every page and verify the complete user flow: signup → login → create tasks → complete tasks → open journal (auto-filled) → view analytics. Fix every broken link in this chain.

**Phase 3 Deliverable:** A fully functional React frontend with all 6 pages, connected to your FastAPI backend via the API service layer, deployed on Vercel. The complete user flow works end to end. Auth persists across page refreshes.

---

# PHASE 4 — ANALYTICS DASHBOARD
## Week 10 | Your Showcase Feature

---

### Significance

The analytics dashboard is the feature that makes this app worth using and the feature that demonstrates your data thinking most clearly. It's where SQL queries you wrote in Week 4, Python functions from Week 5, and API endpoints from Week 7 all become visible to the user. Every decision you made in Phase 1 is now a pixel on the screen.

**Who builds what:** You define what metrics to show and why. AI generates chart components to your specifications. You write data-fetching and connect real backend data.

---

### What to Build and Why Each View Matters

**Daily View — The Mirror**
A pie or donut chart showing today's three-category breakdown. A large intentionality score number (0–100) with a label that changes based on the score range — "Deeply Intentional" for 80+, "Balanced" for 60–79, "Room to Grow" for below 60. A list of today's tracked tasks with their categories. This view answers: how was today?

**Weekly View — The Pattern**
A stacked bar chart with 7 bars (one per day), each bar segmented by category colour. A trend card showing best day, average score, and whether the week improved or declined. A week-over-week comparison — is this week more intentional than last week? This view answers: what patterns is my life building?

**Monthly View — The Calendar Heatmap**
A calendar grid for the current month. Each day cell coloured by intentionality score — parchment (no data), light green (low score), deep forest green (high score). Clicking a day shows that day's breakdown. This is the most visually distinctive feature of your app and the one users will find most compelling.

---

### Implementation

**Day 1 — Install and Learn Recharts**

```bash
npm install recharts
```

Read the Recharts documentation for exactly these components: PieChart/Pie, BarChart/Bar, ResponsiveContainer, Tooltip, and Legend. Spend 2 hours. Build a standalone test component with fake data for each chart type before integrating real data. Understanding the data format each chart expects prevents hours of confusion later.

**Days 2–3 — Daily and Weekly Analytics Pages**

Ask Claude to build the DailyAnalyticsView component to your Figma specification. Provide: "A daily analytics view with a donut chart showing three segments in these colours: productive=#2D5016, necessary=#D4860A, unproductive=#8C7355. Below the chart, a large intentionality score number in Cormorant Garant, a descriptive label, and a task list. The component receives dailyData as a prop with this exact shape: [show the JSON your API returns]."

Wire the component: write the useEffect that calls analyticsApi.getDaily() and passes the result as a prop to the component. This wiring is your work — not AI's.

**Day 4 — Monthly Calendar Heatmap**

The calendar heatmap is worth spending a full day on because it's your most visually impressive feature.

Ask Claude: "Build a CalendarHeatmap React component. It receives an array of objects with 'date' (ISO string) and 'intentionality_score' (0–100) as props. Render a calendar grid for the given month — 7 columns (Mon-Sun), rows for each week. Each day cell is a square, coloured by score: no data = #F5F0E8, score 1–40 = #C8D9B8, score 41–70 = #6B9E52, score 71–100 = #2D5016. Add a Tooltip component that shows the score and date on hover. Cells for future dates are greyed out. Clicking a past day calls an onDayClick callback."

Read the component. Wire it to analyticsApi.getMonthly(). This is the screen you'll use as the hero image in your README and LinkedIn post.

**Day 5 — Real Data Testing**

Enter 2 full weeks of real personal data — your actual tasks from yesterday and today, your actual habits. Then open the analytics dashboard and see your real life reflected in data. This is also when you find the bugs that only real data reveals. Fix them. The gap between fake test data and real user data is where most analytics bugs live.

**Phase 4 Deliverable:** A complete three-view analytics dashboard powered by real data from your backend. Take a screenshot of the monthly heatmap — this is your project's hero image.

---

# PHASE 5 — AI INTEGRATION
## Week 11 | The Intelligent Layer

---

### Significance

AI integration is increasingly a required skill in data roles. Machine learning engineers serve models via APIs. Data scientists integrate LLM capabilities into data products. Understanding how to structure data for LLM consumption, write effective prompts, and handle AI responses is directly career-relevant. This is not a bonus feature — it is a demonstration of a skill that will be on job descriptions within 2 years.

**Who builds what:** You write every prompt and all data preparation. You own the API integration layer. AI helps with boilerplate HTTP client setup only.

---

### Day 1 — Claude API Setup

Get your API key from console.anthropic.com. Create services/ai_service.py:

```python
# services/ai_service.py
import anthropic
import json
from core.config import settings

client = anthropic.Anthropic(api_key=settings.ANTHROPIC_API_KEY)

async def call_claude(
    system_prompt: str,
    user_message: str,
    max_tokens: int = 500,
    expect_json: bool = False
) -> str | dict:
    """
    Base function for all Claude API calls.
    
    Args:
        system_prompt: Instructions for Claude's behaviour
        user_message: The actual data or question to process
        max_tokens: Maximum response length
        expect_json: If True, parse and return response as dict
    
    Returns:
        String response or parsed dict if expect_json=True
    """
    message = client.messages.create(
        model="claude-sonnet-4-6",
        max_tokens=max_tokens,
        system=system_prompt,
        messages=[{"role": "user", "content": user_message}]
    )
    
    response_text = message.content[0].text
    
    if expect_json:
        try:
            return json.loads(response_text)
        except json.JSONDecodeError:
            # Fallback: extract JSON if Claude added surrounding text
            import re
            json_match = re.search(r'\{.*\}', response_text, re.DOTALL)
            if json_match:
                return json.loads(json_match.group())
            raise ValueError(f"Could not parse JSON from: {response_text}")
    
    return response_text
```

---

### Day 2 — Smart Category Suggestion

**Write this prompt yourself — iterate at least 5 times:**

```python
CATEGORY_SUGGESTION_PROMPT = """
You are a classifier for a lifestyle tracking app built on Vedic principles.

The three categories are:

PRODUCTIVE — Activities that create direct value, develop meaningful skills, 
or serve the user's deeper purpose. This includes: deep work, studying, 
creative projects, meditation, intentional exercise, reading for growth, 
meaningful conversations, prayer, learning.

NECESSARY — Essential maintenance activities required for sustainable life, 
but not directly value-creating. This includes: eating, sleeping, commuting, 
hygiene, routine chores, medical appointments, administrative tasks, 
essential errands, cooking.

UNPRODUCTIVE — Time spent without clear value or necessity. This includes: 
mindless social media scrolling, excessive passive entertainment, gossip, 
unnecessary meetings, procrastination activities.

IMPORTANT: When in doubt between productive and necessary, choose necessary.
When in doubt between necessary and unproductive, choose necessary.
Only mark as unproductive when the activity is clearly without value.

Respond with ONLY valid JSON, no other text:
{"category": "productive|necessary|unproductive", "confidence": "high|medium|low"}
"""

async def suggest_task_category(task_title: str) -> dict:
    """
    Suggests a Vedic category for a task based on its title.
    Used for real-time suggestion as users type.
    """
    result = await call_claude(
        system_prompt=CATEGORY_SUGGESTION_PROMPT,
        user_message=f'Task: "{task_title}"',
        max_tokens=60,
        expect_json=True
    )
    return result
```

Test this function with 20 different task titles. For every one it gets wrong, examine your prompt. Add examples to the prompt. Iterate until it's right at least 18 out of 20. This iterative prompt refinement is prompt engineering as a data discipline.

---

### Day 3 — Weekly Report System Prompt

This prompt is the most important creative work in the entire project. Spend a full day on it:

```python
WEEKLY_REPORT_PROMPT = """
You are a Vedic lifestyle guide — not a wellness coach, not a productivity 
consultant. You understand that in the Vedic tradition, time is sacred and 
how we spend our hours is how we spend our lives.

You receive structured data about a person's week: how their time distributed 
across productive, necessary, and unproductive activities, how their habits 
performed, and what patterns emerged across the days.

Your weekly reflection follows these principles:
1. Reference actual numbers — never be vague
2. Acknowledge both the light and the shadow without judgment
3. Offer exactly one suggestion — an invitation, never a command
4. Connect the data to something deeper than productivity
5. Write as a wise elder who has lived intentionally, not a corporate app

Style requirements:
- Three paragraphs exactly
- 120 to 150 words total
- First paragraph: what the numbers reveal
- Second paragraph: the one pattern that stands out
- Third paragraph: one gentle invitation for next week
- Never use: "mindfulness", "optimize", "hustle", "crush it", "productivity hack"
- Tone: warm, grounded, honest, specific
"""

async def generate_weekly_report(weekly_summary: str) -> str:
    """
    Generates a personalised weekly lifestyle reflection.
    
    Args:
        weekly_summary: Output of prepare_weekly_summary_for_ai()
    
    Returns:
        A 120-150 word personalised reflection
    """
    return await call_claude(
        system_prompt=WEEKLY_REPORT_PROMPT,
        user_message=weekly_summary,
        max_tokens=300
    )
```

---

### Days 4–5 — AI Endpoints + Frontend Integration

Build the FastAPI endpoints:

```python
# routers/ai.py
@router.post("/ai/suggest-category")
async def suggest_category(
    payload: CategorySuggestionRequest,
    current_user = Depends(get_current_user)
):
    result = await suggest_task_category(payload.task_title)
    return result

@router.post("/ai/weekly-report")  
async def generate_report(
    current_user = Depends(get_current_user),
    supabase = Depends(get_supabase)
):
    # Gather week data, prepare summary, call Claude
    # [full implementation using your analytics functions]
    pass
```

**Frontend AI features (AI generates the components, you wire them):**

For category suggestion: Ask Claude to build a CategorySuggestionBadge component that appears below the task title input field after 700ms of typing inactivity (debouncing). It shows a badge with the suggested category and confidence, plus an "Accept" button that pre-fills the category selector. This is a UX pattern called debouncing — it prevents an API call on every keystroke.

For weekly report: Ask Claude to build a WeeklyReport modal with a "Generate This Week's Report" button, a loading state showing "Reflecting on your week..." while the API call runs, and the generated text displayed in large Cormorant Garant typography on a warm parchment background.

**Phase 5 Deliverable:** Two AI features working in the live app. Category suggestions feel accurate and instant. Weekly report feels personal and wise, not generic.

---

# PHASE 6 — DESIGN POLISH + LAUNCH
## Weeks 12–13 | Making It Worthy of Being Seen

---

### Week 12 — Full Design Polish

**Significance:** Design polish is the difference between "a project I built" and "a product I made." The same functionality presented beautifully gets taken more seriously, used more consistently, and remembered more vividly. This week is not superficial — it is the professional finishing that makes everything you built in the previous 11 weeks worth showing.

**Day 1 — Typography audit.**
Go through every screen. Every heading should be Cormorant Garant. Every body text should be Inter. Open your Tailwind config and ensure every font is applied via your CSS classes — never hardcoded anywhere else. Check font sizes follow a consistent scale. Check line heights are generous — text that breathes reads better and feels calmer.

**Day 2 — Colour and spacing audit.**
Every background should use your parchment colour. Every primary action (buttons, links) should use forest green. Every accent (category badges, scores) should use saffron. Spacing should be consistent — 4px base unit, everything in multiples of 4. No element should feel randomly placed. This is called a "spacing rhythm" and it's what makes designs feel intentional versus accidental.

**Day 3 — Micro-interactions (AI helps here).**

Ask Claude to add Tailwind transition classes to create these specific animations: Task card slides and fades out smoothly when marked complete (transition-all duration-300 ease-out). The analytics donut chart animates in on page load. The category suggestion badge slides up from below the input. The weekly report text fades in paragraph by paragraph. These 10-line additions make the app feel alive, not static.

**Day 4 — Empty states and error states.**

Write the copy for every empty state yourself — in your app's voice. The Planner with no tasks: "Your day is unwritten. Begin with intention." The Habits page with no habits: "A life of intention begins with a single practice. Add your first habit." The Analytics page with no data yet: "Your story begins today. Every task you track becomes a mirror of how you lived." These copy decisions reflect your brand more than any colour palette.

**Day 5 — Mobile responsiveness.**

Open Chrome DevTools. Set the viewport to 375px (iPhone SE — the smallest common screen size). Go through every page. Fix every layout that breaks. Your Tailwind responsive prefixes (sm:, md:, lg:) handle most of it — the work is identifying what breaks and applying the right classes.

---

### Week 13 — Documentation, Deployment, and Launch

**Day 1 — README.md (You write, Claude edits)**

Structure:

Opening line — one compelling sentence about what the app does. Not "a habit tracker." Something like: "A lifestyle analytics app built on the Vedic principle that not all time is equal — because knowing you were busy is not the same as knowing you were alive."

GIF or screen recording — record a 60-second demo using Loom. Show the full flow: add tasks with category suggestions, complete them, open the journal (auto-filled), view the analytics heatmap, generate the weekly AI report.

Tech stack section with a brief explanation of why each technology was chosen.

Features section.

Local setup instructions — step by step, assuming the reader has never heard of Supabase or FastAPI.

Screenshots of every major screen.

After writing your draft, ask Claude: "Edit this README to be more compelling without making it sound corporate or AI-written. Keep my voice and my specific language. Make it more direct and confident."

**Day 2 — Google Cloud Run Deployment (Backend)**

This is where your GCP credits become valuable:

```bash
# Install Google Cloud CLI
# Authenticate: gcloud auth login
# Set project: gcloud config set project your-project-id

# Create a Dockerfile for your FastAPI app
# (Ask Claude to generate this -- it's configuration)

# Build and deploy to Cloud Run
gcloud run deploy vedic-app-backend \
  --source . \
  --region asia-south1 \
  --allow-unauthenticated \
  --set-env-vars "SUPABASE_URL=your-url,ANTHROPIC_API_KEY=your-key"
```

Cloud Run automatically scales to zero when not in use — you pay only for actual requests. With your ₹28,444 credits, your backend is effectively free for the duration of this project and well beyond.

**Day 3 — Vercel Deployment (Frontend)**

Connect your GitHub repo to Vercel. Set environment variables: VITE_API_URL (your Cloud Run URL), VITE_SUPABASE_URL, VITE_SUPABASE_ANON_KEY. Deploy. Test the live URL as a real user — go through the complete flow on your phone, not just your laptop. Fix anything that feels broken in the real deployment.

**Day 4 — Project Case Study**

Write this 400-word case study in Notion first, then adapt it for LinkedIn:

*Problem* — 2 sentences. What specific gap in existing tools does this fill?
*The Vedic Insight* — 2 sentences. Why the three-category framework transforms the problem.
*Technical Architecture* — 3 sentences. What you built and how the pieces connect.
*Data Engineering Work* — 2 sentences. The SQL query library, the Python analytics engine, the database schema.
*AI Integration* — 1 sentence. What you used AI for and how you approached prompt engineering.
*What I Learned* — 2 sentences. The most technically surprising challenge and how you solved it.
*What I'd Do Differently* — 1 sentence. This shows intellectual honesty and growth mindset.

**Day 5 — Share It**

Post on LinkedIn. Pin the GitHub repo. Share the live URL. This is not optional vanity — it is how technical reputation is built before you have a job title. The post should include: one screenshot (the monthly heatmap), your case study as the text, the live URL, and relevant hashtags (#Python #DataEngineering #SQL #React #FastAPI #BuildInPublic).

**Phase 6 Deliverable:** A live, polished, deployed web application. A professional README with screen recording. A published case study. A clean GitHub repo with 13 weeks of commit history.

---

# THE MASTER SUMMARY TABLE

| Week | Phase | Primary Focus | Who Codes | Key Deliverable |
|---|---|---|---|---|
| 1 | 0 | PRD + Data Dictionary + Design Brief | You (writing) | 3 documents in Notion |
| 2 | 0 | Architecture Diagram + Environment Setup | You (setup) | GitHub repo + configured VS Code + Supabase |
| 3 | 1 | Relational DB design + Schema + RLS + Indexes | You | Complete Supabase schema |
| 4 | 1 | SQL analytics query library (8+ queries) | You | Documented query library |
| 5 | 1 | Python analytics engine (analytics.py) | You | Tested analytics.py module |
| 6 | 2 | FastAPI structure + Task/Habit endpoints | Scaffold: AI. Logic: You | 10+ working API endpoints |
| 7 | 2 | Analytics endpoints + Figma wireframes | Endpoints: You. Figma: AI-assisted | Analytics API + 6 Figma screens |
| 8 | 3 | React setup + API service layer + core pages | UI: AI. Data logic: You | Auth + Planner + Habits pages live on Vercel |
| 9 | 3 | Journal auto-fill + full app integration | Auto-fill logic: You. UI: AI | Complete working app, full user flow |
| 10 | 4 | Analytics dashboard (daily/weekly/monthly) | Charts: AI. Data wiring: You | Full analytics dashboard with real data |
| 11 | 5 | Claude API integration + prompt engineering | Prompts: You. Boilerplate: AI | Category suggestion + weekly report live |
| 12 | 6 | Full design polish + micro-interactions | Collaborative with AI | Every screen matches design brief |
| 13 | 6 | README + GCP deployment + case study + launch | You | Live app + published case study |

---

# THE NON-NEGOTIABLE RULES

**Commit to GitHub every day you work.** No exceptions. Your commit history is your proof of work and your work diary. Write meaningful messages: "feat: add intentionality score calculation with edge case handling for zero-duration days" — not "update".

**Update your Sprint Log every Sunday.** What you planned, what you actually built, what blocked you, what you learned. 10 minutes every Sunday. In Week 13 your case study writes itself from this log.

**Use the app every day from Week 8.** Track your actual tasks. Log your actual habits. Read your actual analytics. The bugs you find as a real user are more valuable than any test you could write.

**Never let a week pass without a concrete deliverable.** A feature that is 90% complete and not working is worth less than a feature that is 60% complete and fully working. Finish things.

**The 20-minute rule for being stuck.** Spend 20 minutes genuinely attempting to solve a problem yourself before asking anyone — Claude, Google, Stack Overflow. Those 20 minutes of struggle are where most of your learning happens. After 20 minutes, ask for help without guilt.

---

# THE CAREER CONNECTION — WHAT THIS PROJECT PROVES

When you finish this project and walk into an interview or send a portfolio link, here is exactly what you have demonstrated:

**Data Engineering:** You designed a relational database schema from scratch, implemented Row Level Security, created performance indexes, and built a Python data transformation pipeline that processes raw user behaviour into structured analytical outputs.

**Data Analysis:** You wrote a library of 8+ analytical SQL queries including window functions, CTEs, conditional aggregation, and date arithmetic. You defined metrics before computing them. You built a metrics catalogue and documented every analytical decision.

**Data Science:** You integrated an LLM API, engineered prompts that produce high-quality structured and unstructured outputs, and built a data preparation pipeline that transforms raw user data into feature-rich context for AI reasoning.

**Software Engineering:** You built a full-stack application with a FastAPI backend, React frontend, PostgreSQL database, and cloud deployment on GCP — using industry-standard tools and practices including auth, RLS, environment variables, and API versioning.

**Professional Maturity:** You produced a PRD, a Data Dictionary, an Analytics Design Document, and a Sprint Log — the same documents used on real data teams at real companies.

That is not a student project. That is a professional portfolio.

**Start today. Open Notion. Write your Problem Statement.**
