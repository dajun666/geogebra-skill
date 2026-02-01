[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Manual](../)

  *     * Commands
      * [3D Commands](../commands/3D_Commands/)
      * [Algebra Commands](../commands/Algebra_Commands/)
      * [Chart Commands](../commands/Chart_Commands/)
      * [Conic Commands](../commands/Conic_Commands/)
      * [Discrete Math Commands](../commands/Discrete_Math_Commands/)
      * [Function Commands](../commands/Functions_and_Calculus_Commands/)
      * [Geometry Commands](../commands/Geometry_Commands/)
      * [GeoGebra Commands](../commands/GeoGebra_Commands/)
      * [List Commands](../commands/List_Commands/)
      * [Logic Commands](../commands/Logic_Commands/)
      * [Optimization Commands](../commands/Optimization_Commands/)
      * [Probability Commands](../commands/Probability_Commands/)
      * [Scripting Commands](../commands/Scripting_Commands/)
      * [Spreadsheet Commands](../commands/Spreadsheet_Commands/)
      * [Statistics Commands](../commands/Statistics_Commands/)
      * [Financial Commands](../commands/Financial_Commands/)
      * [Text Commands](../commands/Text_Commands/)
      * [Transformation Commands](../commands/Transformation_Commands/)
      * [Vector and Matrix Commands](../commands/Vector_and_Matrix_Commands/)
      * [CAS Specific Commands](../commands/CAS_Specific_Commands/)
    * Tools
      * [Movement Tools](../tools/Movement_Tools/)
      * [Point Tools](../tools/Point_Tools/)
      * [Line Tools](../tools/Line_Tools/)
      * [Special Line Tools](../tools/Special_Line_Tools/)
      * [Polygon Tools](../tools/Polygon_Tools/)
      * [Circle and Arc Tools](../tools/Circle_and_Arc_Tools/)
      * [Conic Section Tools](../tools/Conic_Section_Tools/)
      * [Measurement Tools](../tools/Measurement_Tools/)
      * [Transformation Tools](../tools/Transformation_Tools/)
      * [Special Object Tools](../tools/Special_Object_Tools/)
      * [Action Object Tools](../tools/Action_Object_Tools/)
      * [General Tools](../tools/General_Tools/)
      * [CAS Tools](../tools/CAS_Tools/)
      * [Spreadsheet Tools](../tools/Spreadsheet_Tools/)
      * [3D Graphics Tools](../tools/3D_Graphics_Tools/)
      * [Custom Tools](../tools/Custom_Tools/)



Manual English

  * [Manual](../../en/)

  * [Reference](../../../reference/en/)




[](../)

  * [Manual](../)
  * [Functions](./)



English

[Česky](../../cs/Funkce/) [Deutsch](../../de/Funktionen/) [English](./) [Español](../../es/Funciones/) [Français](../../fr/Fonctions/) [Magyar](../../hu/Függvények/) [Italiano](../../it/Funzioni/) [日本語](../../ja/関数/) [Nederlands](../../nl/Functies/) [Język polski](../../pl/Funkcje/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Functions.adoc)

# Functions

To enter a function you can use previously defined variables (e.g. numbers, points, vectors) as well as other functions.

  * Function f: `f(x) = 3 x^3 – x^2`

  * Function g: `g(x) = tan(f(x))`

  * Nameless function: `sin(3 x) + tan(x)`




__ |  All available predefined functions (e.g. sin, cos, tan) are described in section [Predefined Functions and Operators](../Predefined_Functions_and_Operators/).  
---|---  
  
In GeoGebra you can also use commands to get for example, the [integral](../commands/Integral/) and [derivative](../commands/Derivative/) of a function. You can use [If Command](../commands/If/) to get conditional functions.

__ |  You can also use the commands f'(x) or f''(x), … in order to get the derivatives of a previously defined function f(x).  
---|---  
  
Define function _f_ as `f(x) = 3 x^3 – x^2`. Then, you can type in `g(x) = cos(f' (x + 2))` in order to get function _g_.

Furthermore, functions can be translated by a vector (see [Translate Command](../commands/Translate/)) and a free function can be moved by using the ![Mode move.svg](../_images/22px-Mode_move.svg.png)[Move Tool](../tools/Move/). Other [Transformation Commands](../commands/Transformation_Commands/) can be also applied to functions, but in most cases the result is not a function but a curve.

## Limit Function to Interval

In order to limit a function to an interval [a, b], you need to use the [Function Command](../commands/Function/) or the [If Command](../commands/If/).

`If[3<=x<=5,x^2]` and `Function[x^2,3,5]` both define a function _x 2_ restricted to interval [3,5]

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
