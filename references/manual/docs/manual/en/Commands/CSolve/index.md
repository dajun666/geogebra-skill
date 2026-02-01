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
  * [CSolve Command](./)



English

[Česky](../../../cs/commands/CVyresit/) [Deutsch](../../../de/commands/KLöse/) [English](./) [Español](../../../es/commands/ResoluciónC/) [Français](../../../fr/commands/CRésoudre/) [Magyar](../../../hu/commands/MegoldKomplex/) [Italiano](../../../it/commands/RisolviC/) [日本語](../../../ja/commands/CSolve/) [Nederlands](../../../nl/commands/COplossen/) [Język polski](../../../pl/commands/ZRozwiąż/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/CSolve.adoc)

# CSolve Command

## CAS Syntax

CSolve( <Equation> )
    

Solves a given equation for the main variable and returns a list of all solutions, allowing for complex solutions.

`CSolve(x^2 = -1)` yields _{x = ί, x = -ί}_ , the complex solutions of _x 2 = -1_.

CSolve( <Equation>, <Variable> )
    

Solves an equation for a given unknown variable and returns a list of all solutions, allowing for complex solutions.

`CSolve(a^2 = -1, a)` yields _{a = ί, a = -ί}_ , the complex solutions of _a 2 = -1_.

CSolve( <List of Equations>, <List of Variables> )
    

Solves a set of equations for a given set of unknown variables and returns a list of all solutions, allowing for complex solutions.

`CSolve({y^2 = x - 1, x = 2 * y - 1}, {x, y})` yields _{{x = 1 - 2 ί, y = 1 - ί}, {x = 1 + 2 ί, y = 1 + ί}}_ , the complex solutions of _y 2 = x - 1_ and _x = 2 * y - 1_.

__ | 

  * The complex ί is obtained by pressing ALT \+ i.
  * See also [CSolutions Command](../CSolutions/) and [Solve Command](../Solve/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
