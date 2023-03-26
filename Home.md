Welcome to the SimpleGoogleSignIn wiki!

The asset provides Google sign-in with OAuth 2.0 on Desktop (Windows / Mac), Universal Windows Platform and WebGL.

### Understanding how it works:
* For Windows and Mac
	1) Request auth code with loopback to localhost
	2) Receive auth code by listening localhost using System.Net.HttpListener
	3) Exchange auth code for access token using UnityWebRequest
	4) Get user info (OpenID, name, email) using access token using UnityWebRequest

* For Universal Windows Platform:
	1) Request auth code with redirecting to the app using deep linking
	2) Receive auth code by handling Application.deepLinkActivated
	3) Exchange auth code for access token using UnityWebRequest
	4) Get user info (OpenID, name, email) using access token using UnityWebRequest

* For WebGL:
	1) Request access token with redirecting by URL (the app will be launched in a new browser tab)
	2) Get access token from Application.absoluteURL
	3) Get user info (OpenID, name, email) using access token using UnityWebRequest

### Preconditions:
	* For Universal Windows Platform: navigate to [Player Settings / Publishing Settings] and set "Protocol" (it MUST contain a period symbol, for example "myapp.uwp"), then enable "InternetClient" in [Capabilities]

### Setup steps:
1) Visit https://console.cloud.google.com/apis/credentials
2) Create a new app if needed
3) Create OAuth client ID
	* For Windows and Mac: select "Desktop app"
	* For Universal Windows Platform: select "iOS" (it's not a typo) and fill "Bundle ID" with your app "Protocol" (see Preconditions)
	* For WebGL select "Web application" and provide "Authorized JavaScript origins" and "Authorized redirect URIs" (it's an URL of your published app, for testing local builds set "http://localhost" and "http://localhost:PORT/",  set a correct port after each [Build And Run])		
4) Copy "Client ID"
	* For Windows and Mac: copy "Client secret" as well
	
### Usage:
1) Check our Example scene and C# code of Example.cs
2) Call GoogleAuth.Auth
	* For Windows and Mac: pass "Client ID" and "Client secret"
	* For Universal Windows Platform: pass "Client ID" and "Protocol"
	* For WebGL: pass "Client ID" only
3) Set AuthCallback as the last argument for GoogleAuth.Auth
4) Build and test

### Notes:
* Mobile support is planned and depends on your reviews
* Google OpenID is not the same as Play Games ID (Google Play Game Services), but they both have the same user email

### Links:
* For Desktop: https://developers.google.com/identity/protocols/oauth2/native-app
* For WebGL: https://developers.google.com/identity/protocols/oauth2/javascript-implicit-flow