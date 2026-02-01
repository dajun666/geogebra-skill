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
  * [ExtendedGCD Command](./)



English

[Česky](../../../cs/commands/ExtendedGCD/) [English](./) [Español](../../../es/commands/MCDAmpliado/) [Français](../../../fr/commands/Bézout/) [Italiano](../../../it/commands/MCDEsteso/) [日本語](../../../ja/commands/ExtendedGCD/) [Nederlands](../../../nl/commands/UitgebreideGGD/) [Język polski](../../../pl/commands/RozszerzonyNWD/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands) [Magyar [Create] ](https://github.com/geogebra/manual/new/main/hu/modules/ROOT/pages/commands) [Deutsch [Create] ](https://github.com/geogebra/manual/new/main/de/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/ExtendedGCD.adoc)

# ExtendedGCD Command

## CAS Syntax

ExtendedGCD( <Integer>,<Integer> )
    

Returns a list containing the integer coefficients \\(s, t\\) of Bézout's identity \\(as+bt= GCD(a,b)\\) and the greatest common divisor of the given integers \\(a\\) and \\(b\\). Results are calculated by applying the [Extended Euclidean algorithm](https://en.wikipedia.org/wiki/Extended_Euclidean_algorithm).

`ExtendedGCD(240,46)` yields {\\(-9,47,2\\)}. (Plugging the result into the Bézout's identity we have: \\(-9 \cdot 240+47 \cdot 46=2\\)).

ExtendedGCD( <Polynomial>, <Polynomial> )
    

Returns a list containing the polynomial coefficients \\(S(x), T(x)\\) of Bézout's identity for polynomials \\(A(x)S(x) + B(x)T(x) = GCD(A(x), B(x))\\) and the greatest common divisor of the given polynomials \\(A(x)\\) and \\(B(x)\\). Results are calculated by applying the [Extended Euclidean algorithm](https://en.wikipedia.org/wiki/Extended_Euclidean_algorithm).

`ExtendedGCD(x^2-1,x+4)` yields {\\(1,-x+4,15\\)}. (Plugging the result into the Bézout's identity for polynomials we have: \\(1 \cdot (x^2-1) + (-x+4) \cdot (x+4) = 15\\)).

__ | 

  * The GCD of two polynomials is not unique (it's unique up to a scalar multiple).
  * See also [GCD Command](../GCD/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
