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
  * [Tangent Command](./)



English

[Česky](../../../cs/commands/Tecna/) [Deutsch](../../../de/commands/Tangente/) [English](./) [Español](../../../es/commands/Tangente/) [Français](../../../fr/commands/Tangente/) [Magyar](../../../hu/commands/Érintő/) [Italiano](../../../it/commands/Tangenti/) [日本語](../../../ja/commands/Tangent/) [Nederlands](../../../nl/commands/Raaklijn/) [Język polski](../../../pl/commands/Styczna/) [Türkçe](../../../tr/commands/Teğet/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Tangent.adoc)

# Tangent Command

Tangent( <Point>, <Conic> )
    

Creates (all) tangents through the point to the conic section.

`Tangent((5, 4), 4x^2 - 5y^2 = 20)` yields _x - y = 1_.

Tangent( <Point>, <Function> )
    

Creates the tangent to the function at _x = x(A)_.

`Tangent((1, 0), x^2)` yields _y = 2x - 1_.

__ |  _x(A)_ is the _x_ -coordinate of the given point _A_.  
---|---  
  
Tangent( <Point on Curve>, <Curve> )
    

Creates the tangent to the curve in the given point.

`Tangent((0, 1), Curve(cos(t), sin(t), t, 0, π))` yields _y = 1_.

Tangent( <x-Value>, <Function> )
    

Creates the tangent to the function at _x-Value_.

`Tangent(1, x^2)` yields _y = 2x - 1_.

Tangent( <Line>, <Conic> )
    

Creates (all) tangents to the conic section that are parallel to the given line.

`Tangent(y = 4, x^2 + y^2 = 4)` yields _y = 2_ and _y = -2_.

Tangent( <Circle>, <Circle> )
    

Creates the common tangents to the two Circles (up to 4).

`Tangent(x^2 + y^2 = 4, (x - 6)^2 + y^2 = 4)` yields _y = 2_ , _y = -2_ , _1.49x + 1.67y = 4.47_ and _-1.49x + 1.67y = -4.47_.

Tangent( <Point>, <Spline> )
    

Creates the tangent to the spline in the given point.

Let _A = (0, 1)_ , _B = (4, 4)_ and _C = (0, 4)_. `Tangent(A, Spline({A, B, C}))` yields line _a_ : _y_ = _0.59x + 1_.

Tangent( <Point>, <Implicit Curve> )
    

Creates the tangent to the implicit curve in the given point.

`Tangent((1,1), x^2+y^2=1)` yields lines _x=1_ and _y=1_.

__ |  See also ![Mode tangent.svg](../../_images/24px-Mode_tangent.svg.png) [Tangents](../../tools/Tangents/) tool.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
