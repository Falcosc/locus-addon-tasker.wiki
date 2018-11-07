I did create some example profiles and screen for common usecases

## Remaining elevation to target as dashboard overlay
Example does only run every 2 minutes which means it will only apear 2 minutes after you did open your dashboard.
- [Download Profile Remaining_Elevation_Overlay.prf](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/profiles/Remaining_Elevation_Overlay.prf.xml)
- [Download Scene LocusDashOverlay.scn](https://raw.githubusercontent.com/Falcosc/locus-addon-tasker/master/examples/scenes/LocusDashOverlay.scn.xml)
- based on idea: http://help.locusmap.eu/topic/elevation-to-target

Usage recommendations: create an action for a hardware button in Tasker to open your dashboard and call the example after your dashboard button task got done.

## Planed example Tasks
For many of them I did already create a task but they need to be described before I can share them.

### Open Navigation Target in Google Maps
- state: not startet
- http://help.locusmap.eu/topic/add-navigation-apps-link-to-menu
### Center Map to GPS on move
- state: prototype done
- similar to the existing feature "center Map to GPS after 5s" but only if you are moving
- http://help.locusmap.eu/topic/hold-map-center
### locus software display lock as replacement for android display lock
- state: prototype done
- http://help.locusmap.eu/topic/auto-screen-lock-when-display-off
