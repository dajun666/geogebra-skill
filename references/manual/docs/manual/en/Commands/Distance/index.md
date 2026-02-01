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
  * [Distance Command](./)



English

[Česky](../../../cs/commands/Vzdalenost/) [Deutsch](../../../de/commands/Abstand/) [English](./) [Español](../../../es/commands/Distancia/) [Français](../../../fr/commands/Distance/) [Magyar](../../../hu/commands/Távolság/) [Italiano](../../../it/commands/Distanza/) [日本語](../../../ja/commands/Distance/) [Nederlands](../../../nl/commands/Afstand/) [Język polski](../../../pl/commands/Odległość/) [Türkçe](../../../tr/commands/Uzaklık/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Distance.adoc)

# Distance Command

Distance( <Point>, <Object> )
    

Yields the shortest distance between a point and an object.

  * ` Distance((2, 1), x^2 + (y - 1)^2 = 1)` yields _1_

  * `Distance((2, 1, 2), (1, 3, 0)) ` yields _3_

  * Let _f_ be a function and _A_ be a point. `Distance(A, f)` yields the distance between _A_ and _(x(A), f(x(A)))_ , that is the distance between point _A_ and `ClosestPoint(f, A)`.




__ |  The command works for points, segments, lines, conics, functions, and implicit curves. For functions, it uses a numerical algorithm which works better for polynomials.  
---|---  
  
Distance( <Line>, <Line> )
    

Yields the distance between two lines.

  * `Distance(y = x + 3, y = x + 1)` yields _1.41_

  * `Distance(y = 3x + 1, y = x + 1)` yields _0_

  * Let _a: X = (-4, 0, 0) + λ*(4, 3, 0)_ and _b: X = (0, 0, 0) + λ*(0.8, 0.6, 0)_. `Distance(a, b)` yields _2.4_




__ |  The distance between intersecting lines is _0_. Thus, this command is only interesting for parallel lines.  
---|---  
  
Distance( <Plane>, <Plane> )
    

Yields the distance between the two planes.

Let _eq1: x + y + 2z = 1_ and _eq2: 2x + 2y + 4z = -2_. `Distance(eq1, eq2)` yields _0.82_

__ |  The distance between intersecting planes is 0. Thus, this command is only meaningful for parallel planes.  
---|---  
  
__ |  See also ![Mode distance.svg](../../_images/20px-Mode_distance.svg.png) [Distance or Length](../../tools/Distance_or_Length/) tool .  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
