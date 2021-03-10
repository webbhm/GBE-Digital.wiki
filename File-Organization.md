Files tend to have the following naming convention:
## Display_*
These files are displays, the code to create a screen.  Display_Class is the parent class from which most of the other displays are sub-typed.  The parent deals with default action handling, creating and managing the columns and has a validate stub.  Validate is the action to be performed via the screen and needs to be over-ridden by the particular class.

Flags can be set to add a selection and/or confirm.  Selection (Yes/No action choice) is used to confirm risky behavior.  Confirm is feedback to let the user know that the action has been completed, or there is an error that needs correction.

## Column_*
These are the types of columns that compose a screen.  The main types are:
* Text - displays up to six lines of text
* SmallScroll - a small scrolling selector, primarily used for Yes/No selection
* NumberScroll - picks a number, used for hour, minute, day, year selections

## Util
Helper functions that may be called from various activities and are not specific to a single class file.

## lower case files
Several files have names all in lower case.  These are usually static dictionaries read in by program files (ie main_menu, exp_config, default_display_dict), though some are used to persist dynamic variables (env, default_display).