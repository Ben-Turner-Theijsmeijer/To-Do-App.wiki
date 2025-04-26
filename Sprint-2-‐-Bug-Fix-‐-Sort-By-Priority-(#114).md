
**Issue:** #114 

**Completed by:** Jennifer Lithgow

Problem: High-priority item remains at the bottom of the list, even when sort order of priority means it should be at the top.

Possible cause: #28, allowing fields to be optional.

Found during: #84 

**What was changed:** 

Sort by Priority behaviour handles null/no priority items.

**Demo:**

https://github.com/user-attachments/assets/1e9e8d06-df23-409f-a7ca-1e7256d7f211

