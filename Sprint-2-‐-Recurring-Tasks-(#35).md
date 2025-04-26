**Issue:** #35 

**Completed by:** Emily Kozatchiner

## **What Was Changed?**
- During Task Creation, the user has an option of assigning a recurring status to the new task.
- The dropdown offers a daily reccurence, weekly, or monthly. The task is attached a tag to indicate the chosen frequency.
- The dropdown is inaccessible unless a date is chosen.
- Once a task with a recurring status is marked as 'complete', a new identical task is created with a new due date (extended by the chosen frequency).
- The import and export functionality now include 'reccuring' as a column

**Note: The issue is not fully complete, with Calendar View and the new in-line editing having no access to the recurring status. We will work on the issue in Sprint 3.**

## **Demonstration of Changes:**

![image](https://github.com/user-attachments/assets/7c031714-e89f-46d6-a0de-7ce2762bf45d)

Recurring dropdown is greyed out because of missing date.

![image](https://github.com/user-attachments/assets/a0157100-91a1-4532-9d5e-b90f86781291)

Recurring dropdown displays three different frequencies of repetition.


![image](https://github.com/user-attachments/assets/328aa0b6-f9de-46ec-a019-944af76adf96)

Created tasks with a recurring status have a blue tag indicating the frequency it will recur at.


![image](https://github.com/user-attachments/assets/8c35a743-4ddd-48b9-ae3d-d68310242572)

When a task with recurring status is complete, a new task is automatically created. The new task extends the date by the specified reccured frequency (in the screenshot, it would be 7 days forward).

![image](https://github.com/user-attachments/assets/927b110e-b56a-4f3f-9a4f-7f6f4049aa64)

The exported CSV stores the recurred status attached to certain tasks.

https://github.com/user-attachments/assets/baf44a29-93be-445f-8cdf-8305163e0c7f
