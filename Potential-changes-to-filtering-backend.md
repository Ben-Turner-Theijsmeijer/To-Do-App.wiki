
Currently we have:

* Tasklist - array holding tasks 
* TasksToDisplay - array holding remaining tasks after filters are applied

All user input (calling event listeners) interacts with the tasks in TasksToDisplay which causes some scuffed shenanigans when we need to make edits to the full list because we have to find where the task is in the full list.

This came up while doing #178 (drag&drop) since it need to modify the order of the tasklist.

I might wanna change how filtering works in the future to make this kind of thing less scuffed but honestly not sure how, I'll think about it more later