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
  * [IntegralBetween Command](./)



English

[Česky](../../../cs/commands/IntegralMezi/) [Deutsch](../../../de/commands/IntegralZwischen/) [English](./) [Español](../../../es/commands/IntegralEntre/) [Français](../../../fr/commands/IntégraleDomaine/) [Magyar](../../../hu/commands/KözrezártTerület/) [Italiano](../../../it/commands/IntegraleTra/) [日本語](../../../ja/commands/IntegralBetween/) [Nederlands](../../../nl/commands/IntegraalTussen/) [Język polski](../../../pl/commands/CałkaPomiędzy/) [Türkçe](../../../tr/commands/Arasındakiİntegral/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/IntegralBetween.adoc)

# IntegralBetween Command

IntegralBetween( <Function>, <Function>, <Number>, <Number> )
    

Gives the definite integral of the difference _f(x) ‐ g(x)_ of two function _f_ and _g_ over the interval _[a, b]_ , where _a_ is the first number and _b_ the second, with respect to the main variable.

`IntegralBetween(sin(x), cos(x), 0, pi)` yields 2.

__ |  This command also shades the area between the function graphs of _f_ and _g_.  
---|---  
  
IntegralBetween( <Function>, <Function>, <Number>, <Number>, <Boolean Evaluate> )
    

Gives the definite integral of the difference _f(x) ‐ g(x)_ of two function _f_ and _g_ over the interval _[a, b]_ , where _a_ is the first number and _b_ the second, with respect to the main variable and shadows the related area if _Evaluate_ is _true_. In case _Evaluate_ is _false_ the related area is shaded but the integral value is not calculated.

## CAS Syntax

IntegralBetween( <Function>, <Function>, <Number>, <Number> )
    

Gives the definite integral of the difference _f(x) ‐ g(x)_ of two function _f_ and _g_ over the interval _[a, b]_ , where _a_ is the first number and _b_ the second, with respect to the main variable.

`IntegralBetween(sin(x), cos(x), pi / 4, pi * 5 / 4)` yields \\(2 \sqrt{2}\\).

IntegralBetween( <Function>, <Function>, <Variable>, <Number>, <Number> )
    

Gives the definite integral of a variable of the difference _f(x) ‐ g(x)_ of two function _f_ and _g_ over the interval _[a, b]_ , where _a_ is the first number and _b_ the second, with respect to the given variable.

`IntegralBetween(a * sin(t), a * cos(t), t, pi / 4, pi * 5 / 4)` yields \\(2 \sqrt{2} a\\).

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
