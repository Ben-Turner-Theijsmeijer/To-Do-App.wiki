

## Issue Info:
**Issue:** #231 

**Merge Request:** !35 

**Completed By:** Ben Turner-Theijsmeijer

**Reason For Change:** Tasks have a time of day and recurring status that should only be set if there is a selected date, this could be circumvented and allowed these values to be added anyways.

**What Was Changed:**
- Fixed bug where time recurring status would remain when you cleared the date value when creating a task
- Fixed bug where when clearing the date in task creation it would not remove the warning that the date/time was in the past if prior to clearing the date the date/time was in the past.
- Fixed bug where time and recurring status could be changed freely in edit menu, even if date was empty
- Fixed bug where time and recurring status are not disabled in edit menu when date is empty
- Fixed bug where when clearing the date in task edit menu it would not remove the warning that the date/time was in the past if prior to clearing the date the date/time was in the past.

## Demo of Changes:
bug fixes for creating tasks:

https://github.com/user-attachments/assets/34ec653a-d78f-4ff9-b771-16aad0c9ee9b


Bug fixes for editing tasks: 


https://github.com/user-attachments/assets/538c8dd4-604c-4864-80a4-bbcdae34187e


