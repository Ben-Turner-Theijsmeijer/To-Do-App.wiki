## Issue Info

Issues: #127 & #147 

**Completed by:** Emily Kozatchiner 

**What was Changed?**

- Selecting a date/time that has past for a task now yields a warning message that the task will be **overdue** if created/edited
- The message will show up under the date if the date is one day before current time in both the creation and editing UI
- The message will show up under the time if the date is the same as the day the user adds the task, but the time has already past.
- The following messages will disappear afer task is created or edited.

## Demonstrated Change

The following showcase the date warnings for both the creation and edit UI

**Creation UI:**

![image](https://github.com/user-attachments/assets/c73bab5b-6231-4d80-8a70-2ad9e7a3fb5f)

![image](https://github.com/user-attachments/assets/63f4dc16-aa1f-4e32-b0e3-b1c1225ce1a0)

**Editing UI:**

![image](https://github.com/user-attachments/assets/5da024f4-58db-4f6e-8679-a2b132f16448)

![image](https://github.com/user-attachments/assets/249dcf21-39b8-467f-806a-a1a834f417b6)

Once you finish creating or editing the task with a past date/time, the following task will be marked as overdue:

![image](https://github.com/user-attachments/assets/3a57851b-8f3b-48d7-bf02-f4186dd220c3)

If you have a future date/time, the warnings will not show. At the time of testing the date is 2025-03-17 and the time is 5:58 pm.

![image](https://github.com/user-attachments/assets/0c446a6e-e8f6-4da6-b958-27aadf80c197)

## Video

https://github.com/user-attachments/assets/f259e660-10d1-4847-81d9-2dcd56fc0e3f
