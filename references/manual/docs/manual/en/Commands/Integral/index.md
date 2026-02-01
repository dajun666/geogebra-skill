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
  * [Integral Command](./)



English

[Česky](../../../cs/commands/Integral/) [Deutsch](../../../de/commands/Integral/) [English](./) [Español](../../../es/commands/Integral/) [Français](../../../fr/commands/Intégrale/) [Magyar](../../../hu/commands/Integrál/) [Italiano](../../../it/commands/Integrale/) [日本語](../../../ja/commands/Integral/) [Nederlands](../../../nl/commands/Integraal/) [Język polski](../../../pl/commands/Całka/) [Türkçe](../../../tr/commands/İntegral/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Integral.adoc)

# Integral Command

Integral( <Function> )
    

Gives the indefinite integral with respect to the main variable.

`Integral(x³)` gives _\\(\frac{1}{4}x^4\\)_ .

Integral( <Function>, <Variable> )
    

Gives the partial integral with respect to the given variable.

`Integral(x³+3x y, x)` gives _\\(\frac{1}{4}x^4+\frac{3}{2}x^2 y\\)_ .

Integral( <Function>, <Start x-Value>, <End x-Value> )
    

Gives the definite integral over the interval _[Start x-Value , End x-Value]_ with respect to the main variable.

`Integral(x³, 1, 2)` yields 3.75.

__ |  This command also shades the area between the function graph of _f_ and the _x_ -axis.  
---|---  
  
Integral( <Function>, <Start x-Value>, <End x-Value>, <Boolean Evaluate> )
    

Gives the definite integral of the function over the interval _[Start x-Value , End x-Value]_ with respect to the main variable and shades the related area if _Evaluate_ is _true_. In case _Evaluate_ is _false_ the related area is shaded but the integral value is not calculated.

## CAS Syntax

In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) undefined variables are allowed as input as well.

`Integral(cos(a t), t)` yields \\(\frac{sin(a t)}{a} + c_1\\).

Integral( <Function>, <Variable>, <Start Value>, <End Value> )
    

Gives the definite integral over the interval [_Start Value_ , _End Value_] of the given variable.

`Integral(cos(t), t, a, b)` yields \\(- sin(a) + sin(b)\\).

__ | 

  * The answer isn't guaranteed to be continuous, eg `Integral(floor(x))`, that is the integral of the function ⌊x⌋ - in that case you can define your own function to use eg `F(x)=(floor(x)² - floor(x))/2 + x floor(x) - floor(x)²`, i.e. the function \\(\frac{⌊x⌋² - ⌊x⌋}{2} + x \cdot⌊x⌋ - ⌊x⌋²\\)
  * in some versions of GeoGebra, a numerical algorithm is used so integrating up to an asypmtote or similar eg `Integral(ln(x), 0, 1)` won't work. In this case try `Integral(ln(x), 0, 1, false)`

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
