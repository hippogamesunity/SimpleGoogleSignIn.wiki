### Welcome to Simple Google Sign-In wiki!
The asset provides Google sign-in with OAuth 2.0 for Android, iOS, Windows, Mac, Universal Windows Platform (UWP) and WebGL apps made with Unity.

### Benefits
* Cross-platform user auth for cross-platform games and apps
* No plugins, no 3rd party libs, no dependencies
* No impact to build size
* More security for client-server apps (get an access token on a client, get all user data on a server to avoid tampering)

### Alternatives
* `Sign-in with Play Games` for Android (a part of Google Play Game Services, difficult to setup, super massive with a lot of dependencies, you can't get user email anymore in last versions)
* `Sign-in with Apple` for iOS (native, but there are issues with getting user emails)
* 3rd party SDK for other platforms

### Understanding how it works
* For Android, iOS, Universal Windows Platform:
	- Request an auth code with redirecting to the app using deep linking
	- Receive the auth code by handling Application.deepLinkActivated
	- Exchange the auth code for an access token using UnityWebRequest
	- Get user info (OpenID, name, email) using the access token with UnityWebRequest

* For Windows and Mac
	- Request an auth code with loopback to localhost
	- Receive the auth code by listening localhost using System.Net.HttpListener
	- Exchange the auth code for an access token using UnityWebRequest
	- Get user info (OpenID, name, email) using the access token with UnityWebRequest

* For WebGL
	- Request an access token with redirecting by URL (the app will be launched in a new browser tab)
	- Get the access token from Application.absoluteURL
	- Get user info (OpenID, name, email) using the access token with UnityWebRequest

### Terminology
* `Custom URL scheme` is the first part of an URL before `:`, it's used to determine an app that should be launched. The second part of an URL is `path`, it can be used to pass additional parameters to the app. For example "google.auth:/oauth2callback", "google.auth" is a scheme and "/oauth2callback" is a path. It's the way how _deep linking_ works when your app is launched by URL redirecting. Note that the path should begin with a single slash, which is different from regular HTTP URLs.
* `Protocol` for Universal Windows Platform is the same thing as `Custom URL scheme` for Android and iOS.

### Preconditions
* **COME UP** with your `Custom URL scheme` (or `Protocol`), in my example it is "google.auth", but it can be "myapp.auth" (**note** that `Custom URL scheme` (or `Protocol`) is not the same as your actual package name or bundle id). **Don't use "google.auth", create your own scheme to avoid conflicts!**
* For Android, iOS, UWP: enable deep linking as described in Unity [documentation](https://docs.unity3d.com/Manual/deep-linking.html) or as described below
* For Android: create `AndroidManifest.xml` inside `Assets/Plugins/Android/`, **SET** your `Custom URL scheme` inside, like `<data android:scheme="google.auth" />`. You can use `AndroidManifestExample.xml` from the asset as an example, just copy, rename and edit. **AGAIN, DON'T FORGET TO CHANGE** "google.auth" to your `Custom URL scheme`! ![AndroidManifest](https://github.com/hippogamesunity/SimpleGoogleSignIn/blob/main/Screenshots/AndroidManifest.png?raw=true)
* For iOS: navigate to `Player Settings > Other > Configuration` and add your `Custom URL scheme` to `Supported URL schemes`, for example "google.auth"
* For Universal Windows Platform: navigate to `Player Settings > Publishing Settings` and set `Protocol` (it MUST contain a period symbol, for example "google.auth"), then enable `InternetClient` in `Capabilities`

### Setup steps
1) Visit https://console.cloud.google.com/apis/credentials
2) Create a new app if needed
3) Create OAuth client ID
	* For Android, iOS, UWP: select `iOS` (for all 3 platforms, it's not a typo) and fill `Bundle ID` with your app `Custom URL scheme` or `Protocol` (see Preconditions). **AGAIN, IT SHOULD BE EXACTLY** `iOS` (this is the most common mistake)! ![CredentialsUniversal](https://github.com/hippogamesunity/SimpleGoogleSignIn/blob/main/Screenshots/CredentialsUniversal.png?raw=true)
	* For Windows and Mac: select `Desktop app` ![CredentialsDesktop](https://github.com/hippogamesunity/SimpleGoogleSignIn/blob/main/Screenshots/CredentialsDesktop.png?raw=true)
	* For WebGL select `Web application` and provide "Authorized JavaScript origins" and "Authorized redirect URIs" (they are URLs of your published app, for testing local builds set "http://localhost" and "http://localhost:PORT/",  set a correct port after each [Build And Run]) ![CredentialsWebGL](https://github.com/hippogamesunity/SimpleGoogleSignIn/blob/main/Screenshots/CredentialsWebGL.png?raw=true)
4) Copy `Client ID`
	* For Windows and Mac: copy `Client secret` as well
	
### Usage
1) Check our `Example` scene and C# code of `Example.cs`
2) Call `GoogleAuth.Auth`
	* For Android, iOS, UWP: pass `Client ID` and `Custom URL scheme` (or `Protocol`)
	* For Windows and Mac: pass `Client ID` and `Client secret`
	* For WebGL: pass `Client ID` only
3) Set `AuthCallback` as the last argument for `GoogleAuth.Auth`
4) Build and test

### Next steps (extend the asset by yourself):
* You may want to save access tokens for further use, please refer to `TokenExchangeResponse` and uncomment all properties
* Check `expires_in` and request a new access token with `refresh_token`
* If you have the backend (server-side), send access tokens and get user info on it (to avoid tapmering user data when sending from a client to your server)

### Notes
* Google OpenID is not the same as Play Games ID (Google Play Game Services), but they both have the same user email
* Don't use default client IDs that come with the asset in production, they are for test purposes only and can be disabled/blocked
* You can use the same client ID for Android, iOS and UWP

### Support
* [FAQ & Troubleshooting](https://github.com/hippogamesunity/SimpleGoogleSignIn/wiki/FAQ-&-Troubleshooting)
* [Discord](https://discord.gg/4ht2AhW)

### Links
* For Mobile & Desktop: https://developers.google.com/identity/protocols/oauth2/native-app
* For WebGL: https://developers.google.com/identity/protocols/oauth2/javascript-implicit-flow
* Samples: https://github.com/googlesamples/oauth-apps-for-windows