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
  * [Coefficients Command](./)



English

[Česky](../../../cs/commands/Koeficienty/) [Deutsch](../../../de/commands/Koeffizienten/) [English](./) [Español](../../../es/commands/Coeficientes/) [Français](../../../fr/commands/Coefficients/) [Magyar](../../../hu/commands/Együtthatók/) [Italiano](../../../it/commands/Coefficienti/) [日本語](../../../ja/commands/Coefficients/) [Nederlands](../../../nl/commands/Coëfficiënten/) [Język polski](../../../pl/commands/Współczynniki/) [Türkçe](../../../tr/commands/Katsayılar/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Coefficients.adoc)

# Coefficients Command

Coefficients( <Polynomial> )
    

Yields the list of all coefficients \\(a_k,a_{k-1},\ldots,a_1, a_0\\) of the polynomial \\(a_k x^k+a_{k-1}x^{k-1}+\cdots+a_1 x+a_0\\).

`Coefficients(x^3 - 3 x^2 + 3 x)` yields _{1, -3, 3, 0}_.

__ |  For non-polynomial curves obtained using one the fitting commands e.g. `f(x) = FitExp(l1)`, the command `Coefficients(f)` will return the list of the calculated parameters.  
---|---  
  
Coefficients( <Conic> )
    

Returns the list of the coefficients _a_ , _b_ , _c_ , _d_ , _e_ , _f_ of a conic in standard form: \\(a\cdot x^2 + b\cdot y^2 + c + d\cdot x\cdot y + e\cdot x + f\cdot y = 0\\)

__ |  For a line in implicit form _l: ax + by + c = 0_ it is possible to obtain the coefficients using the syntax _x_(_l_), _y_(_l_), _z_(_l_).  
---|---  
  
Given line `l: 3x + 2y - 2 = 0`:

  * `x(l)` returns 3

  * `y(l)` returns 2

  * `z(l)` returns -2




## CAS Syntax

Coefficients( <Polynomial> )
    

Yields the list of all coefficients of the polynomial in the main variable.

`Coefficients(x^3 - 3 x^2 + 3 x)` yields _{1, -3, 3, 0}_.

Coefficients( <Polynomial>, <Variable> )
    

Yields the list of all coefficients of the polynomial in the given variable.

  * `Coefficients(a^3 - 3 a^2 + 3 a, a)` yields _{1, -3, 3, 0}_.

  * `Coefficients(a^3 - 3 a^2 + 3 a, x)` yields {_a_ ³ - 3 _a_ ² + 3 _a_}.




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
