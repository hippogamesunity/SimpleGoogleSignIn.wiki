### Welcome to the Simple Google Sign-In wiki!
The asset provides Google sign-in with OAuth 2.0 for Desktop (Windows / Mac), Universal Windows Platform and WebGL apps made with Unity. Mobile platforms (Android / iOS) are not supported, but planned.

### Understanding how it works:
* For Windows and Mac
	- Request auth code with loopback to localhost
	- Receive auth code by listening localhost using System.Net.HttpListener
	- Exchange auth code for access token using UnityWebRequest
	- Get user info (OpenID, name, email) using access token with UnityWebRequest

* For Universal Windows Platform:
	- Request auth code with redirecting to the app using deep linking
	- Receive auth code by handling Application.deepLinkActivated
	- Exchange auth code for access token using UnityWebRequest
	- Get user info (OpenID, name, email) using access token with UnityWebRequest

* For WebGL:
	- Request access token with redirecting by URL (the app will be launched in a new browser tab)
	- Get access token from Application.absoluteURL
	- Get user info (OpenID, name, email) using access token with UnityWebRequest

### Preconditions:
* For Universal Windows Platform: navigate to `Player Settings / Publishing Settings` and set `Protocol` (it MUST contain a period symbol, for example "google.auth"), then enable `Capabilities / InternetClient`

### Setup steps:
1) Visit https://console.cloud.google.com/apis/credentials
2) Create a new app if needed
3) Create OAuth client ID
	* For Windows and Mac: select `Desktop app`
	* For Universal Windows Platform: select `iOS` (it's not a typo) and fill `Bundle ID` with your app `Protocol` (see Preconditions)
	* For WebGL select `Web application` and provide "Authorized JavaScript origins" and "Authorized redirect URIs" (they are URLs of your published app, for testing local builds set "http://localhost" and "http://localhost:PORT/",  set a correct port after each [Build And Run])		
4) Copy `Client ID`
	* For Windows and Mac: copy `Client secret` as well
	
### Usage:
1) Check our `Example` scene and C# code of `Example.cs`
2) Call `GoogleAuth.Auth`
	* For Windows and Mac: pass `Client ID` and `Client secret`
	* For Universal Windows Platform: pass "Client ID" and `Protocol`
	* For WebGL: pass `Client ID` only
3) Set `AuthCallback` as the last argument for `GoogleAuth.Auth`
4) Build and test

### Next steps (extend the asset by yourself):
* You may want to save access tokens for further use, please refer to `TokenExchangeResponse` and uncomment all properties
* Check `expires_in` and request a new access token with `refresh_token`

### Notes:
* Mobile support is planned and depends on your reviews
* Google OpenID is not the same as Play Games ID (Google Play Game Services), but they both have the same user email
* Don't use default client IDs that come with the asset in production, they are for test purposes only and can be disabled/blocked

### Links:
* For Desktop: https://developers.google.com/identity/protocols/oauth2/native-app
* For WebGL: https://developers.google.com/identity/protocols/oauth2/javascript-implicit-flow
* Samples: https://github.com/googlesamples/oauth-apps-for-windows