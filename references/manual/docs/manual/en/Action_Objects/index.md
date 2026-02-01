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
  * [Action Objects](./)



English

[Česky](../../cs/Aktivní_prvky/) [Deutsch](../../de/Aktionsobjekte/) [English](./) [Español](../../es/Objetos_de_Acción/) [Français](../../fr/Objets_InterAction/) [Magyar](../../hu/tools/Aktív_eszközök/) [Italiano](../../it/Oggetti_azione/) [日本語](../../ja/アクションオブジェクト/) [Nederlands](../../nl/Actie_objecten/) [Język polski](../../pl/Obiekty_Akcji/) [Türkçe](../../tr/Eylem_Nesneleri/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Action_Objects.adoc)

# Action Objects

For interactive worksheets with [scripting](../Scripting/) Action Objects may come handy. There are four types of them:

## Checkboxes

Checkboxes are graphical representations of [Boolean values](../Boolean_values/). See ![Mode showcheckbox.svg](../_images/22px-Mode_showcheckbox.svg.png) [Check Box Tool](../tools/Check_Box/) for details. Checkboxes can be created using the aforementioned tool or the [Checkbox Command](../commands/Checkbox/).

## Input Boxes

Input Boxes work as text inputs for [scripts](../Scripting/). The script is triggered by changing text in the Input Box and either pressing enter or leaving the Input Box. The inserted value may be accessed using the %0 variable.

Input Box with `a=a+%0` in its _OnClick_ script will increase number _a_ by the entered value. Works only if _a_ is [free](../Free_Dependent_and_Auxiliary_Objects/).

If you want the Input Box to change value of a free object (or redefine dependent object), you may define that object as linked. This way you don't have to insert any script. Input Boxes can be created using the ![Mode textfieldaction.svg](../_images/22px-Mode_textfieldaction.svg.png) [Input Box Tool](../tools/Input_Box/) or the [InputBox Command](../commands/InputBox/).

## Buttons

Buttons are meant to trigger scripts by being clicked. Although scripts can be triggered by clicking any other object (e.g. an [image](../tools/Image/)), using buttons for this makes your worksheet more intuitive. Buttons can be created using the ![Mode buttonaction.svg](../_images/22px-Mode_buttonaction.svg.png) [Button Tool](../tools/Button/) or the [Button Command](../commands/Button/).

__ |  The _Properties_ panel of buttons needs to be closed for scripts to work.  
---|---  
  
## Drop-down lists

If you want to show the contents of a list, organized in a drop-down list:

  * in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/): check the _Draw as drop-down list_ box in the _Basics_ tab of the ![Menu-options.svg](../_images/18px-Menu-options.svg.png) [Properties Dialog](../Properties_Dialog/) of the list.

  * in the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) [Spreadsheet View](../Spreadsheet_View/): enter a list into the spreadsheet, then check the _Use Buttons and Checkboxes_ box in the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet Options_.




The selected element of a drop-down list may be also obtained using [SelectedIndex](../commands/SelectedIndex/) and [SelectedElement](../commands/SelectedElement/) commands.

To create a drop-down list with three functions `x+1`, `x^2`, `sqrt(x)`, first create a list by typing `L={x+1, x^2,sqrt(x)}` in the input bar. Then right-click the list in _Algebra View_ and select _Object Properties …​_. Select the _Draw as drop-down list_ option in the appearing dialog window. You can also enter a caption that describes the drop-down list. In order to plot in _Graphics View_ the currently selected function, enter the command `SelectedElement(L)` in the input bar .

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
