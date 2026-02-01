[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Manual](../)

  *     * Commands
      * [3D Commands](../commands/3D_Commands/)
      * [Algebra Commands](../commands/Algebra_Commands/)
      * [Chart Commands](../commands/Chart_Commands/)
      * [Conic Commands](../commands/Conic_Commands/)
      * [Discrete Math Commands](../commands/Discrete_Math_Commands/)
      * [Function Commands](../commands/Functions_and_Calculus_Commands/)
      * [Geometry Commands](../commands/Geometry_Commands/)
      * [GeoGebra Commands](../commands/GeoGebra_Commands/)
      * [List Commands](../commands/List_Commands/)
      * [Logic Commands](../commands/Logic_Commands/)
      * [Optimization Commands](../commands/Optimization_Commands/)
      * [Probability Commands](../commands/Probability_Commands/)
      * [Scripting Commands](../commands/Scripting_Commands/)
      * [Spreadsheet Commands](../commands/Spreadsheet_Commands/)
      * [Statistics Commands](../commands/Statistics_Commands/)
      * [Financial Commands](../commands/Financial_Commands/)
      * [Text Commands](../commands/Text_Commands/)
      * [Transformation Commands](../commands/Transformation_Commands/)
      * [Vector and Matrix Commands](../commands/Vector_and_Matrix_Commands/)
      * [CAS Specific Commands](../commands/CAS_Specific_Commands/)
    * Tools
      * [Movement Tools](../tools/Movement_Tools/)
      * [Point Tools](../tools/Point_Tools/)
      * [Line Tools](../tools/Line_Tools/)
      * [Special Line Tools](../tools/Special_Line_Tools/)
      * [Polygon Tools](../tools/Polygon_Tools/)
      * [Circle and Arc Tools](../tools/Circle_and_Arc_Tools/)
      * [Conic Section Tools](../tools/Conic_Section_Tools/)
      * [Measurement Tools](../tools/Measurement_Tools/)
      * [Transformation Tools](../tools/Transformation_Tools/)
      * [Special Object Tools](../tools/Special_Object_Tools/)
      * [Action Object Tools](../tools/Action_Object_Tools/)
      * [General Tools](../tools/General_Tools/)
      * [CAS Tools](../tools/CAS_Tools/)
      * [Spreadsheet Tools](../tools/Spreadsheet_Tools/)
      * [3D Graphics Tools](../tools/3D_Graphics_Tools/)
      * [Custom Tools](../tools/Custom_Tools/)



Manual English

  * [Manual](../../en/)

  * [Reference](../../../reference/en/)




[](../)

  * [Manual](../)
  * [CAS View](./)



English

[Česky](../../cs/CAS_pohled/) [Deutsch](../../de/CAS_Ansicht/) [English](./) [Español](../../es/Vista_CAS/) [Français](../../fr/Calcul_formel/) [Magyar](../../hu/CAS_nézet/) [Italiano](../../it/Vista_CAS/) [日本語](../../ja/CASビュー/) [Nederlands](../../nl/CAS_venster/) [Język polski](../../pl/Widok_CAS/) [Türkçe](../../tr/CAS_Görünümü/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/CAS_View.adoc)

# CAS View

## ![Menu view cas.svg](../_images/24px-Menu_view_cas.svg.png) CAS View User Interface

By default, the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_ is opened next to the ![Graphics View](../_images/16px-Menu_view_graphics.svg.png) _[Graphics View](../Graphics_View/)_. Depending on which one of these two _Views_ is active, either the [_CAS View Toolbar_](../tools/CAS_Tools/) or the [_Graphics View Toolbar_](../tools/Graphics_Tools/) is displayed at the top of the GeoGebra window, with the ![Menu-edit-undo.svg](../_images/16px-Menu-edit-undo.svg.png)![Menu-edit-redo.svg](../_images/16px-Menu-edit-redo.svg.png) _Undo / Redo_ buttons in the top right corner.

![CAS-View.png](../_images/314px-CAS-View.png) CAS View  
---  
  
The ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_ is part of the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) [_CAS Perspective_](../Perspectives/), although you may [change the layout](../GeoGebra_5_0_Desktop_vs_Web_and_Tablet_App/) of GeoGebra's user interface according to your needs.

## Creating Mathematical Objects

### Direct Input

The ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_ allows you to use GeoGebra's CAS (Computer Algebra System) for symbolic computations. It consists of cells with an _Input Field_ at the top and output display at the bottom. You can use these _Input Fields_ in the same way as the normal _[Input Bar](../Input_Bar/)_ , with the following differences:

  * You can use variables that were not assigned any value.

  * `=` is used for equations and `:=` for assignments. This means that the input `a=2` will not assign value 2 to _a_. See the section about assignments for details.

  * Multiplication needs to be marked explicitly. While in the _[Input Bar](../Input_Bar/)_ you can use both `a(b+c)` and `a*(b+c)` for multiplication, in the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_ only `a*(b+c)` is valid.




### Keyboard Shortcuts for Direct Input

In the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_ of GeoGebra´s Desktop Version the following keyboard shortcuts help you to evaluate or check your input.

__ |  Instead of using these keyboard shortcuts, you may also use the corresponding [_Tools_](../tools/CAS_Tools/) of the _CAS View Toolbar_.  
---|---  
  
  * Enter: Evaluates your input.




__ | 

  * Assignments are always evaluated, e.g. `a := 5`
  * You may suppress any output with a semicolon at the end of your input, e.g. `a := 5;`

.  
---|---  
  
### Variable Assignments and Connection with other Views

You may use the `:=` notation for assignments, e.g. `b := 5`, `a(n) := 2n + 3`.

  * _Free up a name_ : Use `Delete[b]` in order to free up a variable name again.

  * _Redefine a variable or function_ : You may redefine a variable or function, but you must do so **in the same cell** , otherwise it will be treated as a new variable and automatically renamed.




Variables and functions are always shared between the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_ and the other _Views_ if possible. For example:

  * If you define `b:=5` in the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_ , then you can use _b_ in all the other _Views_ of GeoGebra.

  * If you define a function `f(x)=x^2` in another _View_ , you can also use this function in the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_.




__ |  The output will always be just the expression **after** the `:=`, e.g. if you type `b:=5` the output will be _5_. Please also note, that for clarification actually _b := 5_ will be displayed.  
---|---  
  
### Equations

  * You may write equations using the simple _Equals_ sign, e.g. `3x + 5 = 7`.

  * _Arithmetic operations_ : You can perform arithmetic operations on equations, which is useful for manual equation solving.

`(3x + 5 = 7) - 5` subtracts 5 from both sides of the equation.

  * _Extracting one Side_ : You may extract either the left or right side of an equation by using the commands `LeftSide[]` and `RightSide[]`.

`LeftSide[3x + 5 = 7]` returns _3 x + 5_ and `RightSide[3x + 5 = 7]` returns _7_




### Row References

You can refer to other rows in the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_ in two ways:

  * **Static row references** copy the output and **won 't be updated** if the _referenced_ row is subsequently changed

    * `#`: Copies the previous output.

    * `#5`: Copies the output of row 5.

  * **Dynamic row references** insert a reference to another row instead of the actual output and therefore **will be updated** if the _referenced_ row is subsequently changed

    * `$`: Inserts a reference to the previous output.

    * `$5`: Inserts a reference to the output of row 5




## CAS Commands

GeoGebra also offers a wide range of _[CAS Commands](../commands/CAS_Specific_Commands/)_ that can be used to create objects in the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_. Just start typing the name of a _Command_ into the _Input Field_ and GeoGebra will offer you a list of _Commands_ that match your input.

__ |  For a complete list of _Commands_ see section [CAS Commands](../commands/CAS_Specific_Commands/).  
---|---  
  
__ |  From GeoGebra 5.0 onwards, the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_ supports exact versions of [some _Geometry Commands_](../commands/CAS_View_Supported_Geometry_Commands/)  
---|---  
  
.

## CAS View Toolbar

