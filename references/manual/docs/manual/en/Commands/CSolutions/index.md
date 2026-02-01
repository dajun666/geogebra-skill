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
  * [CSolutions Command](./)



English

[Česky](../../../cs/commands/CReseni/) [Deutsch](../../../de/commands/KLösungen/) [English](./) [Español](../../../es/commands/SolucionesC/) [Français](../../../fr/commands/CSolutions/) [Magyar](../../../hu/commands/MegoldásokKomplex/) [Italiano](../../../it/commands/SoluzioniC/) [日本語](../../../ja/commands/CSolutions/) [Nederlands](../../../nl/commands/COplossingen/) [Język polski](../../../pl/commands/ZRozwiązania/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/CSolutions.adoc)

# CSolutions Command

## CAS Syntax

CSolutions( <Equation> )
    

Solves a given equation for the main variable and returns a list of all solutions, allowing for complex solutions.

`CSolutions(x^2 = -1)` yields _{ί, -ί}_ , the complex solutions of _x 2 = -1_.

CSolutions( <Equation>, <Variable> )
    

Solves an equation for a given unknown variable and returns a list of all solutions, allowing for complex solutions.

`CSolutions(a^2 = -1, a)` yields _{ί, -ί}_ , the complex solutions of _a 2 = -1_.

CSolutions( <List of Equations>, <List of Variables> )
    

Solves a set of equations for a given set of unknown variables and returns a list of all solutions, allowing for complex solutions.

`CSolutions({y^2 = x - 1, x = 2 * y - 1}, {x, y})` yields \\(\begin{pmatrix}1 + 2 ί&1 + ί\\\1 - 2 ί&1 - ί\end{pmatrix}\\), the complex solutions of _y 2 = x - 1_ and _x = 2 * y - 1_.

__ | 

  * The complex ί is obtained by pressing ALT \+ i.
  * See also [CSolve Command](../CSolve/) and [Solutions Command](../Solutions/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
