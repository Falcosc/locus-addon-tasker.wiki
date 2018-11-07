I did create some example profiles and screen for common usecases. All examples are created with Locus Pro, you may need to adjust them to use other Locus Version. Some of the examples may rely on device specific features. Feel free to create an issue if you have trouble with any of them.

## Remaining elevation to target as dashboard overlay
- [Download and import Scene LocusDashOverlay.scn](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/scenes/LocusDashOverlay.scn.xml)
- [Download and import Profile Remaining_Elevation_Overlay.prf](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/profiles/Remaining_Elevation_Overlay.prf.xml)
- configure scene to fit in your dashboard

Example does only run every 2 minutes which means it will only apear 2 minutes after you did open your dashboard.
- based on idea: http://help.locusmap.eu/topic/elevation-to-target and http://help.locusmap.eu/topic/upcoming-elevation-gain
- Usage recommendations: create an action for a hardware button in Tasker to open your dashboard and call the example after your dashboard button task got done.

## Planed example Tasks
For many of them I did already create a task but they need to be described before I can share them.

### Open Navigation Target in Google Maps
- state: not startet
- Google Navigation to Locus Route Start (only Working with active Routing)
- Google Navigation to Locus Route End (only Working with active Routing)
- Google Navigation to Locus Point Detail (only Working at Point Detail Share menu)
- Google Navigation to Locus Map Center (Works allways)
- Google Navigation to Locus select Target Dialog (Works allways)
- http://help.locusmap.eu/topic/add-navigation-apps-link-to-menu
### Center Map to GPS on move
- state: prototype done
This is similar to the existing feature "center Map to GPS after 5s" but only if you are moving. It does check every 5 seconds but first check start after 2 minutes.
- based on idea: http://help.locusmap.eu/topic/hold-map-center
### Locus Software display lock as replacement for android display lock
- state: prototype done
If you disable android screen lock with Locus you would like to prevent unintentional touch events you need to enable locus screen lock. This Task does this for you if you turn your screen off.
- based on idea: http://help.locusmap.eu/topic/auto-screen-lock-when-display-off

