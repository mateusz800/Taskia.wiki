You have to have _fastlane_  installed.

## Generate screenshots
* Build app and make screenshots:
`fastlane grab_screens`
* Make screenshots without rebuilding app:
`fastlane screengrab`
* Frame screenshots:
`fastlane frameit` (you have to be in _fastlane/metadata/android_ folder)

## Publish app
* Publish beta version:
`fastlane beta`