# Event Reminder and Birthday Manager

A console-based personal event management application in Python (Project 20, PBL).
Stores birthdays, anniversaries and deadlines, reminds you of upcoming events and
generates personalised greeting messages.

**Author:** Shravan Biswal (Roll No. 58)
B.Tech AI & ML, Bharati Vidyapeeth (Deemed to be University) College of Engineering, Pune - 43

## Features
- Add events with name, date, category (birthday / anniversary / deadline) and relationship (family / friend / colleague)
- Show events for today, this week and this month
- Automatic age / anniversary-years calculation (handles 29 Feb)
- Personalised greetings from predefined templates (random choice)
- Priority marking (1 = high, 2 = medium, 3 = low) so important events appear first
- Export a monthly calendar to a text file
- Events saved permanently in `events.json`

## Concepts used
datetime, dictionaries, sorting, file I/O (json), string formatting, random

## How to run
Requires Python 3.8+ (standard library only, nothing to install).

```bash
python event_manager.py
```

Date format for input: `YYYY-MM-DD`.

## Files
| File | Description |
|---|---|
| `event_manager.py` | Complete application |
| `README.md` | This file |
