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
  * [Extremum Command](./)



English

[Česky](../../../cs/commands/Extrem/) [Deutsch](../../../de/commands/Extremum/) [English](./) [Español](../../../es/commands/Extremo/) [Français](../../../fr/commands/Extremum/) [Magyar](../../../hu/commands/Szélsőérték/) [Italiano](../../../it/commands/Estremo/) [日本語](../../../ja/commands/Extremum/) [Nederlands](../../../nl/commands/Extrema/) [Język polski](../../../pl/commands/Ekstremum/) [Türkçe](../../../tr/commands/UçNokta/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Extremum.adoc)

# Extremum Command

__ |  ![Globe.png](../../_images/64px-Globe.png) This command differs among variants of English:

  * Extremum (US)
  * TurningPoint (UK + Aus)

  
---|---  
  
Extremum( <Polynomial> )
    

Yields all local extrema of the polynomial function as points on the function graph.

`Extremum(x³ + 3x² - 2x + 1)` creates local extrema _(0.29, 0.70)_ and _(-2.29, 9.30)_ and shows them in the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/).

Extremum( <Function>, <Start x-Value>, <End x-Value> )
    

Calculates (numerically) the extremum of the function in the open interval ( <Start x-Value>, <End x-Value> ).

`Extremum((x⁴ - 3x³ - 4x² + 4) / 2, 0, 5)` creates local extremum _(2.93, -16.05)_ in the given interval and shows it in the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/).

__ |  The function should be continuous in [ <Start x-Value>, <End x-Value> ], otherwise false extrema near discontinuity might be calculated.  
---|---  
  
## CAS Syntax

Extremum( <Function> )
    

Will attempt to return all local extrema of the function (which should be continuous and differentiable)

`Extremum(x³ + 3x² - 2x + 1)` creates a list of the points and plots them _\\( \left\\{ \left(\frac{-\sqrt{15} \- 3}{3}, \frac{10 \; \sqrt{15} + 45}{9} \right), \left(\frac{\sqrt{15} - 3}{3}, \frac{-10 \; \sqrt{15} + 45}{9} \right) \right\\}\\)_.

`Assume(0 < x < 20, Extremum(15/2 * sin( 2/15*pi * x) + 56/5))` yields the local turning points in the range given _\\( \left\\{ \left(\frac{15}{4}, \frac{187}{10} \right), \left(\frac{45}{4}, \frac{37}{10} \right), \left(\frac{75}{4}, \frac{187}{10} \right) \right\\} \\)_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
