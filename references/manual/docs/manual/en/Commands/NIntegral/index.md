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
  * [NIntegral Command](./)



English

[Česky](../../../cs/commands/NIntegral/) [Deutsch](../../../de/commands/NIntegral/) [English](./) [Español](../../../es/commands/IntegralN/) [Français](../../../fr/commands/NIntégrale/) [Magyar](../../../hu/commands/HatározottIntegrál/) [Italiano](../../../it/commands/IntegraleN/) [日本語](../../../ja/commands/NIntegral/) [Nederlands](../../../nl/commands/Numerieke_Integraal/) [Język polski](../../../pl/commands/NCałka/) [Türkçe](../../../tr/commands/Sİntegral/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/NIntegral.adoc)

# NIntegral Command

NIntegral( <Function> )
    

Plots the graph of the indefinite integral \\(y=F(x)+c\\) of the given function, with constant of integration _c_ = 0. The equation of the primitive is not shown in _Algebra View_ , because it is computed numerically.

NIntegral( <Function>, <Start x-Value>, <End x-Value> )
    

Computes (numerically) and plots the definite integral \\(\int_a^bf(x)\mathrm{d}x\\) of the given function _f_ , from _a_ (_Start x-Value_) to _b_ (_End x-Value_).

`NIntegral(ℯ^(-x^2), 0, 1)` yields _0.75_.

NIntegral( <Function>, <Start x-Value>, <Start y-Value>, <End x-Value> )
    

Computes (numerically) the indefinite integral of the given function, and plots the graph of that function through (_Start x-Value_ , _Start y-Value_), with end point at (_End x-Value_).

`NIntegral(sin(x)/x, π, 1, 2π)` plots the graph of the indefinite integral \\(y=F(x)+c\\) of the given function in the interval [π, 2π]. The value of \\(c\\) is defined by the initial condition (start x-Value, start y-Value)=(π, 1).

__ |  **![Note](../../_images/18px-Bulbgraph.png)Hint:** In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) the following syntax can also be used:

NIntegral( <Function>, <Variable>, <Start Value>, <End Value> )
     Computes (numerically) the definite integral \\(\int_a^bf(t)\mathrm{d}x\\) of the given function _f_ , from _a_ (_Start value_) to _b_ (_End value_), with respect to the given variable.  
---|---  
  
`NIntegral(ℯ^(-a^2), a, 0, 1)` yields _0.75_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
