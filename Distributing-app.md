You have to have _fastlane_ installed.

## Generate screenshots
* Build app and create images from screenshoots:
`fastlane grab_screens`
* Upload images to store
e.g. `fastlane supply --track beta --version_code 6`

## Publish app
* Publish beta version:
`fastlane beta`