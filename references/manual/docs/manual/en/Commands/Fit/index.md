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
  * [Fit Command](./)



English

[Česky](../../../cs/commands/RegreseFunkce/) [Deutsch](../../../de/commands/Trend/) [English](./) [Español](../../../es/commands/Ajusta/) [Français](../../../fr/commands/Ajustement/) [Magyar](../../../hu/commands/Görbeillesztés/) [Italiano](../../../it/commands/Regressione/) [日本語](../../../ja/commands/Fit/) [Nederlands](../../../nl/commands/PassendeKromme/) [Język polski](../../../pl/commands/Regresja/) [Türkçe](../../../tr/commands/Yaklaştır/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Fit.adoc)

# Fit Command

Fit( <List of Points>, <List of Functions> )
    

Returns a linear combination of the _functions_ that best fit the _points_ in the list.

  * `Fit({(-2, 3), (0, 1), (2, 1), (2, 3)}, {x^2, x})` yields _0.625 x^2 - 0.25x_.

  * Let _L = {A, B, C, …​}_, _f(x) = 1_ , _g(x) = x_ , _h(x) = e^x_ , _F = {f, g, h}_. `Fit(L, F)` calculates a function of the form _a + b x + c e^x_ that fits the points in the list.




Fit( <List of points>, <Function> )
    

Returns a function that fits the _points_ in the list with minimum squared error with respect to the specified model. The given model _function_ must depend on one or more sliders, that are taken as start values of parameters to be optimized. The non-linear iteration might not converge, but adjusting the sliders to a better starting point might help.

Let _a_ be slider with interval from _-5_ to _5_ and increment 1. `Fit({(-2, 3), (0, 1), (2, 1), (2, 3)}, a + x^2)` yields _-1 + x^2_.

__ | 

  * See also [FitExp](../FitExp/), [FitGrowth](../FitGrowth/), [FitLine](../FitLine/), [FitLineX](../FitLineX/), [FitLog](../FitLog/), [FitLogistic](../FitLogistic/), [FitPoly](../FitPoly/), [FitPow](../FitPow/) and [FitSin](../FitSin/)
  * If you work with big/small numbers, you should consider normalizing them for a more accurate result, see [Normalize Command](../Normalize/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
