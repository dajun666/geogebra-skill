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
  * [Weibull Command](./)



English

[Česky](../../../cs/commands/Weibull/) [Deutsch](../../../de/commands/Weibull/) [English](./) [Español](../../../es/commands/Weibull/) [Français](../../../fr/commands/Weibull/) [Magyar](../../../hu/commands/WeibullEloszlás/) [Italiano](../../../it/commands/Weibull/) [日本語](../../../ja/commands/Weibull/) [Nederlands](../../../nl/commands/Weibull/) [Język polski](../../../pl/commands/RozkładWeibulla/) [Türkçe](../../../tr/commands/Weibull/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Weibull.adoc)

# Weibull Command

Weibull( <Shape>, <Scale>, <Variable Value> )
    

Evaluates the cumulative distribution function of a Weibull distribution at _variable value v_ , i.e. calculates the probability _P(X ≤ v)_ where _X_ is a random variable with a Weibull distribution defined by the given parameters _shape_ and _scale_.

  * `Weibull(0.5, 1, 0)` yields _0_.

  * `Weibull(0.5, 1, 1)` yields _\\(1 - \frac{1} { e } \\)._




__ |  This syntax returns the probability at a given value, that is the area under the Weibull distribution curve to the left of the given _x_ -coordinate.  
---|---  
  
Weibull( <Shape>, <Scale>, <Variable Value>, <Boolean Cumulative> )
    

If _Cumulative = true_ , evaluates the cumulative distribution function of a Weibull distribution with given _shape_ and _scale_ at the given _variable value_ , otherwise it evaluates the probability density function of the distribution at _variable value_.

Weibull( <Shape>, <Scale>, x, <Boolean Cumulative> )
    

If _Cumulative = true_ , creates the cumulative density function (cdf) of a Weibull distribution with given _shape_ and _scale_ , otherwise it creates the probability density function (pdf) of the distribution.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
