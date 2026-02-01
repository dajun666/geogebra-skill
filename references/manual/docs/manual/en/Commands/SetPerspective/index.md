[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Manual](../../)

  *     * Commands
      * [3D Commands](../3D_Commands/)
      * [Algebra Commands](../Algebra_Commands/)
      * [Chart Commands](../Chart_Commands/)
      * [Conic Commands](../Conic_Commands/)
      * [Discrete Math Commands](../Discrete_Math_Commands/)
      * [Function Commands](../Functions_and_Calculus_Commands/)
      * [Geometry Commands](../Geometry_Commands/)
      * [GeoGebra Commands](../GeoGebra_Commands/)
      * [List Commands](../List_Commands/)
      * [Logic Commands](../Logic_Commands/)
      * [Optimization Commands](../Optimization_Commands/)
      * [Probability Commands](../Probability_Commands/)
      * [Scripting Commands](../Scripting_Commands/)
      * [Spreadsheet Commands](../Spreadsheet_Commands/)
      * [Statistics Commands](../Statistics_Commands/)
      * [Financial Commands](../Financial_Commands/)
      * [Text Commands](../Text_Commands/)
      * [Transformation Commands](../Transformation_Commands/)
      * [Vector and Matrix Commands](../Vector_and_Matrix_Commands/)
      * [CAS Specific Commands](../CAS_Specific_Commands/)
    * Tools
      * [Movement Tools](../../tools/Movement_Tools/)
      * [Point Tools](../../tools/Point_Tools/)
      * [Line Tools](../../tools/Line_Tools/)
      * [Special Line Tools](../../tools/Special_Line_Tools/)
      * [Polygon Tools](../../tools/Polygon_Tools/)
      * [Circle and Arc Tools](../../tools/Circle_and_Arc_Tools/)
      * [Conic Section Tools](../../tools/Conic_Section_Tools/)
      * [Measurement Tools](../../tools/Measurement_Tools/)
      * [Transformation Tools](../../tools/Transformation_Tools/)
      * [Special Object Tools](../../tools/Special_Object_Tools/)
      * [Action Object Tools](../../tools/Action_Object_Tools/)
      * [General Tools](../../tools/General_Tools/)
      * [CAS Tools](../../tools/CAS_Tools/)
      * [Spreadsheet Tools](../../tools/Spreadsheet_Tools/)
      * [3D Graphics Tools](../../tools/3D_Graphics_Tools/)
      * [Custom Tools](../../tools/Custom_Tools/)



Manual English

  * [Manual](../../../en/)

  * [Reference](../../../../reference/en/)




[](../../)

  * [Manual](../../)
  * [SetPerspective Command](./)



English

[Česky](../../../cs/commands/NastavitProstredi/) [Deutsch](../../../de/commands/SetzePerspektive/) [English](./) [Español](../../../es/commands/Disposición/) [Français](../../../fr/commands/SoitDispositions/) [Magyar](../../../hu/commands/Munkaasztal/) [Italiano](../../../it/commands/ImpInterfaccia/) [日本語](../../../ja/commands/SetPerspective/) [Nederlands](../../../nl/commands/SetPerspective/) [Język polski](../../../pl/commands/UstawPerspektywę/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SetPerspective.adoc)

# SetPerspective Command

SetPerspective( <Text> )
    

Changes the layout and visibility of _Views_. The text parameter is either the full description of the layout, description of a single view you want to change or ID of one of the standard perspectives.

## Full layout description

To change the whole layout you can describe the view positions using an expression. _Views_ are represented by variables (letters): the horizontal arrangement of _Views_ is represented by the related letters juxtaposition, and their vertical arrangement by a division symbol ` /`.

Letter | View  
---|---  
A | ![Menu view algebra.svg](../../_images/16px-Menu_view_algebra.svg.png) [Algebra](../../Algebra_View/)  
B | ![Menu view probability.svg](../../_images/18px-Menu_view_probability.svg.png) [Probability Calculator](../../Probability_Calculator/)  
C | ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS](../../CAS_View/)  
D | ![Menu view graphics2.svg](../../_images/16px-Menu_view_graphics2.svg.png) [Graphics 2](../../Graphics_View/)  
G | ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics](../../Graphics_View/)  
L | ![Menu view construction protocol.svg](../../_images/16px-Menu_view_construction_protocol.svg.png) [Construction Protocol](../../Construction_Protocol/)  
P | ![Menu-options.svg](../../_images/16px-Menu-options.svg.png) [Properties](../../Properties_Dialog/)  
R | Data analysis (Desktop only)  
S | ![Menu view spreadsheet.svg](../../_images/16px-Menu_view_spreadsheet.svg.png) [Spreadsheet](../../Spreadsheet_View/)  
T | ![Perspectives algebra 3Dgraphics.svg](../../_images/16px-Perspectives_algebra_3Dgraphics.svg.png) [3D Graphics](../../3D_Graphics_View/)  
  
  * `SetPerspective("G")` makes only the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) _Graphics View_ visible

  * `SetPerspective("AGS")` makes ![Menu view algebra.svg](../../_images/16px-Menu_view_algebra.svg.png) _Algebra_ , ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) _Graphics_ and ![Menu view spreadsheet.svg](../../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet View_ visible, aligned horizontally

  * `SetPerspective("S/G")` makes ![Menu view spreadsheet.svg](../../_images/16px-Menu_view_spreadsheet.svg.png) _Spreadsheet_ and ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) _Graphics View_ visible with _Spreadsheet_ on top and _Graphics View_ below

  * `SetPerspective("S/(GA)")` is similar as above, the bottom part of the screen consists of ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) _Graphics View_ on the left and ![Menu view algebra.svg](../../_images/16px-Menu_view_algebra.svg.png) _Algebra View_ on the right




## Single view change

To open or close individual _Views_ , add the symbols `+` or `-` before the _View_ name (letter), respectively. In apps other than GeoGebra Classic (e.g. the Graphing Calculator) you can also use `Tools` and `Table`for the tools and table of values.

  * `SetPerspective("+D")` adds _Graphics View_ 2 to the currently displayed ones, on the right

  * `SetPerspective("-D")` removes _Graphics View_ 2 from the currently displayed ones

  * `SetPerspective("+Tools")` opens the sidebar in Graphing Calculator and switches it to tools tab

  * `SetPerspective("+Table")` opens the sidebar in Graphing Calculator and switches it to table of values

  * `SetPerspective("-Tools")` closes the sidebar in Graphing Calculater, no matter which tab is selected




## Standard perspectives

You may also use a text containing a single digit to use a predefined perspective:

Text | Perspective  
---|---  
"1" | Algebra And Graphics  
"2" | Geometry  
"3" | Spreadsheet  
"4" | CAS  
"5" | 3D Graphics  
"6" | Probability  
  
These roughly correspond to "AG", "G", "SG", "CG", "AT" and "B" respectively, but may also affect the display of [Input Bar](../../Input_Bar/) and content of [Toolbar](../../Toolbar/).

__ | 

  * See also [SetActiveView](../SetActiveView/) command.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
