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
  * [Normal Command](./)



English

[Česky](../../../cs/commands/NormalniRozdeleni/) [Deutsch](../../../de/commands/Normal/) [English](./) [Español](../../../es/commands/Normal/) [Français](../../../fr/commands/Normale/) [Magyar](../../../hu/commands/NormálisEloszlás/) [Italiano](../../../it/commands/Normale/) [日本語](../../../ja/commands/Normal/) [Nederlands](../../../nl/commands/Normaal/) [Język polski](../../../pl/commands/RozkładNormalny/) [Türkçe](../../../tr/commands/Normal/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Normal.adoc)

# Normal Command

Normal( <Mean>, <Standard Deviation>, <Variable Value> )
    

Evaluates the function \\(\Phi \left(\frac{x- \mu}{\sigma} \right) \\) at _variable value v_ , where _Φ_ is the cumulative distribution function of _N(0,1)_ with given _mean μ_ and _standard deviation σ_.

`Normal(2, 0.5, 1)` yields _0.02_ in the ![16px Menu view algebra.svg](../../_images/16px-Menu_view_algebra.svg.png) [Algebra View](../../Algebra_View/) and \\(\frac{erf(-\sqrt{2})+1}{2}\\) in the ![16px Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/).

__ |  This syntax returns the probability at a given value, that is the area under the normal distribution curve to the left of the given _x_ -coordinate.  
---|---  
  
Normal( <Mean>, <Standard Deviation>, <Variable Value>, <Boolean Cumulative> )
    

If _Cumulative = true_ , evaluates the cumulative distribution function of a [normal distribution](https://en.wikipedia.org/wiki/Normal_distribution) with given _mean_ and _standard deviation_ at the given _variable value_ , otherwise it evaluates the probability density function of the distribution at _variable value_.

Normal( <Mean>, <Standard Deviation>, <Variable Value u> , <Variable Value v>)
    

Computes the probability of a normal random variable in the interval [_u_ , _v_], given the mean and the standard deviation. In other words, the syntax `Normal(_m_ , _s_ , _u_ , _v_)` is equivalent to `Normal(_m_ , _s_ , _v_ , true) - Normal(_m_ , _s_ , _u_ , true)`

Normal( <Mean>, <Standard Deviation>, x, <Boolean Cumulative> )
    

If _Cumulative = true_ , creates the cumulative density function (cdf) of a normal distribution with given _mean_ and _standard deviation_ , otherwise it creates the probability density function (pdf) of the distribution.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
