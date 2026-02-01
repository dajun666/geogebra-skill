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
  * [DynamicCoordinates Command](./)



English

[Česky](../../../cs/commands/DynamickeSouradnice/) [Deutsch](../../../de/commands/DynamischeKoordinaten/) [English](./) [Español](../../../es/commands/CoordenadasDinámicas/) [Français](../../../fr/commands/CoordonnéesDynamiques/) [Magyar](../../../hu/commands/DinamikusKoordináták/) [Italiano](../../../it/commands/CoordinateDinamiche/) [日本語](../../../ja/commands/DynamicCoordinates/) [Nederlands](../../../nl/commands/DynamischeCoördinaten/) [Język polski](../../../pl/commands/WspółrzędneDynamiczne/) [Türkçe](../../../tr/commands/DinamikKoordinatlar/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/DynamicCoordinates.adoc)

# DynamicCoordinates Command

DynamicCoordinates( <Point>, <x-Coordinate>, <y-Coordinate> )
    

Creates a new point with given coordinates: this point is dependent, but can be moved. Whenever you try to move the new point to coordinates (x, y), the given point is moved there and coordinates for the new point are calculated. Works best if the given point is not [visible](../../Object_Properties/) and dragging is done with the mouse. At least one of the given coordinates should depend on the given point.

  * Let _A_ be a point and `B = DynamicCoordinates(A, round(x(A)), round(y(A)))`. When you try to move _B_ to (1.3, 2.1) using the ![Mode move.svg](../../_images/20px-Mode_move.svg.png)[Move Tool](../../tools/Move/), point _A_ becomes (1.3, 2.1) and _B_ appears at (1,2).

  * `B = DynamicCoordinates(A, x(A), min(y(A), sin(x(A))))` creates a point under sin(x).




`PointIn(y < sin(x))` is the easier solution in this case.

The following examples show other ways to restrain the positions of a point _C_ :

  * Let `A = Point(xAxis)` and `B = Point(xAxis)`.




Now type in the [Input Bar](../../Input_Bar/):

`DynamicCoordinates(B, Min(x(B), x(A)), 0)` and press Enter

`SetVisibleInView(B, 1, false)` and press Enter

`SetLayer(C, 1)` and press Enter

Now, _C_ cannot be moved to the right of _A_.

  * Define `A=(1, 2)`.




Now, type in the [Input Bar](../../Input_Bar/):

`SetVisibleInView(A, 1, false)` and press Enter

`B = DynamicCoordinates(A, If(x(A) > 3, 3, If(x(A) < -3, -3, If(x(A) < 0, round(x(A)), x(A)))), If(x(A) < 0, 0.5, If(y(A) > 2, 2, If(y(A) < 0, 0, y(A)))))` and press Enter

  * This example makes _A_ a sticky point when a point _C_ is dragged near it. Define `A = (1, 2)` and `B = (2, 3)`.




Now, type in the [Input Bar](../../Input_Bar/):

`SetVisibleInView(B, 1, false)` and press Enter

`C = DynamicCoordinates(B, If(Distance(A, B) < 1, x(A), x(B)), If(Distance(A, B) < 1, y(A), y(B)))`.

DynamicCoordinates( <Point>, <x-Coordinate>, <y-Coordinate>, <z-Coordinate> )
    

Creates a new 3D point with given coordinates: this point is dependent, but can be moved. Whenever you try to move the new point to coordinates (x, y, z), the given point is moved there and coordinates for the new point are calculated. Works best if the given point is not [visible](../../Object_Properties/) and dragging is done with the mouse. At least one of the given coordinates should depend on the given point.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
