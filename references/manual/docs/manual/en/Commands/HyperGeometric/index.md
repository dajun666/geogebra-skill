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
  * [HyperGeometric Command](./)



English

[Česky](../../../cs/commands/HyperGeometricke/) [Deutsch](../../../de/commands/Hypergeometrisch/) [English](./) [Español](../../../es/commands/Hipergeométrica/) [Français](../../../fr/commands/HyperGéométrique/) [Magyar](../../../hu/commands/HipergeometrikusEloszlás/) [Italiano](../../../it/commands/IperGeometrica/) [日本語](../../../ja/commands/HyperGeometric/) [Nederlands](../../../nl/commands/HyperGeometrisch/) [Język polski](../../../pl/commands/RozkładHiperGeometryczny/) [Türkçe](../../../tr/commands/HiperGeometri/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/HyperGeometric.adoc)

# HyperGeometric Command

HyperGeometric( <Population Size>, <Number of Successes>, <Sample Size>)
    

Returns a [Hypergeometric distribution](https://en.wikipedia.org/wiki/Hypergeometric_distribution) bar graph.

Parameters:

  * _Population size_ : number of balls in an urn

  * _Number of Successes_ : number of white balls in the urn

  * _Sample Size_ : number of balls drawn from the urn




A random sample is repeatedly extracted from an urn, without replacement. `HyperGeometric(100, 50, 5)` generates a bar graph showing the probability distribution of the number of white balls in the sample.

HyperGeometric( <Population Size>, <Number of Successes>, <Sample Size>, <Boolean Cumulative> )
    

When _Cumulative = false_ returns a bar graph of a Hypergeometric distribution, otherwise it returns the graph of a cumulative Hypergeometric distribution function. First three parameters are same as above.

HyperGeometric( <Population Size>, <Number of Successes>, <Sample Size>, <Variable Value>, <Boolean Cumulative> )
    

Let X be a Hypergeometric random variable and v the variable value. The first three parameters are same as above.

  * When _Cumulative = false_ it returns P( X = _v_)

  * When _Cumulative = true_ it returns P( X ≤ _v_)




Assume you select two balls out of ten balls, two of which are white, without putting any back.

  * `HyperGeometric(10, 2, 2, 0, false)` yields \\(\frac{28}{45}\\), the probability of selecting zero white balls,

  * `HyperGeometric(10, 2, 2, 1, false)` yields \\(\frac{16}{45}\\), the probability of selecting one white ball,

  * `HyperGeometric(10, 2, 2, 2, false)` yields \\(\frac{1}{45}\\), the probability of selecting both white balls,

  * `HyperGeometric(10, 2, 2, 3, false)` yields _0_ , the probability of selecting three white balls.

  * `HyperGeometric(10, 2, 2, 0, true)` yields \\(\frac{28}{45}\\), the probability of selecting zero (or less) white balls,

  * `HyperGeometric(10, 2, 2, 1, true)` yields \\(\frac{44}{45}\\), the probability of selecting one or less white balls,

  * `HyperGeometric(10, 2, 2, 2, true)` yields _1_ , the probability of selecting two or less white balls and

  * `HyperGeometric(10, 2, 2, 3, true)` yields _1_ , the probability of selecting three or less white balls.




## CAS Syntax

In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) you can use only the following syntax:

HyperGeometric( <Population Size>, <Number of Successes>, <Sample Size>, <Variable Value>, <Boolean Cumulative> )
    

Let X be a Hypergeometric random variable and v the variable value. The first three parameters are the same as above.

  * When _Cumulative = false_ it returns P( X = _v_)

  * When _Cumulative = true_ it returns P( X ≤ _v_)




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
