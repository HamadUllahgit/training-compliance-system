# Power BI Dashboard Documentation

## Overview

Real-time compliance dashboard showing training status across all care homes with manager-level filtering through Row Level Security.

## Data Source

Connected directly to SharePoint Online lists using the SharePoint Online connector.

### Tables Imported

| Table | Purpose |
|-------|---------|
| Training Matrix | Main fact table with all training records |
| Care Homes | Dimension table for locations |
| Staff | Dimension table for employees |
| Modules | Dimension table for training courses |

## Data Model

```
Care Homes (1) ──────── (Many) Staff
     │                         │
     │                         │
     └───────── Training Matrix ─────────┘
                      │
                      │
               Modules (1) ──── (Many)
```

### Relationships

- Care Homes → Training Matrix (1:Many on CareHomeID)
- Staff → Training Matrix (1:Many on StaffID)
- Modules → Training Matrix (1:Many on ModuleID)

## Calculated Columns

### Status Color

```dax
StatusColor = 
SWITCH(
    'Training Matrix'[Status],
    "Green", "#28a745",
    "Amber", "#ffc107", 
    "Red", "#dc3545",
    "#6c757d"
)
```

### Days Category

```dax
DaysCategory = 
SWITCH(
    TRUE(),
    'Training Matrix'[DaysToRenewal] < 0, "Overdue",
    'Training Matrix'[DaysToRenewal] <= 30, "Due Soon",
    'Training Matrix'[DaysToRenewal] <= 90, "Upcoming",
    "Compliant"
)
```

## Measures

### Total Trainings

```dax
Total Trainings = COUNTROWS('Training Matrix')
```

### Total Overdue

```dax
Total Overdue = 
CALCULATE(
    COUNTROWS('Training Matrix'),
    'Training Matrix'[Status] = "Red"
)
```

### Total Upcoming

```dax
Total Upcoming = 
CALCULATE(
    COUNTROWS('Training Matrix'),
    'Training Matrix'[Status] = "Amber"
)
```

### Total Compliant

```dax
Total Compliant = 
CALCULATE(
    COUNTROWS('Training Matrix'),
    'Training Matrix'[Status] = "Green"
)
```

### Compliance Percentage

```dax
Compliance % = 
DIVIDE(
    [Total Compliant],
    [Total Trainings],
    0
) * 100
```

### Overdue by Manager

```dax
Manager Overdue = 
CALCULATE(
    [Total Overdue],
    ALLEXCEPT('Training Matrix', 'Training Matrix'[ManagerName])
)
```

## Dashboard Pages

### Page 1: Executive Summary

**Visuals:**

1. **KPI Cards** (Top row)
   - Total Upcoming (Amber background)
   - Total Overdue (Red background)
   - Total Courses Valid (Purple background)
   - Compliance % (Green background)

2. **Bar Chart: Overdue/Upcoming by Care Home**
   - Axis: Care Home Name
   - Values: Total Overdue, Total Upcoming
   - Stacked horizontal bars

3. **Bar Chart: Overdue/Upcoming by Manager**
   - Axis: Manager Name
   - Values: Total Overdue, Total Upcoming
   - Stacked horizontal bars

4. **Table: Training Details**
   - Columns: Care Home, Manager, Employee, Module, Status, Days to Renewal
   - Conditional formatting on Status column
   - Sortable by any column

### Page 2: Manager Drill-Down

**Visuals:**

1. **Slicer: Care Home**
2. **Slicer: Manager**
3. **Slicer: Status**

4. **Detailed Table**
   - All training records for selected filters
   - Export to Excel enabled

5. **Trend Chart**
   - Compliance % over time (if historical data available)

## Row Level Security

### Role: Manager

```dax
[ManagerEmail] = USERPRINCIPALNAME()
```

### Implementation

1. Go to Modeling → Manage Roles
2. Create role "Manager"
3. Add DAX filter on Training Matrix table
4. Assign users to role in Power BI Service

### Testing RLS

1. Modeling → View as Roles
2. Select "Manager" role
3. Enter test user email
4. Verify only their data appears

## Refresh Schedule

- **Frequency:** Daily
- **Time:** 6:00 AM (before notification flow runs)
- **Gateway:** Not required (cloud-to-cloud)

## Sharing

### For Managers

1. Publish to Power BI Service
2. Create App workspace
3. Add managers as Viewers
4. RLS automatically filters their view

### For Management

1. Same workspace
2. Add as Admin or Member (bypasses RLS)
3. Full visibility of all data

## Conditional Formatting Rules

### Status Column

| Value | Background | Font Color |
|-------|------------|------------|
| Green | #28a745 | White |
| Amber | #ffc107 | Black |
| Red | #dc3545 | White |

### Days to Renewal Column

| Condition | Background |
|-----------|------------|
| < 0 | Red gradient |
| 0-30 | Amber gradient |
| > 30 | Green gradient |

## Export Options

- PDF export enabled for Management
- Excel export enabled for detailed analysis
- CSV export disabled (data protection)
