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
  * [Derivative Command](./)



English

[Česky](../../../cs/commands/Derivace/) [Deutsch](../../../de/commands/Ableitung/) [English](./) [Español](../../../es/commands/Derivada/) [Français](../../../fr/commands/Dérivée/) [Magyar](../../../hu/commands/Derivált/) [Italiano](../../../it/commands/Derivata/) [日本語](../../../ja/commands/Derivative/) [Nederlands](../../../nl/commands/Afgeleide/) [Język polski](../../../pl/commands/Pochodna/) [Türkçe](../../../tr/commands/Türev/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Derivative.adoc)

# Derivative Command

Derivative( <Function> )
    

Returns the derivative of the function with respect to the main variable.

`Derivative(x^3 + x^2 + x)` yields _3x² + 2x + 1_.

Derivative( <Function>, <Number> )
    

Returns the _n_ th derivative of the function with respect to the main variable, whereupon _n_ equals <Number>.

`Derivative(x^3 + x^2 + x, 2)` yields _6x + 2_.

Derivative( <Function>, <Variable> )
    

Returns the partial derivative of the function with respect to the given variable.

`Derivative(x^3 y^2 + y^2 + xy, y)` yields _2x³y + x + 2y_.

Derivative( <Function>, <Variable>, <Number> )
    

Returns the _n_ th partial derivative of the function with respect to the given variable, whereupon _n_ equals <Number>.

`Derivative(x^3 + 3x y, x, 2)` yields _6x_.

Derivative( <Curve> )
    

Returns the derivative of the curve.

`Derivative(Curve(cos(t), t sin(t), t, 0, π))` yields curve _x = -sin(t), y = sin(t) + t cos(t)_.

__ |  This only works for parametric curves.  
---|---  
  
Derivative( <Curve>, <Number> )
    

Returns the _n_ th derivative of the curve, whereupon _n_ equals <Number>.

`Derivative(Curve(cos(t), t sin(t), t, 0, π), 2)` yields curve _x = -cos(t), y = 2cos(t) - t sin(t)_.

__ |  This only works for parametric curves.  
---|---  
  
__ |  You can use `f'(x)` instead of `Derivative(f)`, or `f''(x)` instead of `Derivative(f, 2)`, and so on.  
---|---  
  
## CAS Syntax

Derivative( <Expression> )
    

Returns derivative of an expression with respect to the main variable.

`Derivative(x^2)` yields _2x_.

Derivative( <Expression>, <Variable> )
    

Returns derivative of an expression with respect to the given variable.

`Derivative(a x^3, a)` yields _x³_.

Derivative( <Expression>, <Variable>, <Number> )
    

Returns the _n_ th derivative of an expression with respect to the given variable, whereupon _n_ equals <Number>.

  * `Derivative(y x^3, x, 2)` yields _6xy_.

  * `Derivative(x³ + 3x y, x, 2)` yields _6x_.




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
