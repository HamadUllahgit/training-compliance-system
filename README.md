# Training Compliance Management System

A SharePoint + Power Automate + Power BI solution for tracking mandatory training compliance across multiple care homes.

## The Problem

A UK care home consultancy needed to track training compliance for hundreds of employees across 6 locations. Each employee had 35-40 mandatory trainings with different renewal cycles (annual, biannual, triannual).

The challenges:

- **No visibility** into who was overdue or upcoming
- **Manual tracking** via spreadsheets was failing
- **Managers couldn't see** their team's compliance status
- **No automated reminders** meant trainings expired without notice
- **Management had no dashboard** for organization-wide compliance

## The Solution

Built an end-to-end compliance tracking system using Microsoft 365 Business Basic (no premium licenses needed).

### System Components

| Component | Purpose |
|-----------|---------|
| SharePoint Lists | Store care homes, staff, modules, training records |
| Power Automate | Daily automated notifications for overdue/upcoming |
| Power BI Dashboard | Real-time compliance metrics with drill-down |
| Row Level Security | Managers only see their own team's data |

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    SharePoint Online                         │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  ┌──────────────┐     ┌──────────────┐     ┌──────────────┐ │
│  │  Care Homes  │────▶│    Staff     │────▶│   Training   │ │
│  │    List      │     │    List      │     │    Matrix    │ │
│  └──────────────┘     └──────────────┘     └──────────────┘ │
│         │                                         │          │
│         │                    ┌────────────────────┘          │
│         │                    ▼                               │
│  ┌──────────────┐     ┌──────────────┐                      │
│  │   Modules    │────▶│  Calculated  │                      │
│  │    List      │     │   Columns    │                      │
│  └──────────────┘     └──────────────┘                      │
│                              │                               │
│                              ▼                               │
│                       ┌──────────────┐                      │
│                       │    Status    │                      │
│                       │ Green/Amber/ │                      │
│                       │     Red      │                      │
│                       └──────────────┘                      │
│                                                              │
├─────────────────────────────────────────────────────────────┤
│                    Power Automate                            │
│                                                              │
│  Daily Scheduled Flow:                                       │
│  ├─▶ Check for Amber (≤30 days) → Email Employee + Manager  │
│  ├─▶ Check for Red (Overdue) → Email Employee + Manager     │
│  └─▶ Monthly → Excel Report to Management                   │
│                                                              │
├─────────────────────────────────────────────────────────────┤
│                      Power BI                                │
│                                                              │
│  ├─▶ Compliance Dashboard                                   │
│  ├─▶ Overdue/Upcoming by Care Home                          │
│  ├─▶ Overdue/Upcoming by Manager                            │
│  └─▶ Row Level Security (Managers see own data only)        │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

## Data Model

### Lists Structure

**Care Homes**
- Care Home Name
- Manager (Person)
- Manager Email

**Staff**
- Staff Name (Person)
- Staff Email
- Job Title
- Care Home (Lookup)
- Manager (Lookup)

**Modules**
- Module Name
- Renewal Cycle (Annual/Biannual/Triannual)
- Care Certificate Standards

**Training Matrix** (Main tracking list)
- Staff (Lookup)
- Care Home (Lookup)
- Manager (Lookup)
- Module (Lookup)
- Completion Date
- Renewal Date (Calculated)
- Days to Renewal (Calculated)
- Status (Calculated: Green/Amber/Red)
- Last Amber Notified
- Last Red Notified

### Calculated Columns

```
Renewal Date = Completion Date + Renewal Cycle Period

Days to Renewal = Renewal Date - Today

Status = 
  IF Days to Renewal < 0 → Red (Overdue)
  IF Days to Renewal ≤ 30 → Amber (Upcoming)
  ELSE → Green (Compliant)
```

## Automation Logic

### Daily Notification Flow

```
Trigger: Daily at 7:00 AM

For each Training Matrix item:
│
├─▶ IF Status = Amber AND Last Amber Notified ≠ Today
│   ├─▶ Send email to Employee
│   │   "Your training [Module] is due in [Days] days"
│   ├─▶ CC Manager
│   └─▶ Update Last Amber Notified = Today
│
└─▶ IF Status = Red AND Last Red Notified ≠ Today
    ├─▶ Send email to Employee
    │   "Your training [Module] is OVERDUE"
    ├─▶ CC Manager
    └─▶ Update Last Red Notified = Today
```

### Monthly Management Report

```
Trigger: 1st of each month

Actions:
├─▶ Query all Amber and Red items
├─▶ Generate Excel file with full details
└─▶ Email to Management team
```

## Security Implementation

### SharePoint Filtered Views

Each manager sees only their team's data through pre-built views:

| View Name | Filter |
|-----------|--------|
| My Home - Training Matrix | Manager = [Me] |
| My Home - Due Soon | Manager = [Me] AND Status = Amber |
| My Home - Overdue | Manager = [Me] AND Status = Red |

### Power BI Row Level Security

```dax
[Manager Email] = USERPRINCIPALNAME()
```

Managers only see their care home's data in the dashboard.

## Results

| Metric | Before | After |
|--------|--------|-------|
| Compliance visibility | None | Real-time |
| Overdue notifications | Manual/missed | Automated daily |
| Time to check compliance | Hours | Seconds |
| Management reporting | Manual Excel | Automated monthly |

### Live Metrics (at deployment)

- **4,100+** training records tracked
- **118** upcoming trainings identified
- **160** overdue trainings flagged
- **93.22%** overall compliance rate
- **6** care homes consolidated

## Key Features

### For Employees
- Personal email notifications for upcoming/overdue trainings
- Clear status indicators (Green/Amber/Red)

### For Managers
- Filtered view showing only their team
- Dashboard with team compliance metrics
- CC'd on all employee notifications

### For Management
- Organization-wide compliance dashboard
- Monthly Excel reports
- Drill-down by care home and manager
- Historical trend tracking

## Tech Stack

- SharePoint Online (Microsoft Lists)
- Power Automate (Standard connectors only)
- Power BI (Pro license for RLS)
- Microsoft 365 Business Basic compatible

## Deliverables

```
/lists
  care-homes.csv          → Import template
  staff.csv               → Import template
  modules.csv             → Pre-loaded training modules
  training-matrix.csv     → Import template

/automation
  daily-notification-flow.md    → Flow documentation
  monthly-report-flow.md        → Flow documentation

/power-bi
  compliance-dashboard.md       → Dashboard documentation

/docs
  user-guide.pdf          → End user documentation
  admin-guide.pdf         → Administration guide
```

## Lessons Learned

1. **Calculated columns have limits** - SharePoint calculated columns can't reference Today() reliably. Used Power Automate to update status instead.

2. **Minimize flow runs** - Business Basic has API limits. Batched operations and used "Last Notified" timestamps to avoid duplicate emails.

3. **RLS in both places** - Applied row level security in both SharePoint (views) and Power BI (DAX) for defense in depth.

4. **Templates save onboarding** - CSV import templates meant the client could add new staff and trainings without calling me.

---

## About Me

I'm Hamad, a Microsoft 365 & Power Platform consultant specializing in SharePoint solutions, Power Automate workflows, and Power BI dashboards.

- 🌐 [hamad365.com](https://hamad365.com)
- 💼 [Upwork](https://www.upwork.com/freelancers/~01f28bdcd32df9fe01)
- 📧 h@hamad365.com

---

*Note: Client details have been anonymized. This case study documents my approach and technical solutions without exposing proprietary information.*
