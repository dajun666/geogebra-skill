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
  * [Zipf Command](./)



English

[Česky](../../../cs/commands/Zipf/) [Deutsch](../../../de/commands/Zeta/) [English](./) [Español](../../../es/commands/Zipf/) [Français](../../../fr/commands/Zipf/) [Magyar](../../../hu/commands/ZétaEloszlás/) [Italiano](../../../it/commands/Zipf/) [日本語](../../../ja/commands/Zipf/) [Nederlands](../../../nl/commands/Zipf/) [Język polski](../../../pl/commands/RozkładZipfa/) [Türkçe](../../../tr/commands/Zipf/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Zipf.adoc)

# Zipf Command

Zipf( <Number of Elements>, <Exponent> )
    

Returns a bar graph of a [Zipf distribution](https://en.wikipedia.org/wiki/Zipf%27s_law). Parameters: _Number of Elements_ : number of elements whose rank we study _Exponent_ : exponent characterizing the distribution

Zipf( <Number of Elements>, <Exponent> , <Boolean Cumulative> )
    

Returns a bar graph of a _Zipf distribution_ when _Cumulative_ = false. Returns a graph of a cumulative Zipf distribution when _Cumulative_ = true. First two parameters are same as above.

Zipf( <Number of Elements>, <Exponent> , <Variable Value v>, <Boolean Cumulative> )
    

Let X be a Zipf random variable. Returns P( X = _v_) when _Cumulative_ = false. Returns P( X ≤ _v_) when _Cumulative_ = true. First two parameters are same as above.

`Zipf(10, 1 , 5, false)` yields _0.07_ in the ![Menu view algebra.svg](../../_images/16px-Menu_view_algebra.svg.png) _Algebra View_ and _\\(\frac{504}{7381}\\)_ in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) _CAS View_.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
