# Developers Guide

Please follow following guideline while contributing to app development 

## Nomenclature
### Package Name
Start your package name with following package. You are free to make your own packages however all activities should come under following package. 

    com.rohitsuratekar.NCBSinfo

Package name is not very good but at the time of uploading to Play Store , it was used and now we can't change it :(
All sub-packages should have lower case. 

### Class Names
All class names should start with upper case and combination of upper and lower cases. e.g. _MyClass.java, Awesome.java, ThisIsClassName.java_ etc.

### Variable Names
* All public final static variables should be in upper case. e.g. _DATABASE_NO, CURRENT_MODE_ etc.
* Try to keep all local variables in lower case e.g. _myLocalVariable, variable15_ etc.
* Declare all user preference variables in separate interface e.g _User , UserProfile_ etc. If someone wants to use these variables can just implement interface in class. This will avoid confusion and formation of multiple variables for same thing.
* For temporary variables, it is good practice to provide some keyword inside variable to identify that this is temporary variable or use single letter variable names e.g. _tempVar1, i, c, temp_var_ etc

### Layout Names
As per android guide lines, they should be lower case. In layouts use underscore to separate words e.g. _activity_layout, my_custom_adapter_layout_ etc. Setting preferences xml should start with "pref_" e.g. _pref_general, pref_notifications_ etc.

### Menu Names
* All navigation menu names should start with "nav_" e.g. _nav_home, nav_settings_ etc
* All toolbar menu names should start with "action_" e.g. _action_clear, action_profile_ etc. 
* All context menu names should start with "context_" e.g. _context_list, context_array_ etc.

### Values
You are free to create own value file for Strings, Integers, Arrays, Dimensions etc if needed. Avoid making multiple files for same activity. While defining keys to values, keep first word in lowercase as activity/class name in which values will be used. e.g. If you want to create string for welcome message in 'Credits' activity, then you should use value key name as _'credits_welcome_message' or 'credits_message1'_ etc.

