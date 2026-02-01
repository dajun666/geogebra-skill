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
  * [NSolutions Command](./)



English

[Česky](../../../cs/commands/NReseni/) [Deutsch](../../../de/commands/NLösungen/) [English](./) [Español](../../../es/commands/SolucionesN/) [Français](../../../fr/commands/NSolutions/) [Magyar](../../../hu/commands/NumerikusMegoldás/) [Italiano](../../../it/commands/SoluzioniN/) [日本語](../../../ja/commands/NSolutions/) [Nederlands](../../../nl/commands/NOplossingen/) [Język polski](../../../pl/commands/NRozwiązania/) [Türkçe](../../../tr/commands/SÇözümler/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/NSolutions.adoc)

# NSolutions Command

NSolutions( <Equation> )
    

Attempts (numerically) to find a solution for the equation for the main variable. For non-polynomials you should always specify a starting value (see below)

`NSolutions(x^6 - 2x + 1 = 0)` yields _{0.51, 1}_ or _{0.508660391642, 1}_ (the number of decimals depends on the choosen in [global rounding](../../Options_Menu/))

## CAS Syntax

The following syntaxes are only available in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/).

NSolutions( <Equation>, <Variable> )
    

Attempts (numerically) to find a solution of the equation for the given unknown variable. For non-polynomials you should always specify a starting value (see below)

`NSolutions(a^4 + 34a^3 = 34, a)` yields _{a = -34.00086498588374, a = 0.9904738885574178}_.

NSolutions( <Equation>, <Variable = starting value> )
    

Finds numerically the list of solutions to the given equation for the given unknown variable with its starting value.

  * `NSolutions(cos(x) = x, x = 0)` yields _{0.74}_

  * `NSolutions(a^4 + 34a^3 = 34, a = 3)` yields the list _{0.99}_.




NSolutions( <List of Equations>, <List of Variables> )
    

Attempts (numerically) to find a solution of the set of equations for the given set of unknown variables.

`NSolutions({pi / x = cos(x - 2y), 2 y - pi = sin(x)}, {x = 3, y = 1.5})` yields the list _{3.14, 1.57}_

__ | 

  * If you don't give a starting point like _a=3_ or _{x = 3, y = 1.5}_ the numerical algorithm may find it hard to find a solution (and giving a starting point doesn't guarantee that a solution will be found)
  * The number of decimals depends on the choosen in [global rounding](../../Options_Menu/).
  * NSolutions won't work for functions that are asymptotic to the x-axis. They can often be reformulated though.
  * NSolutions will work only if the function is continuous
  * See also [Solutions Command](../Solutions/) and [NSolve Command](../NSolve/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
