**Issue:** #47 

**Completed By:** Ben Turner-Theijsmeijer

**What was changed:** 

An optional toggle has been added that when clicked switches the time formatting on existing tasks between 12 and 24 hour time, and remains constant across page reload or multiple visits
- **note:** this change does not affect the creation or editing of tasks as HTML element used for time `<input type="time">` [is based on the settings of the users OS](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/input/time#time_value_format) and cannot be forced one way or the other

**Demo:**

https://github.com/user-attachments/assets/51c7f63f-b543-46c0-ba77-374f5f02c730