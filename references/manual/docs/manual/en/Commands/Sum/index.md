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
  * [Sum Command](./)



English

[Česky](../../../cs/commands/Suma/) [Deutsch](../../../de/commands/Summe/) [English](./) [Español](../../../es/commands/Suma/) [Français](../../../fr/commands/Somme/) [Magyar](../../../hu/commands/Összeg/) [Italiano](../../../it/commands/Somma/) [日本語](../../../ja/commands/Sum/) [Nederlands](../../../nl/commands/Som/) [Język polski](../../../pl/commands/SumaElementów/) [Türkçe](../../../tr/commands/Toplam/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Sum.adoc)

# Sum Command

Sum( <List> )
    

Calculates the sum of all the elements in the list.

  * `Sum({1, 2, 3})` yields the number _a = 6_.

  * `Sum({x^2, x^3})` yields _f(x) = x 2 \+ x3_.

  * `Sum(Sequence(i, i, 1, 100))` yields the number _a = 5050_.

  * `Sum({(1, 2), (2, 3)})` yields the point _A = (3, 5)_.

  * `Sum({"a", "b", "c"})` yields the text _"abc"_.




Sum( <List>, <Number of Elements> )
    

Calculates the sum of the first _n_ elements in the list.

`Sum({1, 2, 3, 4, 5, 6}, 4)` yields the number _a = 10_.

Sum( <List>, <List of Frequencies> )
    

Returns the sum of the given list of values, considering the related frequencies.

`Sum({1, 2, 3, 4, 5}, {3, 2, 4, 4, 1})` yields _a = 40_.

__ | 

  * This command works for numbers, points, vectors, text, and functions.
  * Lists must contain objects of the same type.

  
---|---  
  
## CAS Syntax

The following command works only in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/).

Sum( <Expression>, <Variable>, <Start Value>, <End Value> )
    

Computes the sum \\(\sum_{t=Start Value}^{End Value}f(t)\\). End value can also be infinity.

  * `Sum(n^2, n, 1, 3)` yields _14_.

  * `Sum(r^k, k, 0, n)` yields _\\(\frac{r^{n+1} }{r - 1} - \frac{1}{r - 1}\\)_.

  * `Sum((1/3)^n, n, 0, Infinity)` yields _\\(\frac{3}{2}\\)_.




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
