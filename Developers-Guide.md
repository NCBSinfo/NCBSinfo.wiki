> Update : This is an outdated version. Development of this app has been halted indefinitely by the original developers. If you are interested in developing this app further, please send pull requests. 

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

## Access Methods and packages
As code will grow larger, things (code, methods, services etc.) will get messy. Hence try to use simple guidelines while creating new packages or methods. Use these are "Optional" guidelines for the sake of organization. You are free to create your own structure!
### Packages
There are few main packages. Try to make new package withing these categories. 
 * activities : all activity packages will go under this
 * database : all SQLight database related packages
 * preferences : all shared-preferences 
 * background : all background services, broadcast receivers, threads, handlers, network operations etc
 * ui : all ui related elements which are not activities (e.g. custom UI components, helpers, base activities etc)

### Activities 
All activities should extend 'BaseActivity.java'. You are free to override any method. This is to achieve uniform consistency in UI-UX. Keep all activities and their related classes (e.g. adapters, view holders, models etc) in their separate package. Try to keep all classes local (Except main activity class). This will avoid confusion about methods and their names. 
