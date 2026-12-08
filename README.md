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
[WebView2]
Measure=Plugin
Plugin=WebView2

; WebView Options
AutoStart=1
URL=""

; Virtual Host Options
HostSecurity=1
HostOrigin=1
HostPath=""

; Window Options
X=0
Y=0
W=0
H=0
Margin=0
Scale=1.0
ZoomFactor=1.0
MeterName=""
Hidden=0
Clickthrough=2

;Browser Options
UserAgent=""
ZoomControl=1
NewWindow=0
Notifications=0
AssistiveFeatures=1
DefaultFavicon=""

; JavaScript Options
ApiAccess=0
FileAccess=0
CustomEvents=""

; WebView State Actions
OnWebViewLoadAction=[]
OnWebViewFailAction=[]
OnWebViewStopAction=[]

; Navigation State Actions
OnStateChangeAction=[]
OnUrlChangeAction=[]
OnPageLoadStartAction=[]
OnPageLoadingAction=[]
OnPageDOMLoadAction=[]
OnPageFirstLoadAction=[]
OnPageReloadAction=[]
OnPageLoadFinishAction=[]
OnPageLoadFailAction=[]

; Page Actions
OnTitleChangeAction=[]
OnFaviconChangeAction=[]

; Placeholders (in any action)
$URL$ $Title$ $Error$ $Favicon$

---

; WebView Commands
[!CommandMeasure WebView2 "WebView Start"]
[!CommandMeasure WebView2 "WebView Stop"]
[!CommandMeasure WebView2 "WebView Restart"]

; Navigation Commands
[!CommandMeasure WebView2 "Navigate Home"]
[!CommandMeasure WebView2 "Navigate Back"]
[!CommandMeasure WebView2 "Navigate Forward"]
[!CommandMeasure WebView2 "Navigate Reload"]
[!CommandMeasure WebView2 "Navigate Stop"]
[!CommandMeasure WebView2 "Navigate http://www.example.com"]

; Open Commands
[!CommandMeasure WebView2 "Open DevTools"]
[!CommandMeasure WebView2 "Open TaskManager"]

; Execute Commands
[!CommandMeasure WebView2 "Execute alert('Hello Rainmeter!')"]
[!CommandMeasure WebView2 "Execute path\to\file.js"]

;Section Variables
[WebView2:Url()]
[WebView2:Title()]
[WebView2:Error()]
[WebView2:Favicon()]
[WebView2:CanGoBack()]
[WebView2:CanGoForward()]
[WebView2:CallJS('alert("Example script")')]

;User Data Folder Path
#SETTINGSPATH#Plugins\WebView2\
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

