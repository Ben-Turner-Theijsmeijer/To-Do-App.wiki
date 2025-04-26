**Issue:** #25

**Completed By:** Jeremy Critoph & Emily Kozatchiner

# **Changes**

Before the implementation of in-line editing, tasks had to be edited using the same bar at the top of the page for adding tasks. Now, tasks are edited in place which makes for a much more natural user experience.

**NOTE: you may need to wait for around 20 seconds for pictures to load on this page.**

# **Testing**

## 1) Editing multiple fields of a task to change their values/contents

Task before editing: ![image](https://github.com/user-attachments/assets/a94021f6-cf7e-4daa-bae8-4f1a14e4c62a)

Task after edit button is clicked and inline-edit mode is entered: ![image](https://github.com/user-attachments/assets/14a86d9b-f720-46c3-b838-88dee14d9043)

Task after "update" button is clicked and information is saved: ![image](https://github.com/user-attachments/assets/6678c5f1-6152-45d2-a2ed-efb4e37a784f)

Conclusion: Tasks can be edited by changing, adding, or removing values

## 2) Editing a task while filters are on
Filter category is set to personal and edit is clicked on a task:
![image](https://github.com/user-attachments/assets/e44b5fa3-6c36-42c1-88ac-ef516e0c25dc)

The fields of a task are changed and update is clicked:
![image](https://github.com/user-attachments/assets/ae48fb50-410c-43ed-903d-baf26ce332de)

The task changes, it no longer shows up in personal filter so the filter is removed to see it:
![image](https://github.com/user-attachments/assets/9a6e03cd-4e7d-4e17-9672-98d1527af602)

Conclusion: As intended, tasks can be edited while filters are on, they also may be immediately filtered out after editing as intended.

## 3) Editing a task while sorts are on
Turning on sort by priority:
![image](https://github.com/user-attachments/assets/c5fe7076-2ed8-40ad-b6af-e33a816a6d45)

Editing a task:
![image](https://github.com/user-attachments/assets/41715d71-5f08-4c41-81c3-d9ffd6b35a40)

After saving the edits:
![image](https://github.com/user-attachments/assets/74a69dc1-f634-4218-8924-439ef91155f0)

Conclusion: As intended, tasks can be edited while sorts are on. They will not be sorted immediately after being edited

## 4) Cancel editing
Task before clicking edit mode:
![image](https://github.com/user-attachments/assets/068d9509-369a-448a-8974-d11794e1ecfe)

While editing task: 
![image](https://github.com/user-attachments/assets/41a09a9d-7eb5-464a-817a-fbb7206a115a)

When cancel is clicked:
![image](https://github.com/user-attachments/assets/6dfab44d-d733-43ac-a46f-8bbecc4c0005)

Conclusion: As intended, cancel succesfully stops edits from happening and closes edit mode.

## 5) While a task is currently being edited, Clicking edit on another task or clicking sort/filter should stop editing the task
Task is being edited:
![image](https://github.com/user-attachments/assets/6f203992-5ef6-4525-aa92-a9dcdfa79e00)

A filter is changed (complete changed from 'ongoing' to 'all':
![image](https://github.com/user-attachments/assets/baf8ec39-9ffe-4fa7-876e-a51e2e204ca7)

The task leaves edit mode and the filter is applied:
![image](https://github.com/user-attachments/assets/dda5468e-f833-4b53-b004-6396f7976e9c)

This also works when clicking any other filter, any sort, or the edit button on any task.

Conclusion: As intended, when another button is clicked while editing, the editing mode is halted and closed.

## 6) Editing a task that has been completed
Edit button is clicked on a task that has been completed:
![image](https://github.com/user-attachments/assets/69399a7d-5731-49ec-be20-a9881e42237f)

The task enters edit mode and fields are changed:
![image](https://github.com/user-attachments/assets/1d4ba17f-4420-4312-a34c-5d1288e21098)

The task is updated and fields are saved:
![image](https://github.com/user-attachments/assets/fea1eda1-4b60-4c85-b367-157e83a4ff28)

Conclusion: As intended, tasks can also be edited after they're completed
