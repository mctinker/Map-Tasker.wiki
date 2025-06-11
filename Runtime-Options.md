This is a detailed list of all of the runtime options...
&nbsp;&nbsp;`-h` for help.

&nbsp;&nbsp;`-android_ipaddr` TCP/IP address of the Android device from which to fetch the backup/exported XML file (see Note 2).

&nbsp;&nbsp;`-android_port` the port number of the Android device from which to fetch the backup/exported XML file.
      Example: 1821

&nbsp;&nbsp;`-android_file` the location of the backup/exported XML file on the Android device.
&nbsp;&nbsp;Example: /Tasker/configs/user/backup.xml

&nbsp;&nbsp;The above three 'android' options are mutually inclusive.

&nbsp;&nbsp;`-appearance` for appearance mode, one of system, light, dark.

&nbsp;&nbsp;`-conditions` to display a Profile's and Task's condition(s),

&nbsp;&nbsp;`-c(type) color_name` defines a specific color to 'type', where 'type' is *one* of the following:

      'Project' 'Profile' 'Task' 'Action' 'DisabledProfile' 'UnknownTask'
      'DisabledAction' 'ActionCondition' 'ProfileCondition' 'LauncherTask'
      'Background' 'ActionLabel' 'Bullets' 'TaskerNetInfo', "Preferences',
      "Heading', 'Highlight'

        Example color options: -cTask Green -cBackground Black cProfile 19c8ff

&nbsp;&nbsp;`-ch` color help: display all valid colors",

&nbsp;&nbsp;`-detail 0` for minimal mode: simple Project/Profile/Task/Scene names with no details,

&nbsp;&nbsp;`-detail 1` to display the Action list only if the Task is unnamed or anonymous,

&nbsp;&nbsp;`-detail 2` to display Action list names for *all* Tasks,

&nbsp;&nbsp;`-detail 3` to display Action list names with *all* parameters for all Tasks,

&nbsp;&nbsp;`-detail 5` to display level 4 detail plus Scene element UI details.

&nbsp;&nbsp;`-e` to display 'everything': Runtime settings, Tasker Preferences, Directory, Profile 'conditions', TaskerNet info, and full Task (action) details with Project variables, etc.

&nbsp;&nbsp;`-file` to specify a specific XML file to read from your local PC/MAC/Linux drive.

&nbsp;&nbsp;`-font` font to use (preferably a monospace font),  If "-font help" is entered, then the list of installed monospace fonts on your system will be printed out on the runtime console.

&nbsp;&nbsp;`-g` run using the GUI and get arguments from the GUI rather than via the command line,

&nbsp;&nbsp;`-i` the amount of indentation for If/Then/Else Task actions (default=4),

&nbsp;&nbsp;`-n {bold highlight italicize}` to add formatting options to Project/Profile/Task/Scene names,

&nbsp;&nbsp;`-o` to display the Configuration outline and output a map as MapTasker_map.txt

&nbsp;&nbsp;`-preferences` to display Tasker's preference settings,

&nbsp;&nbsp;`-pretty` to make the output pretty by breaking the lines at commas and open parenthesis,

&nbsp;&nbsp;`-reset` to ignore and reset the previously stored runtime arguments to default values,

&nbsp;&nbsp;`-runtime` to display the runtime arguments and their settings at the top of the output,

&nbsp;&nbsp;`-twisty` to display Task details hidden by a twisty "▶︎".  Click on twisty to reveal.  (Mutually exclusive with '-everything')

&nbsp;&nbsp;`-taskernet` to display any TaskerNet share details,

&nbsp;&nbsp;The following three arguments are mutually exclusive.  Use one only:

&nbsp;&nbsp;`-project 'name of the project'` to display a single Project, its Profiles and Tasks only,

&nbsp;&nbsp;`-profile 'profile name'` to display a single Profile and its Tasks only,

&nbsp;&nbsp;`-task 'task name'` to display a single Task only,