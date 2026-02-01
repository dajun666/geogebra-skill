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
  * [TaylorPolynomial Command](./)



English

[Česky](../../../cs/commands/TaylorovaRada/) [Deutsch](../../../de/commands/TaylorReihe/) [English](./) [Español](../../../es/commands/PolinomioTaylor/) [Français](../../../fr/commands/PolynômeTaylor/) [Magyar](../../../hu/commands/TaylorPolinom/) [Italiano](../../../it/commands/PolinomioTaylor/) [日本語](../../../ja/commands/TaylorPolynomial/) [Nederlands](../../../nl/commands/Taylorveelterm/) [Język polski](../../../pl/commands/SzeregTaylora/) [Türkçe](../../../tr/commands/TaylorPolinomu/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/TaylorPolynomial.adoc)

# TaylorPolynomial Command

TaylorPolynomial( <Function>, <x-Value>, <Order Number> )
    

Creates the Taylor series expansion of the given function at the point _x-Value_ up to the given order.

`TaylorPolynomial(x^2, 3, 1)` gives _9 + 6 (x - 3)_ , the Taylor series expansion of _x 2_ at _x = 3_ up to order _1_.

## CAS Syntax

TaylorPolynomial( <Expression>, <x-Value>, <Order Number> )
    

Creates the Taylor series expansion of the given expression at the point _x-Value_ up to the given order.

`TaylorPolynomial(x^2, a, 1)` gives _a 2 \+ 2a (x - a)_, the Taylor series expansion of _x 2_ at _x = a_ up to order _1_.

TaylorPolynomial( <Expression>, <Variable>, <Variable Value>, <Order Number> )
    

Creates the Taylor series expansion of the given expression with respect to the given variable at the point _Variable Value_ up to the given order.

  * `TaylorPolynomial(x^3 sin(y), x, 3, 2)` gives _27 sin(y) + 27 sin(y) (x - 3) + 9 sin(y) (x - 3) 2_, the Taylor series expansion with respect to _x_ of _x 3 sin(y)_ at _x = 3_ up to order _2_.

  * `TaylorPolynomial(x^3 sin(y), y, 3, 2)` gives _x 3 sin(3) + x3 cos(3) (y - 3) - x3 \\(\frac{sin(3) }{2}\\) (y - 3)2_, the Taylor series expansion with respect to _y_ of _x 3 sin(y)_ at _y = 3_ up to order _2_.




__ |  The order has got to be an integer greater or equal to zero.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
