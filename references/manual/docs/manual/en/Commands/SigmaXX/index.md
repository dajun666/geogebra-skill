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
  * [SigmaXX Command](./)



English

[Česky](../../../cs/commands/SigmaXX/) [Deutsch](../../../de/commands/SigmaXX/) [English](./) [Español](../../../es/commands/SigmaXX/) [Français](../../../fr/commands/SommeXX/) [Magyar](../../../hu/commands/NégyzetöszegXX/) [Italiano](../../../it/commands/SigmaXX/) [日本語](../../../ja/commands/SigmaXX/) [Nederlands](../../../nl/commands/SigmaXX/) [Język polski](../../../pl/commands/SigmaXX/) [Türkçe](../../../tr/commands/SigmaXX/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SigmaXX.adoc)

# SigmaXX Command

SigmaXX( <List of Points> )
    

Calculates the sum of squares of the _x_ -coordinates of the given points.

Let `list1 = {(-3, 4), (-1, 4), (-2, 3), (1, 3), (2, 2), (1, 5)}` be a list of points. `SigmaXX(list1)` yields the value _20_.

SigmaXX( <List of Raw Data> )
    

Calculates the sum of squares of the given numbers.

In order to work out the variance of a list you may use `SigmaXX(list) / Length(list) - Mean(list)^2`.

SigmaXX( <List of Numbers>, <List of Frequencies> )
    

Calculates the weighted sum of squares of the given numbers.

Let `list1 = {3, 2, 4, 3, 3, 2, 1, 1, 2, 3, 3, 4, 5, 3, 2, 1, 1, 2, 3}` be a list of numbers. `Unique(list1)` yields _list2 = {1, 2, 3, 4, 5}_ and `Frequency(list1)` yields _list3 = {4, 5, 7, 2, 1}_. Command `SigmaXX(list2, list3)` yields the value _144_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