The [_CAS View Toolbar_](../tools/CAS_Tools/) provides a range of _[CAS Tools](../tools/CAS_Tools/)_ that allow you to evaluate input and perform calculations. Just enter your input and select the corresponding _CAS Tool_ afterwards in order to apply it to your input.

[![Toolbar-CAS.png](../_images/315px-Toolbar-CAS.png)](../tools/CAS_Tools/)

__ |  **![Note](../_images/18px-Bulbgraph.png)Hint:** In GeoGebra Classic 5 you may select part of the input text to only apply the operation to this selected part. This feature is not available in Classic 6 at the moment.  
---|---  
  
__ |  For a complete list of _Tools_ see _[CAS Tools](../tools/CAS_Tools/)_.  
---|---  
  
## Context Menus

### Row Header Context Menu

In the GeoGebra Desktop Version you can right click (MacOS: Ctrl-click) on a row header in order to show a _Context Menu_ with the following options:

  * **Insert Above** : Inserts an empty row above the current one.

  * **Insert Below** : Inserts an empty row below the current one.

  * **Delete Row** : Deletes the contents of the current row.

  * **Text** : Toggles between the current result and a text showing the current result contained in the row, which allows the user to insert comments.

  * **Copy as LaTeX** (GeoGebra Desktop): Copies the contents of the current row to your computer’s clipboard, allowing you to paste the contents e.g. in a [Text](../Texts/) object.




__ |  To copy the contents of more than one CAS row as LaTeX, select the rows you want with Ctrl-click (MacOS: Cmd-click), then right-click (MacOS: Ctrl-click) on the row header and select _Copy as LaTeX_.  
---|---  
  
### Cell Context Menu

In the GeoGebra Desktop Version you can right click (MacOS: Ctrl-click) on a CAS output cell in order to show a _Context Menu_ with the following options:

  * **Copy** : Copies the cell contents to the your computer’s clipboard. Then, right click on a new cell in order to show the **Paste** option.

  * **Copy as LaTeX** : Copies the cell contents in LaTeX format to the your computer’s clipboard, so it can be pasted into a [Text](../Texts/) object or a LaTeX editor.

  * **Copy as LibreOffice Formula** : Copies the cell contents in LibreOffice formula format to your computer’s clipboard, so it can be pasted in a word processing document.

  * **Copy as Image** : Copies the cell contents in PNG format to your computer’s clipboard, so it can be pasted into an [Image](../tools/Image/) object or in a word processing document.




## Display of Mathematical Objects

### [CAS View Style Bar](../Style_Bar/)

The [_CAS View Style Bar_](../Style_Bar/) provides buttons to

  * ![Stylingbar text.svg](../_images/16px-Stylingbar_text.svg.png) change the text style (![Stylingbar text bold.svg](../_images/16px-Stylingbar_text_bold.svg.png) **bold** and ![Stylingbar text italic.svg](../_images/16px-Stylingbar_text_italic.svg.png) _italics_) and ![Stylingbar color white.svg](../_images/16px-Stylingbar_color_white.svg.png) color

  * display a ![Cas-keyboard.png](../_images/16px-Cas-keyboard.png) virtual keyboard (GeoGebra Desktop)

  * display additional ![Stylingbar dots.svg](../_images/16px-Stylingbar_dots.svg.png) [_Views_](../Views/) in the GeoGebra window (GeoGebra Web and Tablet Apps)




### Showing CAS Objects in the ![Graphics View](../_images/20px-Menu_view_graphics.svg.png) _Graphics View_

In the ![Menu view cas.svg](../_images/16px-Menu_view_cas.svg.png) _CAS View_ , the icon to the left of every row shows the current visibility state (shown or hidden) of the object defined in it (when possible). You may directly click on the little ![Mode showhideobject.svg](../_images/16px-Mode_showhideobject.svg.png) _Show / Hide Object_ icon in order to change the visibility status of the object in the ![Graphics View](../_images/16px-Menu_view_graphics.svg.png) _[Graphics View](../Graphics_View/)_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
