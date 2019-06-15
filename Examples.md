# Usage
These are examples for a Tasker Plugin. More about it here: [Instructions](https://github.com/Falcosc/locus-addon-tasker/wiki/)

I did create some example profiles and screen for common usecases. All examples are created with Locus Pro, you may need to adjust them to use other Locus Version. Some examples may rely on device specific features. Feel free to create an issue if you have trouble with any of them.

## Tasker Import
To import these examples you need to long click on the according Tasker tab. For example long click on Tasks to import a Task.
![Image](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/screenshots/Taskimport.png)

# Examples

## Remaining elevation to target as dashboard overlay
- [Download and import Scene LocusDashOverlay.scn](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/scenes/LocusDashOverlay.scn.xml)
- [Download and import Profile Remaining_Elevation_Overlay.prf](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/profiles/Remaining_Elevation_Overlay.prf.xml)
- configure scene to fit in your dashboard
- enable profile and apply your changes

Example does only run every 2 minutes which means it will only apear 2 minutes after you did open your dashboard.
- based on idea: http://help.locusmap.eu/topic/elevation-to-target and http://help.locusmap.eu/topic/upcoming-elevation-gain
- Usage recommendations: create an action for a hardware button in Tasker to open your dashboard and call the example after your dashboard button task got done.

## Center Map to GPS on move
- [Download and import Profile Locus_Center_Map.prf](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/profiles/Locus_Center_Map.prf.xml)
- enable profile and apply your changes

This is similar to the existing feature "center Map to GPS after 5s" but only if you are moving. It does check every 5 seconds but first check start after 2 minutes.
- based on idea: http://help.locusmap.eu/topic/hold-map-center

## Locus Software display lock as replacement for android display lock
- [Download and import Profile Locus_Screenlock_on_Display_Off.prf](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/profiles/Locus_Screenlock_on_Display_Off.prf.xml)
- enable profile and apply your changes

If you disable android screen lock with Locus you would like to prevent unintentional touch events you need to enable locus screen lock. This Task does this for you if you turn your screen off.
- based on idea: http://help.locusmap.eu/topic/auto-screen-lock-when-display-off

## Open Navigation in Google Maps
It's possible to send coordinates to other Apps, for example it's possible to start Google Maps Navigation.
- Google Navigation to Locus Route End (only Working with active Routing)
[Download and import Task GMaps_To_GuideTarget.tsk](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/tasks/GMaps_To_GuideTarget.tsk.xml)
- Google Navigation to Locus Map Center (works allways)
[Download and import Task GMaps_To_MapCenter.tsk](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/tasks/GMaps_To_MapCenter.tsk.xml)
- enable external access on tasker preferences to be able to run Tasker Tasks with Locus
![](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/screenshots/TaskerExternalAccess.png)
- add the Addon Action "Run Task" to your Panel to execute it
![](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/screenshots/RunTaskPanel.png)
- usage recomondation: [[Add Task as icon on Locus panel|Custom-Task-Icon-at-Locus-Panel]]
- based on idea: http://help.locusmap.eu/topic/add-navigation-apps-link-to-menu

## Start Navigation or Guiding in Locus Map
Tasker can directly send intents to Locus Map. Here are 3 examples:
- [Download Task GuideToPoint.tsk](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/tasks/GuideToPoint.tsk.xml)
- [Download Task NavigateToAddress.tsk](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/tasks/NavigateToAddress.tsk.xml)
- [Download Task NavigateToPoint.tsk](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/tasks/NavigateToPoint.tsk.xml)

## Geotagging
If you want to use Locus track database to geotag your photos you can access database file from Locus Maps main directory. I did create an example which does watch your photos folder for files which got modified during last 1 hour and geotag them if GPS coordinates are missing.
It selects the nearest timestamp match and does notify an error if nearest match is over 1 hour away.
To use it you need to import the following 3 files:
- [Download Profile GeotagWatchFolder.prf](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/profiles/GeotagWatchFolder.prf.xml)
- [Download Task GeotagFile.tsk](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/tasks/GeotagFile.tsk.xml)
- [Download Task Improve_Geotag_Performance.tsk](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/tasks/Improve_Geotag_Performance.tsk.xml)

Be careful, to make the example less complicated it doesn't have any timezone adjustments you may get incorrect results if Locus timezone does not match your photo timestamp timezone and spaces in path or filename are maybe not working. You could add necessary adjustments to Task `GeotagFile`

If you have many tracks you need to create a database index with Task `Improve_Geotag_Performance` which will increase you database file by 10% but makes timestamp requests 20 times faster. If you have trouble with write permissions, try to activate one of the other example places for the work directory. You will find example work directories in the first steps of `Improve_Geotag_Performance`

There are plenty of comments in these tasks to make it easier for you to understand where to adjust them for your requirements.
This geotagging profile does use direct file access which is not possible on every android version.
If you want to put the watch folder on your SD card you may need to use the following folder:
`/[anyexternalstorage]/Android/data/net.dinglisch.android.taskerm/files/`

## Planed example Tasks
For many of them I did already create a task, but they need to be described before I can share them.

### More posibilities to Open Navigation in Google Maps
- state: not startet
- Google Navigation to Locus Route Start (only Working with active Routing)
- Google Navigation to Locus Point Detail (only Working at Point Detail Share menu)
- Google Navigation to Locus select Target Dialog (Works allways)
- http://help.locusmap.eu/topic/add-navigation-apps-link-to-menu


