`User cancelled` callback is called automatically when the user returns to the app without performing auth.
To change this behaviour, set `GoogleAuthSettings.ManualCancellation = true`.

Then implement a proper UI:
* Fade the game screen and show a spinner (block UI)
* Create the `Cancel` button
* Call `GoogleAuth.Cancel()` when the user click the `Cancel` button