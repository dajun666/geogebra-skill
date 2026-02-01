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
  * [ContinuedFraction Command](./)



English

[Česky](../../../cs/commands/RetezovyZlomek/) [Deutsch](../../../de/commands/Kettenbruch/) [English](./) [Español](../../../es/commands/FracciónContinua/) [Français](../../../fr/commands/FractionContinue/) [Magyar](../../../hu/commands/LáncTört/) [Italiano](../../../it/commands/FrazioneContinua/) [日本語](../../../ja/commands/ContinuedFraction/) [Nederlands](../../../nl/commands/Kettingbreuk/) [Język polski](../../../pl/commands/UłamekŁańcuchowy/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/ContinuedFraction.adoc)

# ContinuedFraction Command

ContinuedFraction( <Number> )
    

Creates the [continued fraction](https://en.wikipedia.org/wiki/Continued_fraction) approximating a given number. The result is a LaTeX [text object](../../Texts/). The fraction is computed numerically within precision 10-8.

`ContinuedFraction(5.45)` gives _\\(5 + \frac{1}{ 2+ \frac{1}{4+ \frac{1}{ 1+ \frac{1}{ 1 } } } }\\)_

ContinuedFraction( <Number>, <Level> )
    

Creates the continued fraction approximating the given number. The number of quotients is less than or equal to _Level_ , but never exceeding the number of quotients needed to achieve the numerical precision of 10-8.

`ContinuedFraction(5.45, 3)` gives _\\(5 + \frac{1}{ 2+ \frac{1}{4+ ... } }\\)_

ContinuedFraction( <Number>, <Level> (optional), <Boolean Shorthand> )
    

Creates the continued fraction approximating the given number. If the parameter _Level_ is specified, the number of quotients is less than or equal to _Level_ , but never exceeding the number of quotients needed to achieve the numerical precision of 10-8. When _Shorthand_ is _true_ , the LaTeX text uses a shorter syntax, and contains a list of the integer parts of the continued fraction.

  * `ContinuedFraction(5.45, true)` gives [_5; 2, 4, 1, 1_]

  * `ContinuedFraction(5.45, 3, true)` gives [_5; 2, 4, …​_]




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
