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
  * [Spreadsheet View](./)



English

[Česky](../../cs/Tabulka/) [Deutsch](../../de/Tabellen_Ansicht/) [English](./) [Español](../../es/Vista_Hoja_de_Cálculo/) [Français](../../fr/Tableur/) [Magyar](../../hu/Táblázatkezelő_nézet/) [Italiano](../../it/Vista_Foglio_di_calcolo/) [日本語](../../ja/表計算ビュー/) [Nederlands](../../nl/Rekenblad/) [Język polski](../../pl/Widok_Arkusza/) [Türkçe](../../tr/Hesap_Çizelgesi_Görünümü/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Spreadsheet_View.adoc)

# Spreadsheet View

## Spreadsheet View User Interface

By default, the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_ is opened next to the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) _[Graphics View](../Graphics_View/)_. The [_Spreadsheet View Toolbar_](../tools/Spreadsheet_Tools/) is displayed at the top of the GeoGebra window, with the ![Menu-edit-undo.svg](../_images/16px-Menu-edit-undo.svg.png)![Menu-edit-redo.svg](../_images/16px-Menu-edit-redo.svg.png) _Undo / Redo_ buttons in the top right corner.

![Spreadsheet-View.png](../_images/314px-Spreadsheet-View.png) Spreadsheet View  
---  
  
The ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_ is part of the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) [_Spreadsheet Perspective_](../Perspectives/), although you may [change the layout](../GeoGebra_5_0_Desktop_vs_Web_and_Tablet_App/) of GeoGebra's user interface according to your needs.

### Customizing the ![Menu view spreadsheet.svg](../_images/24px-Menu_view_spreadsheet.svg.png) Spreadsheet View

The ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_ can be customized according to your preferences by

  * opening the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _[Preferences Dialog](../Settings_Dialog/)_ and selecting the option ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet_ (GeoGebra Desktop)

  * opening the ![Stylingbar icon spreadsheet.svg](../_images/16px-Stylingbar_icon_spreadsheet.svg.png) [_Spreadsheet View Style Bar_](../Style_Bar/) and selecting ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Preferences_ (GeoGebra Web and Tablet Apps)




In the appearing dialog window you may change the layout by choosing whether to

  * Show the _[Input Bar](../Input_Bar/)_

  * Show _Gridlines_

  * Show the _Column_ or _Row Header_

  * Show _Vertical_ or _Horizontal Scrollbars_




In addition, you may change the behavior of the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_ by

  * allowing _Use of Buttons and Checkboxes_ or _Tooltips_

  * requiring _"=" before Commands_

  * using _Auto-complete_




## Creating Mathematical Objects

In GeoGebra’s ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_ every cell has a specific name that allows you to directly address each cell.

The cell in column _A_ and row _1_ is named _A1_.

__ |  These cell names can be used in expressions and _[Commands](../Commands/)_ in order to address the content of the corresponding cell.  
---|---  
  
### Direct Input, Selection and Commands

In the _Spreadsheet Cells_ you can enter not only numbers, but all types of [General Objects](../General_Objects/) and [Geometric Objects](../Geometric_Objects/) that are supported by GeoGebra (e.g. coordinates of points, [Functions](../Functions/), [Commands](../Commands/)).

To select non adjacent columns or cells in the spreadsheet, use the shortcut Ctrl \+ Click.

### Relative Cell Names

If you copy content from one cell to another, by default all references are changed accordingly to the target position.

Let `A1=1`, `A2=2`. In _B1_ put `(A1, A1)`. By copying _B1_ to _B2_ (either via Ctrl  
C, Ctrl \+ V or by dragging the cell corner) you get _(A2, A2)_ in _B2_.

To prevent this behavior, you can insert `$` before the column and/or row of the referenced cell.

__ |  On Mac OS the Copy & Paste [shortcuts](../Keyboard_Shortcuts/) are Cmd \+ C and Cmd  
V  
---|---  
  
## Input Data into the ![Menu view spreadsheet.svg](../_images/24px-Menu_view_spreadsheet.svg.png) Spreadsheet View

### Manual Entry, Commands, and Tracing

Besides manually adding entries into the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_ cells, you may use the commands [_FillColumn_](../commands/FillColumn/), [_FillRow_](../commands/FillRow/) or [_FillCells_](../commands/FillCells/). You can also enter data by using the feature [_Tracing to Spreadsheet_](../Tracing/).

### Copy Data from the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) Algebra View

With a simple drag and drop operation it is also possible to copy objects from the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) _[Algebra View](../Algebra_View/)_ to the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_. If you drag a list, its elements will be pasted horizontally, starting from the cell in which you release the left mouse button or touchscreen. Pressing the Shift key while dragging opens a dialog window when the mouse button is released, allowing you to choose whether the pasted objects will be [Free or Dependent](../Free_Dependent_and_Auxiliary_Objects/), as well as to choose the vertical placement of the copied objects (check option _Transpose_).

### Copy Data from Other Spreadsheet Software

GeoGebra allows you to import data from other spreadsheet software into the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_.

  * Select and copy the data you want to import. For example, you may use the keyboard shortcut Ctrl  
