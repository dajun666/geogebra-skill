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
  * [Solve Command](./)



English

[Česky](../../../cs/commands/Vyresit/) [Deutsch](../../../de/commands/Löse/) [English](./) [Español](../../../es/commands/Resuelve/) [Français](../../../fr/commands/Résoudre/) [Magyar](../../../hu/commands/Megold/) [Italiano](../../../it/commands/Risolvi/) [日本語](../../../ja/commands/Solve/) [Nederlands](../../../nl/commands/Oplossen/) [Język polski](../../../pl/commands/Rozwiąż/) [Türkçe](../../../tr/commands/Çöz/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Solve.adoc)

# Solve Command

__ |  Commands **Solve** and [Solutions](../Solutions/) solve an equation or a system of equations over the real numbers symbolically. To solve equations numerically, use the [NSolve Command](../NSolve/). For solving equations in complex numbers see [CSolve Command](../CSolve/).  
---|---  
  
Solve( <Equation in x> )
    

Solves a given equation for the main variable and returns a list of all solutions.

`Solve(x^2 = 4x)` yields _{x = 4, x = 0}_ , the solutions of _x 2 = 4x_.

## CAS Syntax

The following commands are only available in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/).

Solve( <Equation>, <Variable> )
    

Solves an equation for a given unknown variable and returns a list of all solutions.

`Solve(x * a^2 = 4a, a)` yields {\\(a = \frac{4}{x}, a = 0\\)}.

Solve( <Equation in x>, <Assumption> )
    

Solves an equation x, conditional on the assumption

`Solve(x^2=1, x>0)` yields \\({x = 1}\\)

Solve( <List of Equations>, <List of Variables> )
    

Solves a set of equations for a given set of unknown variables and returns a list of all solutions.

  * `Solve({x = 4 x + y , y + x = 2}, {x, y})` yields _{{ x = -1, y = 3 }}_

  * `Solve({2a^2 + 5a + 3 = b, a + b = 3}, {a, b})` yields _{{a = 0, b = 3}, {a = -3, b = 6}}_.




Solve( <Equation>, <Variable> , <List of assumptions>)
    

Solves an equation for a given unknown variable with the list of assumptions and returns a list of all solutions.

  * `Solve(u *x < a,x, u>0)` yields _{x < a / u}_, the solution of _u *x < a_ assuming that _u >0_

  * `Solve(u *x < a,x, {u<0, a<0})` yields _{x > a / u}_.




Solve( <List of Parametric Equations>, <List of Variables> )
    

Solves a set of parametric equations for a given set of unknown variables and returns a list of all solutions.

  * `Solve({(x, y) = (3, 2) + t*(5, 1), (x, y) = (4, 1) + s*(1, -1)}, {x, y, t, s})` yields _{{x = 3, y = 2, t = 0, s = -1}}_.




__ | 

  * The right hand side of equations (in any of the above syntaxes) can be omitted. If the right hand side is missing, it is treated as 0.
  * Sometimes you need to do some manipulation to allow the automatic solver to work, for example ` Solve(TrigExpand(sin(5/4 π + x) - cos(x - 3/4 π) = sqrt(6) * cos(x) - sqrt(2)))`.
  * For piecewise-defined functions, you will need to use [NSolve](../NSolve/)

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
