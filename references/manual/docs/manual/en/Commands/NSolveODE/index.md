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
  * [NSolveODE Command](./)



English

[Česky](../../../cs/commands/NVyresitODE/) [Deutsch](../../../de/commands/NLöseDgl/) [English](./) [Español](../../../es/commands/ResuelveNEDO/) [Français](../../../fr/commands/NRésolEquaDiff/) [Italiano](../../../it/commands/RisolviNEDO/) [日本語](../../../ja/commands/NSolveODE/) [Nederlands](../../../nl/commands/NOplossenODE/) [Język polski](../../../pl/commands/NRozwiążRPN/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands) [Magyar [Create] ](https://github.com/geogebra/manual/new/main/hu/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/NSolveODE.adoc)

# NSolveODE Command

NSolveODE( <List of Derivatives>, <Initial x-coordinate>, <List of Initial y-coordinates>, <Final x-coordinate> )
    

Solves (numerically) the system of differential equations

`f'(t, f, g, h) = g `

`g'(t, f, g, h) = h`

`h'(t, f, g, h) = -t h + 3t g + 2f + t`

`NSolveODE({f', g', h'}, 0, {1,2,-2}, 10)`

`NSolveODE({f', g', h'}, 0, {1,2,-2}, -5)` (solves the system backwards in time).

`x1'(t, x1, x2, x3, x4) = x2`

`x2'(t, x1, x2, x3, x4) = x3`

`x3'(t, x1, x2, x3, x4) = x4`

`x4'(t, x1, x2, x3, x4) = -8x1 + sin(t) x2 - 3x3 + t^2`

`x10 = -0.4`

`x20 = -0.3`

`x30 = 1.8`

`x40 = -1.5`

`NSolveODE({x1', x2', x3', x4'}, 0, {x10, x20, x30, x40}, 20)`

Pendulum:

`g = 9.8`

`l = 2`

`a = 5` (starting location)

`b = 3` (starting force)

`y1'(t, y1, y2) = y2`

`y2'(t, y1, y2) = (-g) / l sin(y1) `

`NSolveODE({y1', y2'}, 0, {a, b}, 20) `

`len = Length(numericalIntegral1) `

`c = Slider(0, 1, 1 / len, 1, 100, false, true, true, false) `

`x1 = l sin(y(Point(numericalIntegral1, c))) `

`y1 = -l cos(y(Point(numericalIntegral1, c))) `

`A = (x1, y1) `

`Segment((0, 0), A)`

`StartAnimation()`

__ |  See also [SlopeField command](../SlopeField/), [SolveODE command](../SolveODE/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
