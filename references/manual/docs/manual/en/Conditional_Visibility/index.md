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
  * [Conditional Visibility](./)



English

[Česky](../../cs/Podmíněná_viditelnost/) [Deutsch](../../de/Bedingte_Sichtbarkeit/) [English](./) [Español](../../es/Visibilidad_condicional/) [Français](../../fr/Affichage_conditionnel/) [Magyar](../../hu/Feltételes_megjelenítés/) [Italiano](../../it/Visibilità_condizionata/) [日本語](../../ja/条件付き表示/) [Nederlands](../../nl/Voorwaardelijke_zichtbaarheid/) [Język polski](../../pl/Widoczność_Warunkowa/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Conditional_Visibility.adoc)

# Conditional Visibility

Apart from just showing or hiding certain objects you can also have their visibility status depend on a certain condition. For example, you would like an object to appear on screen if you check a checkbox positioned in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/) or if a [slider](../tools/Slider/) is changed to a certain value.

## Conditionally Show or Hide Existing Objects

You can use the ![Mode showcheckbox.svg](../_images/24px-Mode_showcheckbox.svg.png) [Check Box Tool](../tools/Check_Box/) in order to create a checkbox that controls the visibility of one or more existing objects on screen.

Alternatively, you could also create a [Boolean variable](../Boolean_values/) (e.g. `b = true`) using the [Input Bar](../Input_Bar/) and make it visible as a checkbox in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) _Graphics View_ by changing its visibility status (e.g. use ![Mode showhideobject.svg](../_images/24px-Mode_showhideobject.svg.png) [Show / Hide Object Tool](../tools/Show_Hide_Object/) or the [Context Menu](../Context_Menu/)). A checkbox therefore is a visible _Boolean variable_. In order to use this Boolean variable as a condition for the visibility of certain objects, you need to follow the steps described below.

## Changing the Visibility of Newly Created Objects

In the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) [Properties Dialog](../Properties_Dialog/), you can enter a condition for the visibility of an object on tab _Advanced_.

__ |  You can select the [logic operators](../Boolean_values/) (e.g. ≠, ≥, ˄, ‖) from list to the right of the input field in order to create your conditional statements.  
---|---  
  
  * If a is a slider, then the conditional statement a < 2 means that the corresponding object is only shown in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) _Graphics View_ if the slider value is less than 2.

  * If b is a Boolean variable, you can use b as a conditional statement. The corresponding object is shown whenever the value of b is true and is hidden when the value of b is false.

  * If g and h are two lines and you would like a text to be shown whenever these lines are parallel, then you could use g ‖ h as a conditional statement for the text.




__ |  See also [SetVisibleInView](../commands/SetVisibleInView/) command.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
