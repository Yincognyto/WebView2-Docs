```
; Measure - Option Defaults
; =========================

; Plugin Options
; --------------
[WebView2]
Measure=Plugin              -> Measure type
Plugin=WebView2             -> Plugin name

; WebView Options
; ---------------
AutoStart=1                 -> Automatically load WebView on skin load: 0 = Disabled, 1 = Enabled
URL=""                      -> Home URL: a.html, #@#a.html, file:///a.html, http://a.html, https://a.html, view-source:a.html

; Virtual Host Options
; --------------------
HostSecurity=1              -> Set a preferred protocol for the virtual host: 0 = http (not secure), 1 = https (secure)
HostOrigin=1                -> Host name for the virtual host: 0 = current-config (not shared), 1 = rootconfig (shared)
HostPath=""                 -> The path to the folder that contains the index.html that the virtual host will load

; Window Options
; --------------
X=0                         -> Horizontal position of the WebView inside the skin, in skin units
Y=0                         -> Vertical position of the WebView inside the skin, in skin units
W=0                         -> WebView width, in skin units
H=0                         -> WebView height, in skin units
Margin=0                    -> Inset applied to every side of the X/Y/W/H area, in skin units
ZoomFactor=1.0              -> Page zoom, applied on top of the skin's zoom
MeterName=""                -> Name of an updated meter whose X, Y, W and H the plugin keeps equal to the WebView area
Hidden=0                    -> Window visibility: 0 = Visible, 1 = Hidden
Clickthrough=2              -> Mouse goes to: 0 = Page, 1 = Skin, 2 = Page or Skin (CTRL held), 3 = Skin or Page (CTRL held)

; Browser Options
; ---------------
UserAgent=""                -> Custom user-agent string override
ZoomControl=1               -> Allow user-controlled zoom through CTRL and [SCROLL | + | - | 0]: 0 = Disabled, 1 = Enabled
NewWindow=0                 -> Allow opening links in a new window: 0 = Disabled, 1 = Enabled
Notifications=0             -> Override JavaScript's Notification API permission: 0 = Deny, 1 = Allow
AssistiveFeatures=1         -> Allow Print, Find and Caret Browsing features: 0 = Disabled, 1 = Enabled
DefaultFavicon=""           -> Image returned by Favicon() and $Favicon$ when the page has no icon or failed to load

; JavaScript Options
; ------------------
ApiAccess=0                 -> RainmeterAPI availability to the page: 0 = Off, 1 = Main page, 2 = All frames (any origin)
FileAccess=0                -> 0 = Ask, 1 = Allow File System Access API without a permission prompt for local pages
CustomEvents=""             -> Events sent to the page: Display, Window, Input, Skin, All, None or the empty string

; WebView State Actions
; ---------------------
OnWebViewLoadAction=[]      -> WebView starts
OnWebViewFailAction=[]      -> WebView fails
OnWebViewStopAction=[]      -> WebView stops
OnStateChangeAction=[]      -> WebView initialization or navigation states change

; Navigation State Actions
; ------------------------
OnUrlChangeAction=[]        -> The current URL changes
OnPageLoadStartAction=[]    -> The navigation starts (runs once per navigation, even when it goes through redirects)
OnPageLoadingAction=[]      -> The page starts loading
OnPageDOMLoadAction=[]      -> The DOM content is loaded
OnPageFirstLoadAction=[]    -> The first time a page is loaded
OnPageReloadAction=[]       -> The page is reloaded
OnPageLoadFinishAction=[]   -> The navigation is finished
OnPageLoadFailAction=[]     -> The page fails to load, after the state changes to 500+ and before OnPageLoadFinishAction

; Page Actions
; ------------
OnTitleChangeAction=[]      -> The page's title changes
OnFaviconChangeAction=[]    -> The page's icon changes, or the page no longer has one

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
500..518 = The page failed to load (Navigation Error = 500 + 0..18 Web Error Status)

; Navigation Errors
; -----------------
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

$URL$ = The current URL
$Title$ = The page's title
$Error$ = Why the last navigation failed (Web Error Status); empty once a new navigation starts
$Favicon$ = The path of the page's icon

; Section Variables (case sensitive)
; ==================================

[WebView2:Url()] = The current URL, the same as the measure's string value ([&WebView2])
[WebView2:Title()] = The page's title
[WebView2:Error()] = Why the last navigation failed (Web Error Status); empty once a new navigation starts
[WebView2:Favicon()] = The path of the page's icon
[WebView2:CanGoBack()] = 1 when there's a page to go back to, 0 otherwise or while the WebView isn't running
[WebView2:CanGoForward()] = 1 when there's a page to go forward to, 0 otherwise
[WebView2:CallJS('alert("Script Run")')] = What a JavaScript function returns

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
; - screen positions (Move, SetWindowRect x/y, GetWindowRect x/y, GetCursorPos, GetMonitorFromPoint): physical screen pixels
; - WebView sizes (UpdateWebViewArea, SetWindowRect w/h, GetWindowRect width/height): skin units, like the measure's X/Y/W/H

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
; The skin window and the WebView area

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
