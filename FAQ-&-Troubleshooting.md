### General steps before you start troubleshooting
1) Create a new empty project
2) Import the latest asset version from the Asset Store
3) Refer to the manual and make platform specific changes
3.1) For Android, copy AndroidManifestExample.xml to Plugins/Android/AndroidManifest.xml
4) Build, run and test on a device

### Google shows errors in the sign in window
Check OAuth client ID that you've created in Google Cloud

### The app is not resumed/launched after signing in on Android
Refer to the manual and check AndroidManifest.xml