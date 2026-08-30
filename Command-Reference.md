# MapTasker Command Reference

Every command, option and pulldown in the MapTasker user interface: **420** entries (**325** of them commands) across **8** windows.

_Generated from the MapTasker 13.0.3 source on 2026-08-30 by `build_command_wiki.py`._ _Do not edit this page by hand -- rerun that program instead._

## How to use this page

* **Searching:** press `Ctrl`/`⌘` + `F` and type any part of a command's name. Every command appears twice -- once in the alphabetical index, once in full under its window -- so a search always lands on something.
* **Reading a path:** commands are written as the clicks that get you there. `Edit Profile > Save To Android > Import Into Tasker` means click **Edit Profile**, then **Save To Android** in the dialog that opens, then **Import Into Tasker**.
* **Kinds:** _Command_ is a button, _Menu item_ sits in a pulldown menu, _Option_ is a checkbox or switch, _Pulldown_ is a list to choose from, and _Tab_ switches panels.
* Descriptions are the same text MapTasker shows when you hover over the command.

## Contents

* [Command Index (A-Z)](#command-index-a-z)
* [Main Window](#main-window)
* [Action Condition](#action-condition)
* [Choose An If Variant](#choose-an-if-variant)
* [Item Layout Designer](#item-layout-designer)
* [Map / Diagram / Tree View Toolbar](#map-diagram-tree-view-toolbar)
* [New Version Notice](#new-version-notice)
* [Overwrite Confirmation](#overwrite-confirmation)
* [Scene Preview Window](#scene-preview-window)
* [Command-Line Arguments](#command-line-arguments)

## Command Index (A-Z)

| Command | Kind | Where it is | What it does |
| --- | --- | --- | --- |
| [...replace this argument](#cmd-find-replace-replace-this-argument) | Pulldown | Map / Diagram / Tree View Toolbar &gt; Find/Replace |  |
| [...with this one](#cmd-find-replace-with-this-one) | Pulldown | Map / Diagram / Tree View Toolbar &gt; Find/Replace |  |
| [Action Enabled](#cmd-edit-task-action-enabled) | Option | Edit Task |  |
| [Actions](#cmd-actions) | Option | Scene Preview Window | Show what each component does when tapped, and what it writes to. |
| [Add](#cmd-add) | Command | Item Layout Designer | Adds an element on top of the stack, in the middle of the Scene. |
| [Add](#cmd-add-profile-add-task-pick-add) | Command | Add Profile &gt; Add Task &gt; Pick |  |
| [Add](#cmd-add-profile-pick-add) | Command | Add Profile &gt; Pick |  |
| [Add](#cmd-add-scene-legacy-scene-add) | Command | Add Scene &gt; Legacy Scene | Adds inside the selected component if it can hold children, otherwise directly after it. |
| [Add](#cmd-add-task-pick-add) | Command | Add Task &gt; Pick |  |
| [Add](#cmd-edit-profile-add-task-pick-add) | Command | Edit Profile &gt; Add Task &gt; Pick |  |
| [Add](#cmd-edit-profile-pick-add) | Command | Edit Profile &gt; Pick |  |
| [Add](#cmd-edit-scene-add) | Command | Edit Scene | Adds inside the selected component if it can hold children, otherwise directly after it. |
| [Add](#cmd-edit-task-pick-add) | Command | Edit Task &gt; Pick |  |
| [Add a background](#cmd-add-scene-legacy-scene-add-a-background) | Command | Add Scene &gt; Legacy Scene |  |
| [Add a background](#cmd-add-a-background) | Command | Item Layout Designer |  |
| [Add a background](#cmd-edit-scene-add-a-background) | Command | Edit Scene |  |
| [Add action](#cmd-add-scene-legacy-scene-add-action) | Command | Add Scene &gt; Legacy Scene |  |
| [Add action](#cmd-edit-scene-add-action) | Command | Edit Scene |  |
| [Add App Entry](#cmd-add-profile-add-app-entry) | Command | Add Profile |  |
| [Add App Entry](#cmd-edit-profile-add-app-entry) | Command | Edit Profile |  |
| [Add Condition](#cmd-add-profile-add-condition) | Command | Add Profile |  |
| [Add Condition](#cmd-edit-profile-add-condition) | Command | Edit Profile |  |
| [Add event](#cmd-add-scene-legacy-scene-add-event) | Command | Add Scene &gt; Legacy Scene |  |
| [Add event](#cmd-add-event) | Command | Item Layout Designer |  |
| [Add event](#cmd-edit-scene-add-event) | Command | Edit Scene |  |
| [Add handler](#cmd-add-scene-legacy-scene-add-handler) | Command | Add Scene &gt; Legacy Scene |  |
| [Add handler](#cmd-edit-scene-add-handler) | Command | Edit Scene |  |
| [Add it where missing](#cmd-find-replace-add-it-where-missing) | Option | Map / Diagram / Tree View Toolbar &gt; Find/Replace |  |
| [Add modifier](#cmd-add-scene-legacy-scene-add-modifier) | Command | Add Scene &gt; Legacy Scene |  |
| [Add modifier](#cmd-edit-scene-add-modifier) | Command | Edit Scene |  |
| [Add Profile](#cmd-add-profile) | Command | Main Window | Create a new object and add it to the loaded XML. |
| [Add Project](#cmd-add-project) | Command | Main Window | Create a new object and add it to the loaded XML. |
| [Add Scene](#cmd-add-scene) | Command | Main Window | Create a new object and add it to the loaded XML. |
| [Add scene properties](#cmd-add-scene-legacy-scene-add-scene-properties) | Command | Add Scene &gt; Legacy Scene |  |
| [Add scene properties](#cmd-add-scene-properties) | Command | Item Layout Designer |  |
| [Add scene properties](#cmd-edit-scene-add-scene-properties) | Command | Edit Scene |  |
| [Add Task](#cmd-add-profile-add-task) | Command | Add Profile | Create a new object and add it to the loaded XML. |
| [Add Task](#cmd-add-task) | Command | Main Window | Create a new object and add it to the loaded XML. |
| [Add Task](#cmd-edit-profile-add-task) | Command | Edit Profile | Create a new object and add it to the loaded XML. |
| [AI Model](#cmd-ai-model) | Pulldown | Main Window |  |
| [All](#cmd-add-profile-all) | Command | Add Profile |  |
| [All](#cmd-edit-profile-all) | Command | Edit Profile |  |
| [Analyze](#cmd-analyze) | Tab | Main Window | Run the analysis for a Project, Profile, Task or Scene against an Ai model. |
| [App not listed?](#cmd-add-profile-add-task-pick-app-not-listed) | Command | Add Profile &gt; Add Task &gt; Pick | Fetch the full list of installed applications from your Android device. |
| [App not listed?](#cmd-add-profile-pick-app-not-listed) | Command | Add Profile &gt; Pick | Fetch the full list of installed applications from your Android device. |
| [App not listed?](#cmd-add-task-pick-app-not-listed) | Command | Add Task &gt; Pick | Fetch the full list of installed applications from your Android device. |
| [App not listed?](#cmd-edit-profile-add-task-pick-app-not-listed) | Command | Edit Profile &gt; Add Task &gt; Pick | Fetch the full list of installed applications from your Android device. |
| [App not listed?](#cmd-edit-profile-pick-app-not-listed) | Command | Edit Profile &gt; Pick | Fetch the full list of installed applications from your Android device. |
| [App not listed?](#cmd-edit-task-pick-app-not-listed) | Command | Edit Task &gt; Pick | Fetch the full list of installed applications from your Android device. |
| [Arrow Downward](#cmd-add-scene-legacy-scene-arrow-downward) | Command | Add Scene &gt; Legacy Scene |  |
| [Arrow Downward](#cmd-edit-scene-arrow-downward) | Command | Edit Scene |  |
| [Arrow Upward](#cmd-add-scene-legacy-scene-arrow-upward) | Command | Add Scene &gt; Legacy Scene |  |
| [Arrow Upward](#cmd-edit-scene-arrow-upward) | Command | Edit Scene |  |
| [Available Android Backups](#cmd-get-xml-from-android-device-click-here-to-set-xml-details-available-android-backups) | Pulldown | Get XML from Android Device &gt; Click Here to Set XML Details |  |
| [Available Android Backups](#cmd-get-xml-from-android-device-list-xml-files-available-android-backups) | Pulldown | Get XML from Android Device &gt; List XML Files |  |
| [Back to Editor](#cmd-back-to-editor) | Command | Scene Preview Window |  |
| [Bottom](#cmd-bottom) | Command | Map / Diagram / Tree View Toolbar |  |
| [Bounds](#cmd-bounds) | Option | Scene Preview Window | Outline every component and name it, the way the designer's tree names it. |
| [Buy Me A Coffee](#cmd-buy-me-a-coffee) | Command | Main Window |  |
| [Cancel](#cmd-add-cancel) | Command | Item Layout Designer &gt; Add | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-profile-add-task-cancel) | Command | Add Profile &gt; Add Task | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-profile-add-task-pick-app-not-listed-cancel) | Command | Add Profile &gt; Add Task &gt; Pick &gt; App not listed? | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-profile-add-task-pick-cancel) | Command | Add Profile &gt; Add Task &gt; Pick | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-profile-add-task-save-to-android-cancel) | Command | Add Profile &gt; Add Task &gt; Save To Android | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-profile-cancel) | Command | Add Profile | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-profile-pick-app-not-listed-cancel) | Command | Add Profile &gt; Pick &gt; App not listed? | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-profile-pick-cancel) | Command | Add Profile &gt; Pick | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-profile-save-to-android-cancel) | Command | Add Profile &gt; Save To Android | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-project-cancel) | Command | Add Project | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-scene-cancel) | Command | Add Scene | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-scene-legacy-scene-add-cancel) | Command | Add Scene &gt; Legacy Scene &gt; Add | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-scene-legacy-scene-cancel) | Command | Add Scene &gt; Legacy Scene | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-scene-legacy-scene-pick-cancel) | Command | Add Scene &gt; Legacy Scene &gt; Pick | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-scene-legacy-scene-rename-cancel) | Command | Add Scene &gt; Legacy Scene &gt; Rename | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-task-cancel) | Command | Add Task | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-task-pick-app-not-listed-cancel) | Command | Add Task &gt; Pick &gt; App not listed? | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-task-pick-cancel) | Command | Add Task &gt; Pick | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-add-task-save-to-android-cancel) | Command | Add Task &gt; Save To Android | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-cancel) | Command | Main Window | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-cancel-2) | Command | Action Condition | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-cancel-3) | Command | Choose An If Variant | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-cancel-4) | Command | Overwrite Confirmation | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-change-prompt-cancel) | Command | Change Prompt | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-compare-files-cancel) | Command | Compare Files | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-profile-add-task-cancel) | Command | Edit Profile &gt; Add Task | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-profile-add-task-pick-app-not-listed-cancel) | Command | Edit Profile &gt; Add Task &gt; Pick &gt; App not listed? | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-profile-add-task-pick-cancel) | Command | Edit Profile &gt; Add Task &gt; Pick | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-profile-add-task-save-to-android-cancel) | Command | Edit Profile &gt; Add Task &gt; Save To Android | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-profile-cancel) | Command | Edit Profile | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-profile-delete-profile-cancel) | Command | Edit Profile &gt; Delete Profile | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-profile-pick-app-not-listed-cancel) | Command | Edit Profile &gt; Pick &gt; App not listed? | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-profile-pick-cancel) | Command | Edit Profile &gt; Pick | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-profile-rename-cancel) | Command | Edit Profile &gt; Rename | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-profile-save-to-android-cancel) | Command | Edit Profile &gt; Save To Android | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-project-cancel) | Command | Edit Project | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-project-delete-project-cancel) | Command | Edit Project &gt; Delete Project | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-project-rename-cancel) | Command | Edit Project &gt; Rename | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-project-save-to-android-cancel) | Command | Edit Project &gt; Save To Android | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-scene-add-cancel) | Command | Edit Scene &gt; Add | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-scene-cancel) | Command | Edit Scene | Closes without saving, and puts this Scene back exactly as it was when this dialog opened -- including anything moved or resized in the Preview. |
| [Cancel](#cmd-edit-scene-delete-scene-cancel) | Command | Edit Scene &gt; Delete Scene | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-scene-pick-cancel) | Command | Edit Scene &gt; Pick | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-scene-rename-cancel) | Command | Edit Scene &gt; Rename | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-scene-save-to-android-cancel) | Command | Edit Scene &gt; Save To Android | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-task-cancel) | Command | Edit Task | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-task-delete-task-cancel) | Command | Edit Task &gt; Delete Task | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-task-pick-app-not-listed-cancel) | Command | Edit Task &gt; Pick &gt; App not listed? | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-task-pick-cancel) | Command | Edit Task &gt; Pick | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-task-rename-cancel) | Command | Edit Task &gt; Rename | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-edit-task-save-to-android-cancel) | Command | Edit Task &gt; Save To Android | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-get-local-xml-file-cancel) | Command | Get Local XML File | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-rename-cancel) | Command | Item Layout Designer &gt; Rename | Closes this dialog and keeps nothing it was holding. |
| [Cancel](#cmd-show-edit-api-key-s-cancel) | Command | Show/Edit API Key(s) | Closes this dialog and keeps nothing it was holding. |
| [Cancel Entry](#cmd-get-xml-from-android-device-cancel-entry) | Command | Get XML from Android Device | Back out of the Android fetch process. |
| [Cancel Entry](#cmd-get-xml-from-android-device-click-here-to-set-xml-details-cancel-entry) | Command | Get XML from Android Device &gt; Click Here to Set XML Details | Back out of the Android fetch process. |
| [Cancel Entry](#cmd-get-xml-from-android-device-list-xml-files-cancel-entry) | Command | Get XML from Android Device &gt; List XML Files | Back out of the Android fetch process. |
| [Category](#cmd-add-profile-add-task-category) | Pulldown | Add Profile &gt; Add Task |  |
| [Category](#cmd-add-task-category) | Pulldown | Add Task |  |
| [Category](#cmd-edit-profile-add-task-category) | Pulldown | Edit Profile &gt; Add Task |  |
| [Category](#cmd-edit-task-category) | Pulldown | Edit Task |  |
| [Change Prompt](#cmd-change-prompt) | Command | Main Window | Modify the prompt sent to the AI model. |
| [Choose a Task](#cmd-add-profile-choose-a-task) | Pulldown | Add Profile |  |
| [Choose a Task](#cmd-edit-profile-choose-a-task) | Pulldown | Edit Profile |  |
| [Choose another file...](#cmd-compare-files-choose-another-file) | Command | Compare Files |  |
| [Clear](#cmd-clear) | Command | Main Window | Clear the Map/Diagram/Tree view data currently held and displayed. |
| [Clear](#cmd-clear-2) | Command | Map / Diagram / Tree View Toolbar | Clear the Map/Diagram/Tree view data currently held and displayed. |
| [Clear](#cmd-show-edit-api-key-s-clear) | Command | Show/Edit API Key(s) | Clear the Map/Diagram/Tree view data currently held and displayed. |
| [click](#cmd-add-scene-legacy-scene-add-handler-click) | Menu item | Add Scene &gt; Legacy Scene &gt; Add handler |  |
| [click](#cmd-edit-scene-add-handler-click) | Menu item | Edit Scene &gt; Add handler |  |
| [Click Here to Set XML Details](#cmd-get-xml-from-android-device-click-here-to-set-xml-details) | Command | Get XML from Android Device |  |
| [Close](#cmd-add-scene-legacy-scene-close) | Command | Add Scene &gt; Legacy Scene | Closes this window without changing anything. |
| [Close](#cmd-add-scene-legacy-scene-picker-close) | Command | Add Scene &gt; Legacy Scene &gt; Picker | Closes this window without changing anything. |
| [Close](#cmd-add-scene-legacy-scene-show-when-close) | Command | Add Scene &gt; Legacy Scene &gt; Show When | Closes this window without changing anything. |
| [Close](#cmd-add-scene-legacy-scene-variable-close) | Command | Add Scene &gt; Legacy Scene &gt; Variable | Closes this window without changing anything. |
| [Close](#cmd-close) | Command | Item Layout Designer | Stop firing anything on this event. |
| [Close](#cmd-edit-history-close) | Command | Edit History | Closes this window without changing anything. |
| [Close](#cmd-edit-scene-close) | Command | Edit Scene | Closes this window without changing anything. |
| [Close](#cmd-edit-scene-picker-close) | Command | Edit Scene &gt; Picker | Closes this window without changing anything. |
| [Close](#cmd-edit-scene-show-when-close) | Command | Edit Scene &gt; Show When | Closes this window without changing anything. |
| [Close](#cmd-edit-scene-variable-close) | Command | Edit Scene &gt; Variable | Closes this window without changing anything. |
| [Close](#cmd-find-replace-close) | Command | Map / Diagram / Tree View Toolbar &gt; Find/Replace | Closes this window without changing anything. |
| [Close](#cmd-get-xml-from-android-device-list-helper-tasks-close) | Command | Get XML from Android Device &gt; List Helper Tasks | Closes this window without changing anything. |
| [Close Results Window](#cmd-search-close-results-window) | Command | Map / Diagram / Tree View Toolbar &gt; Search |  |
| [Close Tabs On Exit](#cmd-close-tabs-on-exit) | Option | Main Window | When enabled, clicking 'Exit' also closes the main MapTasker window and any Map/Diagram windows/tabs it opened. |
| [Collapse](#cmd-collapse) | Command | Map / Diagram / Tree View Toolbar | Collapse every Project down to its title bar. |
| [Colors](#cmd-colors) | Tab | Main Window | select colors for various elements of the display. |
| [Compare Files](#cmd-compare-files) | Command | Main Window | Compare another XML file against the loaded one: what was added, removed, renamed and changed. |
| [Condition Type](#cmd-add-profile-condition-type) | Pulldown | Add Profile |  |
| [Condition Type](#cmd-edit-profile-condition-type) | Pulldown | Edit Profile |  |
| [Continue Task After Error](#cmd-add-profile-add-task-continue-task-after-error) | Option | Add Profile &gt; Add Task |  |
| [Continue Task After Error](#cmd-add-task-continue-task-after-error) | Option | Add Task |  |
| [Continue Task After Error](#cmd-edit-profile-add-task-continue-task-after-error) | Option | Edit Profile &gt; Add Task |  |
| [Continue Task After Error](#cmd-edit-task-continue-task-after-error) | Option | Edit Task |  |
| [Copy](#cmd-edit-task-copy) | Command | Edit Task |  |
| [Dark Mode](#cmd-dark-mode) | Option | Main Window | Switch the GUI between light and dark appearance. |
| [Debug](#cmd-debug) | Tab | Main Window | Display Runtime Settings option and turn on Debug mode. |
| [Debug Mode](#cmd-debug-mode) | Option | Main Window |  |
| [Delete](#cmd-add-scene-legacy-scene-delete) | Command | Add Scene &gt; Legacy Scene | Remove the object being edited from the loaded XML. |
| [Delete](#cmd-delete) | Command | Item Layout Designer | Remove the object being edited from the loaded XML. |
| [Delete](#cmd-edit-scene-delete) | Command | Edit Scene | Remove the object being edited from the loaded XML. |
| [Delete](#cmd-edit-task-delete) | Command | Edit Task | Remove the object being edited from the loaded XML. |
| [Delete Condition](#cmd-add-profile-delete-condition) | Command | Add Profile |  |
| [Delete Condition](#cmd-edit-profile-delete-condition) | Command | Edit Profile |  |
| [Delete Contents](#cmd-edit-project-delete-project-delete-contents) | Command | Edit Project &gt; Delete Project |  |
| [Delete Profile](#cmd-edit-profile-delete-profile) | Command | Edit Profile | Deletes only this Profile. |
| [Delete Profile](#cmd-edit-profile-delete-profile-delete-profile) | Command | Edit Profile &gt; Delete Profile |  |
| [Delete Project](#cmd-edit-project-delete-project) | Command | Edit Project |  |
| [Delete Scene](#cmd-edit-scene-delete-scene) | Command | Edit Scene |  |
| [Delete Scene](#cmd-edit-scene-delete-scene-delete-scene) | Command | Edit Scene &gt; Delete Scene |  |
| [Delete Task](#cmd-edit-task-delete-task) | Command | Edit Task | Deletes this Task and every reference to it: it is removed from the Tasks of every Project that owns it, and from any Profile that runs it as its Entry/Exit Task. |
| [Delete Task](#cmd-edit-task-delete-task-delete-task) | Command | Edit Task &gt; Delete Task |  |
| [Detail Level](#cmd-detail-level) | Pulldown | Main Window | 0 = least detail, 5 = most detail. |
| [Diagram](#cmd-diagram) | Command | Main Window |  |
| [Display Conditions](#cmd-display-conditions) | Option | Main Window | Turn on the display of Profile and Task conditions. |
| [Display Directory](#cmd-display-directory) | Option | Main Window |  |
| [Display Help](#cmd-display-help) | Command | Main Window | Display this help text. |
| [Display Prettier Output](#cmd-display-prettier-output) | Option | Main Window | Make the output more human-readable by adding newlines and indentation for all arguments. |
| [Display Runtime Settings](#cmd-display-runtime-settings) | Option | Main Window |  |
| [Display Tasker Preferences](#cmd-display-tasker-preferences) | Option | Main Window |  |
| [Display TaskerNet Info](#cmd-display-taskernet-info) | Option | Main Window |  |
| [Done](#cmd-done) | Command | Item Layout Designer | Closes this dialog, keeping what was edited in it. |
| [Drives](#cmd-get-local-xml-file-drives) | Option | Get Local XML File |  |
| [Duplicate](#cmd-add-scene-legacy-scene-duplicate) | Command | Add Scene &gt; Legacy Scene | Make a copy of the selected Scene element. |
| [Duplicate](#cmd-duplicate) | Command | Item Layout Designer | Make a copy of the selected Scene element. |
| [Duplicate](#cmd-edit-scene-duplicate) | Command | Edit Scene | Make a copy of the selected Scene element. |
| [Edit History](#cmd-edit-history) | Command | Main Window | List every change made to the loaded XML this session, newest first. |
| [Edit item layout](#cmd-add-scene-legacy-scene-edit-item-layout) | Command | Add Scene &gt; Legacy Scene |  |
| [Edit item layout](#cmd-edit-scene-edit-item-layout) | Command | Edit Scene |  |
| [Edit item layout](#cmd-edit-item-layout) | Command | Item Layout Designer |  |
| [Edit Profile](#cmd-edit-profile) | Command | Main Window | Modify the object currently selected in the pulldowns above. |
| [Edit Project](#cmd-edit-project) | Command | Main Window | Modify the object currently selected in the pulldowns above. |
| [Edit Scene](#cmd-edit-scene) | Command | Main Window | Modify the object currently selected in the pulldowns above. |
| [Edit Task](#cmd-edit-task) | Command | Main Window | Modify the object currently selected in the pulldowns above. |
| [Enabled](#cmd-add-profile-enabled) | Option | Add Profile |  |
| [Enabled](#cmd-edit-profile-enabled) | Option | Edit Profile |  |
| [Enabled](#cmd-edit-project-enabled) | Option | Edit Project | Disables the Project in the loaded backup, right now -- like Rename, this takes effect immediately rather than waiting for a save, and Cancel does not undo it. |
| [Event Type](#cmd-add-profile-event-type) | Pulldown | Add Profile |  |
| [Event Type](#cmd-edit-profile-event-type) | Pulldown | Edit Profile |  |
| [Exit](#cmd-exit) | Command | Main Window | Exit the program (quit). |
| [Expand](#cmd-expand) | Command | Map / Diagram / Tree View Toolbar | Expand every collapsed Project. |
| [Export Profile](#cmd-add-profile-export-profile) | Command | Add Profile |  |
| [Export Profile](#cmd-edit-profile-export-profile) | Command | Edit Profile |  |
| [Export Project](#cmd-edit-project-export-project) | Command | Edit Project | Saves this Project, and everything in it -- every Profile and Task -- as one standalone file. |
| [Export Scene](#cmd-edit-scene-export-scene) | Command | Edit Scene | Saves this Scene, with all of its elements, as one standalone .scn.xml file -- the same format Tasker's own Scene export produces. |
| [Export Task](#cmd-add-profile-add-task-export-task) | Command | Add Profile &gt; Add Task |  |
| [Export Task](#cmd-add-task-export-task) | Command | Add Task |  |
| [Export Task](#cmd-edit-profile-add-task-export-task) | Command | Edit Profile &gt; Add Task |  |
| [Export Task](#cmd-edit-task-export-task) | Command | Edit Task | This will save the Task directly to your current drive. |
| [Extended](#cmd-extended) | Option | Main Window | Display an extended list of ALL available models. |
| [Fetch](#cmd-add-profile-add-task-pick-app-not-listed-fetch) | Command | Add Profile &gt; Add Task &gt; Pick &gt; App not listed? |  |
| [Fetch](#cmd-add-profile-pick-app-not-listed-fetch) | Command | Add Profile &gt; Pick &gt; App not listed? |  |
| [Fetch](#cmd-add-task-pick-app-not-listed-fetch) | Command | Add Task &gt; Pick &gt; App not listed? |  |
| [Fetch](#cmd-edit-profile-add-task-pick-app-not-listed-fetch) | Command | Edit Profile &gt; Add Task &gt; Pick &gt; App not listed? |  |
| [Fetch](#cmd-edit-profile-pick-app-not-listed-fetch) | Command | Edit Profile &gt; Pick &gt; App not listed? |  |
| [Fetch](#cmd-edit-task-pick-app-not-listed-fetch) | Command | Edit Task &gt; Pick &gt; App not listed? |  |
| [Find](#cmd-find-replace-find) | Tab | Map / Diagram / Tree View Toolbar &gt; Find/Replace | (Map and Diagram only) Ask the loaded configuration a question rather than searching the text on screen: every Task performing a given action, every Profile a given trigger fires, everything naming a given app or Scene. |
| [Find](#cmd-find-replace-find-2) | Command | Map / Diagram / Tree View Toolbar &gt; Find/Replace | (Map and Diagram only) Ask the loaded configuration a question rather than searching the text on screen: every Task performing a given action, every Profile a given trigger fires, everything naming a given app or Scene. |
| [Find/Replace](#cmd-find-replace) | Command | Map / Diagram / Tree View Toolbar | 'Find/Replace' asks the loaded configuration a question rather than searching the text on screen: every Task performing a given action, every Profile a given trigger fires, everything that names a given app or Scene. |
| [Font Optionmenu](#cmd-font-optionmenu) | Pulldown | Main Window | This is a list of all of the fonts available on your system, monospaced ones first and marked as such. |
| [Get Android Help](#cmd-get-android-help) | Command | Main Window | Display the help for fetching the XML file from your Android device. |
| [Get Local XML File](#cmd-get-local-xml-file) | Command | Main Window | Fetch XML from a local drive on this computer. |
| [Get XML from Android Device](#cmd-get-xml-from-android-device) | Command | Main Window | Fetch XML from an Android device. |
| [Health Check](#cmd-health-check) | Command | Main Window | Scan the loaded XML for broken references, unreferenced Tasks, Profiles and Scenes, and naming problems. |
| [Help](#cmd-help) | Command | Map / Diagram / Tree View Toolbar | The diagram is clickable: |
| [Hide Task Details Under Twisty](#cmd-hide-task-details-under-twisty) | Option | Main Window | hide Task information within ► and click to display. |
| [hold](#cmd-add-scene-legacy-scene-add-handler-hold) | Menu item | Add Scene &gt; Legacy Scene &gt; Add handler |  |
| [hold](#cmd-edit-scene-add-handler-hold) | Menu item | Edit Scene &gt; Add handler |  |
| [Import Into Tasker](#cmd-add-profile-add-task-save-to-android-import-into-tasker) | Command | Add Profile &gt; Add Task &gt; Save To Android | This puts the Task straight into Tasker's live configuration on the Android device. |
| [Import Into Tasker](#cmd-add-profile-save-to-android-import-into-tasker) | Command | Add Profile &gt; Save To Android | This copies the Profile to the device and opens Android's 'Open with...' chooser for it. |
| [Import Into Tasker](#cmd-add-task-save-to-android-import-into-tasker) | Command | Add Task &gt; Save To Android | This puts the Task straight into Tasker's live configuration on the Android device. |
| [Import Into Tasker](#cmd-edit-profile-add-task-save-to-android-import-into-tasker) | Command | Edit Profile &gt; Add Task &gt; Save To Android | This puts the Task straight into Tasker's live configuration on the Android device. |
| [Import Into Tasker](#cmd-edit-profile-save-to-android-import-into-tasker) | Command | Edit Profile &gt; Save To Android | This copies the Profile to the device and opens Android's 'Open with...' chooser for it. |
| [Import Into Tasker](#cmd-edit-project-save-to-android-import-into-tasker) | Command | Edit Project &gt; Save To Android | This copies the Project -- and every Profile and Task in it -- to the device and opens Android's 'Open with...' chooser for it. |
| [Import Into Tasker](#cmd-edit-scene-save-to-android-import-into-tasker) | Command | Edit Scene &gt; Save To Android | This sends the Scene -- and every Task its elements fire -- to the Android device under its own name, into /Tasker/scenes, and opens Android's 'Open with...' chooser for it. |
| [Import Into Tasker](#cmd-edit-task-save-to-android-import-into-tasker) | Command | Edit Task &gt; Save To Android | This puts the Task straight into Tasker's live configuration on the Android device. |
| [In this action](#cmd-find-replace-in-this-action) | Pulldown | Map / Diagram / Tree View Toolbar &gt; Find/Replace |  |
| [Indent Option](#cmd-indent-option) | Pulldown | Main Window | Set the indentation amount for If/Then/Else blocks. |
| [Just Display Everything!](#cmd-just-display-everything) | Option | Main Window |  |
| [Keep Contents](#cmd-edit-project-delete-project-keep-contents) | Command | Edit Project &gt; Delete Project |  |
| [Landscape](#cmd-add-scene-legacy-scene-landscape) | Option | Add Scene &gt; Legacy Scene | This Scene has no landscape layout of its own (its size is -1). |
| [Landscape](#cmd-edit-scene-landscape) | Option | Edit Scene | This Scene has no landscape layout of its own (its size is -1). |
| [Landscape](#cmd-landscape) | Option | Item Layout Designer | This Scene has no landscape layout of its own (its size is -1). |
| [Landscape](#cmd-landscape-2) | Option | Scene Preview Window | Turn the screen on its side and let the layout re-flow into it. |
| [Language Optionmenu](#cmd-language-optionmenu) | Pulldown | Main Window |  |
| [Last Day Of Month](#cmd-add-profile-last-day-of-month) | Option | Add Profile |  |
| [Last Day Of Month](#cmd-edit-profile-last-day-of-month) | Option | Edit Profile |  |
| [Legacy Scene](#cmd-add-scene-legacy-scene) | Command | Add Scene |  |
| [Link](#cmd-add-profile-link) | Command | Add Profile |  |
| [Link](#cmd-edit-profile-link) | Command | Edit Profile |  |
| [List Helper Tasks](#cmd-get-xml-from-android-device-list-helper-tasks) | Command | Get XML from Android Device | Lists the 'MapTasker ...' Tasks this program has installed on the Android device, and says which are left over from an earlier version. |
| [List Unnamed Items](#cmd-list-unnamed-items) | Option | Main Window | Include unnamed Profiles and Tasks in the four pulldowns above. |
| [List XML Files](#cmd-get-xml-from-android-device-list-xml-files) | Command | Get XML from Android Device | List the XML files found on the Android device so you can select one rather than typing its location. |
| [Map](#cmd-map) | Command | Main Window |  |
| [Mode](#cmd-find-replace-mode) | Option | Map / Diagram / Tree View Toolbar &gt; Find/Replace |  |
| [Move](#cmd-edit-task-move) | Command | Edit Task |  |
| [Narrow to Project](#cmd-find-replace-narrow-to-project) | Pulldown | Map / Diagram / Tree View Toolbar &gt; Find/Replace |  |
| [None](#cmd-add-profile-none) | Command | Add Profile |  |
| [None](#cmd-edit-profile-none) | Command | Edit Profile |  |
| [Notify Timeout Optionmenu](#cmd-notify-timeout-optionmenu) | Pulldown | Main Window | How long a pop-up message stays on screen before it disappears. |
| [Odd](#cmd-add-profile-odd) | Command | Add Profile |  |
| [Odd](#cmd-edit-profile-odd) | Command | Edit Profile |  |
| [Ok](#cmd-add-profile-add-task-ok) | Command | Add Profile &gt; Add Task | Keeps what this dialog holds and closes it. |
| [Ok](#cmd-add-profile-ok) | Command | Add Profile | Keeps what this dialog holds and closes it. |
| [Ok](#cmd-add-project-ok) | Command | Add Project | Keeps what this dialog holds and closes it. |
| [Ok](#cmd-add-scene-legacy-scene-ok) | Command | Add Scene &gt; Legacy Scene | Keeps what this dialog holds and closes it. |
| [Ok](#cmd-add-task-ok) | Command | Add Task | Keeps what this dialog holds and closes it. |
| [Ok](#cmd-edit-profile-add-task-ok) | Command | Edit Profile &gt; Add Task | Keeps what this dialog holds and closes it. |
| [Ok](#cmd-edit-profile-ok) | Command | Edit Profile | Keeps what this dialog holds and closes it. |
| [Ok](#cmd-edit-scene-ok) | Command | Edit Scene | Keeps what this dialog holds and closes it. |
| [Ok](#cmd-edit-task-ok) | Command | Edit Task | Keeps what this dialog holds and closes it. |
| [Ok](#cmd-get-local-xml-file-ok) | Command | Get Local XML File | Keeps what this dialog holds and closes it. |
| [Ok](#cmd-ok) | Command | Action Condition | Keeps what this dialog holds and closes it. |
| [OK](#cmd-show-edit-api-key-s-ok) | Command | Show/Edit API Key(s) | Keeps what this dialog holds and closes it. |
| [Only the matching text](#cmd-find-replace-only-the-matching-text) | Option | Map / Diagram / Tree View Toolbar &gt; Find/Replace |  |
| [Open View In New Window](#cmd-open-view-in-new-window) | Option | Main Window | When enabled, each Map/Diagram request opens in its own new window/tab, so you can keep earlier ones up alongside it to compare. |
| [Operator](#cmd-operator) | Pulldown | Action Condition |  |
| [Overwrite](#cmd-overwrite) | Command | Overwrite Confirmation |  |
| [Palette](#cmd-add-scene-legacy-scene-palette) | Command | Add Scene &gt; Legacy Scene | Pick one of Material's own colour roles. |
| [Palette](#cmd-edit-scene-palette) | Command | Edit Scene | Pick one of Material's own colour roles. |
| [Pick](#cmd-add-profile-add-task-pick) | Command | Add Profile &gt; Add Task | Choose from the Applications named in the loaded configuration. |
| [Pick](#cmd-add-profile-pick) | Command | Add Profile | Fill all three fields in from the loaded configuration. |
| [Pick](#cmd-add-scene-legacy-scene-pick) | Command | Add Scene &gt; Legacy Scene | Pick a Material icon. |
| [Pick](#cmd-add-task-pick) | Command | Add Task | Choose from the Applications named in the loaded configuration. |
| [Pick](#cmd-edit-profile-add-task-pick) | Command | Edit Profile &gt; Add Task | Choose from the Applications named in the loaded configuration. |
| [Pick](#cmd-edit-profile-pick) | Command | Edit Profile | Fill all three fields in from the loaded configuration. |
| [Pick](#cmd-edit-scene-pick) | Command | Edit Scene | Pick a Material icon. |
| [Pick](#cmd-edit-task-pick) | Command | Edit Task | Choose from the Applications named in the loaded configuration. |
| [Pick a Task](#cmd-add-profile-add-task-pick-a-task) | Pulldown | Add Profile &gt; Add Task |  |
| [Pick a Task](#cmd-add-scene-legacy-scene-pick-a-task) | Pulldown | Add Scene &gt; Legacy Scene |  |
| [Pick a Task](#cmd-add-task-pick-a-task) | Pulldown | Add Task |  |
| [Pick a Task](#cmd-edit-profile-add-task-pick-a-task) | Pulldown | Edit Profile &gt; Add Task |  |
| [Pick a Task](#cmd-edit-scene-pick-a-task) | Pulldown | Edit Scene |  |
| [Pick a Task](#cmd-edit-task-pick-a-task) | Pulldown | Edit Task |  |
| [Pick a Task](#cmd-pick-a-task) | Pulldown | Item Layout Designer |  |
| [Picker](#cmd-add-scene-legacy-scene-picker) | Command | Add Scene &gt; Legacy Scene | Pick from the Scene's environment and global variables. |
| [Picker](#cmd-edit-scene-picker) | Command | Edit Scene | Pick from the Scene's environment and global variables. |
| [Position](#cmd-add-profile-add-task-position) | Pulldown | Add Profile &gt; Add Task |  |
| [Position](#cmd-add-task-position) | Pulldown | Add Task |  |
| [Position](#cmd-edit-profile-add-task-position) | Pulldown | Edit Profile &gt; Add Task |  |
| [Position](#cmd-edit-task-position) | Pulldown | Edit Task |  |
| [Preview](#cmd-add-scene-legacy-scene-preview) | Command | Add Scene &gt; Legacy Scene | Draws this Scene as a picture in the main window -- including the components you have added or changed here but not yet saved. |
| [Preview](#cmd-edit-scene-preview) | Command | Edit Scene | Draws this Scene as a picture in the main window -- including the components you have added or changed here but not yet saved. |
| [Preview](#cmd-find-replace-preview) | Command | Map / Diagram / Tree View Toolbar &gt; Find/Replace | Display the Scene being edited as it will appear. |
| [Profile](#cmd-profile) | Pulldown | Main Window |  |
| [Profiles Per Line](#cmd-profiles-per-line) | Pulldown | Map / Diagram / Tree View Toolbar | (Diagram only) The number of Profiles drawn side-by-side on a single line. |
| [Project](#cmd-project) | Pulldown | Main Window |  |
| [Rebuild](#cmd-rebuild) | Command | Map / Diagram / Tree View Toolbar |  |
| [Redo](#cmd-redo) | Command | Main Window | Reapply the change most recently backed out by 'Undo'. |
| [Refresh](#cmd-refresh) | Command | Scene Preview Window |  |
| [Remove](#cmd-add-profile-add-task-remove) | Command | Add Profile &gt; Add Task |  |
| [Remove](#cmd-add-profile-remove) | Command | Add Profile |  |
| [Remove](#cmd-add-task-remove) | Command | Add Task |  |
| [Remove](#cmd-edit-profile-add-task-remove) | Command | Edit Profile &gt; Add Task |  |
| [Remove](#cmd-edit-profile-remove) | Command | Edit Profile |  |
| [Remove background](#cmd-add-scene-legacy-scene-remove-background) | Command | Add Scene &gt; Legacy Scene |  |
| [Remove background](#cmd-edit-scene-remove-background) | Command | Edit Scene |  |
| [Remove background](#cmd-remove-background) | Command | Item Layout Designer |  |
| [Rename](#cmd-add-scene-legacy-scene-rename) | Command | Add Scene &gt; Legacy Scene | Tasks address this element by name (Element Text, Element Position, ... |
| [Rename](#cmd-add-scene-legacy-scene-rename-rename) | Command | Add Scene &gt; Legacy Scene &gt; Rename | Give the object being edited a new name. |
| [Rename](#cmd-edit-profile-rename) | Command | Edit Profile | Prompts for a new name and applies just that to the loaded backup, right now. |
| [Rename](#cmd-edit-profile-rename-rename) | Command | Edit Profile &gt; Rename | Give the object being edited a new name. |
| [Rename](#cmd-edit-project-rename) | Command | Edit Project | Prompts for a new name and applies it to the loaded backup, right now. |
| [Rename](#cmd-edit-project-rename-rename) | Command | Edit Project &gt; Rename | Give the object being edited a new name. |
| [Rename](#cmd-edit-scene-rename) | Command | Edit Scene | Tasks address this element by name (Element Text, Element Position, ... |
| [Rename](#cmd-edit-scene-rename-rename) | Command | Edit Scene &gt; Rename | Give the object being edited a new name. |
| [Rename](#cmd-edit-task-rename) | Command | Edit Task | Prompts for a new name and applies just that to the loaded backup, right now. |
| [Rename](#cmd-edit-task-rename-rename) | Command | Edit Task &gt; Rename | Give the object being edited a new name. |
| [Rename](#cmd-rename) | Command | Item Layout Designer | Tasks address this element by name (Element Text, Element Position, ... |
| [Rename](#cmd-rename-rename) | Command | Item Layout Designer &gt; Rename | Give the object being edited a new name. |
| [Rename this variable](#cmd-find-replace-rename-this-variable) | Pulldown | Map / Diagram / Tree View Toolbar &gt; Find/Replace |  |
| [Replace](#cmd-find-replace-replace) | Command | Map / Diagram / Tree View Toolbar &gt; Find/Replace | (Map and Diagram only) Ask the loaded configuration a question rather than searching the text on screen: every Task performing a given action, every Profile a given trigger fires, everything naming a given app or Scene. |
| [Replace](#cmd-find-replace-replace-2) | Tab | Map / Diagram / Tree View Toolbar &gt; Find/Replace | (Map and Diagram only) Ask the loaded configuration a question rather than searching the text on screen: every Task performing a given action, every Profile a given trigger fires, everything naming a given app or Scene. |
| [Replace this action](#cmd-find-replace-replace-this-action) | Pulldown | Map / Diagram / Tree View Toolbar &gt; Find/Replace |  |
| [Replace this Profile condition](#cmd-find-replace-replace-this-profile-condition) | Pulldown | Map / Diagram / Tree View Toolbar &gt; Find/Replace |  |
| [Report Issue](#cmd-report-issue) | Command | Main Window | Report any issues and/or suggestions to the developer. |
| [Reset](#cmd-reset) | Command | Map / Diagram / Tree View Toolbar | Back to the whole diagram: no zoom, nothing folded, nothing filtered. |
| [Reset Options](#cmd-reset-options) | Command | Main Window | Reset all of the options to their default values, including colors, font used, and other settings. |
| [Reset to Default Colors](#cmd-reset-to-default-colors) | Command | Main Window | Restore every color to its default value. |
| [Restore Settings](#cmd-restore-settings) | Command | Main Window |  |
| [Run Analysis](#cmd-run-analysis) | Command | Main Window | Submit the selected Project/Profile/Task and prompt to the selected model. |
| [Save As File](#cmd-add-profile-add-task-save-to-android-save-as-file) | Command | Add Profile &gt; Add Task &gt; Save To Android | This will write the Task as a standalone file onto the Android device, under /Tasker/tasks. |
| [Save As File](#cmd-add-profile-save-to-android-save-as-file) | Command | Add Profile &gt; Save To Android | This will write the Profile as a standalone file onto the Android device, under /Tasker/profiles. |
| [Save As File](#cmd-add-task-save-to-android-save-as-file) | Command | Add Task &gt; Save To Android | This will write the Task as a standalone file onto the Android device, under /Tasker/tasks. |
| [Save As File](#cmd-edit-profile-add-task-save-to-android-save-as-file) | Command | Edit Profile &gt; Add Task &gt; Save To Android | This will write the Task as a standalone file onto the Android device, under /Tasker/tasks. |
| [Save As File](#cmd-edit-profile-save-to-android-save-as-file) | Command | Edit Profile &gt; Save To Android | This will write the Profile as a standalone file onto the Android device, under /Tasker/profiles. |
| [Save As File](#cmd-edit-project-save-to-android-save-as-file) | Command | Edit Project &gt; Save To Android | This will write the Project, and everything in it, as a standalone file onto the Android device, under /Tasker/projects. |
| [Save As File](#cmd-edit-scene-save-to-android-save-as-file) | Command | Edit Scene &gt; Save To Android | This will write the Scene as a standalone file onto the Android device, under /Tasker/scenes. |
| [Save As File](#cmd-edit-task-save-to-android-save-as-file) | Command | Edit Task &gt; Save To Android | This will write the Task as a standalone file onto the Android device, under /Tasker/tasks. |
| [Save Preview](#cmd-find-replace-save-preview) | Command | Map / Diagram / Tree View Toolbar &gt; Find/Replace |  |
| [Save Results](#cmd-find-replace-save-results) | Command | Map / Diagram / Tree View Toolbar &gt; Find/Replace | Save the 'Find/Replace' results to a text file. |
| [Save Settings](#cmd-save-settings) | Command | Main Window |  |
| [Save To Android](#cmd-add-profile-add-task-save-to-android) | Command | Add Profile &gt; Add Task | Write the object back to your Android device. |
| [Save To Android](#cmd-add-profile-save-to-android) | Command | Add Profile | This will write the Profile as a standalone file onto your Android device, under /Tasker/profiles -- it does not import it into Tasker's live configuration. |
| [Save To Android](#cmd-add-task-save-to-android) | Command | Add Task | Write the object back to your Android device. |
| [Save To Android](#cmd-edit-profile-add-task-save-to-android) | Command | Edit Profile &gt; Add Task | Write the object back to your Android device. |
| [Save To Android](#cmd-edit-profile-save-to-android) | Command | Edit Profile | This will write the Profile as a standalone file onto your Android device, under /Tasker/profiles -- it does not import it into Tasker's live configuration. |
| [Save To Android](#cmd-edit-project-save-to-android) | Command | Edit Project | This will write the Project, and everything in it -- every Profile and Task -- as a standalone file onto your Android device, under /Tasker/projects -- it does not import it into Tasker's live configuration. |
| [Save To Android](#cmd-edit-scene-save-to-android) | Command | Edit Scene | This will write the Scene as a standalone file onto your Android device, under /Tasker/scenes -- it does not import it into Tasker's live configuration. |
| [Save To Android](#cmd-edit-task-save-to-android) | Command | Edit Task | This opens a choice of two: write the Task as a standalone file onto your Android device under /Tasker/tasks, or import it straight into Tasker's live configuration. |
| [Save To Current File](#cmd-add-profile-add-task-save-to-current-file) | Command | Add Profile &gt; Add Task | Saves the entire backup -- every Project, Profile and Task in it, not just this one -- with the new Task added to it, the same way 'Ok' adds it. |
| [Save To Current File](#cmd-add-profile-save-to-current-file) | Command | Add Profile | Saves the entire backup -- every Project, Profile and Task in it, not just this one -- with the new Profile added to its Project, the same way 'Ok' adds it. |
| [Save To Current File](#cmd-add-task-save-to-current-file) | Command | Add Task | Saves the entire backup -- every Project, Profile and Task in it, not just this one -- with the new Task added to it, the same way 'Ok' adds it. |
| [Save To Current File](#cmd-edit-profile-add-task-save-to-current-file) | Command | Edit Profile &gt; Add Task | Saves the entire backup -- every Project, Profile and Task in it, not just this one -- with the new Task added to it, the same way 'Ok' adds it. |
| [Save To Current File](#cmd-edit-profile-save-to-current-file) | Command | Edit Profile | Saves the entire backup -- every Project, Profile and Task in it, not just this Profile -- with this dialog's edits applied, the same ones 'Ok' would keep. |
| [Save To Current File](#cmd-edit-project-save-to-current-file) | Command | Edit Project | Saves the entire backup -- every Project, Profile and Task in it, not just this Project -- including every edit made anywhere in this session. |
| [Save To Current File](#cmd-edit-scene-save-to-current-file) | Command | Edit Scene | Saves the entire backup -- every Project, Profile, Task and Scene in it, not just this Scene -- including every edit made anywhere in this session. |
| [Save To Current File](#cmd-edit-task-save-to-current-file) | Command | Edit Task | Saves the entire backup -- every Project, Profile and Task in it, not just this Task -- with this dialog's edits applied, the same ones 'Ok' would keep. |
| [Scene](#cmd-scene) | Pulldown | Main Window |  |
| [Screen](#cmd-screen) | Pulldown | Scene Preview Window | A Version 2 Scene has no size of its own -- it lays itself out inside whatever screen it is shown on, so there is nothing in the backup file to draw it at. |
| [screen_variable_changed](#cmd-add-scene-legacy-scene-add-handler-screen-variable-changed) | Menu item | Add Scene &gt; Legacy Scene &gt; Add handler |  |
| [screen_variable_changed](#cmd-edit-scene-add-handler-screen-variable-changed) | Menu item | Edit Scene &gt; Add handler |  |
| [Search](#cmd-search) | Command | Map / Diagram / Tree View Toolbar | The 'Search' button will search for and highlight every instance of the case-insensitive string entered in the search box, starting at the top of the data. |
| [Select Category to Colorize](#cmd-select-category-to-colorize) | Pulldown | Main Window |  |
| [Show When](#cmd-add-scene-legacy-scene-show-when) | Command | Add Scene &gt; Legacy Scene | Pick from the Scene's environment and global variables. |
| [Show When](#cmd-edit-scene-show-when) | Command | Edit Scene | Pick from the Scene's environment and global variables. |
| [Show/Edit API Key(s)](#cmd-show-edit-api-key-s) | Command | Main Window |  |
| [Snap](#cmd-add-scene-legacy-scene-snap) | Pulldown | Add Scene &gt; Legacy Scene | Round dragged positions and sizes to this many pixels. |
| [Snap](#cmd-edit-scene-snap) | Pulldown | Edit Scene | Round dragged positions and sizes to this many pixels. |
| [Snap](#cmd-snap) | Pulldown | Item Layout Designer | Round dragged positions and sizes to this many pixels. |
| [Snap](#cmd-snap-2) | Pulldown | Scene Preview Window | Round dragged positions and sizes to this many pixels. |
| [Specific Name](#cmd-specific-name) | Tab | Main Window | enter a single, specific named item to display... |
| [State](#cmd-add-scene-legacy-scene-state) | Pulldown | Add Scene &gt; Legacy Scene | Dynamic and Select Variable are worked out when the Scene is shown. |
| [State](#cmd-edit-scene-state) | Pulldown | Edit Scene | Dynamic and Select Variable are worked out when the Scene is shown. |
| [State Type](#cmd-add-profile-state-type) | Pulldown | Add Profile |  |
| [State Type](#cmd-edit-profile-state-type) | Pulldown | Edit Profile |  |
| [Submit](#cmd-change-prompt-submit) | Command | Change Prompt |  |
| [Task](#cmd-task) | Pulldown | Main Window |  |
| [Text density](#cmd-text-density) | Pulldown | Scene Preview Window | A Scene's element positions are stored in device pixels, but its text sizes are stored in Android's sp units. |
| [text_changed](#cmd-add-scene-legacy-scene-add-handler-text-changed) | Menu item | Add Scene &gt; Legacy Scene &gt; Add handler |  |
| [text_changed](#cmd-edit-scene-add-handler-text-changed) | Menu item | Edit Scene &gt; Add handler |  |
| [Tile](#cmd-add-scene-legacy-scene-pick-tile) | Command | Add Scene &gt; Legacy Scene &gt; Pick |  |
| [Tile](#cmd-edit-scene-pick-tile) | Command | Edit Scene &gt; Pick |  |
| [Toggle Wrap](#cmd-toggle-wrap) | Command | Map / Diagram / Tree View Toolbar | Turn line wrapping on or off in the displayed output. |
| [Top](#cmd-top) | Command | Map / Diagram / Tree View Toolbar |  |
| [Tree](#cmd-tree) | Command | Main Window |  |
| [Undo](#cmd-add-scene-legacy-scene-undo) | Command | Add Scene &gt; Legacy Scene | Back out the most recent Add/Edit/Delete/Rename change made to the loaded XML. |
| [Undo](#cmd-edit-scene-undo) | Command | Edit Scene | Back out the most recent Add/Edit/Delete/Rename change made to the loaded XML. |
| [Undo](#cmd-undo) | Command | Main Window | Take back the last change made to the loaded XML -- an edit, an Add, a Delete or a Rename, in any of the Edit panels. |
| [Undo](#cmd-undo-2) | Command | Item Layout Designer | Back out the most recent Add/Edit/Delete/Rename change made to the loaded XML. |
| [Unlink](#cmd-add-profile-unlink) | Command | Add Profile |  |
| [Unlink](#cmd-edit-profile-unlink) | Command | Edit Profile |  |
| [Upgrade to Latest Version](#cmd-upgrade-to-latest-version) | Command | New Version Notice |  |
| [Use](#cmd-add-profile-add-task-pick-use) | Command | Add Profile &gt; Add Task &gt; Pick | Uses what is entered or selected above, and closes the picker. |
| [Use](#cmd-add-profile-pick-use) | Command | Add Profile &gt; Pick | Uses what is entered or selected above, and closes the picker. |
| [Use](#cmd-add-task-pick-use) | Command | Add Task &gt; Pick | Uses what is entered or selected above, and closes the picker. |
| [Use](#cmd-edit-profile-add-task-pick-use) | Command | Edit Profile &gt; Add Task &gt; Pick | Uses what is entered or selected above, and closes the picker. |
| [Use](#cmd-edit-profile-pick-use) | Command | Edit Profile &gt; Pick | Uses what is entered or selected above, and closes the picker. |
| [Use](#cmd-edit-task-pick-use) | Command | Edit Task &gt; Pick | Uses what is entered or selected above, and closes the picker. |
| [Use Selected](#cmd-add-profile-add-task-pick-use-selected) | Command | Add Profile &gt; Add Task &gt; Pick | Uses what is selected in the list above, and closes the picker. |
| [Use Selected](#cmd-add-task-pick-use-selected) | Command | Add Task &gt; Pick | Uses what is selected in the list above, and closes the picker. |
| [Use Selected](#cmd-edit-profile-add-task-pick-use-selected) | Command | Edit Profile &gt; Add Task &gt; Pick | Uses what is selected in the list above, and closes the picker. |
| [Use Selected](#cmd-edit-task-pick-use-selected) | Command | Edit Task &gt; Pick | Uses what is selected in the list above, and closes the picker. |
| [Variable](#cmd-add-scene-legacy-scene-variable) | Command | Add Scene &gt; Legacy Scene | Pick from the Scene's environment and global variables. |
| [Variable](#cmd-edit-scene-variable) | Command | Edit Scene | Pick from the Scene's environment and global variables. |
| [Variable Xref](#cmd-variable-xref) | Command | Main Window | Trace every %variable in the loaded XML: where each one is set, where it is read, which are read but never set, which are set but never read, and which near-identical names (%MyVar against %Myvar) are likely typos. |
| [Viewlimit Optionmenu](#cmd-viewlimit-optionmenu) | Pulldown | Main Window | Select the maximum number of items to display in the view to be allowed. |
| [What's New?](#cmd-what-s-new) | Command | New Version Notice |  |
| [Zoom](#cmd-zoom) | Pulldown | Scene Preview Window |  |
| [Zoom In](#cmd-zoom-in) | Command | Map / Diagram / Tree View Toolbar | Zoom in. |
| [Zoom Out](#cmd-zoom-out) | Command | Map / Diagram / Tree View Toolbar | Zoom out. |

## Main Window

_Initializes the main GUI screen layout using NiceGUI with split sidebars._

<a id="cmd-ai-model"></a>
### AI Model

**Path:** Main Window &gt; AI Model  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiutils.py` line 164</sub>

<a id="cmd-undo"></a>
### Undo

**Path:** Main Window &gt; Undo  
**Kind:** Command

Take back the last change made to the loaded XML -- an edit, an Add, a Delete or a Rename, in any of the Edit panels.

This changes what is loaded, not any file: nothing on disk or on the Android device is touched.

<sub>Source: `guiwins.py` line 420</sub>

<a id="cmd-redo"></a>
### Redo

**Path:** Main Window &gt; Redo  
**Kind:** Command

Reapply the change most recently backed out by 'Undo'.

<sub>Source: `guiwins.py` line 425</sub>

<a id="cmd-edit-history"></a>
### Edit History

**Path:** Main Window &gt; Edit History  
**Kind:** Command

List every change made to the loaded XML this session, newest first.

Opens **Edit History**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 443</sub>

<a id="cmd-edit-history-close"></a>
#### Close

**Path:** Main Window &gt; Edit History &gt; Close  
**Kind:** Command

Closes this window without changing anything.

<sub>Source: `guiwins.py` line 403</sub>

<a id="cmd-buy-me-a-coffee"></a>
### Buy Me A Coffee

**Path:** Main Window &gt; Buy Me A Coffee  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiutils.py` line 1340</sub>

<a id="cmd-dark-mode"></a>
### Dark Mode

**Path:** Main Window &gt; Dark Mode  
**Kind:** Option

Switch the GUI between light and dark appearance.

<sub>Source: `guiwins.py` line 11821</sub>

<a id="cmd-detail-level"></a>
### Detail Level

**Path:** Main Window &gt; Detail Level  
**Kind:** Pulldown

0 = least detail, 5 = most detail.

<sub>Source: `guiwins.py` line 11845</sub>

<a id="cmd-just-display-everything"></a>
### Just Display Everything!

**Path:** Main Window &gt; Just Display Everything!  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 11857</sub>

<a id="cmd-display-conditions"></a>
### Display Conditions

**Path:** Main Window &gt; Display Conditions  
**Kind:** Option

Turn on the display of Profile and Task conditions.

<sub>Source: `guiwins.py` line 11862</sub>

<a id="cmd-display-taskernet-info"></a>
### Display TaskerNet Info

**Path:** Main Window &gt; Display TaskerNet Info  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 11867</sub>

<a id="cmd-display-tasker-preferences"></a>
### Display Tasker Preferences

**Path:** Main Window &gt; Display Tasker Preferences  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 11872</sub>

<a id="cmd-hide-task-details-under-twisty"></a>
### Hide Task Details Under Twisty

**Path:** Main Window &gt; Hide Task Details Under Twisty  
**Kind:** Option

hide Task information within ► and click to display.

<sub>Source: `guiwins.py` line 11877</sub>

<a id="cmd-display-directory"></a>
### Display Directory

**Path:** Main Window &gt; Display Directory  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 11882</sub>

<a id="cmd-display-prettier-output"></a>
### Display Prettier Output

**Path:** Main Window &gt; Display Prettier Output  
**Kind:** Option

Make the output more human-readable by adding newlines and indentation for all arguments.

<sub>Source: `guiwins.py` line 11887</sub>

<a id="cmd-get-local-xml-file"></a>
### Get Local XML File

**Path:** Main Window &gt; Get Local XML File  
**Kind:** Command

Fetch XML from a local drive on this computer.

The XML fetched will become the current source for MapTasker commands.

Opens **Local File Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 11916</sub>

<a id="cmd-get-local-xml-file-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Get Local XML File &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `getfile.py` line 50</sub>

<a id="cmd-get-local-xml-file-ok"></a>
#### Ok

**Path:** Main Window &gt; Get Local XML File &gt; Ok  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `getfile.py` line 51</sub>

<a id="cmd-get-local-xml-file-drives"></a>
#### Drives

**Path:** Main Window &gt; Get Local XML File &gt; Drives  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `getfile.py` line 60</sub>

<a id="cmd-exit"></a>
### Exit

**Path:** Main Window &gt; Exit  
**Kind:** Command

Exit the program (quit).

<sub>Source: `guiwins.py` line 11929</sub>

<a id="cmd-close-tabs-on-exit"></a>
### Close Tabs On Exit

**Path:** Main Window &gt; Close Tabs On Exit  
**Kind:** Option

When enabled, clicking 'Exit' also closes the main MapTasker window and any Map/Diagram windows/tabs it opened.

When disabled, 'Exit' shuts down MapTasker but leaves those windows/tabs open.

<sub>Source: `guiwins.py` line 11938</sub>

<a id="cmd-open-view-in-new-window"></a>
### Open View In New Window

**Path:** Main Window &gt; Open View In New Window  
**Kind:** Option

When enabled, each Map/Diagram request opens in its own new window/tab, so you can keep earlier ones up alongside it to compare.

When disabled, a request reuses that view's existing window/tab, replacing what's in it.

Leave it off unless you want to compare: a brand new window/tab is the one your browser may block, since it gets opened once the view has finished building rather than the instant you click.

<sub>Source: `guiwins.py` line 11953</sub>

<a id="cmd-map"></a>
### Map

**Path:** Main Window &gt; Map  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 11979</sub>

<a id="cmd-diagram"></a>
### Diagram

**Path:** Main Window &gt; Diagram  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 11982</sub>

<a id="cmd-tree"></a>
### Tree

**Path:** Main Window &gt; Tree  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 11985</sub>

<a id="cmd-health-check"></a>
### Health Check

**Path:** Main Window &gt; Health Check  
**Kind:** Command

Scan the loaded XML for broken references, unreferenced Tasks, Profiles and Scenes, and naming problems.

Results are displayed here and saved to a text file in the current directory.

<sub>Source: `guiwins.py` line 11994</sub>

<a id="cmd-compare-files"></a>
### Compare Files

**Path:** Main Window &gt; Compare Files  
**Kind:** Command

Compare another XML file against the loaded one: what was added, removed, renamed and changed.

Use it to see what a TaskerNet import brought in, what an edit changed, or what is different between two backups.

If the loaded file came from 'Save to Current File', the file it was saved from is offered directly.

Results are displayed here and saved to a text file in the current directory.

Opens **Compare Files**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12016</sub>

<a id="cmd-compare-files-choose-another-file"></a>
#### Choose another file...

**Path:** Main Window &gt; Compare Files &gt; Choose another file...  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `userintr.py` line 236</sub>

<a id="cmd-compare-files-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Compare Files &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `userintr.py` line 242</sub>

<a id="cmd-variable-xref"></a>
### Variable Xref

**Path:** Main Window &gt; Variable Xref  
**Kind:** Command

Trace every %variable in the loaded XML: where each one is set, where it is read, which are read but never set, which are set but never read, and which near-identical names (%MyVar against %Myvar) are likely typos.

Searched: Task actions and their conditions, plugin configuration, Profile contexts and Scenes.

Results are displayed here and saved to a text file in the current directory.

<sub>Source: `guiwins.py` line 12041</sub>

<a id="cmd-clear"></a>
### Clear

**Path:** Main Window &gt; Clear  
**Kind:** Command

Clear the Map/Diagram/Tree view data currently held and displayed.

<sub>Source: `guiwins.py` line 12062</sub>

<a id="cmd-specific-name"></a>
### Specific Name

**Path:** Main Window &gt; Specific Name  
**Kind:** Tab

enter a single, specific named item to display...

<sub>Source: `guiwins.py` line 12094</sub>

<a id="cmd-colors"></a>
### Colors

**Path:** Main Window &gt; Colors  
**Kind:** Tab

select colors for various elements of the display.

<sub>Source: `guiwins.py` line 12099</sub>

<a id="cmd-analyze"></a>
### Analyze

**Path:** Main Window &gt; Analyze  
**Kind:** Tab

Run the analysis for a Project, Profile, Task or Scene against an Ai model.

<sub>Source: `guiwins.py` line 12100</sub>

<a id="cmd-debug"></a>
### Debug

**Path:** Main Window &gt; Debug  
**Kind:** Tab

Display Runtime Settings option and turn on Debug mode.

<sub>Source: `guiwins.py` line 12101</sub>

<a id="cmd-project"></a>
### Project

**Path:** Main Window &gt; Project  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 12119</sub>

<a id="cmd-profile"></a>
### Profile

**Path:** Main Window &gt; Profile  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 12132</sub>

<a id="cmd-task"></a>
### Task

**Path:** Main Window &gt; Task  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 12145</sub>

<a id="cmd-scene"></a>
### Scene

**Path:** Main Window &gt; Scene  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 12158</sub>

<a id="cmd-list-unnamed-items"></a>
### List Unnamed Items

**Path:** Main Window &gt; List Unnamed Items  
**Kind:** Option

Include unnamed Profiles and Tasks in the four pulldowns above.

<sub>Source: `guiwins.py` line 12171</sub>

<a id="cmd-edit-project"></a>
### Edit Project

**Path:** Main Window &gt; Edit Project  
**Kind:** Command

Modify the object currently selected in the pulldowns above.

Opens **Edit Project**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12201</sub>

<a id="cmd-edit-project-enabled"></a>
#### Enabled

**Path:** Main Window &gt; Edit Project &gt; Enabled  
**Kind:** Option

Disables the Project in the loaded backup, right now -- like Rename, this takes effect immediately rather than waiting for a save, and Cancel does not undo it.

<sub>Source: `guiwins.py` line 2413</sub>

<a id="cmd-edit-project-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Edit Project &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2442</sub>

<a id="cmd-edit-project-delete-project"></a>
#### Delete Project

**Path:** Main Window &gt; Edit Project &gt; Delete Project  
**Kind:** Command

_No description is attached to this command in the source._

Opens **Delete Project**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 2443</sub>

<a id="cmd-edit-project-delete-project-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Project &gt; Delete Project &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 6991</sub>

<a id="cmd-edit-project-delete-project-keep-contents"></a>
##### Keep Contents

**Path:** Main Window &gt; Edit Project &gt; Delete Project &gt; Keep Contents  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 6992</sub>

<a id="cmd-edit-project-delete-project-delete-contents"></a>
##### Delete Contents

**Path:** Main Window &gt; Edit Project &gt; Delete Project &gt; Delete Contents  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7000</sub>

<a id="cmd-edit-project-rename"></a>
#### Rename

**Path:** Main Window &gt; Edit Project &gt; Rename  
**Kind:** Command

Prompts for a new name and applies it to the loaded backup, right now. The Project Name field above is read-only -- this is the only way to change it.

Opens **Rename**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 2447</sub>

<a id="cmd-edit-project-rename-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Project &gt; Rename &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 6887</sub>

<a id="cmd-edit-project-rename-rename"></a>
##### Rename

**Path:** Main Window &gt; Edit Project &gt; Rename &gt; Rename  
**Kind:** Command

Give the object being edited a new name.

<sub>Source: `guiwins.py` line 6888</sub>

<a id="cmd-edit-project-save-to-current-file"></a>
#### Save To Current File

**Path:** Main Window &gt; Edit Project &gt; Save To Current File  
**Kind:** Command

Saves the entire backup -- every Project, Profile and Task in it, not just this Project -- including every edit made anywhere in this session. It is written to a new, timestamped copy of the file currently loaded: backup.xml becomes backup_20260728_143005.xml. The file you loaded is never written to, so it is left exactly as it was. The app then switches to the new copy, which becomes the current file for any further editing and saving; saving again replaces the timestamp rather than adding a second one. This writes to this computer only -- nothing is sent to your Android device.

<sub>Source: `guiwins.py` line 2458</sub>

<a id="cmd-edit-project-save-to-android"></a>
#### Save To Android

**Path:** Main Window &gt; Edit Project &gt; Save To Android  
**Kind:** Command

This will write the Project, and everything in it -- every Profile and Task -- as a standalone file onto your Android device, under /Tasker/projects -- it does not import it into Tasker's live configuration.

The 'Http Server Example' Tasker Project must be installed and active on the Android device, with the server running.

The Android device must be on the same network, and the IP Address and Port must match its Tasker server settings. No authorization prompt is needed for this.

Opens **Save Project To Android**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 2479</sub>

<a id="cmd-edit-project-save-to-android-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Project &gt; Save To Android &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2542</sub>

<a id="cmd-edit-project-save-to-android-save-as-file"></a>
##### Save As File

**Path:** Main Window &gt; Edit Project &gt; Save To Android &gt; Save As File  
**Kind:** Command

This will write the Project, and everything in it, as a standalone file onto the Android device, under /Tasker/projects.

The IP Address and Port must match the Android device's Tasker server settings.

No authorization prompt is needed for this.

<sub>Source: `guiwins.py` line 2543</sub>

<a id="cmd-edit-project-save-to-android-import-into-tasker"></a>
##### Import Into Tasker

**Path:** Main Window &gt; Edit Project &gt; Save To Android &gt; Import Into Tasker  
**Kind:** Command

This copies the Project -- and every Profile and Task in it -- to the device and opens Android's 'Open with...' chooser for it. Pick Tasker, and its own import screen comes up; you then tap Import to finish, and nothing is imported until you do.

The Project is copied to /Tasker/projects under its own name first and offered from there, so it stays behind under a name you can find -- import it by hand from Tasker if the import screen does not come up. You will be asked before it replaces a file already at that path.

The 'Http Server Example' Tasker Project must be installed and running, and Tasker must be 6.2 or higher.

The device will ask you to authorize MapTasker the first time.

<sub>Source: `guiwins.py` line 2565</sub>

<a id="cmd-edit-project-export-project"></a>
#### Export Project

**Path:** Main Window &gt; Edit Project &gt; Export Project  
**Kind:** Command

Saves this Project, and everything in it -- every Profile and Task -- as one standalone file.

<sub>Source: `guiwins.py` line 2499</sub>

<a id="cmd-add-project"></a>
### Add Project

**Path:** Main Window &gt; Add Project  
**Kind:** Command

Create a new object and add it to the loaded XML.

Opens **Add Project**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12209</sub>

<a id="cmd-add-project-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Add Project &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2351</sub>

<a id="cmd-add-project-ok"></a>
#### Ok

**Path:** Main Window &gt; Add Project &gt; Ok  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `guiwins.py` line 2352</sub>

<a id="cmd-edit-profile"></a>
### Edit Profile

**Path:** Main Window &gt; Edit Profile  
**Kind:** Command

Modify the object currently selected in the pulldowns above.

Opens **Edit Profile**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12218</sub>

<a id="cmd-edit-profile-pick"></a>
#### Pick

**Path:** Main Window &gt; Edit Profile &gt; Pick  
**Kind:** Command

Fill all three fields in from the loaded configuration.

Opens **App Entry Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 948</sub>

<a id="cmd-edit-profile-pick-add"></a>
##### Add

**Path:** Main Window &gt; Edit Profile &gt; Pick &gt; Add  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-edit-profile-pick-use"></a>
##### Use

**Path:** Main Window &gt; Edit Profile &gt; Pick &gt; Use  
**Kind:** Command

Uses what is entered or selected above, and closes the picker.

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-edit-profile-pick-app-not-listed"></a>
##### App not listed?

**Path:** Main Window &gt; Edit Profile &gt; Pick &gt; App not listed?  
**Kind:** Command

Fetch the full list of installed applications from your Android device. What is listed now is only what this configuration already names.

Opens **Fetch Applications From Android Device**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 845</sub>

<a id="cmd-edit-profile-pick-app-not-listed-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Edit Profile &gt; Pick &gt; App not listed? &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 685</sub>

<a id="cmd-edit-profile-pick-app-not-listed-fetch"></a>
###### Fetch

**Path:** Main Window &gt; Edit Profile &gt; Pick &gt; App not listed? &gt; Fetch  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 686</sub>

<a id="cmd-edit-profile-pick-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Profile &gt; Pick &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 921</sub>

<a id="cmd-edit-profile-enabled"></a>
#### Enabled

**Path:** Main Window &gt; Edit Profile &gt; Enabled  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1748</sub>

<a id="cmd-edit-profile-unlink"></a>
#### Unlink

**Path:** Main Window &gt; Edit Profile &gt; Unlink  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1779</sub>

<a id="cmd-edit-profile-choose-a-task"></a>
#### Choose a Task

**Path:** Main Window &gt; Edit Profile &gt; Choose a Task  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1788</sub>

<a id="cmd-edit-profile-link"></a>
#### Link

**Path:** Main Window &gt; Edit Profile &gt; Link  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1797</sub>

<a id="cmd-edit-profile-add-task"></a>
#### Add Task

**Path:** Main Window &gt; Edit Profile &gt; Add Task  
**Kind:** Command

Create a new object and add it to the loaded XML.

Opens **Add Task**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 1808</sub>

<a id="cmd-edit-profile-add-task-pick-a-task"></a>
##### Pick a Task

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Pick a Task  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 554</sub>

<a id="cmd-edit-profile-add-task-pick"></a>
##### Pick

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Pick  
**Kind:** Command

Choose from the Applications named in the loaded configuration.

Opens **App Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 1070</sub>

<a id="cmd-edit-profile-add-task-pick-add"></a>
###### Add

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Pick &gt; Add  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-edit-profile-add-task-pick-use"></a>
###### Use

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Pick &gt; Use  
**Kind:** Command

Uses what is entered or selected above, and closes the picker.

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-edit-profile-add-task-pick-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Pick &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 832</sub>

<a id="cmd-edit-profile-add-task-pick-use-selected"></a>
###### Use Selected

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Pick &gt; Use Selected  
**Kind:** Command

Uses what is selected in the list above, and closes the picker.

<sub>Source: `guiwins.py` line 833</sub>

<a id="cmd-edit-profile-add-task-pick-app-not-listed"></a>
###### App not listed?

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Pick &gt; App not listed?  
**Kind:** Command

Fetch the full list of installed applications from your Android device. What is listed now is only what this configuration already names.

Opens **Fetch Applications From Android Device**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 845</sub>

<a id="cmd-edit-profile-add-task-pick-app-not-listed-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Pick &gt; App not listed? &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 685</sub>

<a id="cmd-edit-profile-add-task-pick-app-not-listed-fetch"></a>
###### Fetch

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Pick &gt; App not listed? &gt; Fetch  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 686</sub>

<a id="cmd-edit-profile-add-task-continue-task-after-error"></a>
##### Continue Task After Error

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Continue Task After Error  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1206</sub>

<a id="cmd-edit-profile-add-task-category"></a>
##### Category

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Category  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7194</sub>

<a id="cmd-edit-profile-add-task-position"></a>
##### Position

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Position  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7196</sub>

<a id="cmd-edit-profile-add-task-remove"></a>
##### Remove

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Remove  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7275</sub>

<a id="cmd-edit-profile-add-task-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 7342</sub>

<a id="cmd-edit-profile-add-task-ok"></a>
##### Ok

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Ok  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `guiwins.py` line 7343</sub>

<a id="cmd-edit-profile-add-task-save-to-current-file"></a>
##### Save To Current File

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Save To Current File  
**Kind:** Command

Saves the entire backup -- every Project, Profile and Task in it, not just this one -- with the new Task added to it, the same way 'Ok' adds it. It is written to a new, timestamped copy of the file currently loaded: backup.xml becomes backup_20260728_143005.xml. The file you loaded is never written to, so it is left exactly as it was. The app then switches to the new copy, which becomes the current file for any further editing and saving; saving again replaces the timestamp rather than adding a second one. This writes to this computer only -- nothing is sent to your Android device.

<sub>Source: `guiwins.py` line 7352</sub>

<a id="cmd-edit-profile-add-task-save-to-android"></a>
##### Save To Android

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Save To Android  
**Kind:** Command

Write the object back to your Android device.

Opens **Save To Android**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 7374</sub>

<a id="cmd-edit-profile-add-task-save-to-android-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Save To Android &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 1637</sub>

<a id="cmd-edit-profile-add-task-save-to-android-save-as-file"></a>
###### Save As File

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Save To Android &gt; Save As File  
**Kind:** Command

This will write the Task as a standalone file onto the Android device, under /Tasker/tasks.

The IP Address and Port must match the Android device's Tasker server settings.

No authorization prompt is needed for this.

<sub>Source: `guiwins.py` line 1638</sub>

<a id="cmd-edit-profile-add-task-save-to-android-import-into-tasker"></a>
###### Import Into Tasker

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Save To Android &gt; Import Into Tasker  
**Kind:** Command

This puts the Task straight into Tasker's live configuration on the Android device. Unlike a Profile, a Project or a Scene, no import screen and no tap on the device are needed -- Tasker's api/import takes a Task directly.

The Task is copied to /Tasker/tasks on the device first and imported from there, so the copy stays behind as a record of exactly what was imported. You will be asked before it replaces a file already at that path.

If Tasker does not report the Task after two attempts, that copy is handed to Android's 'Open with...' chooser instead, so you can import it by picking Tasker.

The 'Http Server Example' Tasker Project must be installed and running, and Tasker must be 6.2 or higher.

The device will ask you to authorize MapTasker the first time.

<sub>Source: `guiwins.py` line 1661</sub>

<a id="cmd-edit-profile-add-task-export-task"></a>
##### Export Task

**Path:** Main Window &gt; Edit Profile &gt; Add Task &gt; Export Task  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7383</sub>

<a id="cmd-edit-profile-delete-condition"></a>
#### Delete Condition

**Path:** Main Window &gt; Edit Profile &gt; Delete Condition  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1857</sub>

<a id="cmd-edit-profile-all"></a>
#### All

**Path:** Main Window &gt; Edit Profile &gt; All  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1982</sub>

<a id="cmd-edit-profile-none"></a>
#### None

**Path:** Main Window &gt; Edit Profile &gt; None  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1989</sub>

<a id="cmd-edit-profile-odd"></a>
#### Odd

**Path:** Main Window &gt; Edit Profile &gt; Odd  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1993</sub>

<a id="cmd-edit-profile-last-day-of-month"></a>
#### Last Day Of Month

**Path:** Main Window &gt; Edit Profile &gt; Last Day Of Month  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2024</sub>

<a id="cmd-edit-profile-remove"></a>
#### Remove

**Path:** Main Window &gt; Edit Profile &gt; Remove  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2054</sub>

<a id="cmd-edit-profile-add-app-entry"></a>
#### Add App Entry

**Path:** Main Window &gt; Edit Profile &gt; Add App Entry  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2061</sub>

<a id="cmd-edit-profile-condition-type"></a>
#### Condition Type

**Path:** Main Window &gt; Edit Profile &gt; Condition Type  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2071</sub>

<a id="cmd-edit-profile-event-type"></a>
#### Event Type

**Path:** Main Window &gt; Edit Profile &gt; Event Type  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2091</sub>

<a id="cmd-edit-profile-state-type"></a>
#### State Type

**Path:** Main Window &gt; Edit Profile &gt; State Type  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2107</sub>

<a id="cmd-edit-profile-add-condition"></a>
#### Add Condition

**Path:** Main Window &gt; Edit Profile &gt; Add Condition  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2130</sub>

<a id="cmd-edit-profile-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Edit Profile &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2180</sub>

<a id="cmd-edit-profile-delete-profile"></a>
#### Delete Profile

**Path:** Main Window &gt; Edit Profile &gt; Delete Profile  
**Kind:** Command

Deletes only this Profile. Its Entry/Exit Tasks are kept -- a Task is owned by the Project, not by the Profile, and the same Task can be used by other Profiles.

Opens **Delete Profile**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 2181</sub>

<a id="cmd-edit-profile-delete-profile-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Profile &gt; Delete Profile &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 6921</sub>

<a id="cmd-edit-profile-delete-profile-delete-profile"></a>
##### Delete Profile

**Path:** Main Window &gt; Edit Profile &gt; Delete Profile &gt; Delete Profile  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 6922</sub>

<a id="cmd-edit-profile-rename"></a>
#### Rename

**Path:** Main Window &gt; Edit Profile &gt; Rename  
**Kind:** Command

Prompts for a new name and applies just that to the loaded backup, right now. Everything else in this dialog stays pending until Ok/Save, and the dialog stays open so you can carry on editing.

Opens **Rename**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 2192</sub>

<a id="cmd-edit-profile-rename-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Profile &gt; Rename &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 6887</sub>

<a id="cmd-edit-profile-rename-rename"></a>
##### Rename

**Path:** Main Window &gt; Edit Profile &gt; Rename &gt; Rename  
**Kind:** Command

Give the object being edited a new name.

<sub>Source: `guiwins.py` line 6888</sub>

<a id="cmd-edit-profile-ok"></a>
#### Ok

**Path:** Main Window &gt; Edit Profile &gt; Ok  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `guiwins.py` line 2204</sub>

<a id="cmd-edit-profile-save-to-current-file"></a>
#### Save To Current File

**Path:** Main Window &gt; Edit Profile &gt; Save To Current File  
**Kind:** Command

Saves the entire backup -- every Project, Profile and Task in it, not just this Profile -- with this dialog's edits applied, the same ones 'Ok' would keep. It is written to a new, timestamped copy of the file currently loaded: backup.xml becomes backup_20260728_143005.xml. The file you loaded is never written to, so it is left exactly as it was. The app then switches to the new copy, which becomes the current file for any further editing and saving; saving again replaces the timestamp rather than adding a second one. This writes to this computer only -- nothing is sent to your Android device.

<sub>Source: `guiwins.py` line 2208</sub>

<a id="cmd-edit-profile-save-to-android"></a>
#### Save To Android

**Path:** Main Window &gt; Edit Profile &gt; Save To Android  
**Kind:** Command

This will write the Profile as a standalone file onto your Android device, under /Tasker/profiles -- it does not import it into Tasker's live configuration.

The 'Http Server Example' Tasker Project must be installed and active on the Android device, with the server running (see the README's Direct XML Retrieval notes).

The Android device must be on the same network, and the IP Address and Port must match its Tasker server settings. No authorization prompt is needed for this.

Opens **Save Profile To Android**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 2229</sub>

<a id="cmd-edit-profile-save-to-android-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Profile &gt; Save To Android &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2280</sub>

<a id="cmd-edit-profile-save-to-android-save-as-file"></a>
##### Save As File

**Path:** Main Window &gt; Edit Profile &gt; Save To Android &gt; Save As File  
**Kind:** Command

This will write the Profile as a standalone file onto the Android device, under /Tasker/profiles.

The IP Address and Port must match the Android device's Tasker server settings.

No authorization prompt is needed for this.

<sub>Source: `guiwins.py` line 2281</sub>

<a id="cmd-edit-profile-save-to-android-import-into-tasker"></a>
##### Import Into Tasker

**Path:** Main Window &gt; Edit Profile &gt; Save To Android &gt; Import Into Tasker  
**Kind:** Command

This copies the Profile to the device and opens Android's 'Open with...' chooser for it. Pick Tasker, and its own import screen comes up; you then tap Import to finish -- nothing is imported until you do.

The Profile is copied to /Tasker/profiles under its own name first and offered from there, so it stays behind under a name you can find -- import it by hand from Tasker if the import screen does not come up. You will be asked before it replaces a file already at that path.

The 'Http Server Example' Tasker Project must be installed and running, and Tasker must be 6.2 or higher.

The device will ask you to authorize MapTasker the first time.

<sub>Source: `guiwins.py` line 2305</sub>

<a id="cmd-edit-profile-export-profile"></a>
#### Export Profile

**Path:** Main Window &gt; Edit Profile &gt; Export Profile  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2248</sub>

<a id="cmd-add-profile"></a>
### Add Profile

**Path:** Main Window &gt; Add Profile  
**Kind:** Command

Create a new object and add it to the loaded XML.

Opens **Add Profile**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12226</sub>

<a id="cmd-add-profile-pick"></a>
#### Pick

**Path:** Main Window &gt; Add Profile &gt; Pick  
**Kind:** Command

Fill all three fields in from the loaded configuration.

Opens **App Entry Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 948</sub>

<a id="cmd-add-profile-pick-add"></a>
##### Add

**Path:** Main Window &gt; Add Profile &gt; Pick &gt; Add  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-add-profile-pick-use"></a>
##### Use

**Path:** Main Window &gt; Add Profile &gt; Pick &gt; Use  
**Kind:** Command

Uses what is entered or selected above, and closes the picker.

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-add-profile-pick-app-not-listed"></a>
##### App not listed?

**Path:** Main Window &gt; Add Profile &gt; Pick &gt; App not listed?  
**Kind:** Command

Fetch the full list of installed applications from your Android device. What is listed now is only what this configuration already names.

Opens **Fetch Applications From Android Device**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 845</sub>

<a id="cmd-add-profile-pick-app-not-listed-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Add Profile &gt; Pick &gt; App not listed? &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 685</sub>

<a id="cmd-add-profile-pick-app-not-listed-fetch"></a>
###### Fetch

**Path:** Main Window &gt; Add Profile &gt; Pick &gt; App not listed? &gt; Fetch  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 686</sub>

<a id="cmd-add-profile-pick-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Add Profile &gt; Pick &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 921</sub>

<a id="cmd-add-profile-enabled"></a>
#### Enabled

**Path:** Main Window &gt; Add Profile &gt; Enabled  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1748</sub>

<a id="cmd-add-profile-unlink"></a>
#### Unlink

**Path:** Main Window &gt; Add Profile &gt; Unlink  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1779</sub>

<a id="cmd-add-profile-choose-a-task"></a>
#### Choose a Task

**Path:** Main Window &gt; Add Profile &gt; Choose a Task  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1788</sub>

<a id="cmd-add-profile-link"></a>
#### Link

**Path:** Main Window &gt; Add Profile &gt; Link  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1797</sub>

<a id="cmd-add-profile-add-task"></a>
#### Add Task

**Path:** Main Window &gt; Add Profile &gt; Add Task  
**Kind:** Command

Create a new object and add it to the loaded XML.

Opens **Add Task**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 1808</sub>

<a id="cmd-add-profile-add-task-pick-a-task"></a>
##### Pick a Task

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Pick a Task  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 554</sub>

<a id="cmd-add-profile-add-task-pick"></a>
##### Pick

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Pick  
**Kind:** Command

Choose from the Applications named in the loaded configuration.

Opens **App Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 1070</sub>

<a id="cmd-add-profile-add-task-pick-add"></a>
###### Add

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Pick &gt; Add  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-add-profile-add-task-pick-use"></a>
###### Use

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Pick &gt; Use  
**Kind:** Command

Uses what is entered or selected above, and closes the picker.

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-add-profile-add-task-pick-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Pick &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 832</sub>

<a id="cmd-add-profile-add-task-pick-use-selected"></a>
###### Use Selected

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Pick &gt; Use Selected  
**Kind:** Command

Uses what is selected in the list above, and closes the picker.

<sub>Source: `guiwins.py` line 833</sub>

<a id="cmd-add-profile-add-task-pick-app-not-listed"></a>
###### App not listed?

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Pick &gt; App not listed?  
**Kind:** Command

Fetch the full list of installed applications from your Android device. What is listed now is only what this configuration already names.

Opens **Fetch Applications From Android Device**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 845</sub>

<a id="cmd-add-profile-add-task-pick-app-not-listed-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Pick &gt; App not listed? &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 685</sub>

<a id="cmd-add-profile-add-task-pick-app-not-listed-fetch"></a>
###### Fetch

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Pick &gt; App not listed? &gt; Fetch  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 686</sub>

<a id="cmd-add-profile-add-task-continue-task-after-error"></a>
##### Continue Task After Error

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Continue Task After Error  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1206</sub>

<a id="cmd-add-profile-add-task-category"></a>
##### Category

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Category  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7194</sub>

<a id="cmd-add-profile-add-task-position"></a>
##### Position

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Position  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7196</sub>

<a id="cmd-add-profile-add-task-remove"></a>
##### Remove

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Remove  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7275</sub>

<a id="cmd-add-profile-add-task-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 7342</sub>

<a id="cmd-add-profile-add-task-ok"></a>
##### Ok

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Ok  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `guiwins.py` line 7343</sub>

<a id="cmd-add-profile-add-task-save-to-current-file"></a>
##### Save To Current File

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Save To Current File  
**Kind:** Command

Saves the entire backup -- every Project, Profile and Task in it, not just this one -- with the new Task added to it, the same way 'Ok' adds it. It is written to a new, timestamped copy of the file currently loaded: backup.xml becomes backup_20260728_143005.xml. The file you loaded is never written to, so it is left exactly as it was. The app then switches to the new copy, which becomes the current file for any further editing and saving; saving again replaces the timestamp rather than adding a second one. This writes to this computer only -- nothing is sent to your Android device.

<sub>Source: `guiwins.py` line 7352</sub>

<a id="cmd-add-profile-add-task-save-to-android"></a>
##### Save To Android

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Save To Android  
**Kind:** Command

Write the object back to your Android device.

Opens **Save To Android**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 7374</sub>

<a id="cmd-add-profile-add-task-save-to-android-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Save To Android &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 1637</sub>

<a id="cmd-add-profile-add-task-save-to-android-save-as-file"></a>
###### Save As File

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Save To Android &gt; Save As File  
**Kind:** Command

This will write the Task as a standalone file onto the Android device, under /Tasker/tasks.

The IP Address and Port must match the Android device's Tasker server settings.

No authorization prompt is needed for this.

<sub>Source: `guiwins.py` line 1638</sub>

<a id="cmd-add-profile-add-task-save-to-android-import-into-tasker"></a>
###### Import Into Tasker

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Save To Android &gt; Import Into Tasker  
**Kind:** Command

This puts the Task straight into Tasker's live configuration on the Android device. Unlike a Profile, a Project or a Scene, no import screen and no tap on the device are needed -- Tasker's api/import takes a Task directly.

The Task is copied to /Tasker/tasks on the device first and imported from there, so the copy stays behind as a record of exactly what was imported. You will be asked before it replaces a file already at that path.

If Tasker does not report the Task after two attempts, that copy is handed to Android's 'Open with...' chooser instead, so you can import it by picking Tasker.

The 'Http Server Example' Tasker Project must be installed and running, and Tasker must be 6.2 or higher.

The device will ask you to authorize MapTasker the first time.

<sub>Source: `guiwins.py` line 1661</sub>

<a id="cmd-add-profile-add-task-export-task"></a>
##### Export Task

**Path:** Main Window &gt; Add Profile &gt; Add Task &gt; Export Task  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7383</sub>

<a id="cmd-add-profile-delete-condition"></a>
#### Delete Condition

**Path:** Main Window &gt; Add Profile &gt; Delete Condition  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1857</sub>

<a id="cmd-add-profile-all"></a>
#### All

**Path:** Main Window &gt; Add Profile &gt; All  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1982</sub>

<a id="cmd-add-profile-none"></a>
#### None

**Path:** Main Window &gt; Add Profile &gt; None  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1989</sub>

<a id="cmd-add-profile-odd"></a>
#### Odd

**Path:** Main Window &gt; Add Profile &gt; Odd  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1993</sub>

<a id="cmd-add-profile-last-day-of-month"></a>
#### Last Day Of Month

**Path:** Main Window &gt; Add Profile &gt; Last Day Of Month  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2024</sub>

<a id="cmd-add-profile-remove"></a>
#### Remove

**Path:** Main Window &gt; Add Profile &gt; Remove  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2054</sub>

<a id="cmd-add-profile-add-app-entry"></a>
#### Add App Entry

**Path:** Main Window &gt; Add Profile &gt; Add App Entry  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2061</sub>

<a id="cmd-add-profile-condition-type"></a>
#### Condition Type

**Path:** Main Window &gt; Add Profile &gt; Condition Type  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2071</sub>

<a id="cmd-add-profile-event-type"></a>
#### Event Type

**Path:** Main Window &gt; Add Profile &gt; Event Type  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2091</sub>

<a id="cmd-add-profile-state-type"></a>
#### State Type

**Path:** Main Window &gt; Add Profile &gt; State Type  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2107</sub>

<a id="cmd-add-profile-add-condition"></a>
#### Add Condition

**Path:** Main Window &gt; Add Profile &gt; Add Condition  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 2130</sub>

<a id="cmd-add-profile-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Add Profile &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 7070</sub>

<a id="cmd-add-profile-ok"></a>
#### Ok

**Path:** Main Window &gt; Add Profile &gt; Ok  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `guiwins.py` line 7071</sub>

<a id="cmd-add-profile-save-to-current-file"></a>
#### Save To Current File

**Path:** Main Window &gt; Add Profile &gt; Save To Current File  
**Kind:** Command

Saves the entire backup -- every Project, Profile and Task in it, not just this one -- with the new Profile added to its Project, the same way 'Ok' adds it. It is written to a new, timestamped copy of the file currently loaded: backup.xml becomes backup_20260728_143005.xml. The file you loaded is never written to, so it is left exactly as it was. The app then switches to the new copy, which becomes the current file for any further editing and saving; saving again replaces the timestamp rather than adding a second one. This writes to this computer only -- nothing is sent to your Android device.

<sub>Source: `guiwins.py` line 7075</sub>

<a id="cmd-add-profile-save-to-android"></a>
#### Save To Android

**Path:** Main Window &gt; Add Profile &gt; Save To Android  
**Kind:** Command

This will write the Profile as a standalone file onto your Android device, under /Tasker/profiles -- it does not import it into Tasker's live configuration.

The 'Http Server Example' Tasker Project (http://spoo.me/http_svr_example) must be installed and active on the Android device, with the server running (see the README's Direct XML Retrieval notes).

The Android device must be on the same network, and the IP Address and Port must match its Tasker server settings. No authorization prompt is needed for this.

Opens **Save Profile To Android**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 7096</sub>

<a id="cmd-add-profile-save-to-android-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Add Profile &gt; Save To Android &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2280</sub>

<a id="cmd-add-profile-save-to-android-save-as-file"></a>
##### Save As File

**Path:** Main Window &gt; Add Profile &gt; Save To Android &gt; Save As File  
**Kind:** Command

This will write the Profile as a standalone file onto the Android device, under /Tasker/profiles.

The IP Address and Port must match the Android device's Tasker server settings.

No authorization prompt is needed for this.

<sub>Source: `guiwins.py` line 2281</sub>

<a id="cmd-add-profile-save-to-android-import-into-tasker"></a>
##### Import Into Tasker

**Path:** Main Window &gt; Add Profile &gt; Save To Android &gt; Import Into Tasker  
**Kind:** Command

This copies the Profile to the device and opens Android's 'Open with...' chooser for it. Pick Tasker, and its own import screen comes up; you then tap Import to finish -- nothing is imported until you do.

The Profile is copied to /Tasker/profiles under its own name first and offered from there, so it stays behind under a name you can find -- import it by hand from Tasker if the import screen does not come up. You will be asked before it replaces a file already at that path.

The 'Http Server Example' Tasker Project must be installed and running, and Tasker must be 6.2 or higher.

The device will ask you to authorize MapTasker the first time.

<sub>Source: `guiwins.py` line 2305</sub>

<a id="cmd-add-profile-export-profile"></a>
#### Export Profile

**Path:** Main Window &gt; Add Profile &gt; Export Profile  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7115</sub>

<a id="cmd-edit-task"></a>
### Edit Task

**Path:** Main Window &gt; Edit Task  
**Kind:** Command

Modify the object currently selected in the pulldowns above.

Opens **Edit Task**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12235</sub>

<a id="cmd-edit-task-pick-a-task"></a>
#### Pick a Task

**Path:** Main Window &gt; Edit Task &gt; Pick a Task  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 554</sub>

<a id="cmd-edit-task-pick"></a>
#### Pick

**Path:** Main Window &gt; Edit Task &gt; Pick  
**Kind:** Command

Choose from the Applications named in the loaded configuration.

Opens **App Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 1070</sub>

<a id="cmd-edit-task-pick-add"></a>
##### Add

**Path:** Main Window &gt; Edit Task &gt; Pick &gt; Add  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-edit-task-pick-use"></a>
##### Use

**Path:** Main Window &gt; Edit Task &gt; Pick &gt; Use  
**Kind:** Command

Uses what is entered or selected above, and closes the picker.

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-edit-task-pick-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Task &gt; Pick &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 832</sub>

<a id="cmd-edit-task-pick-use-selected"></a>
##### Use Selected

**Path:** Main Window &gt; Edit Task &gt; Pick &gt; Use Selected  
**Kind:** Command

Uses what is selected in the list above, and closes the picker.

<sub>Source: `guiwins.py` line 833</sub>

<a id="cmd-edit-task-pick-app-not-listed"></a>
##### App not listed?

**Path:** Main Window &gt; Edit Task &gt; Pick &gt; App not listed?  
**Kind:** Command

Fetch the full list of installed applications from your Android device. What is listed now is only what this configuration already names.

Opens **Fetch Applications From Android Device**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 845</sub>

<a id="cmd-edit-task-pick-app-not-listed-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Edit Task &gt; Pick &gt; App not listed? &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 685</sub>

<a id="cmd-edit-task-pick-app-not-listed-fetch"></a>
###### Fetch

**Path:** Main Window &gt; Edit Task &gt; Pick &gt; App not listed? &gt; Fetch  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 686</sub>

<a id="cmd-edit-task-continue-task-after-error"></a>
#### Continue Task After Error

**Path:** Main Window &gt; Edit Task &gt; Continue Task After Error  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1206</sub>

<a id="cmd-edit-task-category"></a>
#### Category

**Path:** Main Window &gt; Edit Task &gt; Category  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1310</sub>

<a id="cmd-edit-task-position"></a>
#### Position

**Path:** Main Window &gt; Edit Task &gt; Position  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1312</sub>

<a id="cmd-edit-task-copy"></a>
#### Copy

**Path:** Main Window &gt; Edit Task &gt; Copy  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1406</sub>

<a id="cmd-edit-task-move"></a>
#### Move

**Path:** Main Window &gt; Edit Task &gt; Move  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1425</sub>

<a id="cmd-edit-task-delete"></a>
#### Delete

**Path:** Main Window &gt; Edit Task &gt; Delete  
**Kind:** Command

Remove the object being edited from the loaded XML.

<sub>Source: `guiwins.py` line 1438</sub>

<a id="cmd-edit-task-action-enabled"></a>
#### Action Enabled

**Path:** Main Window &gt; Edit Task &gt; Action Enabled  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1448</sub>

<a id="cmd-edit-task-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Edit Task &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 1520</sub>

<a id="cmd-edit-task-delete-task"></a>
#### Delete Task

**Path:** Main Window &gt; Edit Task &gt; Delete Task  
**Kind:** Command

Deletes this Task and every reference to it: it is removed from the Tasks of every Project that owns it, and from any Profile that runs it as its Entry/Exit Task. The Profiles themselves are kept.

Opens **Delete Task**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 1521</sub>

<a id="cmd-edit-task-delete-task-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Task &gt; Delete Task &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 6958</sub>

<a id="cmd-edit-task-delete-task-delete-task"></a>
##### Delete Task

**Path:** Main Window &gt; Edit Task &gt; Delete Task &gt; Delete Task  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 6959</sub>

<a id="cmd-edit-task-rename"></a>
#### Rename

**Path:** Main Window &gt; Edit Task &gt; Rename  
**Kind:** Command

Prompts for a new name and applies just that to the loaded backup, right now. Everything else in this dialog stays pending until Ok/Save, and the dialog stays open so you can carry on editing.

Opens **Rename**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 1533</sub>

<a id="cmd-edit-task-rename-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Task &gt; Rename &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 6887</sub>

<a id="cmd-edit-task-rename-rename"></a>
##### Rename

**Path:** Main Window &gt; Edit Task &gt; Rename &gt; Rename  
**Kind:** Command

Give the object being edited a new name.

<sub>Source: `guiwins.py` line 6888</sub>

<a id="cmd-edit-task-ok"></a>
#### Ok

**Path:** Main Window &gt; Edit Task &gt; Ok  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `guiwins.py` line 1545</sub>

<a id="cmd-edit-task-save-to-current-file"></a>
#### Save To Current File

**Path:** Main Window &gt; Edit Task &gt; Save To Current File  
**Kind:** Command

Saves the entire backup -- every Project, Profile and Task in it, not just this Task -- with this dialog's edits applied, the same ones 'Ok' would keep. It is written to a new, timestamped copy of the file currently loaded: backup.xml becomes backup_20260728_143005.xml. The file you loaded is never written to, so it is left exactly as it was. The app then switches to the new copy, which becomes the current file for any further editing and saving; saving again replaces the timestamp rather than adding a second one. This writes to this computer only -- nothing is sent to your Android device.

<sub>Source: `guiwins.py` line 1549</sub>

<a id="cmd-edit-task-save-to-android"></a>
#### Save To Android

**Path:** Main Window &gt; Edit Task &gt; Save To Android  
**Kind:** Command

This opens a choice of two: write the Task as a standalone file onto your Android device under /Tasker/tasks, or import it straight into Tasker's live configuration.

The 'Http Server Example' Tasker Project must be installed and active on the Android device, with the server running (see the README's Direct XML Retrieval notes), and Tasker must be 6.2 or higher.

The Android device must be on the same network, and the IP Address and Port must match its Tasker server settings.

The file write needs no authorization prompt; the import asks for one, and you must exit and restart Tasker to see an imported Task in the Tasker UI.

Opens **Save To Android**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 1570</sub>

<a id="cmd-edit-task-save-to-android-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Task &gt; Save To Android &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 1637</sub>

<a id="cmd-edit-task-save-to-android-save-as-file"></a>
##### Save As File

**Path:** Main Window &gt; Edit Task &gt; Save To Android &gt; Save As File  
**Kind:** Command

This will write the Task as a standalone file onto the Android device, under /Tasker/tasks.

The IP Address and Port must match the Android device's Tasker server settings.

No authorization prompt is needed for this.

<sub>Source: `guiwins.py` line 1638</sub>

<a id="cmd-edit-task-save-to-android-import-into-tasker"></a>
##### Import Into Tasker

**Path:** Main Window &gt; Edit Task &gt; Save To Android &gt; Import Into Tasker  
**Kind:** Command

This puts the Task straight into Tasker's live configuration on the Android device. Unlike a Profile, a Project or a Scene, no import screen and no tap on the device are needed -- Tasker's api/import takes a Task directly.

The Task is copied to /Tasker/tasks on the device first and imported from there, so the copy stays behind as a record of exactly what was imported. You will be asked before it replaces a file already at that path.

If Tasker does not report the Task after two attempts, that copy is handed to Android's 'Open with...' chooser instead, so you can import it by picking Tasker.

The 'Http Server Example' Tasker Project must be installed and running, and Tasker must be 6.2 or higher.

The device will ask you to authorize MapTasker the first time.

<sub>Source: `guiwins.py` line 1661</sub>

<a id="cmd-edit-task-export-task"></a>
#### Export Task

**Path:** Main Window &gt; Edit Task &gt; Export Task  
**Kind:** Command

This will save the Task directly to your current drive.

<sub>Source: `guiwins.py` line 1593</sub>

<a id="cmd-add-task"></a>
### Add Task

**Path:** Main Window &gt; Add Task  
**Kind:** Command

Create a new object and add it to the loaded XML.

Opens **Add Task**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12243</sub>

<a id="cmd-add-task-pick-a-task"></a>
#### Pick a Task

**Path:** Main Window &gt; Add Task &gt; Pick a Task  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 554</sub>

<a id="cmd-add-task-pick"></a>
#### Pick

**Path:** Main Window &gt; Add Task &gt; Pick  
**Kind:** Command

Choose from the Applications named in the loaded configuration.

Opens **App Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 1070</sub>

<a id="cmd-add-task-pick-add"></a>
##### Add

**Path:** Main Window &gt; Add Task &gt; Pick &gt; Add  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-add-task-pick-use"></a>
##### Use

**Path:** Main Window &gt; Add Task &gt; Pick &gt; Use  
**Kind:** Command

Uses what is entered or selected above, and closes the picker.

<sub>Source: `guiwins.py` line 721</sub>

<a id="cmd-add-task-pick-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Add Task &gt; Pick &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 832</sub>

<a id="cmd-add-task-pick-use-selected"></a>
##### Use Selected

**Path:** Main Window &gt; Add Task &gt; Pick &gt; Use Selected  
**Kind:** Command

Uses what is selected in the list above, and closes the picker.

<sub>Source: `guiwins.py` line 833</sub>

<a id="cmd-add-task-pick-app-not-listed"></a>
##### App not listed?

**Path:** Main Window &gt; Add Task &gt; Pick &gt; App not listed?  
**Kind:** Command

Fetch the full list of installed applications from your Android device. What is listed now is only what this configuration already names.

Opens **Fetch Applications From Android Device**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 845</sub>

<a id="cmd-add-task-pick-app-not-listed-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Add Task &gt; Pick &gt; App not listed? &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 685</sub>

<a id="cmd-add-task-pick-app-not-listed-fetch"></a>
###### Fetch

**Path:** Main Window &gt; Add Task &gt; Pick &gt; App not listed? &gt; Fetch  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 686</sub>

<a id="cmd-add-task-continue-task-after-error"></a>
#### Continue Task After Error

**Path:** Main Window &gt; Add Task &gt; Continue Task After Error  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1206</sub>

<a id="cmd-add-task-category"></a>
#### Category

**Path:** Main Window &gt; Add Task &gt; Category  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7194</sub>

<a id="cmd-add-task-position"></a>
#### Position

**Path:** Main Window &gt; Add Task &gt; Position  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7196</sub>

<a id="cmd-add-task-remove"></a>
#### Remove

**Path:** Main Window &gt; Add Task &gt; Remove  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7275</sub>

<a id="cmd-add-task-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Add Task &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 7342</sub>

<a id="cmd-add-task-ok"></a>
#### Ok

**Path:** Main Window &gt; Add Task &gt; Ok  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `guiwins.py` line 7343</sub>

<a id="cmd-add-task-save-to-current-file"></a>
#### Save To Current File

**Path:** Main Window &gt; Add Task &gt; Save To Current File  
**Kind:** Command

Saves the entire backup -- every Project, Profile and Task in it, not just this one -- with the new Task added to it, the same way 'Ok' adds it. It is written to a new, timestamped copy of the file currently loaded: backup.xml becomes backup_20260728_143005.xml. The file you loaded is never written to, so it is left exactly as it was. The app then switches to the new copy, which becomes the current file for any further editing and saving; saving again replaces the timestamp rather than adding a second one. This writes to this computer only -- nothing is sent to your Android device.

<sub>Source: `guiwins.py` line 7352</sub>

<a id="cmd-add-task-save-to-android"></a>
#### Save To Android

**Path:** Main Window &gt; Add Task &gt; Save To Android  
**Kind:** Command

Write the object back to your Android device.

Opens **Save To Android**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 7374</sub>

<a id="cmd-add-task-save-to-android-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Add Task &gt; Save To Android &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 1637</sub>

<a id="cmd-add-task-save-to-android-save-as-file"></a>
##### Save As File

**Path:** Main Window &gt; Add Task &gt; Save To Android &gt; Save As File  
**Kind:** Command

This will write the Task as a standalone file onto the Android device, under /Tasker/tasks.

The IP Address and Port must match the Android device's Tasker server settings.

No authorization prompt is needed for this.

<sub>Source: `guiwins.py` line 1638</sub>

<a id="cmd-add-task-save-to-android-import-into-tasker"></a>
##### Import Into Tasker

**Path:** Main Window &gt; Add Task &gt; Save To Android &gt; Import Into Tasker  
**Kind:** Command

This puts the Task straight into Tasker's live configuration on the Android device. Unlike a Profile, a Project or a Scene, no import screen and no tap on the device are needed -- Tasker's api/import takes a Task directly.

The Task is copied to /Tasker/tasks on the device first and imported from there, so the copy stays behind as a record of exactly what was imported. You will be asked before it replaces a file already at that path.

If Tasker does not report the Task after two attempts, that copy is handed to Android's 'Open with...' chooser instead, so you can import it by picking Tasker.

The 'Http Server Example' Tasker Project must be installed and running, and Tasker must be 6.2 or higher.

The device will ask you to authorize MapTasker the first time.

<sub>Source: `guiwins.py` line 1661</sub>

<a id="cmd-add-task-export-task"></a>
#### Export Task

**Path:** Main Window &gt; Add Task &gt; Export Task  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 7383</sub>

<a id="cmd-edit-scene"></a>
### Edit Scene

**Path:** Main Window &gt; Edit Scene  
**Kind:** Command

Modify the object currently selected in the pulldowns above.

Opens **Edit Scene**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12258</sub>

<a id="cmd-edit-scene-picker"></a>
#### Picker

**Path:** Main Window &gt; Edit Scene &gt; Picker  
**Kind:** Command

Pick from the Scene's environment and global variables.

Opens **Variable / Show When Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 3139</sub>

<a id="cmd-edit-scene-picker-close"></a>
##### Close

**Path:** Main Window &gt; Edit Scene &gt; Picker &gt; Close  
**Kind:** Command

Closes this window without changing anything.

<sub>Source: `guiwins.py` line 3097</sub>

<a id="cmd-edit-scene-palette"></a>
#### Palette

**Path:** Main Window &gt; Edit Scene &gt; Palette  
**Kind:** Command

Pick one of Material's own colour roles.

<sub>Source: `guiwins.py` line 3188</sub>

<a id="cmd-edit-scene-pick"></a>
#### Pick

**Path:** Main Window &gt; Edit Scene &gt; Pick  
**Kind:** Command

Pick a Material icon.

Opens **Icon**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 3239</sub>

<a id="cmd-edit-scene-pick-tile"></a>
##### Tile

**Path:** Main Window &gt; Edit Scene &gt; Pick &gt; Tile  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3307</sub>

<a id="cmd-edit-scene-pick-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Scene &gt; Pick &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 3334</sub>

<a id="cmd-edit-scene-state"></a>
#### State

**Path:** Main Window &gt; Edit Scene &gt; State  
**Kind:** Pulldown

Dynamic and Select Variable are worked out when the Scene is shown.

<sub>Source: `guiwins.py` line 3406</sub>

<a id="cmd-edit-scene-variable"></a>
#### Variable

**Path:** Main Window &gt; Edit Scene &gt; Variable  
**Kind:** Command

Pick from the Scene's environment and global variables.

Opens **Variable / Show When Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 3454</sub>

<a id="cmd-edit-scene-variable-close"></a>
##### Close

**Path:** Main Window &gt; Edit Scene &gt; Variable &gt; Close  
**Kind:** Command

Closes this window without changing anything.

<sub>Source: `guiwins.py` line 3097</sub>

<a id="cmd-edit-scene-show-when"></a>
#### Show When

**Path:** Main Window &gt; Edit Scene &gt; Show When  
**Kind:** Command

Pick from the Scene's environment and global variables.

Opens **Variable / Show When Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 3752</sub>

<a id="cmd-edit-scene-show-when-close"></a>
##### Close

**Path:** Main Window &gt; Edit Scene &gt; Show When &gt; Close  
**Kind:** Command

Closes this window without changing anything.

<sub>Source: `guiwins.py` line 3097</sub>

<a id="cmd-edit-scene-arrow-upward"></a>
#### Arrow Upward

**Path:** Main Window &gt; Edit Scene &gt; Arrow Upward  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3820</sub>

<a id="cmd-edit-scene-arrow-downward"></a>
#### Arrow Downward

**Path:** Main Window &gt; Edit Scene &gt; Arrow Downward  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3826</sub>

<a id="cmd-edit-scene-close"></a>
#### Close

**Path:** Main Window &gt; Edit Scene &gt; Close  
**Kind:** Command

Closes this window without changing anything.

<sub>Source: `guiwins.py` line 3832</sub>

<a id="cmd-edit-scene-add-modifier"></a>
#### Add modifier

**Path:** Main Window &gt; Edit Scene &gt; Add modifier  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3844</sub>

<a id="cmd-edit-scene-add-action"></a>
#### Add action

**Path:** Main Window &gt; Edit Scene &gt; Add action  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3916</sub>

<a id="cmd-edit-scene-add-handler"></a>
#### Add handler

**Path:** Main Window &gt; Edit Scene &gt; Add handler  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3926</sub>

<a id="cmd-edit-scene-add-handler-click"></a>
##### click

**Path:** Main Window &gt; Edit Scene &gt; Add handler &gt; click  
**Kind:** Menu item

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3929</sub>

<a id="cmd-edit-scene-add-handler-hold"></a>
##### hold

**Path:** Main Window &gt; Edit Scene &gt; Add handler &gt; hold  
**Kind:** Menu item

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3929</sub>

<a id="cmd-edit-scene-add-handler-screen-variable-changed"></a>
##### screen_variable_changed

**Path:** Main Window &gt; Edit Scene &gt; Add handler &gt; screen_variable_changed  
**Kind:** Menu item

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3929</sub>

<a id="cmd-edit-scene-add-handler-text-changed"></a>
##### text_changed

**Path:** Main Window &gt; Edit Scene &gt; Add handler &gt; text_changed  
**Kind:** Menu item

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3929</sub>

<a id="cmd-edit-scene-add"></a>
#### Add

**Path:** Main Window &gt; Edit Scene &gt; Add  
**Kind:** Command

Adds inside the selected component if it can hold children, otherwise directly after it.

Opens **Add Element**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 4047</sub>

<a id="cmd-edit-scene-add-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Scene &gt; Add &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2750</sub>

<a id="cmd-edit-scene-undo"></a>
#### Undo

**Path:** Main Window &gt; Edit Scene &gt; Undo  
**Kind:** Command

Back out the most recent Add/Edit/Delete/Rename change made to the loaded XML. This changes what is loaded, not any file.

<sub>Source: `guiwins.py` line 4058</sub>

<a id="cmd-edit-scene-delete"></a>
#### Delete

**Path:** Main Window &gt; Edit Scene &gt; Delete  
**Kind:** Command

Remove the object being edited from the loaded XML.

<sub>Source: `guiwins.py` line 4111</sub>

<a id="cmd-edit-scene-edit-item-layout"></a>
#### Edit item layout

**Path:** Main Window &gt; Edit Scene &gt; Edit item layout  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5482</sub>

<a id="cmd-edit-scene-pick-a-task"></a>
#### Pick a Task

**Path:** Main Window &gt; Edit Scene &gt; Pick a Task  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5571</sub>

<a id="cmd-edit-scene-add-event"></a>
#### Add event

**Path:** Main Window &gt; Edit Scene &gt; Add event  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5583</sub>

<a id="cmd-edit-scene-add-a-background"></a>
#### Add a background

**Path:** Main Window &gt; Edit Scene &gt; Add a background  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5645</sub>

<a id="cmd-edit-scene-remove-background"></a>
#### Remove background

**Path:** Main Window &gt; Edit Scene &gt; Remove background  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5655</sub>

<a id="cmd-edit-scene-add-scene-properties"></a>
#### Add scene properties

**Path:** Main Window &gt; Edit Scene &gt; Add scene properties  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5697</sub>

<a id="cmd-edit-scene-landscape"></a>
#### Landscape

**Path:** Main Window &gt; Edit Scene &gt; Landscape  
**Kind:** Option

This Scene has no landscape layout of its own (its size is -1).

<sub>Source: `guiwins.py` line 5788</sub>

<a id="cmd-edit-scene-snap"></a>
#### Snap

**Path:** Main Window &gt; Edit Scene &gt; Snap  
**Kind:** Pulldown

Round dragged positions and sizes to this many pixels.

<sub>Source: `guiwins.py` line 5799</sub>

<a id="cmd-edit-scene-duplicate"></a>
#### Duplicate

**Path:** Main Window &gt; Edit Scene &gt; Duplicate  
**Kind:** Command

Make a copy of the selected Scene element.

<sub>Source: `guiwins.py` line 5873</sub>

<a id="cmd-edit-scene-rename"></a>
#### Rename

**Path:** Main Window &gt; Edit Scene &gt; Rename  
**Kind:** Command

Tasks address this element by name (Element Text, Element Position, ... 18 action codes in all), so renaming it is not a field edit. The Rename dialog lists what depends on the current name and offers to bring those Tasks along.

Opens **Rename Legacy Element**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 6078</sub>

<a id="cmd-edit-scene-rename-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Scene &gt; Rename &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2833</sub>

<a id="cmd-edit-scene-rename-rename"></a>
##### Rename

**Path:** Main Window &gt; Edit Scene &gt; Rename &gt; Rename  
**Kind:** Command

Give the object being edited a new name.

<sub>Source: `guiwins.py` line 2834</sub>

<a id="cmd-edit-scene-preview"></a>
#### Preview

**Path:** Main Window &gt; Edit Scene &gt; Preview  
**Kind:** Command

Draws this Scene as a picture in the main window -- including the components you have added or changed here but not yet saved.

A Version 2 layout has no size of its own, so the preview lays it out in a screen you pick, and re-flows it when you change that.

This dialog closes while the preview is up, with everything in it kept; the preview's 'Back to Editor' button brings it back.

It is a representation, not Tasker's own renderer: %variables are named rather than resolved, Material colours come from the baseline palette rather than the device's theme, and images, video and web content are shown as placeholders.

<sub>Source: `guiwins.py` line 6170</sub>

<a id="cmd-edit-scene-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Edit Scene &gt; Cancel  
**Kind:** Command

Closes without saving, and puts this Scene back exactly as it was when this dialog opened -- including anything moved or resized in the Preview.

A Rename is the one thing this cannot take back: it is applied to the loaded backup as it is confirmed, and closes this dialog with it.

<sub>Source: `guiwins.py` line 6536</sub>

<a id="cmd-edit-scene-delete-scene"></a>
#### Delete Scene

**Path:** Main Window &gt; Edit Scene &gt; Delete Scene  
**Kind:** Command

_No description is attached to this command in the source._

Opens **Delete Scene**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 6546</sub>

<a id="cmd-edit-scene-delete-scene-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Scene &gt; Delete Scene &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 6660</sub>

<a id="cmd-edit-scene-delete-scene-delete-scene"></a>
##### Delete Scene

**Path:** Main Window &gt; Edit Scene &gt; Delete Scene &gt; Delete Scene  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 6661</sub>

<a id="cmd-edit-scene-ok"></a>
#### Ok

**Path:** Main Window &gt; Edit Scene &gt; Ok  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `guiwins.py` line 6565</sub>

<a id="cmd-edit-scene-save-to-current-file"></a>
#### Save To Current File

**Path:** Main Window &gt; Edit Scene &gt; Save To Current File  
**Kind:** Command

Saves the entire backup -- every Project, Profile, Task and Scene in it, not just this Scene -- including every edit made anywhere in this session. It is written to a new, timestamped copy of the file currently loaded: backup.xml becomes backup_20260728_143005.xml. The file you loaded is never written to, so it is left exactly as it was. The app then switches to the new copy, which becomes the current file for any further editing and saving; saving again replaces the timestamp rather than adding a second one. This writes to this computer only -- nothing is sent to your Android device.

<sub>Source: `guiwins.py` line 6569</sub>

<a id="cmd-edit-scene-save-to-android"></a>
#### Save To Android

**Path:** Main Window &gt; Edit Scene &gt; Save To Android  
**Kind:** Command

This will write the Scene as a standalone file onto your Android device, under /Tasker/scenes -- it does not import it into Tasker's live configuration.

The 'Http Server Example' Tasker Project must be installed and active on the Android device, with the server running.

The Android device must be on the same network, and the IP Address and Port must match its Tasker server settings. No authorization prompt is needed for this.

Opens **Save Scene To Android**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 6590</sub>

<a id="cmd-edit-scene-save-to-android-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Edit Scene &gt; Save To Android &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 6702</sub>

<a id="cmd-edit-scene-save-to-android-save-as-file"></a>
##### Save As File

**Path:** Main Window &gt; Edit Scene &gt; Save To Android &gt; Save As File  
**Kind:** Command

This will write the Scene as a standalone file onto the Android device, under /Tasker/scenes.

The IP Address and Port must match the Android device's Tasker server settings.

No authorization prompt is needed for this.

<sub>Source: `guiwins.py` line 6703</sub>

<a id="cmd-edit-scene-save-to-android-import-into-tasker"></a>
##### Import Into Tasker

**Path:** Main Window &gt; Edit Scene &gt; Save To Android &gt; Import Into Tasker  
**Kind:** Command

This sends the Scene -- and every Task its elements fire -- to the Android device under its own name, into /Tasker/scenes, and opens Android's 'Open with...' chooser for it.

If Tasker is in that chooser, pick it. A Scene is the one kind Tasker has been seen to refuse when it is handed one, so if it is not there -- or nothing happens -- finish it with Tasker's 'Scenes > Import One Scene' and pick the Scene by name. The file is on the device either way, and the message tells you its name.

You will be asked before it replaces a file already at that path.

The 'Http Server Example' Tasker Project must be installed and running, and Tasker must be 6.2 or higher.

The device will ask you to authorize MapTasker the first time.

<sub>Source: `guiwins.py` line 6724</sub>

<a id="cmd-edit-scene-export-scene"></a>
#### Export Scene

**Path:** Main Window &gt; Edit Scene &gt; Export Scene  
**Kind:** Command

Saves this Scene, with all of its elements, as one standalone .scn.xml file -- the same format Tasker's own Scene export produces.

Tasks the Scene's elements run are not included; they belong to their own Project.

<sub>Source: `guiwins.py` line 6609</sub>

<a id="cmd-add-scene"></a>
### Add Scene

**Path:** Main Window &gt; Add Scene  
**Kind:** Command

Create a new object and add it to the loaded XML.

Opens **Add Scene Version**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12266</sub>

<a id="cmd-add-scene-legacy-scene"></a>
#### Legacy Scene

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene  
**Kind:** Command

_No description is attached to this command in the source._

Opens **Add Scene**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 6275</sub>

<a id="cmd-add-scene-legacy-scene-picker"></a>
##### Picker

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Picker  
**Kind:** Command

Pick from the Scene's environment and global variables.

Opens **Variable / Show When Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 3139</sub>

<a id="cmd-add-scene-legacy-scene-picker-close"></a>
###### Close

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Picker &gt; Close  
**Kind:** Command

Closes this window without changing anything.

<sub>Source: `guiwins.py` line 3097</sub>

<a id="cmd-add-scene-legacy-scene-palette"></a>
##### Palette

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Palette  
**Kind:** Command

Pick one of Material's own colour roles.

<sub>Source: `guiwins.py` line 3188</sub>

<a id="cmd-add-scene-legacy-scene-pick"></a>
##### Pick

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Pick  
**Kind:** Command

Pick a Material icon.

Opens **Icon**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 3239</sub>

<a id="cmd-add-scene-legacy-scene-pick-tile"></a>
###### Tile

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Pick &gt; Tile  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3307</sub>

<a id="cmd-add-scene-legacy-scene-pick-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Pick &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 3334</sub>

<a id="cmd-add-scene-legacy-scene-state"></a>
##### State

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; State  
**Kind:** Pulldown

Dynamic and Select Variable are worked out when the Scene is shown.

<sub>Source: `guiwins.py` line 3406</sub>

<a id="cmd-add-scene-legacy-scene-variable"></a>
##### Variable

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Variable  
**Kind:** Command

Pick from the Scene's environment and global variables.

Opens **Variable / Show When Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 3454</sub>

<a id="cmd-add-scene-legacy-scene-variable-close"></a>
###### Close

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Variable &gt; Close  
**Kind:** Command

Closes this window without changing anything.

<sub>Source: `guiwins.py` line 3097</sub>

<a id="cmd-add-scene-legacy-scene-show-when"></a>
##### Show When

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Show When  
**Kind:** Command

Pick from the Scene's environment and global variables.

Opens **Variable / Show When Picker**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 3752</sub>

<a id="cmd-add-scene-legacy-scene-show-when-close"></a>
###### Close

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Show When &gt; Close  
**Kind:** Command

Closes this window without changing anything.

<sub>Source: `guiwins.py` line 3097</sub>

<a id="cmd-add-scene-legacy-scene-arrow-upward"></a>
##### Arrow Upward

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Arrow Upward  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3820</sub>

<a id="cmd-add-scene-legacy-scene-arrow-downward"></a>
##### Arrow Downward

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Arrow Downward  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3826</sub>

<a id="cmd-add-scene-legacy-scene-close"></a>
##### Close

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Close  
**Kind:** Command

Closes this window without changing anything.

<sub>Source: `guiwins.py` line 3832</sub>

<a id="cmd-add-scene-legacy-scene-add-modifier"></a>
##### Add modifier

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add modifier  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3844</sub>

<a id="cmd-add-scene-legacy-scene-add-action"></a>
##### Add action

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add action  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3916</sub>

<a id="cmd-add-scene-legacy-scene-add-handler"></a>
##### Add handler

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add handler  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3926</sub>

<a id="cmd-add-scene-legacy-scene-add-handler-click"></a>
###### click

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add handler &gt; click  
**Kind:** Menu item

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3929</sub>

<a id="cmd-add-scene-legacy-scene-add-handler-hold"></a>
###### hold

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add handler &gt; hold  
**Kind:** Menu item

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3929</sub>

<a id="cmd-add-scene-legacy-scene-add-handler-screen-variable-changed"></a>
###### screen_variable_changed

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add handler &gt; screen_variable_changed  
**Kind:** Menu item

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3929</sub>

<a id="cmd-add-scene-legacy-scene-add-handler-text-changed"></a>
###### text_changed

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add handler &gt; text_changed  
**Kind:** Menu item

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 3929</sub>

<a id="cmd-add-scene-legacy-scene-add"></a>
##### Add

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add  
**Kind:** Command

Adds inside the selected component if it can hold children, otherwise directly after it.

Opens **Add Element**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 4047</sub>

<a id="cmd-add-scene-legacy-scene-add-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2750</sub>

<a id="cmd-add-scene-legacy-scene-undo"></a>
##### Undo

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Undo  
**Kind:** Command

Back out the most recent Add/Edit/Delete/Rename change made to the loaded XML. This changes what is loaded, not any file.

<sub>Source: `guiwins.py` line 4058</sub>

<a id="cmd-add-scene-legacy-scene-delete"></a>
##### Delete

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Delete  
**Kind:** Command

Remove the object being edited from the loaded XML.

<sub>Source: `guiwins.py` line 4111</sub>

<a id="cmd-add-scene-legacy-scene-edit-item-layout"></a>
##### Edit item layout

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Edit item layout  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5482</sub>

<a id="cmd-add-scene-legacy-scene-pick-a-task"></a>
##### Pick a Task

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Pick a Task  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5571</sub>

<a id="cmd-add-scene-legacy-scene-add-event"></a>
##### Add event

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add event  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5583</sub>

<a id="cmd-add-scene-legacy-scene-add-a-background"></a>
##### Add a background

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add a background  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5645</sub>

<a id="cmd-add-scene-legacy-scene-remove-background"></a>
##### Remove background

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Remove background  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5655</sub>

<a id="cmd-add-scene-legacy-scene-add-scene-properties"></a>
##### Add scene properties

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Add scene properties  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5697</sub>

<a id="cmd-add-scene-legacy-scene-landscape"></a>
##### Landscape

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Landscape  
**Kind:** Option

This Scene has no landscape layout of its own (its size is -1).

<sub>Source: `guiwins.py` line 5788</sub>

<a id="cmd-add-scene-legacy-scene-snap"></a>
##### Snap

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Snap  
**Kind:** Pulldown

Round dragged positions and sizes to this many pixels.

<sub>Source: `guiwins.py` line 5799</sub>

<a id="cmd-add-scene-legacy-scene-duplicate"></a>
##### Duplicate

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Duplicate  
**Kind:** Command

Make a copy of the selected Scene element.

<sub>Source: `guiwins.py` line 5873</sub>

<a id="cmd-add-scene-legacy-scene-rename"></a>
##### Rename

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Rename  
**Kind:** Command

Tasks address this element by name (Element Text, Element Position, ... 18 action codes in all), so renaming it is not a field edit. The Rename dialog lists what depends on the current name and offers to bring those Tasks along.

Opens **Rename Legacy Element**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 6078</sub>

<a id="cmd-add-scene-legacy-scene-rename-cancel"></a>
###### Cancel

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Rename &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2833</sub>

<a id="cmd-add-scene-legacy-scene-rename-rename"></a>
###### Rename

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Rename &gt; Rename  
**Kind:** Command

Give the object being edited a new name.

<sub>Source: `guiwins.py` line 2834</sub>

<a id="cmd-add-scene-legacy-scene-preview"></a>
##### Preview

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Preview  
**Kind:** Command

Draws this Scene as a picture in the main window -- including the components you have added or changed here but not yet saved.

A Version 2 layout has no size of its own, so the preview lays it out in a screen you pick, and re-flows it when you change that.

This dialog closes while the preview is up, with everything in it kept; the preview's 'Back to Editor' button brings it back.

It is a representation, not Tasker's own renderer: %variables are named rather than resolved, Material colours come from the baseline palette rather than the device's theme, and images, video and web content are shown as placeholders.

<sub>Source: `guiwins.py` line 6170</sub>

<a id="cmd-add-scene-legacy-scene-cancel"></a>
##### Cancel

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 6353</sub>

<a id="cmd-add-scene-legacy-scene-ok"></a>
##### Ok

**Path:** Main Window &gt; Add Scene &gt; Legacy Scene &gt; Ok  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `guiwins.py` line 6354</sub>

<a id="cmd-add-scene-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Add Scene &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 6309</sub>

<a id="cmd-reset-to-default-colors"></a>
### Reset to Default Colors

**Path:** Main Window &gt; Reset to Default Colors  
**Kind:** Command

Restore every color to its default value.

<sub>Source: `guiwins.py` line 12299</sub>

<a id="cmd-select-category-to-colorize"></a>
### Select Category to Colorize

**Path:** Main Window &gt; Select Category to Colorize  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 12310</sub>

<a id="cmd-debug-mode"></a>
### Debug Mode

**Path:** Main Window &gt; Debug Mode  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 12356</sub>

<a id="cmd-display-runtime-settings"></a>
### Display Runtime Settings

**Path:** Main Window &gt; Display Runtime Settings  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 12359</sub>

<a id="cmd-cancel"></a>
### Cancel

**Path:** Main Window &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 12369</sub>

<a id="cmd-show-edit-api-key-s"></a>
### Show/Edit API Key(s)

**Path:** Main Window &gt; Show/Edit API Key(s)  
**Kind:** Command

_No description is attached to this command in the source._

Opens **AI API Key Entry**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12407</sub>

<a id="cmd-show-edit-api-key-s-ok"></a>
#### OK

**Path:** Main Window &gt; Show/Edit API Key(s) &gt; OK  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `guiwins2.py` line 39</sub>

<a id="cmd-show-edit-api-key-s-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Show/Edit API Key(s) &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins2.py` line 50</sub>

<a id="cmd-show-edit-api-key-s-clear"></a>
#### Clear

**Path:** Main Window &gt; Show/Edit API Key(s) &gt; Clear  
**Kind:** Command

Clear the Map/Diagram/Tree view data currently held and displayed.

<sub>Source: `guiwins2.py` line 87</sub>

<a id="cmd-change-prompt"></a>
### Change Prompt

**Path:** Main Window &gt; Change Prompt  
**Kind:** Command

Modify the prompt sent to the AI model.

Opens **Change Prompt**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12411</sub>

<a id="cmd-change-prompt-cancel"></a>
#### Cancel

**Path:** Main Window &gt; Change Prompt &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `userintr.py` line 6128</sub>

<a id="cmd-change-prompt-submit"></a>
#### Submit

**Path:** Main Window &gt; Change Prompt &gt; Submit  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `userintr.py` line 6131</sub>

<a id="cmd-run-analysis"></a>
### Run Analysis

**Path:** Main Window &gt; Run Analysis  
**Kind:** Command

Submit the selected Project/Profile/Task and prompt to the selected model.

<sub>Source: `guiwins.py` line 12416</sub>

<a id="cmd-extended"></a>
### Extended

**Path:** Main Window &gt; Extended  
**Kind:** Option

Display an extended list of ALL available models.

Note: If the API key is not set for OpenAI or Gemini, then the default model list for the respective AI provider will be displayed.

Note: Not all models have been validated and one or more may return an error on analysis.

Note: Enabling this option for the first time will force the installation of the following modules and all of their dependencies: google-genai, anthropic, openai, ollama

<sub>Source: `guiwins.py` line 12435</sub>

<a id="cmd-indent-option"></a>
### Indent Option

**Path:** Main Window &gt; Indent Option  
**Kind:** Pulldown

Set the indentation amount for If/Then/Else blocks.

The default is '4'.

This affects how the output is formatted in the Map and Diagram views.

<sub>Source: `guiwins.py` line 12542</sub>

<a id="cmd-language-optionmenu"></a>
### Language Optionmenu

**Path:** Main Window &gt; Language Optionmenu  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 12575</sub>

<a id="cmd-viewlimit-optionmenu"></a>
### Viewlimit Optionmenu

**Path:** Main Window &gt; Viewlimit Optionmenu  
**Kind:** Pulldown

Select the maximum number of items to display in the view to be allowed.

Anything over this amount will stop the generation of the view as a means to throttle the program.

Note: This is only for the 'Map' and 'Diagram' views, not the tree view.

<sub>Source: `guiwins.py` line 12592</sub>

<a id="cmd-notify-timeout-optionmenu"></a>
### Notify Timeout Optionmenu

**Path:** Main Window &gt; Notify Timeout Optionmenu  
**Kind:** Pulldown

How long a pop-up message stays on screen before it disappears.

'Until dismissed' keeps every message up until you close it, which is useful when a message scrolls past before you can read it.

A few messages set their own longer duration because they list things you have to read -- the Tasks affected by deleting or renaming a Scene element, for instance. Those keep their own timing whatever is chosen here.

<sub>Source: `guiwins.py` line 12633</sub>

<a id="cmd-reset-options"></a>
### Reset Options

**Path:** Main Window &gt; Reset Options  
**Kind:** Command

Reset all of the options to their default values, including colors, font used, and other settings.

The currently loaded XML will be cleared out.

<sub>Source: `guiwins.py` line 12657</sub>

<a id="cmd-save-settings"></a>
### Save Settings

**Path:** Main Window &gt; Save Settings  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 12676</sub>

<a id="cmd-restore-settings"></a>
### Restore Settings

**Path:** Main Window &gt; Restore Settings  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 12683</sub>

<a id="cmd-report-issue"></a>
### Report Issue

**Path:** Main Window &gt; Report Issue  
**Kind:** Command

Report any issues and/or suggestions to the developer.

This will open a browser window to the GitHub Issues page, and you will need a GitHub account to submit an issue.

<sub>Source: `guiwins.py` line 12690</sub>

<a id="cmd-font-optionmenu"></a>
### Font Optionmenu

**Path:** Main Window &gt; Font Optionmenu  
**Kind:** Pulldown

This is a list of all of the fonts available on your system, monospaced ones first and marked as such.

The font selected will be used in all output.

'Courier' or 'Courier New' is highly recommended for Diagrams to ensure proper connector alignment. A font that is not monospaced will not hold the Diagram's connectors or the output's indentation in line.

<sub>Source: `guiwins.py` line 12730</sub>

<a id="cmd-get-xml-from-android-device"></a>
### Get XML from Android Device

**Path:** Main Window &gt; Get XML from Android Device  
**Kind:** Command

Fetch XML from an Android device.

You must be on the same network as the Android device, and the device must be running and connected.

Opens **Get XML From Android Device**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 12759</sub>

<a id="cmd-get-xml-from-android-device-list-xml-files"></a>
#### List XML Files

**Path:** Main Window &gt; Get XML from Android Device &gt; List XML Files  
**Kind:** Command

List the XML files found on the Android device so you can select one rather than typing its location.

Opens **Android XML File List**, whose own commands are listed beneath this one.

<sub>Source: `userintr.py` line 2829</sub>

<a id="cmd-get-xml-from-android-device-list-xml-files-available-android-backups"></a>
##### Available Android Backups

**Path:** Main Window &gt; Get XML from Android Device &gt; List XML Files &gt; Available Android Backups  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiutils.py` line 1640</sub>

<a id="cmd-get-xml-from-android-device-list-xml-files-cancel-entry"></a>
##### Cancel Entry

**Path:** Main Window &gt; Get XML from Android Device &gt; List XML Files &gt; Cancel Entry  
**Kind:** Command

Back out of the Android fetch process.

<sub>Source: `guiutils.py` line 1647</sub>

<a id="cmd-get-xml-from-android-device-list-helper-tasks"></a>
#### List Helper Tasks

**Path:** Main Window &gt; Get XML from Android Device &gt; List Helper Tasks  
**Kind:** Command

Lists the 'MapTasker ...' Tasks this program has installed on the Android device, and says which are left over from an earlier version.

Each one is installed under a versioned name and never replaced -- Tasker's import adds a second Task rather than replacing the first -- so old ones stay behind in your Task list. They do no harm; they are clutter.

Delete the ones it names from Tasker's own Tasks tab. Nothing here can do it for you: Tasker's HTTP API has no way to delete a Task.

Opens **Helper Tasks**, whose own commands are listed beneath this one.

<sub>Source: `userintr.py` line 2845</sub>

<a id="cmd-get-xml-from-android-device-list-helper-tasks-close"></a>
##### Close

**Path:** Main Window &gt; Get XML from Android Device &gt; List Helper Tasks &gt; Close  
**Kind:** Command

Closes this window without changing anything.

<sub>Source: `guiwins.py` line 6804</sub>

<a id="cmd-get-xml-from-android-device-cancel-entry"></a>
#### Cancel Entry

**Path:** Main Window &gt; Get XML from Android Device &gt; Cancel Entry  
**Kind:** Command

Back out of the Android fetch process.

<sub>Source: `userintr.py` line 2870</sub>

<a id="cmd-get-xml-from-android-device-click-here-to-set-xml-details"></a>
#### Click Here to Set XML Details

**Path:** Main Window &gt; Get XML from Android Device &gt; Click Here to Set XML Details  
**Kind:** Command

_No description is attached to this command in the source._

Opens **Android XML File List**, whose own commands are listed beneath this one.

<sub>Source: `userintr.py` line 2887</sub>

<a id="cmd-get-xml-from-android-device-click-here-to-set-xml-details-available-android-backups"></a>
##### Available Android Backups

**Path:** Main Window &gt; Get XML from Android Device &gt; Click Here to Set XML Details &gt; Available Android Backups  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiutils.py` line 1640</sub>

<a id="cmd-get-xml-from-android-device-click-here-to-set-xml-details-cancel-entry"></a>
##### Cancel Entry

**Path:** Main Window &gt; Get XML from Android Device &gt; Click Here to Set XML Details &gt; Cancel Entry  
**Kind:** Command

Back out of the Android fetch process.

<sub>Source: `guiutils.py` line 1647</sub>

<a id="cmd-display-help"></a>
### Display Help

**Path:** Main Window &gt; Display Help  
**Kind:** Command

Display this help text.

<sub>Source: `guiwins.py` line 12790</sub>

<a id="cmd-get-android-help"></a>
### Get Android Help

**Path:** Main Window &gt; Get Android Help  
**Kind:** Command

Display the help for fetching the XML file from your Android device.

<sub>Source: `guiwins.py` line 12797</sub>

## Action Condition

_Prompts for a per-action If condition (Target/Operator/Value) when the action's "If" checkbox is checked -- see _render_action_condition_checkbox._

<a id="cmd-operator"></a>
### Operator

**Path:** Action Condition &gt; Operator  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 1126</sub>

<a id="cmd-cancel-2"></a>
### Cancel

**Path:** Action Condition &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 1133</sub>

<a id="cmd-ok"></a>
### Ok

**Path:** Action Condition &gt; Ok  
**Kind:** Command

Keeps what this dialog holds and closes it. Nothing is written to a file: the change is kept in the loaded configuration, for a save to write out later.

<sub>Source: `guiwins.py` line 1137</sub>

## Choose An If Variant

_Prompts for how much of an If block to insert when the user picks the "If" action in an Add/Edit Task action picker: just the "If", "If" plus a matching "End If", or a full "If"/"Else"/"End If" skeleton -- see taskedit.IF_BLOCK_VARIANTS/add_if_block_to_task._

<a id="cmd-cancel-3"></a>
### Cancel

**Path:** Choose An If Variant &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 1252</sub>

## Item Layout Designer

_Edit the Scene inside a List or a Spinner, in a designer of its own._

<a id="cmd-edit-item-layout"></a>
### Edit item layout

**Path:** Item Layout Designer &gt; Edit item layout  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5482</sub>

<a id="cmd-close"></a>
### Close

**Path:** Item Layout Designer &gt; Close  
**Kind:** Command

Stop firing anything on this event.

<sub>Source: `guiwins.py` line 5562</sub>

<a id="cmd-pick-a-task"></a>
### Pick a Task

**Path:** Item Layout Designer &gt; Pick a Task  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5571</sub>

<a id="cmd-add-event"></a>
### Add event

**Path:** Item Layout Designer &gt; Add event  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5583</sub>

<a id="cmd-add-a-background"></a>
### Add a background

**Path:** Item Layout Designer &gt; Add a background  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5645</sub>

<a id="cmd-remove-background"></a>
### Remove background

**Path:** Item Layout Designer &gt; Remove background  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5655</sub>

<a id="cmd-add-scene-properties"></a>
### Add scene properties

**Path:** Item Layout Designer &gt; Add scene properties  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 5697</sub>

<a id="cmd-landscape"></a>
### Landscape

**Path:** Item Layout Designer &gt; Landscape  
**Kind:** Option

This Scene has no landscape layout of its own (its size is -1).

<sub>Source: `guiwins.py` line 5788</sub>

<a id="cmd-snap"></a>
### Snap

**Path:** Item Layout Designer &gt; Snap  
**Kind:** Pulldown

Round dragged positions and sizes to this many pixels.

<sub>Source: `guiwins.py` line 5799</sub>

<a id="cmd-add"></a>
### Add

**Path:** Item Layout Designer &gt; Add  
**Kind:** Command

Adds an element on top of the stack, in the middle of the Scene.

Opens **Add Legacy Element**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 5807</sub>

<a id="cmd-add-cancel"></a>
#### Cancel

**Path:** Item Layout Designer &gt; Add &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2957</sub>

<a id="cmd-undo-2"></a>
### Undo

**Path:** Item Layout Designer &gt; Undo  
**Kind:** Command

Back out the most recent Add/Edit/Delete/Rename change made to the loaded XML. This changes what is loaded, not any file.

<sub>Source: `guiwins.py` line 5814</sub>

<a id="cmd-duplicate"></a>
### Duplicate

**Path:** Item Layout Designer &gt; Duplicate  
**Kind:** Command

Make a copy of the selected Scene element.

<sub>Source: `guiwins.py` line 5873</sub>

<a id="cmd-delete"></a>
### Delete

**Path:** Item Layout Designer &gt; Delete  
**Kind:** Command

Remove the object being edited from the loaded XML.

<sub>Source: `guiwins.py` line 5876</sub>

<a id="cmd-done"></a>
### Done

**Path:** Item Layout Designer &gt; Done  
**Kind:** Command

Closes this dialog, keeping what was edited in it.

<sub>Source: `guiwins.py` line 5952</sub>

<a id="cmd-rename"></a>
### Rename

**Path:** Item Layout Designer &gt; Rename  
**Kind:** Command

Tasks address this element by name (Element Text, Element Position, ... 18 action codes in all), so renaming it is not a field edit. The Rename dialog lists what depends on the current name and offers to bring those Tasks along.

Opens **Rename Legacy Element**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 6078</sub>

<a id="cmd-rename-cancel"></a>
#### Cancel

**Path:** Item Layout Designer &gt; Rename &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 2833</sub>

<a id="cmd-rename-rename"></a>
#### Rename

**Path:** Item Layout Designer &gt; Rename &gt; Rename  
**Kind:** Command

Give the object being edited a new name.

<sub>Source: `guiwins.py` line 2834</sub>

## Map / Diagram / Tree View Toolbar

_Builds the UI layout for the various text views, including toolbar and scrollable display area._

<a id="cmd-zoom-out"></a>
### Zoom Out

**Path:** Map / Diagram / Tree View Toolbar &gt; Zoom Out  
**Kind:** Command

Zoom out. Ctrl/⌘ and the scroll wheel does the same.

<sub>Source: `guiwins.py` line 7504</sub>

<a id="cmd-zoom-in"></a>
### Zoom In

**Path:** Map / Diagram / Tree View Toolbar &gt; Zoom In  
**Kind:** Command

Zoom in. Ctrl/⌘ and the scroll wheel does the same.

<sub>Source: `guiwins.py` line 7512</sub>

<a id="cmd-collapse"></a>
### Collapse

**Path:** Map / Diagram / Tree View Toolbar &gt; Collapse  
**Kind:** Command

Collapse every Project down to its title bar.

One Project on its own collapses by clicking the top edge of its box.

<sub>Source: `guiwins.py` line 7517</sub>

<a id="cmd-expand"></a>
### Expand

**Path:** Map / Diagram / Tree View Toolbar &gt; Expand  
**Kind:** Command

Expand every collapsed Project.

<sub>Source: `guiwins.py` line 7530</sub>

<a id="cmd-reset"></a>
### Reset

**Path:** Map / Diagram / Tree View Toolbar &gt; Reset  
**Kind:** Command

Back to the whole diagram: no zoom, nothing folded, nothing filtered.

<sub>Source: `guiwins.py` line 7535</sub>

<a id="cmd-help"></a>
### Help

**Path:** Map / Diagram / Tree View Toolbar &gt; Help  
**Kind:** Command

The diagram is clickable:

Click a Project, Profile, Task or Scene name to be taken to it in the Map.

Shift-click a Task to light up the whole chain of calls it takes part in -- everything it calls, everything that calls it, and the arrows between them.

Right-click any name for the rest: collapse its Project, show only that Project, follow its chain.

Click the ▾ beside a Project to collapse it, and the ▸ to bring it back.

Ctrl (or ⌘) and the scroll wheel zooms. Esc clears a chain.

<sub>Source: `guiwins.py` line 7542</sub>

<a id="cmd-rebuild"></a>
### Rebuild

**Path:** Map / Diagram / Tree View Toolbar &gt; Rebuild  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 8935</sub>

<a id="cmd-search"></a>
### Search

**Path:** Map / Diagram / Tree View Toolbar &gt; Search  
**Kind:** Command

The 'Search' button will search for and highlight every instance of the case-insensitive string entered in the search box, starting at the top of the data.

It will only show the first 200 instances of the search string.

Click on the line number to go to that line in the text view box.

The 'Clear' button will clear the search results.

Opens **Search Results**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 8981</sub>

<a id="cmd-search-close-results-window"></a>
#### Close Results Window

**Path:** Map / Diagram / Tree View Toolbar &gt; Search &gt; Close Results Window  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 9884</sub>

<a id="cmd-clear-2"></a>
### Clear

**Path:** Map / Diagram / Tree View Toolbar &gt; Clear  
**Kind:** Command

Clear the Map/Diagram/Tree view data currently held and displayed.

<sub>Source: `guiwins.py` line 8991</sub>

<a id="cmd-find-replace"></a>
### Find/Replace

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace  
**Kind:** Command

'Find/Replace' asks the loaded configuration a question rather than searching the text on screen: every Task performing a given action, every Profile a given trigger fires, everything that names a given app or Scene.

The boxes combine -- pick a trigger and an action to find the Profiles that trigger that way and run a Task that does that.

Results come back as a list of objects; click one to be taken to it.

Opens **Find / Replace**, whose own commands are listed beneath this one.

<sub>Source: `guiwins.py` line 9000</sub>

<a id="cmd-find-replace-mode"></a>
#### Mode

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Mode  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 9932</sub>

<a id="cmd-find-replace-replace-this-action"></a>
#### Replace this action

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Replace this action  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 9945</sub>

<a id="cmd-find-replace-with-this-one"></a>
#### ...with this one

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; ...with this one  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 9950</sub>

<a id="cmd-find-replace-narrow-to-project"></a>
#### Narrow to Project

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Narrow to Project  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 9956</sub>

<a id="cmd-find-replace-in-this-action"></a>
#### In this action

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; In this action  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 9975</sub>

<a id="cmd-find-replace-replace-this-argument"></a>
#### ...replace this argument

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; ...replace this argument  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 9980</sub>

<a id="cmd-find-replace-only-the-matching-text"></a>
#### Only the matching text

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Only the matching text  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 10011</sub>

<a id="cmd-find-replace-add-it-where-missing"></a>
#### Add it where missing

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Add it where missing  
**Kind:** Option

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 10017</sub>

<a id="cmd-find-replace-replace-this-profile-condition"></a>
#### Replace this Profile condition

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Replace this Profile condition  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 10028</sub>

<a id="cmd-find-replace-rename-this-variable"></a>
#### Rename this variable

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Rename this variable  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 10053</sub>

<a id="cmd-find-replace-preview"></a>
#### Preview

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Preview  
**Kind:** Command

Display the Scene being edited as it will appear.

<sub>Source: `guiwins.py` line 10501</sub>

<a id="cmd-find-replace-replace"></a>
#### Replace

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Replace  
**Kind:** Command

(Map and Diagram only) Ask the loaded configuration a question rather than searching the text on screen: every Task performing a given action, every Profile a given trigger fires, everything naming a given app or Scene. Click a result to be taken to it.

<sub>Source: `guiwins.py` line 10502</sub>

<a id="cmd-find-replace-save-preview"></a>
#### Save Preview

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Save Preview  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 10506</sub>

<a id="cmd-find-replace-find"></a>
#### Find

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Find  
**Kind:** Tab

(Map and Diagram only) Ask the loaded configuration a question rather than searching the text on screen: every Task performing a given action, every Profile a given trigger fires, everything naming a given app or Scene. Click a result to be taken to it.

<sub>Source: `guiwins.py` line 10718</sub>

<a id="cmd-find-replace-replace-2"></a>
#### Replace

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Replace  
**Kind:** Tab

(Map and Diagram only) Ask the loaded configuration a question rather than searching the text on screen: every Task performing a given action, every Profile a given trigger fires, everything naming a given app or Scene. Click a result to be taken to it.

<sub>Source: `guiwins.py` line 10719</sub>

<a id="cmd-find-replace-find-2"></a>
#### Find

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Find  
**Kind:** Command

(Map and Diagram only) Ask the loaded configuration a question rather than searching the text on screen: every Task performing a given action, every Profile a given trigger fires, everything naming a given app or Scene. Click a result to be taken to it.

<sub>Source: `guiwins.py` line 10907</sub>

<a id="cmd-find-replace-save-results"></a>
#### Save Results

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Save Results  
**Kind:** Command

Save the 'Find/Replace' results to a text file.

<sub>Source: `guiwins.py` line 10908</sub>

<a id="cmd-find-replace-close"></a>
#### Close

**Path:** Map / Diagram / Tree View Toolbar &gt; Find/Replace &gt; Close  
**Kind:** Command

Closes this window without changing anything.

<sub>Source: `guiwins.py` line 10918</sub>

<a id="cmd-top"></a>
### Top

**Path:** Map / Diagram / Tree View Toolbar &gt; Top  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 9015</sub>

<a id="cmd-bottom"></a>
### Bottom

**Path:** Map / Diagram / Tree View Toolbar &gt; Bottom  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 9016</sub>

<a id="cmd-toggle-wrap"></a>
### Toggle Wrap

**Path:** Map / Diagram / Tree View Toolbar &gt; Toggle Wrap  
**Kind:** Command

Turn line wrapping on or off in the displayed output.

<sub>Source: `guiwins.py` line 9017</sub>

<a id="cmd-profiles-per-line"></a>
### Profiles Per Line

**Path:** Map / Diagram / Tree View Toolbar &gt; Profiles Per Line  
**Kind:** Pulldown

(Diagram only) The number of Profiles drawn side-by-side on a single line.

<sub>Source: `guiwins.py` line 9027</sub>

## New Version Notice

_Check if a new version is available and dynamically populate the upgrade container slot inside the right sidebar._

<a id="cmd-upgrade-to-latest-version"></a>
### Upgrade to Latest Version

**Path:** New Version Notice &gt; Upgrade to Latest Version  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiutils.py` line 1768</sub>

<a id="cmd-what-s-new"></a>
### What's New?

**Path:** New Version Notice &gt; What's New?  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiutils.py` line 1775</sub>

## Overwrite Confirmation

_Confirms overwriting something that is already there, before anything is written._

<a id="cmd-cancel-4"></a>
### Cancel

**Path:** Overwrite Confirmation &gt; Cancel  
**Kind:** Command

Closes this dialog and keeps nothing it was holding.

<sub>Source: `guiwins.py` line 6842</sub>

<a id="cmd-overwrite"></a>
### Overwrite

**Path:** Overwrite Confirmation &gt; Overwrite  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 6850</sub>

## Scene Preview Window

_Toolbar, then the scroll area the canvas is drawn into._

<a id="cmd-back-to-editor"></a>
### Back to Editor

**Path:** Scene Preview Window &gt; Back to Editor  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 8269</sub>

<a id="cmd-refresh"></a>
### Refresh

**Path:** Scene Preview Window &gt; Refresh  
**Kind:** Command

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 8274</sub>

<a id="cmd-zoom"></a>
### Zoom

**Path:** Scene Preview Window &gt; Zoom  
**Kind:** Pulldown

_No description is attached to this command in the source._

<sub>Source: `guiwins.py` line 8279</sub>

<a id="cmd-bounds"></a>
### Bounds

**Path:** Scene Preview Window &gt; Bounds  
**Kind:** Option

Outline every component and name it, the way the designer's tree names it.

<sub>Source: `guiwins.py` line 8292</sub>

<a id="cmd-actions"></a>
### Actions

**Path:** Scene Preview Window &gt; Actions  
**Kind:** Option

Show what each component does when tapped, and what it writes to.

<sub>Source: `guiwins.py` line 8305</sub>

<a id="cmd-landscape-2"></a>
### Landscape

**Path:** Scene Preview Window &gt; Landscape  
**Kind:** Option

Turn the screen on its side and let the layout re-flow into it.

<sub>Source: `guiwins.py` line 8346</sub>

<a id="cmd-text-density"></a>
### Text density

**Path:** Scene Preview Window &gt; Text density  
**Kind:** Pulldown

A Scene's element positions are stored in device pixels, but its text sizes are stored in Android's sp units. The number that converts between the two is a property of the phone the Scene is shown on, and is not in the backup file.

So it is set here. Raise it if the text looks too small for its elements, lower it if the text overflows them.

<sub>Source: `guiwins.py` line 8369</sub>

<a id="cmd-snap-2"></a>
### Snap

**Path:** Scene Preview Window &gt; Snap  
**Kind:** Pulldown

Round dragged positions and sizes to this many pixels.

<sub>Source: `guiwins.py` line 8402</sub>

<a id="cmd-screen"></a>
### Screen

**Path:** Scene Preview Window &gt; Screen  
**Kind:** Pulldown

A Version 2 Scene has no size of its own -- it lays itself out inside whatever screen it is shown on, so there is nothing in the backup file to draw it at.

Change this to see the layout re-flow. A Flow Row wraps differently, and any 'Show when' written against %sv2_render_width is asking about exactly this.

<sub>Source: `guiwins.py` line 8425</sub>

## Command-Line Arguments

MapTasker can also be run from a terminal, where these arguments do the same job the settings above do in the window:

```
maptasker [arguments]
```

| Argument | Choices | What it does |
| --- | --- | --- |
| `-ai_model` |  | The model to use for Profiles and Tasks Ai analysis. |
| `-android_file` |  | File location of Tasker backup file on Android device Example: -a-android_file /Tasker/configs/user/backup.xml Also requires -android_ipaddr and -android_port arguments |
| `-android_ipaddr` |  | TCP/IP Address of Android device running Tasker server Example: -android_ipaddr 192.168.0.210 Also requires -android_port and -android_file arguments |
| `-android_port` |  | Port number of Android device running Tasker server Example: -android_port 1821 Also requires -android_ipaddr and -android_file arguments |
| `-appearance` | system, light, dark | Display appearance mode: system (default), light, dark Example: -appearance dark |
| `-conditions` |  | Display the condition(s) for Profiles and Tasks |
| `-debug` |  | Print and log debug information |
| `-detail` |  | Level of detail to display: 0 = display simple Project/Profile/Task/Scene names only with no details 1 = display all Task action details for unknown Tasks only 2 = display full Task action name on every Task 3 = display full Task action details on every Task with action details (default) 4 = detail level 3 plus global variables 5 = detail level 4 plus Scene element UI details. Example: '-detail 2' for Task action names only |
| `-directory` |  | Display a directory of hotlinks for all Projects/Profiles/Tasks/Scenes. |
| `-e`, `-everything` |  | Display everything: full detail, Profile/Task conditions, TaskerNet information, directory, etc.. |
| `-file` |  | Directory and file name of Tasker XML file to analyze. Example: -file ~/Downloads/backup.xml |
| `-font` |  | Name of monospaced font to use in output (default = 'Courier'). Enter font name of 'help' for a list of valid fonts. |
| `-g`, `-gui` |  | Prompt for (these) settings via the graphical user interface (GUI): This argument overrides all other arguments. |
| `-guiview` |  |  |
| `-i`, `-indent` |  | Number of spaces to indent Task If/Then/Else Actions (default = 4) |
| `-names` | bold, highlight, underline, italicize | Display all Projects/Profiles/Tasks/Scenes in bold, underlined, italicized and/or highlighted text. Example: names underline italicize |
| `-o`, `-outline` |  | Display configuration outline of Projects, Profiles, Tasks and Scenes, and display the configuraion Map (MapTasker_map.txt) in the default text editor" |
| `-preferences` |  | Display Tasker preferences |
| `-pretty` |  | Make output prettier (one argument/parameter per line) |
| `-profile` |  | Display the details for a specific Profile only. |
| `-project` |  | Display the details for a specific Project only. |
| `-reset` |  | Reset previously saved arguments...start fresh. |
| `-runtime` |  | Display all runtime arguments/settings at the top of the output. |
| `-scene` |  | Display the details for a single Scene only (forces minimum of "-detail 3"). |
| `-task` |  | Display the details for a single Task only (forces minimum of "-detail 3"). |
| `-taskernet` |  | Display any TaskerNet information for Projects/Profiles. |
| `-twisty` |  | Hide Task's details under 'twisty' ➤. Click on twisty to display details. |
| `-v`, `-version` |  | Display the program version and license information. |
| `-view_limit` |  |  |

---

This page is generated from the MapTasker source by [`build_command_wiki.py`](https://github.com/mctinker/Map-Tasker/blob/Master/build_command_wiki.py). To refresh it after commands are added or changed:

```
python build_command_wiki.py --publish
```

