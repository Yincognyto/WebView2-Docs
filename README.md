```[WebView2]```
<details>
  <summary><code>AutoStart=1</code></summary>
  Powered by Microsoft Edge WebView2
</details>
<details>
  <summary><code>URL=""</code></summary>
  Powered by Microsoft Edge WebView2
</details>

<table>
  <thead>
    <tr>
      <th>Option</th>
      <th>Description</th>
      <th>Default</th>
      <th>Values</th>
      <th>Details</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td align="center"><code>AutoStart</code></td>
      <td align="center">Load WebView2 on skin load</td>
      <td align="center"><code>1</code></td>
      <td align="left">
        <code>0</code> = Disabled<br/>
        <code>1</code> = Enabled
      </td>
      <td align="center"><a href="#autostart">Details</a></td>
    </tr>
    <tr>
      <td align="center"><code>URL</code></td>
      <td align="center">Home URL</td>
      <td align="center"><code>""</code></td>
      <td align="left">
        <code>file:///#@#file.html</code><br/>
        <code>http://example.com</code><br/>
        <code>https://example.com</code><br/>
        <code>view-source:https://example.com</code><br/>
        <code>path\to\file.html</code><br/>
        <code>path\to\img.gif</code><br/>
        <code>file.html</code><br/>
      </td>
      <td align="center"><a href="#autostart">Details</a></td>
    </tr>
  </tbody>
</table>
<br/>

