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
  * [Simplify Command](./)



English

[Česky](../../../cs/commands/Zjednodusit/) [Deutsch](../../../de/commands/Vereinfache/) [English](./) [Español](../../../es/commands/Simplifica/) [Français](../../../fr/commands/Simplifier/) [Magyar](../../../hu/commands/Egyszerűsít/) [Italiano](../../../it/commands/Semplifica/) [日本語](../../../ja/commands/Simplify/) [Nederlands](../../../nl/commands/Vereenvoudig/) [Język polski](../../../pl/commands/Uprość/) [Türkçe](../../../tr/commands/Sadeleştir/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Simplify.adoc)

# Simplify Command

Simplify( <Function> )
    

Simplifies the terms of the given function, if possible.

`Simplify(x + x + x)` yields the function _f(x) = 3x_.

Simplify( <Text> )
    

Attempts to tidy up text expressions by removing repeated negatives etc.

For _a_ = _b_ = _c_ = -1 `Simplify("f(x) = " + a + "x² + " + b + "x + " + c)` yields the text _f(x) = -x 2 \- x - 1_.

__ |  The [FormulaText Command](../FormulaText/) normally produces better results and is simpler.  
---|---  
  
__ |  This command needs to load the Computer Algebra System, so can be slow on some computers. Try using the [Polynomial Command](../Polynomial/) instead.  
---|---  
  
## CAS Syntax

Simplify( <Function> )
    

Simplifies the terms of the given function, if possible. Undefined variables can be included in the terms.

  * `Simplify(3 * x + 4 * x + a * x)` yields ` a x + 7x`.

  * `Assume(x<2,Simplify(sqrt(x-2sqrt(x-1))))` yields `-sqrt(abs(x - 1)) + 1`

  * `Assume(x>2,Simplify(sqrt(x-2sqrt(x-1))))` yields `sqrt(x - 1) + 1`




__ |  See also [Factor Command](../Factor/), [Assume Command](../Assume/), [PartialFractions Command](../PartialFractions/), [Expand Command](../Expand/), [Polynomial Command](../Polynomial/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
