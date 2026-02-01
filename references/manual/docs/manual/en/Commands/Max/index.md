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
  * [Max Command](./)



English

[Česky](../../../cs/commands/Maximum/) [Deutsch](../../../de/commands/Max/) [English](./) [Español](../../../es/commands/Máximo/) [Français](../../../fr/commands/Max/) [Magyar](../../../hu/commands/Maximum/) [Italiano](../../../it/commands/Max/) [日本語](../../../ja/commands/Max/) [Nederlands](../../../nl/commands/Max/) [Język polski](../../../pl/commands/Max/) [Türkçe](../../../tr/commands/EnBüyük/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Max.adoc)

# Max Command

Max( <List> )
    

Returns the maximum of the numbers within the list.

`Max({-2, 12, -23, 17, 15})` yields _17_.

__ |  If the input consists of non-numeric objects, then this command considers the numbers associated with those objects. If you have a list of segments for example, the command _Max( <List> )_ will yield the maximum segment length.  
---|---  
  
Max( <Interval> )
    

Returns the upper bound of the interval.

`Max(2 < x < 3)` yields _3_.

__ |  Open and closed intervals are treated the same.  
---|---  
  
Max( <Number>, <Number> )
    

Returns the maximum of the two given numbers.

`Max(12, 15)` yields _15_.

Max( <Function>, <Start x-Value>, <End x-Value> )
    

Calculates (numerically) the **local** maximum point of the function in the given interval. The function should be continuous and have only one _local_ maximum point in the interval (and no local minimum).

`Max(exp(x)x^2,-3,-1)` creates the point (-2, 0.54134).

__ |  For polynomials you should use the [Extremum Command](../Extremum/).  
---|---  
  
Max(<List of Data>, <List of Frequencies> )
    

Returns the maximum of the list of data with corresponding frequencies.

`Max({1, 2, 3, 4, 5}, {5, 3, 4, 2, 0})` yields 4, the highest number of the list whose frequency is greater than 0.

__ | 

  * If you want the maximum of two functions `f(x)` and `g(x)` then you can define `(f(x) + g(x) + abs(f(x) - g(x)))/2`
  * See also [Extremum Command](../Extremum/), [Min Command](../Min/) and [Function Inspector Tool](../../tools/Function_Inspector/).

  
---|---  
  
## CAS Syntax

Max( <Function>, <Start x-Value>, <End x-Value> )
    

Unlike in the Algebra View, this syntax will give the maximum over the interval, including endpoints

  * `Max(x^2,-1,2)` yields the point _(2,4)_

  * `Max(-x^2,-1,2)` yields the point _(0,0)_




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
