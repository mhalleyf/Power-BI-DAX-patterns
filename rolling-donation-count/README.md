# Rolling Blood Donation Count — 3-Week Window

## What it does

Counts the total number of blood donations within a **rolling 21-day (3-week) window** ending on the latest date in the current filter context.
The window is **inclusive** on both ends: `[LastDate - 20 days … LastDate]`.

## File

| File | Description |
|------|-------------|
| `rolling_donation_count_3w.dax` | DAX measure definition |

## Required data model

| Object | Detail |
|--------|--------|
| `Donations` | Fact table — one row per donation event |
| `Donations[DonationDate]` | Date column in the fact table |
| `Calendar` | Date dimension, **marked as a Date Table** |
| `Calendar[Date]` | Date key column |

An **active relationship** must exist between `Calendar[Date]` and `Donations[DonationDate]`.

## How the measure works

```
LastVisibleDate  = MAX ( Calendar[Date] )
WindowStartDate  = LastVisibleDate - 20   -- gives a 21-day inclusive range
Result           = COUNTROWS ( Donations )
                   filtered to Calendar[Date] in [WindowStartDate, LastVisibleDate]
```

`CALCULATE` with the date range filter overrides the existing `Calendar[Date]` filter context while keeping all other active filters (e.g. donation type, blood group, location) intact.

## Usage examples

| Visual | Behaviour |
|--------|-----------|
| Card with no date slicer | Shows the 3-week count up to today (latest date in `Calendar`) |
| Line chart by week | Each point shows the rolling 3-week total as of that week's end date |
| Table with date slicer | Updates dynamically as the user adjusts the date range |

## Adapting the measure

**Change the window length**

```dax
-- 4-week (28-day) window
WindowStartDate = LastVisibleDate - 27

-- 2-week (14-day) window
WindowStartDate = LastVisibleDate - 13
```

**Add additional filters** (e.g. only whole-blood donations)

```dax
Rolling Donation Count 3W (Whole Blood) =
VAR LastVisibleDate = MAX ( Calendar[Date] )
VAR WindowStartDate = LastVisibleDate - 20
RETURN
    CALCULATE (
        COUNTROWS ( Donations ),
        Calendar[Date] >= WindowStartDate
            && Calendar[Date] <= LastVisibleDate,
        Donations[DonationType] = "Whole Blood"
    )
```

**Use `DATESINPERIOD` alternative** (requires marked Date Table)

```dax
Rolling Donation Count 3W (alt) =
CALCULATE (
    COUNTROWS ( Donations ),
    DATESINPERIOD ( Calendar[Date], MAX ( Calendar[Date] ), -21, DAY )
)
```

Both approaches produce identical results; the explicit range form is easier to debug step-by-step in DAX Studio.
