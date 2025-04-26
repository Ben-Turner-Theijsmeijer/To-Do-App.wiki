## Issue Info

**Issues:** #124, #215

**Completed by:** Emily Kozatchiner

**What Was Changed?**

* A description textfield was added in the task creation UI, where users can give more detail about their tasks aside from naming.
* Tasks now have an attached description attribute that can be displayed in the task list
* Users can toggle a chevron icon to display a task's description
* A description textfield was added to the task editing UI, where the user can change, add, or remove a description from any given task

## Demonstrated Changes:

### Creation UI

The following is a showcase of the new description box in the creation UI, where a user can add more written details to a task before creating it.

![image](https://github.com/user-attachments/assets/241b082f-924a-4f9d-89e3-14ee7e371d74)

### Task Description in Task List

Once you click 'Add Task', the task will get created and pushed to the task list. If the task has a description attached to it, it will display an information icon that can be clicked to expand the description. Below is an example of the chevrons being unopened and expanded.

![image](https://github.com/user-attachments/assets/c082e880-89bb-4d27-aaa1-6031101342ad)

### Editing UI

When you click the edit button on a task, it will open the edit menu. If you click on a task with a description, it will load the description text into the description box when you start editing. If the task does not have a description, the textfield will be empty. You can add, change, or delete the description text, and it will update accordingly with a confirmed update to the task.

![image](https://github.com/user-attachments/assets/3087d56b-b592-49d9-85f2-0634411c6d8c)

### Testing

Testing text overflow and box resizing for the description were key to ensure the description stayed in place. There was a cap on word count, and the height of the description box is restricted. Another test involved recurring tasks, specifically if one task made with a description was copied over to the subsequent task. All areas were tested.

## Video

https://github.com/user-attachments/assets/548769c6-1444-4f17-b09d-3558b3340bcc