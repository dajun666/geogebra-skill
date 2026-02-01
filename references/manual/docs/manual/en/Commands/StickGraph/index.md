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
  * [StickGraph Command](./)



English

[Česky](../../../cs/commands/HulkovyGraf/) [Deutsch](../../../de/commands/Stabdiagramm/) [English](./) [Español](../../../es/commands/PaloHockey/) [Français](../../../fr/commands/DiagrammeBâtons/) [Magyar](../../../hu/commands/VonalGrafikon/) [Italiano](../../../it/commands/DiagrammaAste/) [日本語](../../../ja/commands/StickGraph/) [Nederlands](../../../nl/commands/Stokdiagram/) [Język polski](../../../pl/commands/WykresOdcinkowy/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/StickGraph.adoc)

# StickGraph Command

StickGraph( <List of Points> )
    

Draws a stick graph of the given points. For each point a vertical line segment is drawn from the x-axis to the point.

`StickGraph({(1, 1), (3, 2), (4, 5), (5, 7)})`

StickGraph( <List of Points>, <Boolean Horizontal> )
    

Draws a stick graph of the given points. If _Horizontal = true_ , then horizontal line segments are drawn from the y-axis to each point. If _Horizontal = false_ , then vertical line segments are drawn from the x-axis to each point.

`StickGraph({(1, 1), (3, 2), (4, 5), (5, 7)}, false)`

StickGraph( <List of x-coordinates>, <List of y-coordinates> )
    

Draws a stick graph of points created from the two lists of coordinates. For each point a vertical line segment is drawn from the x-axis to the point.

`StickGraph({1, 3, 4, 5}, {1, 2, 5, 7})`

StickGraph( <List of x-coordinates>, <List of y-coordinates>, <Boolean Horizontal> )
    

Draws a stick graph of points created from the two lists of coordinates. If _Horizontal_ = _true_ , then horizontal line segments are drawn from the y-axis to each point. If _Horizontal_ = _false_ , then vertical line segments are drawn from the x-axis to each point.

`StickGraph({1, 3, 4, 5}, {1, 2, 5, 7}, true)`

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
