# Power Automate Flows Documentation

## Flow 1: Daily Training Notifications

### Overview

Scheduled flow that runs daily to send reminder emails to employees with upcoming or overdue trainings.

### Trigger

```
Recurrence
├─▶ Frequency: Day
├─▶ Interval: 1
└─▶ Start time: 07:00 AM
```

### Logic

```
Get items from Training Matrix
├─▶ Filter: Status ne 'Green'
│
For each item:
│
├─▶ Condition: Status = 'Amber'
│   │
│   └─▶ Condition: Last Amber Notified ≠ Today
│       │
│       ├─▶ YES:
│       │   ├─▶ Send Email (V2)
│       │   │   To: Staff Email
│       │   │   CC: Manager Email
│       │   │   Subject: Training Due Soon: [Module Name]
│       │   │   Body: (HTML template below)
│       │   │
│       │   └─▶ Update item
│       │       Last Amber Notified = utcNow()
│       │
│       └─▶ NO: Skip
│
└─▶ Condition: Status = 'Red'
    │
    └─▶ Condition: Last Red Notified ≠ Today
        │
        ├─▶ YES:
        │   ├─▶ Send Email (V2)
        │   │   To: Staff Email
        │   │   CC: Manager Email
        │   │   Subject: OVERDUE Training: [Module Name]
        │   │   Body: (HTML template below)
        │   │
        │   └─▶ Update item
        │       Last Red Notified = utcNow()
        │
        └─▶ NO: Skip
```

### Email Templates

#### Amber (Upcoming) Email

```html
<p>Hi,</p>

<p>The following training is <strong>due soon</strong>:</p>

<table border="1" cellpadding="8" style="border-collapse: collapse;">
  <tr style="background-color: #FFA500; color: white;">
    <th>Module</th>
    <th>Renewal Date</th>
    <th>Days Remaining</th>
  </tr>
  <tr>
    <td>@{items('Apply_to_each')?['Module']?['Value']}</td>
    <td>@{items('Apply_to_each')?['RenewalDate']}</td>
    <td>@{items('Apply_to_each')?['DaysToRenewal']}</td>
  </tr>
</table>

<p>Please complete this training before the renewal date.</p>

<p>Regards,<br>Training Compliance</p>
```

#### Red (Overdue) Email

```html
<p>Hi,</p>

<p>The following training is <strong style="color: red;">OVERDUE</strong>:</p>

<table border="1" cellpadding="8" style="border-collapse: collapse;">
  <tr style="background-color: #FF0000; color: white;">
    <th>Module</th>
    <th>Renewal Date</th>
    <th>Days Overdue</th>
  </tr>
  <tr>
    <td>@{items('Apply_to_each')?['Module']?['Value']}</td>
    <td>@{items('Apply_to_each')?['RenewalDate']}</td>
    <td>@{abs(items('Apply_to_each')?['DaysToRenewal'])}</td>
  </tr>
</table>

<p>Please complete this training immediately.</p>

<p>Regards,<br>Training Compliance</p>
```

---

## Flow 2: Manager Weekly Summary

### Overview

Weekly flow that sends each manager a summary of their team's compliance status.

### Trigger

```
Recurrence
├─▶ Frequency: Week
├─▶ Interval: 1
└─▶ On: Monday
└─▶ Start time: 08:00 AM
```

### Logic

```
Get items from Care Homes
│
For each Care Home:
│
├─▶ Get items from Training Matrix
│   Filter: CareHome eq '[Current Care Home]'
│
├─▶ Filter array: Status = 'Amber'
│   └─▶ Store count as UpcomingCount
│
├─▶ Filter array: Status = 'Red'
│   └─▶ Store count as OverdueCount
│
├─▶ Create HTML Table from filtered items
│
└─▶ Send Email
    To: Manager Email
    Subject: Weekly Training Compliance - [Care Home Name]
    Body: Summary + HTML Table
```

---

## Flow 3: Monthly Management Report

### Overview

Monthly flow that generates an Excel report of all overdue and upcoming trainings for senior management.

### Trigger

```
Recurrence
├─▶ Frequency: Month
├─▶ Interval: 1
└─▶ On day: 1
└─▶ Start time: 06:00 AM
```

### Logic

```
Get items from Training Matrix
├─▶ Filter: Status ne 'Green'
│
Create CSV Table
├─▶ Columns: Care Home, Employee, Module, Status, 
│            Renewal Date, Days to Renewal, Manager
│
Create file in OneDrive/SharePoint
├─▶ Filename: TrainingDue_@{utcNow('yyyy-MM')}.csv
│
Send Email
├─▶ To: Management Distribution List
├─▶ Subject: Monthly Training Compliance Report
├─▶ Attachment: CSV file
└─▶ Body: Summary statistics + link to file
```

---

## Optimization Notes

### Minimizing API Calls

Business Basic has limited API calls. Optimizations used:

1. **Filter at source** - Use OData filter in "Get items" instead of filtering in flow
2. **Batch updates** - Update "Last Notified" only when email actually sent
3. **Skip duplicates** - Check "Last Notified" date before processing
4. **Limit columns** - Select only needed columns in queries

### Expressions Used

**Check if notified today:**
```
formatDateTime(items('Apply_to_each')?['LastAmberNotified'], 'yyyy-MM-dd') ne formatDateTime(utcNow(), 'yyyy-MM-dd')
```

**Get absolute value for days overdue:**
```
abs(int(items('Apply_to_each')?['DaysToRenewal']))
```

**Format date for display:**
```
formatDateTime(items('Apply_to_each')?['RenewalDate'], 'dd/MM/yyyy')
```
