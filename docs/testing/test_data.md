# Test Data

## Applications

| Application | Download / installation | Purpose |
| --- | --- | --- |
| Vanadium Browser, Vanadium System WebView | Built into GrapheneOS | Browser and WebView. |
| Messaging | Built into GrapheneOS | Opening links from SMS and MMS; sharing links and images. |
| Phone | Built into GrapheneOS | Opening a phone number from a link. |
| Camera | Built into GrapheneOS | Taking photos and recording videos for upload. |
| Files | Built into GrapheneOS | Selecting, saving and opening files. |
| PDF Viewer | Built into GrapheneOS | Opening PDFs. |
| Wikipedia | [F-Droid](https://f-droid.org/en/packages/org.wikipedia/) | Following links within WebView and opening articles in the browser. |
| CanIWebView | [F-Droid](https://f-droid.org/en/packages/com.caniwebview.android/) | Opening a website within WebView. |
| FREE Browser | [F-Droid](https://f-droid.org/en/packages/org.woheller69.browser/) | Opening a website in a second WebView app. |
| Dev Tabs Launcher | [Google Play](https://play.google.com/store/apps/details?id=net.mm2d.dev.tabs.launcher), [GitHub](https://github.com/ohmae/dev-tabs-launcher) | Opening a website in a Custom Tab. |
| Vivaldi | [Official website](https://vivaldi.com/android/) | Opening links in another browser; [importing and exporting bookmarks](https://help.vivaldi.com/android/android-bookmarks/android-bookmarks/). |
| Firefox | [Official website](https://www.firefox.com/en-US/download/android/) | Opening links and comparing data across browsers. |
| Markor | [F-Droid](https://f-droid.org/en/packages/net.gsantner.markor/) | Sharing text and links using Share. |
| Thunderbird | [F-Droid](https://f-droid.org/packages/net.thunderbird.android/) | Opening an email client from a link. |
| KeePassDX | [F-Droid](https://f-droid.org/packages/com.kunzisoft.keepass.libre/) | Autofill and passkeys. |
| Bitwarden | [Official website](https://bitwarden.com/download/) | Autofill and passkeys. |
| VLC | [Google Play](https://play.google.com/store/apps/details?id=org.videolan.vlc) | Audio and video playback and switching playback between applications. |

To install apps from F-Droid, [download F-Droid](https://f-droid.org/) and install the app from its catalog.

## Websites

### Navigation and URL

| Website | What to test |
| --- | --- |
| [Wikipedia](https://en.wikipedia.org/wiki/Android_%28operating_system%29) | Navigation, links, find in page, images, Desktop site and bookmarks. |
| [Example Domain](https://example.com/) | Opening a basic page. |
| [HTTPBingo GET](https://httpbingo.org/get) | URL parameters. |
| [HTTPBingo Redirect](https://httpbingo.org/redirect/2) | Redirects. |
| [HTTPBingo Delay](https://httpbingo.org/delay/10) | Stopping page loading. |
| [HTTPBingo User-Agent](https://httpbingo.org/user-agent) | User-Agent with Desktop site enabled. |

### Internationalized domain names

| Script | Unicode | Punycode |
| --- | --- | --- |
| Cyrillic | [рнидс.срб](https://рнидс.срб/) | [xn--d1aholi.xn--90a3ac](https://xn--d1aholi.xn--90a3ac/) |
| Latin with diacritics | [www.bücher.de](https://www.bücher.de/) | [www.xn--bcher-kva.de](https://www.xn--bcher-kva.de/) |
| Arabic | [المملكة.العربية.السعودية](https://المملكة.العربية.السعودية/) | [xn--mgbe1fdafa.xn--mgbcd4a2b0d2b.xn--mgberp4a5d4ar](https://xn--mgbe1fdafa.xn--mgbcd4a2b0d2b.xn--mgberp4a5d4ar/) |
| Hebrew | [דוגמא.ישראל](https://דוגמא.ישראל/) | [xn--4dbdci0c.xn--4dbrk0ce](https://xn--4dbdci0c.xn--4dbrk0ce/) |
| Chinese | [www.中国互联网络信息中心.中国](https://www.中国互联网络信息中心.中国/) | [www.xn--fiqa61au8b7zsevnm8ak20mc4a87e.xn--fiqs8s](https://www.xn--fiqa61au8b7zsevnm8ak20mc4a87e.xn--fiqs8s/) |
| Japanese (Hiragana) | [はじめよう.みんな](https://はじめよう.みんな/) | [xn--p8j9a0d9c9a.xn--q9jyb4c](https://xn--p8j9a0d9c9a.xn--q9jyb4c/) |
| Korean | [한국인터넷진흥원.한국](https://한국인터넷진흥원.한국/) | [xn--3e0bx5e6xzftae3gxzpskhile.xn--3e0b707e](https://xn--3e0bx5e6xzftae3gxzpskhile.xn--3e0b707e/) |

### Permissions

| Website | What to test |
| --- | --- |
| [Permission.site](https://permission.site/) | Site permissions, pop-ups and automatic downloads. |
| [WebRTC Camera](https://webrtc.github.io/samples/src/content/getusermedia/gum/) | Camera access. |
| [WebRTC Audio](https://webrtc.github.io/samples/src/content/getusermedia/volume/) | Microphone access. |
| [WebRTC MediaRecorder](https://webrtc.github.io/samples/src/content/getusermedia/record/) | Recording, playing and downloading video with sound. |

### Location

| Website | What to test |
| --- | --- |
| [The Internet - Geolocation](https://the-internet.herokuapp.com/geolocation) | Location access and coordinates. |
| [BrowserLeaks Geolocation](https://browserleaks.com/geo) | Coordinates and location accuracy (Accuracy). |

### Notifications and pop-ups

| Website | What to test |
| --- | --- |
| [Notification Generator](https://tests.peter.sh/notification-generator/) | Notification permissions and delivery. |
| [Pop-up Blocker Test](https://webbrowsertools.com/popup-blocker/) | Pop-up blocking. |

### Login and sessions

| Website | Username | Password | What to test |
| --- | --- | --- | --- |
| [The Internet - Login](https://the-internet.herokuapp.com/login) | `tomsmith` | `SuperSecretPassword!` | Sign-in, autofill, session persistence and clearing cookies. |
| [Sauce Demo](https://www.saucedemo.com/) | `standard_user` | `secret_sauce` | Sign-in and session isolation across sites and browsers. |
| [HTTPBingo Basic Auth](https://httpbingo.org/basic-auth/qa/demo) | `qa` | `demo` | Username and password prompt (HTTP 401). |

### Site data and offline

| Website | What to test |
| --- | --- |
| [MDN Web Storage](https://mdn.github.io/dom-examples/web-storage/) | Persistence of site data in localStorage. |
| [MDN js13kPWA](https://mdn.github.io/pwa-examples/js13kpwa/) | Web app installation, offline mode and notifications. |
| [Basic Service Worker Sample](https://googlechrome.github.io/samples/service-worker/basic/) | Opening the page offline after its first load. |

### Autofill and passkeys

| Website | What to test |
| --- | --- |
| [WebAuthn.io](https://webauthn.io/) | Creating a passkey, signing in and canceling sign-in. |

### JavaScript and ad filtering

| Website | What to test |
| --- | --- |
| [The Internet](https://the-internet.herokuapp.com/) | Dynamic content and JavaScript. |
| [AdBlock Test](https://d3ward.github.io/toolz/adblock.html) | Blocking ad resources. |

### File selection and upload

| Website | What to test |
| --- | --- |
| [The Internet - File Upload](https://the-internet.herokuapp.com/upload) | Selecting and uploading a single file. |
| [Multiple File Input](https://www.w3schools.com/jsref/tryit.asp?filename=tryjsref_fileupload_files) | Selecting multiple files without uploading them to a server. |
| [HTML Media Capture](https://addpipe.com/tech-demos/html-media-capture-demo/) | Opening the camera from a form, capturing and selecting photos or videos. |
| [Text Editor](https://googlechromelabs.github.io/text-editor/) | Opening and editing a text file. |

### Downloads and PDF

| Website | What to test |
| --- | --- |
| [W3C Dummy PDF](https://www.w3.org/WAI/ER/tests/xhtml/testfiles/resources/pdf/dummy.pdf) | Opening and downloading a single-page PDF. |
| [Mozilla PDF.js sample](https://mozilla.github.io/pdf.js/web/compressed.tracemonkey-pldi-09.pdf) | Opening a multi-page PDF and navigating between pages. |
| [ThinkBroadband Download Files](https://www.thinkbroadband.com/download) | Downloading files of different sizes, pausing, resuming and canceling downloads. |
| [HTTPBingo PNG](https://httpbingo.org/image/png), [JPEG](https://httpbingo.org/image/jpeg) | Opening and downloading images. |

### Video and audio

| Website | What to test |
| --- | --- |
| [MDN Video](https://interactive-examples.mdn.mozilla.net/pages/tabbed/video.html) | Video playback, pause and full-screen mode. |
| [Shaka Player](https://shaka-project.github.io/shaka-player/demo/) | Video, audio and DRM-protected content playback. |

### HTTP and network errors

| Website | What to test |
| --- | --- |
| [HTTPBingo status](https://httpbingo.org/status/404) | 4xx and 5xx responses: 400, 403, 404, 408, 410, 429, 500, 502, 503, 504. Replace the code at the end of the URL. |
| [HTTPBingo Headers](https://httpbingo.org/headers) | HTTP request headers. |
| [BadSSL](https://badssl.com/) | Certificate warnings: [expired](https://expired.badssl.com/), [self-signed](https://self-signed.badssl.com/), [wrong hostname](https://wrong.host.badssl.com/). |
| [NeverSSL](http://neverssl.com/) | Opening a site over HTTP. |
| [WebRTC Peer Connection](https://webrtc.github.io/samples/src/content/peerconnection/pc1/) | WebRTC connection. |
| [BrowserLeaks](https://browserleaks.com/) | IP, DNS, WebRTC and browser information. |
