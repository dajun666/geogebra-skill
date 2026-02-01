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
  * [Pascal Command](./)



English

[Česky](../../../cs/commands/Pascal/) [Deutsch](../../../de/commands/NegativBinomial/) [English](./) [Español](../../../es/commands/Pascal/) [Français](../../../fr/commands/Pascal/) [Magyar](../../../hu/commands/NegatívBinomiálisEloszlás/) [Italiano](../../../it/commands/Pascal/) [日本語](../../../ja/commands/Pascal/) [Nederlands](../../../nl/commands/Pascal/) [Język polski](../../../pl/commands/RozkładPascala/) [Türkçe](../../../tr/commands/Pascal/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Pascal.adoc)

# Pascal Command

Pascal( <n>, <p> )
    

Returns a bar graph of a [Pascal distribution](https://en.wikipedia.org/wiki/Negative_binomial_distribution).

The Pascal distribution models the number of failures before the _n_ th success in repeated mutually independent Bernoulli trials, each with probability of success _p_.

Pascal( <n>, <p>, <Boolean Cumulative> )
    

Returns a bar graph of a Pascal distribution when _Cumulative_ = false. Returns a graph of a cumulative Pascal distribution when _Cumulative_ = true. First two parameters are same as above.

Pascal( <n>, <p>, <Variable Value>, <Boolean Cumulative> )
    

Let X be a Pascal random variable and _v_ the variable value. Returns P( X = _v_) when _Cumulative_ = false. Returns P( X ≤ _v_) when _Cumulative_ = true. First two parameters are same as above.

If the number of independent Bernoulli trials that must be successful is n = 1, the probability of success in one trial is p = \\(\frac{1}{6}\\), then the probability of 2 failures before the success is given by

` Pascal(1, 1/6, 2, false)` which yields _0.12_ in the ![Menu view algebra.svg](../../_images/16px-Menu_view_algebra.svg.png) [Algebra View](../../Algebra_View/) and _25/216_ in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/).

__ |  This command also works in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
