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
  * [Cauchy Command](./)



English

[Česky](../../../cs/commands/Cauchy/) [Deutsch](../../../de/commands/Cauchy/) [English](./) [Español](../../../es/commands/Cauchy/) [Français](../../../fr/commands/Cauchy/) [Magyar](../../../hu/commands/CauchyEloszlás/) [Italiano](../../../it/commands/Cauchy/) [日本語](../../../ja/commands/Cauchy/) [Nederlands](../../../nl/commands/Cauchy/) [Język polski](../../../pl/commands/RozkładCauchy/) [Türkçe](../../../tr/commands/Cauchy/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Cauchy.adoc)

# Cauchy Command

Cauchy( <Median>, <Scale>, <Variable value> )
    

Calculates the value of the cumulative density function (cdf) at the given _variable value v_ of a [Cauchy distribution](https://en.wikipedia.org/wiki/Cauchy_distribution), that is the probability _P(X≤v)_ where _X_ is a random variable of a Cauchy distribution of given parameters _median_ and _scale_.

`Cauchy(1, 2, 3)` yields _0.75_ in the ![Menu view algebra.svg](../../_images/16px-Menu_view_algebra.svg.png) [Algebra View](../../Algebra_View/) and _\\(\frac{3}{4}\\)_ in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/).

__ |  This syntax returns the probability for a given value, that is the area under the Cauchy distribution curve to the left of the given _x_ -coordinate.  
---|---  
  
Cauchy( <Median>, <Scale>, <Variable value>, <Boolean Cumulative>)
    

If _Cumulative_ is _true_ , calculates the value of a cumulative distribution function of a Cauchy distribution at _variable value_ , otherwise it calculates the value of the probability density function (pdf) at _variable value_ of the given Cauchy distribution of parameters _median_ and _scale_.

Cauchy( <Median>, <Scale>, x, <Boolean Cumulative>)
    

If _Cumulative_ is _true_ , creates the cumulative distribution function of a Cauchy distribution, otherwise creates the probability density function of the given Cauchy distribution of parameters _median_ and _scale_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
