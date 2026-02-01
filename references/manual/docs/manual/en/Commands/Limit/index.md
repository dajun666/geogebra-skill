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
  * [Limit Command](./)



English

[Česky](../../../cs/commands/Limita/) [Deutsch](../../../de/commands/Grenzwert/) [English](./) [Español](../../../es/commands/Límite/) [Français](../../../fr/commands/Limite/) [Magyar](../../../hu/commands/Határérték/) [Italiano](../../../it/commands/Limite/) [日本語](../../../ja/commands/Limit/) [Nederlands](../../../nl/commands/Limiet/) [Język polski](../../../pl/commands/Granica/) [Türkçe](../../../tr/commands/Limit/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Limit.adoc)

# Limit Command

Limit( <Function>, <Value> )
    

Computes the [limit](https://en.wikipedia.org/wiki/Limit_of_a_function) of the function for the given value of the main function variable. (This may also yield infinity.)

`Limit((x^2 + x) / x^2, +∞)` yields _1_.

__ |  Not all limits can be calculated by GeoGebra, so _undefined_ will be returned in those cases (as well as when the correct result is undefined).  
---|---  
  
## CAS Syntax

Limit( <Expression>, <Value> )
    

Computes the limit of the expression for the given value of the main function variable.

`Limit(a sin(x) / x, 0)` yields _a_.

Limit( <Expression>, <Variable>, <Value> )
    

Computes the limit of the expression for the given value of the given function variable.

`Limit(a sin(v) / v, v, 0)` yields _a_.

__ | 

  * Not all limits can be calculated by GeoGebra, so _?_ will be returned in those cases (as well as when the correct result is undefined).
  * If you want the limit of a [piecewise-defined function](../If/) you need to use [LimitAbove](../LimitAbove/) or [LimitBelow](../LimitBelow/), for example `LimitAbove(If(x>1, x^2, -2x), 1)`
  * See also [Asymptote Command](../Asymptote/), [LimitAbove Command](../LimitAbove/) and [LimitBelow Command](../LimitBelow/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
