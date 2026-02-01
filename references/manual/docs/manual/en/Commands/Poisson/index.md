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
  * [Poisson Command](./)



English

[Česky](../../../cs/commands/Poisson/) [Deutsch](../../../de/commands/Poisson/) [English](./) [Español](../../../es/commands/Poisson/) [Français](../../../fr/commands/Poisson/) [Magyar](../../../hu/commands/PoissonEloszlás/) [Italiano](../../../it/commands/Poisson/) [日本語](../../../ja/commands/Poisson/) [Nederlands](../../../nl/commands/Poisson/) [Język polski](../../../pl/commands/RozkładPoissona/) [Türkçe](../../../tr/commands/Poisson/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Poisson.adoc)

# Poisson Command

Poisson( <Mean> )
    

Returns a bar graph of a [Poisson distribution](https://en.wikipedia.org/wiki/Poisson_distribution) with given mean _λ_.

Poisson( <Mean>, <Boolean Cumulative> )
    

Returns a bar graph of a Poisson distribution when _Cumulative = false_. Returns a graph of a cumulative Poisson distribution when _Cumulative = true_. The first parameter is same as above.

Poisson( <Mean>, <Variable Value v>, <Boolean Cumulative> )
    

Let X be a Poisson random variable. Returns P( X = _v_) when _Cumulative_ = false. Returns P( X ≤ _v_) when _Cumulative_ = true. First parameter is same as above.

  * `Poisson(3, 1, true)` yields _0.2_ in the ![Menu view algebra.svg](../../_images/16px-Menu_view_algebra.svg.png) _Algebra View_ and _\\(\frac{4}{e³}\\) in the![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png)_ CAS View _._

  * `Poisson(3, 1, false)` yields _0.15_ in the ![Menu view algebra.svg](../../_images/16px-Menu_view_algebra.svg.png) _Algebra View_ and _\\(\frac{3}{e³}\\)_ in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) _CAS View_.




__ |  A simplified syntax is available to calculate P(_u_ ≤ X ≤ _v_): e.g. `Poisson(1, 1..5)` yields _0.63153_ , that is the same as Poisson(1, {1, 2, 3, 4, 5}).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
