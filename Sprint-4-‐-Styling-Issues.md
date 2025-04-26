


**Related issue:** #235 

**Summary:** Finding issues regarding the styling of the application according to the themes implemented (Light, Dark, High Contrast). This includes some accessibility issues.

# Home

- Dark Theme: keyboard focus blue is too dark/makes text unreadable
- Light Theme: link focus blue too dark (since header is black)
- High Contrast Theme: not much indicator on links; add hover/focus border expansion?

# To Do Manager
## Light Theme
Focus could maybe be a bit better on the theme dropdown

## Dark Theme
Suggested CSS colour changes (may have to verify this doesn't have an effect on other pages): 

```css
/* Todolist.css */
.dark-mode {
	--cancel-edit-bg: #888;
}

/* General.css */
.dark-mode {
	--primary-text: #dedede;
	--secondary-bg: #4c4c4c;
	--task-text: #dedede;
	--button-color: #117bee;
	--button-color-secondary: #777f80;
	--button-text-color-secondary: #dedede;
	--button-hover-text-color-secondary: #dedede;
	--delete-bg: #e33;
	--delete-bg-hover: #811;
	--delete-border: #e33;
	--delete-border-hover: #811;
	--overdue-date: #e33; 
}
```

- overdue dates: not enough contrast. perhaps bold?
- filters: give lighter/solid bg, or lighten the blue used (more sky blue)
- red & blue may require further desaturation
- keyboard focus border on creation form not super visible (easy to lose track). give thicker border, maybe lighter blue (same with search tasks input box, filter dropdowns, and 24 hour time)
- reset filters should use a paler grey (not very visible against dark bg)
- edit form has good focus borders
- Description field text is white on a white background, switch text to black

## High Contrast Theme
- task creation lacking focus border (make lighter & thicker). same for search tasks
- apply styling to filters (yellow outline button style). dropdowns have dark grey on black, not readable. text should probably be white
- checkbox could do with stronger highlight/focus border, but not a big issue (it has a focus border at least)
- 24 hour time toggle has no noticeable border on focus
- Description field text is white on a white background, switch background to black with green border
- Description field text is black on white background in edit mode, should look the same as the task name field

# Calendar
- Styling does not show which of month view or week view is currently selected.
- tags on no date list not centered

## Light Theme
- looks like its broken (missing top and bottom borders on days)
- Tasks colour and text not great for reading (grey with white instead maybe?)
- Change today styling so only the number has colour background
- white on blue instead of black on blue, as mentioned in dark mode
- focus issues
- month view and week view are different types of buttons causing confusion as to which is active, make them the same or make the active one the button that is filled in 
![image](https://github.com/user-attachments/assets/867549c3-5608-445e-bff7-5b51fef0ee33)

**A few ideas for new light mode calendar:**
![image](https://github.com/user-attachments/assets/a4cc3ce1-90b1-44a9-b908-aa00790f2415)
![image](https://github.com/user-attachments/assets/42925f9c-6c7a-49e5-997a-e1792d49026a)
![image](https://github.com/user-attachments/assets/c7a1be50-7190-4286-9e12-bb15d8efd1cd)


## Dark Theme
- desaturate white (`#dedede` probably)
- use white on blue, not black on blue
- lighten/desaturate blue; the one used for today looks like a decent contrast with the dark grey background
- tags might need text to be less saturated
- there's no focus on the calendar; users should be able to navigate to items in the calendar using their keyboard
- make previous, next, and week view buttons change like month view does when keyboard is focused on them
- Month view and Week View are different types of buttons but have been styled to look the same, but still have different hover effects, make them the same
![image](https://github.com/user-attachments/assets/56958050-22ce-4178-92bd-456a3250899c)

## High Contrast Theme
- Five next, previous, and week view buttons a stronger on-focus border & a colour change (currently has neither)
- Month view and Week View are different types of buttons but have been styled to look the same, make them the same
![image](https://github.com/user-attachments/assets/a6dec9fb-e3db-4282-8d0b-557b72126703)

# Board

## Light Theme

- red X in overdue tasks could maybe have better visibility
- focus issues
- should improve contrast between: 
	- category tag & yellow
	- green & category/high priority tags
	- blue & high priority tags

## Dark Theme
- blue, red & green titles don't have enough contrast. they're also oversaturated. use lighter desaturated colours
- red X decently visible, though it overlaps with priority tag when the screen is thin enough. less noticeable in the overdue column
- blue & green tasks seem fine. yellow may also be fine. could be good to lighten/desaturate the red.
- focus movement/choice of board view doesn't make sense. can't navigate to X icons on tasks or the + icons of each column (that appear on mouse hover over)

## High Contrast Theme
- medium tag text could have darker shade
- red is a bit dark (greyscale), could maybe lighten it