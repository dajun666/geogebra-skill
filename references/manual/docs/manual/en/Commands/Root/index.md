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
  * [Root Command](./)



English

[Česky](../../../cs/commands/NulovyBod/) [Deutsch](../../../de/commands/Nullstelle/) [English](./) [Español](../../../es/commands/Raíz/) [Français](../../../fr/commands/Racine/) [Magyar](../../../hu/commands/Gyök/) [Italiano](../../../it/commands/Radice/) [日本語](../../../ja/commands/Root/) [Nederlands](../../../nl/commands/SnijpuntenxAs/) [Język polski](../../../pl/commands/Pierwiastek/) [Türkçe](../../../tr/commands/Kök/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Root.adoc)

# Root Command

Root( <Polynomial> )
    

Yields all roots of the polynomial as intersection points of the function graph and the _x_ ‐axis.

`Root(0.1*x^2 - 1.5*x + 5)` yields _A = (5, 0)_ and _B = (10, 0)_.

Root( <Function>, <Initial x-Value> )
    

Yields one root of the function using the initial value _a_ for a numerical iterative method.

`Root(0.1*x^2 - 1.5*x + 5, 6)` yields _A = (5, 0)_.

Root( <Function>, <Start x-Value>, <End x-Value> )
    

Let _a_ be the _Start x-Value_ and _b_ the _End x-Value_ . This command yields one root of the function in the interval [_a, b_] using a numerical iterative method.

`Root(0.1x² - 1.5x + 5, 8, 13)` yields _A = (10, 0)_.

## CAS Syntax

Root( <Polynomial> )
    

Yields all roots of the polynomial as a list.

`Root(x^3 - 3 * x^2 - 4 * x + 12)` yields _{x = -2, x = 2, x = 3}_.

__ |  In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/), this command is only a special variant of [Solve Command](../Solve/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
