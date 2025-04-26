## Issue Info

**Issue:** #158

**Completed By:** Emily Kozatchiner

**What Was Changed?**

* All filters (except for search) now save on reload, meaning that the user will always retain the filters that they've applied on the list.
* On initial load, the application will check local storage to see if there are any previously saved filters and load them. If there aren't, the application will load default values.
* You'll need to unselect filters from the dropdowns to undo them.

## Demonstrated Change

The following screenshot below demonstrates the original default filters on load. 

![image](https://github.com/user-attachments/assets/8df53c49-52e2-40b0-86fe-2f21a13389e1)

Once I change the filters, the correct tasks will be filtered and stay filtered on a refresh.

![image](https://github.com/user-attachments/assets/0a594f40-9992-42df-993e-70ff56cdc1f7)

## Video

https://github.com/user-attachments/assets/ca6c47e1-4cf8-4b79-8ba7-9bb7fe71a6be