```
; Measure - Option Defaults
; =========================

; Plugin Options
; --------------
[WebView2]
Measure=Plugin
Plugin=WebView2

; WebView Options
; ---------------
AutoStart=1
URL=""

; Virtual Host Options
; --------------------
HostSecurity=1
HostOrigin=1
HostPath=""

; Window Options
; --------------
X=0
Y=0
W=0
H=0
Margin=0
ZoomFactor=1.0
MeterName=""
Hidden=0
Clickthrough=2

; Browser Options
; ---------------
UserAgent=""
ZoomControl=1
NewWindow=0
Notifications=0
AssistiveFeatures=1
DefaultFavicon=""

; JavaScript Options
; ------------------
ApiAccess=0
FileAccess=0
CustomEvents=""

; WebView State Actions
; ---------------------
OnWebViewLoadAction=[]
OnWebViewFailAction=[]
OnWebViewStopAction=[]
OnStateChangeAction=[]

; Navigation State Actions
; ------------------------
OnUrlChangeAction=[]
OnPageLoadStartAction=[]
OnPageLoadingAction=[]
OnPageDOMLoadAction=[]
OnPageFirstLoadAction=[]
OnPageReloadAction=[]
OnPageLoadFinishAction=[]
OnPageLoadFailAction=[]

; Page Actions
; ------------
OnTitleChangeAction=[]
OnFaviconChangeAction=[]

; Measure - Number Value
; ======================

; Web Status
; ----------
-2 = WebView failed during initialization
-1 = WebView2 is idle
0 = WebView2 is initializing
1 = WebView2 is initialized
100 = Navigation has started
200 = Web content is loading
300 = Web content is loaded
400 = Navigation has finished
500..518 = The page failed to load (Web Error Status = 500 + 0..18 reason code)

; Web Error Status
; ----------------
500 = Unknown
501 = CertificateCommonNameIsIncorrect
502 = CertificateExpired
503 = ClientCertificateContainsErrors
504 = CertificateRevoked
505 = CertificateIsInvalid
506 = ServerUnreachable
507 = Timeout
508 = ErrorHttpInvalidServerResponse
509 = ConnectionAborted
510 = ConnectionReset
511 = Disconnected
512 = CannotConnect
513 = HostNameNotResolved
514 = OperationCanceled
515 = RedirectFailed
516 = UnexpectedError
517 = ValidAuthenticationCredentialsRequired
518 = ValidProxyAuthenticationRequired

; Measure - String Value
; ======================
CurrentURL

; Measure - Commands
; ==================

; WebView Commands
; ----------------
[!CommandMeasure WebView2 "WebView Start"]
[!CommandMeasure WebView2 "WebView Stop"]
[!CommandMeasure WebView2 "WebView Restart"]

; Navigation Commands
; -------------------
[!CommandMeasure WebView2 "Navigate Home"]
[!CommandMeasure WebView2 "Navigate Back"]
[!CommandMeasure WebView2 "Navigate Forward"]
[!CommandMeasure WebView2 "Navigate Reload"]
[!CommandMeasure WebView2 "Navigate Stop"]
[!CommandMeasure WebView2 "Navigate http://www.example.com"]

; Open Commands
; -------------
[!CommandMeasure WebView2 "Open DevTools"]
[!CommandMeasure WebView2 "Open TaskManager"]

; Execute Commands
; ----------------
[!CommandMeasure WebView2 "Execute alert('Hello Rainmeter!')"]
[!CommandMeasure WebView2 "Execute path\to\file.js"]

; Placeholders (in any action)
; ============================

$URL$
$Title$
$Error$
$Favicon$

; Section Variables
; =================

[WebView2:Url()]
[WebView2:Title()]
[WebView2:Error()]
[WebView2:Favicon()]
[WebView2:CanGoBack()]
[WebView2:CanGoForward()]
[WebView2:CallJS('alert("Example script")')]

; User Data Folder Path
; =====================
#SETTINGSPATH#Plugins\WebView2\

; User Settings File
; ==================
#SETTINGSPATH#Plugins\WebView2\UserSettings.ini

; User Settings File - Defaults
; =============================

; Environment Options
; -------------------
[Environment]
Extensions = false
FluentOverlayScrollBars = true
TrackingPrevention = true
BrowserLocale = system
BrowserArguments = --allow-file-access-from-files

; Controller Options
; ------------------
[Controller]
ScriptLocale = system
PrivateMode = false

; Core Options
; ------------
[Core]
StatusBar = true
PinchZoom = true
SwipeNavigation = true
SmartScreen = true

; Profile Options
; ---------------
[Profile]
DownloadsFolderPath = 
ColorScheme = system
PasswordAutoSave = false
GeneralAutoFill = true

; User Extensions Path
; ====================
#SETTINGSPATH#Plugins\WebView2\Extensions\

; User Extensions File
; ====================
#SETTINGSPATH#Plugins\WebView2\Extensions\Extensions.ini

; User Settings File - Defaults
; =============================

; Extension Options
; -----------------
[ExtensionFolderName]
ID = ExtensionID
Name = ExtensionName
Enabled = true
Uninstall = false

; JavaScript Integration
; ======================

window.OnInitialize = function() {console.log('Initialized');};
window.OnUpdate = function() {console.log('Updated');};

; Using app-region CSS Style
; ==========================

body {app-region: drag;}
button {app-region: no-drag;}

; Complete API Reference
; ======================

; Units
; -----
; - screen positions (Move, SetWindowRect x/y, GetWindowRect x/y, GetCursorPos, GetMonitorFromPoint) = physical screen pixels
; - WebView sizes (UpdateWebViewArea, SetWindowRect w/h, GetWindowRect width/height) = skin units, like the measure's X/Y/W/H

; Reading Options
; ---------------
ReadString(option, defaultValue) = string
ReadInt(option, defaultValue) = number
ReadDouble(option, defaultValue) = number
ReadFormula(option, defaultValue) = number
ReadPath(option, defaultValue) = string

; Reading from Sections
; ---------------------
ReadStringFromSection(section, option, defaultValue) = string
ReadIntFromSection(section, option, defaultValue) = number
ReadDoubleFromSection(section, option, defaultValue) = number
ReadFormulaFromSection(section, option, defaultValue) = number

; Utility Functions
; -----------------
ReplaceVariables(text) = string
GetVariable(variableName) = string
PathToAbsolute(relativePath) = string
Bang(command)
Log(message, level)
GetCursorPos() = JSON string: {x, y}
GetMonitorFromPoint(x, y, fallback) = JSON string, or "null"; fallback = "null" (default), "nearest" or "primary"

; Window & WebView
; ----------------
Move(x, y) = moves the skin window
Drag(threshold) = boolean: starts a native skin drag
SetWindowRect(x, y, w, h) = sets the WebView size to w × h and moves the skin window to x, y
GetWindowRect() = JSON string: {x, y, width, height}, in the same units as SetWindowRect
UpdateWebViewArea(x, y, w, h, margin) = moves and resizes the WebView inside the skin
UpdateWebViewScale(scale) = changes Scale at runtime (0.25 to 5)
Focus() = boolean: gives the WebView keyboard focus

; Properties
; ----------
MeasureName = string
SkinName = string
SkinWindowHandle = string
SettingsFile = string
PluginVersion = string
SkinScale = number: the skin's effective scale (DPI × zoom)
SkinDpiFactor = number: the skin window's DPI as a factor, like [$SkinDpiFactor] (e.g. 1.25 at 125%)
SkinZoomFactor = number: the skin's zoom as a factor, like [$SkinZoomFactor] (e.g. 1.5 at 150%)

; Legacy
; ------
Initialize() = does nothing; kept for older skins
Update() = number: 1 while the WebView is running, 0 otherwise

; Custom Events
; =============

window.addEventListener('CustomEvents', e => {console.log(e.detail);});

; Display Event - detail Field
; ----------------------------
; The monitor the skin is on

index = 1-based monitor number (enumeration order, which may differ from Rainmeter's @N)
count = Number of monitors
device = Device name, e.g. \\.\DISPLAY1
primary = true on the primary monitor
dpi, dpiFactor = Effective DPI, and the same as a factor (dpi / 96, like [$DisplayDpiFactor])
refreshRate = Refresh rate in Hz
bounds, workArea = {x, y, width, height} in screen pixels
changes = init, monitor, count, primary, dpi, refreshRate, bounds, workArea

; Window Event - detail Field
; ---------------------------
; The skin window and the WebView area.

window = Skin window {x, y, width, height}, screen pixels
skinScale, skinDpiFactor, skinZoomFactor = The skin's scale (DPI × zoom), DPI and zoom, as in RainmeterAPI
visible = false while the measure has Hidden=1
area = WebView area {x, y, width, height, margin, scale}, skin units after Scale
webView = WebView rectangle {x, y, width, height}, physical pixels relative to the skin window
changes = init, position, size, scale, visibility, area

; Input Event - detail Field
; --------------------------
; Dragging and the Ctrl key

; Drag events

source = region (app-region or Ctrl drag), script (Drag() function) or keyboard (Move from the window menu)
cursor = {x, y} in screen pixels
delta = {x, y} moved since the drag started
movement = {x, y} moved since the previous drag event
elapsed = Milliseconds since the drag started
window = Skin window {x, y, width, height}
changes = dragStart, dragMove or dragEnd

; Ctrl events (only while Clickthrough is 2 or 3)

pressed = true while either Ctrl key is held
changes = ctrl

; Skin Event - detail Field
; -------------------------
; Requires Rainmeter 5.0 or later (on older versions the plugin doesn't send this event)

skinScale, skinDpiFactor, skinZoomFactor = The skin's scale (DPI × zoom), DPI and zoom, as in RainmeterAPI
transparency = 0–255
clickThrough, draggable = The skin's settings, true/false
zPosition = Same values as !ZPos: -2 on desktop, -1 bottom, 0 normal, 1 topmost, 2 stay topmost
changes = init, scale, transparency, clickThrough, draggable, zPosition
```

<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>
<br/>

#### AutoStart

