# UI test run: only Json_problems_show_while_typing

Commit b619eb1c6b4c2e4ab048707323ced69a0f549ce2 (diag-json-test), 2026-12-22 11:09 UTC, run [51041169323](https://github.com/BrainCluster/vibe-salamander/actions/runs/51041169323)

| Test | Result | Seconds |
|---|---|---:|
| Json problems show while typing | Failed | 48.2 |

## Failures

### Json problems show while typing

```
System.TimeoutException : Waited 20 s for: the problem in the status line | EditorProblems found: False, name: '', text: '' | editor window: '● config.json - Vibe Salamander Editor' | its children: Window/WinUIDesktopWin32WindowClass/Win32//● config.json - Vibe Salamander Editor; >Pane/InputNonClientPointerSource/Win32//Non Client Input Sink Window; >Pane/ReunionWindowingCaptionControls/Win32//AppWindow Custom Title Bar; >>Button///Minimize/Minimize; >>Button///Maximize/Maximize; >>Button///Close/Close; >Pane/Microsoft.UI.Content.DesktopChildSiteBridge/Win32//; >>Pane/Chrome_WidgetWin_1/Win32//vibe-editor.local/Editor/editor.html; >>>Pane/Intermediate D3D Window/Win32//; >>>Pane/RootView/Chrome//vibe-editor.local/Editor/editor.html - Web content; >>Pane/InputSiteWindowClass/XAML//; >>>Image/Image/XAML//; >>>Text/TextBlock/XAML//● config.json - Vibe Salamander Editor; >>>AppBar/ApplicationBar/XAML//; >>>>Button/AppBarButton/XAML//Save; >>>>Button/AppBarButton/XAML//Save as...; >>>>Button/AppBarButton/XAML//Find; >>>>Button/AppBarButton/XAML//Replace; >>>>Button/AppBarButton/XAML//Go to line; >>>>Button/AppBarButton/XAML//Format; >>>>Button/AppBarToggleButton/XAML//Wrap; >>>>ComboBox/ComboBox/XAML//; >>>>ComboBox/ComboBox/XAML//; >>>>ComboBox/ComboBox/XAML//; >>>>Button/Button/XAML/MoreButton/More options; >>>Pane/Microsoft.UI.Xaml.Controls.WebView2/Win32//; >>>>Pane/Chrome_WidgetWin_1/Win32//vibe-editor.local/Editor/editor.html; >>>>>Pane/Intermediate D3D Window/Win32//; >>>>>Pane/RootView/Chrome//vibe-editor.local/Editor/editor.html - Web content; >>>>Pane/InputSiteWindowClass/XAML//; >>>>>Image/Image/XAML//; >>>>>Text/TextBlock/XAML//● config.json - Vibe Salamander Editor; >>>>>AppBar/ApplicationBar/XAML//; >>>>>>Button/AppBarButton/XAML//Save; >>>>>>Button/AppBarButton/XAML//Save as...; >>>>>>Button/AppBarButton/XAML//Find; >>>>>>Button/AppBarButton/XAML//Replace; >>>>>>Button/AppBarButton/XAML//Go to line; >>>>>>Button/AppBarButton/XAML//Format; >>>>>>Button/AppBarToggleButton/XAML//Wrap; >>>>>>ComboBox/ComboBox/XAML//; >>>>>>ComboBox/ComboBox/XAML//; >>>>>>ComboBox/ComboBox/XAML//; >>>>>>Button/Button/XAML/MoreButton/More options; >>>>>Pane/Microsoft.UI.Xaml.Controls.WebView2/Win32//; >>>>>>Pane/Chrome_WidgetWin_1/Win32//vibe-editor.local/Editor/editor.html; >>>>>>>Pane/Intermediate D3D Window/Win32//; >>>>>>>Pane/RootView/Chrome//vibe-editor.local/Editor/editor.html - Web content; >>>>>>Pane/InputSiteWindowClass/XAML//; >>>>>>>Image/Image/XAML//; >>>>>>>Text/TextBlock/XAML//● config.json - Vibe Salamander Editor; >>>>>>>AppBar/ApplicationBar/XAML//; >>>>>>>>Button/AppBarButton/XAML//Save; >>>>>>>>Button/AppBarButton/XAML//Save as...; >>>>>>>>Button/AppBarButton/XAML//Find; >>>>>>>>Button/AppBarButton/XAML//Replace; >>>>>>>>Button/AppBarButton/XAML//Go to line; >>>>>>>>Button/AppBarButton/XAML//Format; >>>>>>>>Button/AppBarToggleButton/XAML//Wrap; >>>>>>>>ComboBox/ComboBox/XAML//; >>>>>>>>ComboBox/ComboBox/XAML//; >>>>>>>>ComboBox/ComboBox/XAML//; >>>>>>>>Button/Button/XAML/MoreButton/More options; >>>>>>>Pane/Microsoft.UI.Xaml.Controls.WebView2/Win32//; >>>>>>>>Pane/Chrome_WidgetWin_1/Win32//vibe-editor.local/Editor/editor.html; >>>>>>>>Pane/InputSiteWindowClass/XAML//; >>>>>>>Text/TextBlock/XAML//Ln 9, Col 11; >>>>>>>Text/TextBlock/XAML/EditorProblems/Line 9: 'u' is invalid after a single JSON value. Expected end of data.; >>>>>>>Text/TextBlock/XAML//UTF-8; >>>>>Text/TextBlock/XAML//Ln 9, Col 11; >>>>>Text/TextBlock/XAML/EditorProblems/Line 9: 'u' is invalid after a single JSON value. Expected end of data.; >>>>>Text/TextBlock/XAML//UTF-8; >>>Text/TextBlock/XAML//Ln 9, Col 11; >>>Text/TextBlock/XAML/EditorProblems/Line 9: 'u' is invalid after a single JSON value. Expected end of data.; >>>Text/TextBlock/XAML//UTF-8; >TitleBar///TitleBar/; >>MenuBar///SystemMenuBar/System; >>>MenuItem////System; >>Button///Minimize-Restore/Minimize; >>Button///Maximize-Restore/Maximize; >>Button///Close/Close | top windows: ● config.json - Vibe Salamander Editor (pid 1728); C:\Users\runneradmin\AppData\Local\Temp\vibe-ui-44e33db2\Samples - Vibe Salamander (pid 1728); Taskbar (pid 6344); C:\ProgramData\GitHub\HostedComputeAgent\hosted-compute-agent (pid 3564); System Properties (pid 5532); Program Manager (pid 6344)
---- System.TimeoutException : Waited 20 s for: the problem in the status line
```

## Where the time went

| Where the time went | Seconds | Times |
|---|---:|---:|
| Closing the app | 8.2 | 1 |
| Waiting for a state | 7.0 | 7 |
| Waiting while the app is busy (after keys and clicks) | 5.0 | 6 |
| Fixed pauses | 2.1 | 9 |
| Starting the app (until it is ready) | 2.1 | 1 |
| Making the dummy files | 0.7 | 1 |
| Screenshots | 0.1 | 1 |
| **The whole run so far** | **47.4** | |

## Screenshots

### FAILED - the problem in the status line

![FAILED - the problem in the status line](<FAILED - the problem in the status line.png>)

