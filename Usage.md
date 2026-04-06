## Contents

* [Running](#running)
* [Showing Objects](#showing-objects)
* [Rotate, Pan and Zoom the 3D View](#rotate-pan-and-zoom-the-3d-view)
* [Debugging Objects](#debugging-objects)
* [Console Logging](#console-logging)
* [Using an External Code Editor](#using-an-external-code-editor)
* [Exporting an Object](#exporting-an-object)
* [Displaying All Wires for Debugging](#displaying-all-wires-for-debugging)
* [Highlighting a Specific Face](#highlighting-a-specific-face)
* [Naming an Object](#naming-an-object)
* [Uploading Models to Online Services](#uploading-models-to-online-services)
* [Code Auto-completion (Experimental)](#code-auto-completion-experimental)

## Running

Whether CQ-editor was installed via conda or pip, it should now be possible to start the application using the following command.
```bash
CQ-editor
```
If you are running a Linux distribution which uses Wayland, you may get an error. The following command line is a work-around for Wayland issues.
```bash
CQ-editor --platform xcb
```
If you are using a pre-built package, the `run.sh` (Linux/MacOS) or `run.bat` (Windows) script is the way to start the application.
## Showing Objects

By default, CQ-editor will implicitly display a 3D representation of all `Workplane` objects in a script with a default color and alpha (transparency). To have more control over what is shown, and what the color and alpha settings are, the `show_object` method can be used. `show_object` tells CQ-editor to explicitly display an object, and accepts the `options` parameter. The `options` parameter is a dictionary of rendering options named `alpha`, `color` and `edgecolor`. Any, or all, of these options may be omitted.

* `alpha` is scaled between 0.0 and 1.0, with 0.0 being completely transparent and 1.0 being completely opaque. `alpha` does not apply to the edge color.
* `color` is set using R (red), G (green) and B (blue) values in a tuple, and each value is scaled from 0 to 255, or 0.0 to 1.0. If you use the 0-1 scale, all three values must be defined as floats (no integers). It is also possible to use a color name such as `"red"`.
* `edgecolor` is set using R (red), G (green) and B (blue) values in a tuple, and each value is scaled from 0 to 255, or 0.0 to 1.0. If you use the 0-1 scale, all three values must be defined as floats (no integers). It is also possible to use a color name such as `"red"`. `alpha` does not apply to the edge color.

In addition to the color and alpha in the `options` parameter, the `name` parameter of `show_object` can assign a custom name to the CadQuery object which will appear in the objects pane of CQ-editor.

The code snippet below gives an example of how to use each parameter and option.

```python
show_object(result, name="somename", options={"alpha":0.5, "color": (64, 164, 223), "edgecolor": "red"})
```

Note that `show_object` works for `Shape` and `TopoDS_Shape` objects too. In order to display objects from the embedded Python console use `show`.

## Rotate, Pan and Zoom the 3D View

The following mouse controls can be used to alter the view of the 3D object, and should be familiar to CAD users, even if the mouse buttons used may differ.

* _Left Mouse Button_ + _Drag_ = Rotate
* _Middle Mouse Button_ + _Drag_ (or _Left Mouse Button_ + _Ctrl_) = Pan
* _Right Mouse Button_ + _Drag_ (or _Left Mouse Button_ + _Shift_) = Zoom
* _Mouse Wheel_ = Zoom

## Debugging Objects

There are multiple menu options to help in debugging a CadQuery script. They are included in the `Run` menu, with corresponding buttons in the toolbar. Below is a listing of what each menu item does.

* `Debug` (Ctrl + F5) - Instead of running the script completely through as with the `Render` item, it begins executing the script but stops at the first non-empty line, waiting for the user to continue execution manually.
* `Step` (Ctrl + F10) - Will move execution of the script to the next  non-empty line.
* `Step in` (Ctrl + F11) - Will follow the flow of execution to the inside of a user-created function defined within the script.
* `Continue` (Ctrl + F12) - Completes execution of the script, starting from the current line that is being debugged.

It is also possible to do visual debugging of objects. This is possible by using the `debug()` function to display an object instead of `show_object()`. An alternative method for the following code snippet is shown below for highlighting a specific face, but it demonstrates one use of `debug()`.
```python
import cadquery as cq

result = cq.Workplane().box(10, 10, 10)

highlight = result.faces('>Z')

show_object(result, name='box')
debug(highlight)
```
Objects displayed with `debug()` are colored in red and have their alpha set so they are semi-transparent. This can be useful for checking for interference, clearance, or whether the expected face is being selected, as in the code above.

## Console Logging

Python's standard `print()` function will output to the _Log viewer_ panel and any command line that CQ-editor was started from. `log()` will output the provided text to the _Log viewer_ panel along with a timestamp. This provides another way to debug CadQuery scripts.

## Using an External Code Editor

Some users prefer to use an external code editor instead of the built-in Spyder-based editor that comes stock with CQ-editor. The steps below should allow CQ-editor to work alongside most text editors.

1. Open the Preferences dialog by clicking `Edit->Preferences`.
2. Make sure that `Code Editor` is selected in the left pane.
3. Check `Autoreload` in the right pane.
4.  If CQ-editor is not catching the saves from your external editor, increasing `Autoreload delay` in the right pane may help. This issue has been reported when using vim or emacs.

## Exporting an Object

Any object can be exported to either STEP or STL format. The steps for doing so are listed below.

1. Highlight the object to be exported in the _Objects_ panel.
2. Click either `Export as STL` or `Export as STEP` from the `Tools` menu, depending on which file format you want to export. Both of these options will be disabled if an object is not selected in the _Objects_ panel.

Clicking either _Export_ item will present a file dialog that allows the file name and location of the export file to be set.

## Displaying All Wires for Debugging

**NOTE:** This is intended for debugging purposes, and if not removed, could interfere with the execution of your model in some cases.

Using `consolidateWires()` is a quick way to combine all wires so that they will display together in CQ-editor's viewer. In the following code, it is used to make sure that both rects are displayed. This technique can make it easier to debug in-progress 2D sketches.

```python
import cadquery as cq
res = cq.Workplane().rect(1,1).rect(3,3).consolidateWires()
show_object(res)
```

## Highlighting a Specific Face

Highlighting a specific face in a different color can be useful when debugging, or when trying to learn CadQuery selectors. The following code creates a separate, highlighted object to show the selected face in red. This is an alternative to using a `debug()` object, and in most cases `debug()` will provide the same result with less code. However, this method will allow the color and alpha of the highlight object to be customized.

```python
import cadquery as cq

result = cq.Workplane().box(10, 10, 10)

highlight = result.faces('>Z')

show_object(result)
show_object(highlight,'highlight',options=dict(alpha=0.1,color=(1.,0,0)))
```

## Naming an Object

By default, objects have a randomly generated ID in the object inspector. However, it can be useful to name objects so that it is easier to identify them. The `name` parameter of `show_object()` can be used to do this.

```python
import cadquery as cq

result = cq.Workplane().box(10, 10, 10)

show_object(result, name='box')
```

## Uploading Models to Online Services

It is possible to upload CadQuery models to online services (like PCBWay) directly from the CQ-editor user interface. To do so, select a model in the object tree and click `Tools->Upload Model...` in the menu bar. That will open the `Upload Model` dialog.

<img width="496" height="429" alt="upload_model_dialog" src="https://github.com/user-attachments/assets/194b7aec-c767-446a-beb0-67bd83b6df7d" />

A `Presets` button will fill in the `URL` field and set the `File type` drop down. It is also possible to enter a url manually, and set the file type for the service being uploaded to.

Once those fields are filled in correctly, clicking the `Upload` button will upload the model. Any response from the server will be shown in the response field.

## Code Auto-completion (Experimental)

**Please Note:** Jedi is an existing dependency of CQ-editor and so it was used for code completion. Jedi struggles somewhat with the longer call chains that are common with CadQuery's fluent API. If code completion stops giving correct completions, you have likely gone beyond the depth of the chain that Jedi can understand.

The menu item for auto-complete is `Edit->Auto-Complete` and the hotkey combo is `Alt+/`.

After making sure the code editor has focus and placing the cursor after a period (`.`) character, pressing `Alt+/` should show completion options like method names. For example, pressing `Alt+/` after the period in the following...
```python
import cadquery as cq
thing = cq.
```
...should give you options like `Assembly` and `Workplane`. You can click with the mouse or use the arrow keys along with the `Enter` key to select an option, the completion will be inserted into the editor.

By placing the cursor after an opening parenthesis (`(`) of a method and pressing `Alt+/`, the code completion list will fill with possible function signatures. The mouse cursor or the arrow keys can be used to select the desired option.