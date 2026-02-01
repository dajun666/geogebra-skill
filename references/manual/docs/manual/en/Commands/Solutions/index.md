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
  * [Solutions Command](./)



English

[Česky](../../../cs/commands/Reseni/) [Deutsch](../../../de/commands/Lösungen/) [English](./) [Español](../../../es/commands/Soluciones/) [Français](../../../fr/commands/Solutions/) [Magyar](../../../hu/commands/Megoldások/) [Italiano](../../../it/commands/Soluzioni/) [日本語](../../../ja/commands/Solutions/) [Nederlands](../../../nl/commands/Oplossingen/) [Język polski](../../../pl/commands/Rozwiązania/) [Türkçe](../../../tr/commands/Çözümler/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Solutions.adoc)

# Solutions Command

__ |  Starting from version 823 this command behaves as [Solve](../Solve/) command, except for the format of the result: command _Solutions_ returns a list of values, while command _Solve_ returns a list of equations in the form _variable name = value_.  
---|---  
  
Solutions( <Equation> )
    

Solves a given equation for the main variable and returns a list of all solutions.

`Solutions(x^2 = 4x)` yields _{0, 4}_.

## CAS Syntax

Solutions( <Equation>, <Variable> )
    

Solves an equation for a given unknown variable and returns a list of all solutions.

`Solutions(x * a^2 = 4a, a)` yields {\\(\frac{4}{x},0\\)}.

Solutions( <List of Equations>, <List of Variables> )
    

Solves a set of equations for a given set of unknown variables and returns a list of all solutions.

  * `Solutions({x = 4 x + y , y + x = 2}, {x, y})` yields _{{-1, 3}}_ , the sole solution of _x = 4x + y_ and _y + x = 2_ , displayed as \\(\begin{pmatrix}-1&3\end{pmatrix}\\).

  * `Solutions({2a^2 + 5a + 3 = b, a + b = 3}, {a, b})` yields _{{-3, 6}, {0, 3}}_ , displayed as \\(\begin{pmatrix}-3&6\\\0&3\end{pmatrix}\\).




__ | 

  * Sometimes you need to do some manipulation to allow the automatic solver to work, for example ` Solutions(TrigExpand(sin(5/4 π + x) - cos(x - 3/4 π) = sqrt(6) * cos(x) - sqrt(2))) `
  * See also [Solve Command](../Solve/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
