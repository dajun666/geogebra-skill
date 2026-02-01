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
  * [Polynomial Command](./)



English

[Česky](../../../cs/commands/Mnohoclen/) [Deutsch](../../../de/commands/Polynom/) [English](./) [Español](../../../es/commands/Polinomio/) [Français](../../../fr/commands/Polynôme/) [Magyar](../../../hu/commands/Polinom/) [Italiano](../../../it/commands/Polinomio/) [日本語](../../../ja/commands/Polynomial/) [Nederlands](../../../nl/commands/Veeltermfunctie/) [Język polski](../../../pl/commands/Wielomian/) [Türkçe](../../../tr/commands/Polinom/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Polynomial.adoc)

# Polynomial Command

Polynomial( <Function> )
    

Yields the expanded polynomial function.

`Polynomial((x - 3)^2)` yields _x 2 \- 6x + 9_.

`Polynomial(y^2+(x+y)^2)` yields _x 2+2xy+2y^2_.

Polynomial( <List of Points> )
    

Creates the interpolation polynomial of degree _n-1_ through the given _n_ points.

`Polynomial({(1, 1), (2, 3), (3, 6)})` yields _0.5 x 2 \+ 0.5 x_.

## CAS Syntax

Polynomial( <Function> )
    

Expands the function and writes it as a polynomial in x (grouping the coefficients).

`Polynomial((x - 3)^2 + (a + x)^2)` yields _2 x 2 \+ (2a - 6) x + a2 \+ 9_.

Polynomial( <Function>, <Variable> )
    

Expands the function and writes it as a polynomial in the variable (grouping the coefficients).

`Polynomial((x - 3)^2 + (a + x)^2, a)` yields _a 2 \+ 2 x a + 2 x2 \- 6 x + 9_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