C (Mac OS: Cmd \+ C) in order to copy the data to your computer’s clipboard.

  * Open a GeoGebra window and show the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_.

  * Click on the spreadsheet cell that should contain the first data value (e.g. cell _A1_)

  * Paste the data from your computer’s clipboard into GeoGebra’s ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_. For example, you may select a cell and use the keyboard shortcut Ctrl \+ V (Mac OS: Cmd \+ V) in order to paste the data into the highlighted spreadsheet cell.




.

### Import Data Files from other Applications

You can also import data from other applications, if stored using ._txt_ , ._csv_ and ._dat_ formats. Simply right click on a free cell of the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_ , then choose the _Import Data File …​_ option.

__ |  GeoGebra uses the dot . as decimal separator, and the comma , as field separator. Ensure to check if your data file matches these settings before importing.  
---|---  
  
### Spreadsheet View Toolbar

The [_Spreadsheet View Toolbar_](../tools/Spreadsheet_Tools/) provides a range of _[Tools](../Tools/)_ that allow you to create objects in the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_. Every icon in the _[Toolbar](../Toolbar/)_ represents a [_Toolbox_](../Tools/) that contains a selection of related _[Tools](../Tools/)_. In order to open a _Toolbox_ , you need to click on the corresponding default _Tool_ shown in the _Spreadsheet View Toolbar_ (GeoGebra Web and Tablet Apps) or on the small arrow in the lower right corner of the _Toolbar_ icon (GeoGebra Desktop).

![Spreadsheet Tools](../_images/146px-Toolbar-Spreadsheet.png)

__ |  The _Tools_ of the _Spreadsheet View Toolbar_ are organized by the nature of resulting objects or their functionality. For example, you will find _Tools_ that analyze data in the ![One Variable Analysis Tool](../_images/16px-Mode_onevarstats.svg.png) [_Data Analysis Toolbox_](../tools/Spreadsheet_Tools/).  
---|---  
  
## Display of Mathematical Objects

### Display of Spreadsheet Objects in other Views

If possible, GeoGebra immediately displays the graphical representation of the object you entered in a _Spreadsheet Cell_ in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) _[Graphics View](../Graphics_View/)_ as well. Thereby, the name of the object matches the name of the _Spreadsheet Cell_ used to initially create it (e.g. _A5_ , _C1_).

__ |  By default, _Spreadsheet Objects_ are classified as [_Auxiliary Objects_](../Free_Dependent_and_Auxiliary_Objects/) in the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) _[Algebra View](../Algebra_View/)_. You can show or hide these _Auxiliary Objects_ by selecting _Auxiliary Objects_ from the _[Context Menu](../Context_Menu/)_ or by clicking on the ![Stylingbar algebraview auxiliary objects.svg](../_images/16px-Stylingbar_algebraview_auxiliary_objects.svg.png) icon in the [_Algebra View Style Bar_](../Algebra_View/)  
---|---  
  
### Using Spreadsheet Data in other _Views_

You may process the _Spreadsheet Data_ by selecting multiple cells and right-clicking (Mac OS: Cmd-clicking) on the selection. In the appearing _[Context Menu](../Context_Menu/)_ , choose the submenu _Create_ and select the appropriate option (_List_ , _List of points_ , _Matrix_ , _Table_ , _Polyline_ and _Operation table_).

### Operation Table

For a function with two parameters you can create an _Operation Table_ with values of the first parameter written in the top row and values of second parameter written in the left column. The function itself must be entered in the top left cell.

After entering the function and the parameter values in the appropriate cells, select the rectangular area of the desired _Operation Table_ with the mouse. Then, right click (Mac OS: Cmd-click) on the selection and choose option _Create > Operation Table_ of the appearing _[Context Menu](../Context_Menu/)_.

Let `A1 = x y`, `A2 = 1`, `A3 = 2`, `A4 = 3`, `B1 = 1`, `C1 = 2` and `D1 = 3`. Select cells _A1:D4_ with the mouse. Then, right click (Mac OS: Cmd-click) on the selection and choose _Create > Operation Table_ in the _[Context Menu](../Context_Menu/)_ to create a table containing the results of substitution of the inserted values in the given function.

### Spreadsheet View Style Bar

The [_Spreadsheed View Style Bar_](../Style_Bar/) provides buttons to

  * show / hide the _[Input Bar](../Input_Bar/)_ (GeoGebra Desktop)

  * change the text style to ![Stylingbar text bold.svg](../_images/16px-Stylingbar_text_bold.svg.png) **bold** or ![Stylingbar text italic.svg](../_images/16px-Stylingbar_text_italic.svg.png) _italic_

  * set the text alignment to ![Stylingbar spreadsheet align left.svg](../_images/16px-Stylingbar_spreadsheet_align_left.svg.png) _left_ , ![Stylingbar spreadsheet align center.svg](../_images/16px-Stylingbar_spreadsheet_align_center.svg.png) _center_ , or ![Stylingbar spreadsheet align right.svg](../_images/16px-Stylingbar_spreadsheet_align_right.svg.png) _right_

  * change the ![Stylingbar color white.svg](../_images/16px-Stylingbar_color_white.svg.png) background color of a cell

  * change the cell borders (GeoGebra Desktop)

  * open the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _[Properties Dialog](../Properties_Dialog/)_ (GeoGebra Web and Tablet Apps)

  * display additional ![Stylingbar dots.svg](../_images/16px-Stylingbar_dots.svg.png) [_Views_](../Views/) in the GeoGebra window (GeoGebra Web and Tablet Apps)




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
