## Issue Info:

**Issue:** #284  

**Merge Request:** !54 

**Completed By:** Ben Turner-Theijsmeijer

**Reason For Change:** 

The calendar was displaying the wrong dates for tasks when viewed by week, task would not show in week view as they fell in the next month because the next month would not show if it started mid week, and pressing the Today button would incorrectly set the date to one ahead of the current date due to time zone issues, making it jump two forward when pressing the next month button or no changing if you pressed the previous month button.

**What Was Changed:**
- Fixed issue where in month view, after clicking "go to today" button using the buttons to go to next or previous month are not pointing to the current month but actually the next (making you jump two forward, or back zero on first click) (time zone conversion issue)
- Fixed issue that when in week view the tasks were all one day behind where they should be (Time zone conversion issue)
- made all dates show in week view even if they were part of the next month to ensure dates in the calendar were not omitted.
- removed old code

## Demo of Changes:

### Before changes:
The same tasks shown on monthly and on weekly view (week view they are one day behind)

![image](https://github.com/user-attachments/assets/17b46259-ad48-4967-8316-8d9f63e9207a)

![image](https://github.com/user-attachments/assets/5d64b02e-7135-4b84-96ab-a1d83cd6f7b7)

### After Change:

Week view with the correct dates on the tasks

![image](https://github.com/user-attachments/assets/549b407a-7b54-4e1a-b091-ec1656f056c6)

Go To Today button then switching month working as intended:

## Video

https://github.com/user-attachments/assets/82942090-5ef8-47f2-8256-1805ea5834c8


