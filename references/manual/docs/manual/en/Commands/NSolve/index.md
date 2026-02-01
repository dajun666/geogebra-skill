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
  * [NSolve Command](./)



English

[Česky](../../../cs/commands/NVyresit/) [Deutsch](../../../de/commands/NLöse/) [English](./) [Español](../../../es/commands/ResuelveN/) [Français](../../../fr/commands/NRésoudre/) [Magyar](../../../hu/commands/NumerikusanMegold/) [Italiano](../../../it/commands/RisolviN/) [日本語](../../../ja/commands/NSolve/) [Nederlands](../../../nl/commands/NOplossen/) [Język polski](../../../pl/commands/NRozwiąż/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/NSolve.adoc)

# NSolve Command

NSolve( <Equation> )
    

Attempts (numerically) to find a solution for the equation for the main variable. For non-polynomials you should always specify a starting value (see below).

`NSolve(x^6 - 2x + 1 = 0)` yields _{x = 0.51, x = 1}_.

## CAS Syntax

These syntaxes are only available in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/).

NSolve( <Equation>, <Variable> )
    

Attempts (numerically) to find a solution of the equation for the given unknown variable. For non-polynomials you should always specify a starting value (see below).

`NSolve(a^4 + 34a^3 = 34, a)` yields _{a = -34, a = 0.99}_.

NSolve( <Equation>, <Variable = starting value> )
    

Finds numerically the list of solutions to the given equation for the given unknown variable with its starting value.

  * `NSolve(cos(x) = x, x = 0)` yields _{x = 0.74}_

  * `NSolve(a^4 + 34a^3 = 34, a = 3)` yields _{a = 0.99}_.




NSolve( <List of Equations>, <List of Variables> )
    

Attempts (numerically) to find a solution of the set of equations for the given set of unknown variables.

`NSolve({pi / x = cos(x - 2y), 2 y - pi = sin(x)}, {x = 3, y = 1.5})` yields _{x = 3.14, y = 1.57}_.

__ | 

  * If you don't give a starting point like _a=3_ or _{x = 3, y = 1.5}_ the numerical algorithm may find it hard to find a solution (and giving a starting point doesn't guarantee that a solution will be found)
  * The number of decimals depends on the choosen in [global rounding](../../Options_Menu/).
  * NSolve won't work for functions that are asymptotic to the x-axis or other extreme examples. They can often be reformulated though.
  * NSolve will work only if the function is continuous!
  * See also [Solve Command](../Solve/) and [NSolutions Command](../NSolutions/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
