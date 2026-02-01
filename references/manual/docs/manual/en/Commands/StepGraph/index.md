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
  * [StepGraph Command](./)



English

[Česky](../../../cs/commands/SchodovyGraf/) [Deutsch](../../../de/commands/Stufendiagramm/) [English](./) [Español](../../../es/commands/GráficoEscalonado/) [Français](../../../fr/commands/DiagrammeEscaliers/) [Magyar](../../../hu/commands/LépésVonal/) [Italiano](../../../it/commands/DiagrammaGradini/) [日本語](../../../ja/commands/StepGraph/) [Nederlands](../../../nl/commands/Trapdiagram/) [Język polski](../../../pl/commands/WykresSchodkowy/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/StepGraph.adoc)

# StepGraph Command

StepGraph( <List of Points> )
    

Draws a step graph of the given list of points. Each point is connected to the next point in the list by a horizontal line segment.

`StepGraph({(1, 1), (3, 2), (4, 5), (5, 7)})`

StepGraph( <List of Points>, <Boolean Join> )
    

Draws a step graph of the given list of points. If _Join = false_ , then a horizontal line segment is drawn towards the x-coordinate of the next point, but a vertical line segment is not drawn. If _Join = true_ , then each point is connected to the next point in the list by a horizontal and a vertical line segment.

`StepGraph({(1, 1), (3, 2), (4, 5), (5, 7)}, true)`

StepGraph( <List of x-coordinates>, <List of y-coordinates> )
    

Draws a step graph of a list of points created from the given lists of coordinates. Each point is connected to the next point in the list by a horizontal line segment.

`StepGraph({1, 3, 4, 5}, {1, 2, 5, 7})`

StepGraph( <List of x-coordinates>, <List of y-coordinates>, <Boolean Join> )
    

Draws a step graph of a list of points created from the given lists of coordinates. If _Join = false_ , then a horizontal line segment is drawn towards the x-coordinate of the next point, but a vertical line segment is not drawn. If _Join = true_ , then each point is connected to the next point in the list by a horizontal and a vertical line segment.

`StepGraph({1, 3, 4, 5}, {1, 2, 5, 7}, true)`

StepGraph( <List of x-coordinates>, <List of y-coordinates>, <Boolean Join>, <Point Style> )
    

Draws a step graph as described above. Point style values of _-2, -1, 0, 1, -1_ determine how points are drawn as follows:

  * _0_ = no points are drawn

  * _1_ = solid points on the right

  * _2_ = solid points on the right, open points on the left

  * _-1_ = solid points on the left

  * _-2_ = solid points on the left, open points on the right




`StepGraph({1, 3, 4, 5}, {1, 2, 5, 7}, false, 1)`

StepGraph( <List of Points>, <Boolean Join>, <Point Style> )
    

Draws a step graph as described above.

`StepGraph({(1, 1), (3, 2), (4, 5), (5, 7)}, false, 1)`

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
