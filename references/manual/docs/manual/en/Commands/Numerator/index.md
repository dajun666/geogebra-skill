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
  * [Numerator Command](./)



English

[Česky](../../../cs/commands/Citatel/) [Deutsch](../../../de/commands/Zähler/) [English](./) [Español](../../../es/commands/Numerador/) [Français](../../../fr/commands/Numérateur/) [Magyar](../../../hu/commands/Számláló/) [Italiano](../../../it/commands/Numeratore/) [日本語](../../../ja/commands/Numerator/) [Nederlands](../../../nl/commands/Teller/) [Język polski](../../../pl/commands/Licznik/) [Türkçe](../../../tr/commands/Pay/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Numerator.adoc)

# Numerator Command

Numerator( <Function> )
    

Returns the numerator of the function.

`Numerator((3x² + 1) / (2x - 1))` yields _f(x) = 3x² + 1_.

Numerator( <Number> )
    

For a rational number returns its (simplified) numerator. It uses a numerical method, which limits this command to numbers with small denominator. For irrational input the numerator of its [continued fraction](../ContinuedFraction/) is returned.

  * `Numerator(5 / 3)` yields 5.

  * `Numerator(10 / 6)` yields 5.

  * `Numerator(15 / 3)` yields 5.




__ |  See also [Denominator Command](../Denominator/) and [FractionText Command](../FractionText/).  
---|---  
  
## CAS Syntax

Numerator( <Expression> )
    

Returns the numerator of a rational number or expression.

  * `Numerator(2/3 + 1/15)` yields _11_.

  * If variables _a, b_ and _c_ haven't been previously defined in GeoGebra, then `Numerator(a/b)` yields _a_ and `Numerator(Simplify(a + b/c))` yields _a c + b_




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
