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
  * [Min Command](./)



English

[Česky](../../../cs/commands/Minimum/) [Deutsch](../../../de/commands/Min/) [English](./) [Español](../../../es/commands/Mínimo/) [Français](../../../fr/commands/Min/) [Magyar](../../../hu/commands/Minimum/) [Italiano](../../../it/commands/Min/) [日本語](../../../ja/commands/Min/) [Nederlands](../../../nl/commands/Min/) [Język polski](../../../pl/commands/Min/) [Türkçe](../../../tr/commands/EnKüçük/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Min.adoc)

# Min Command

Min( <List> )
    

Returns the minimum of the numbers within the list.

`Min({-2, 12, -23, 17, 15})` yields _-23_.

__ |  If the input consists of non-numeric objects, then this command considers the numbers associated with those objects. If you have a list of segments for example, the command Min( <List> ) will yield the minimum segment length.  
---|---  
  
Min( <Interval> )
    

Returns the lower bound of the interval.

`Min(2 < x < 3)` yields _2_ .

__ |  Open and closed intervals are not distinguished.  
---|---  
  
Min( <Number>, <Number> )
    

Returns the minimum of the two given numbers.

`Min(12, 15)` yields _12_.

Min( <Function>, <Start x-Value>, <End x-Value> )
    

Calculates (numerically) the **local** minimum point for function in the given interval. Function should be continuous and have only one _local_ minimum point in the interval (and no local maximum).

`Min(exp(x) x^3,-4,-2)` creates the point (-3, -1.34425) .

__ |  For polynomials you should use the [Extremum Command](../Extremum/).  
---|---  
  
Min( <List of Data>, <List of Frequencies> )
    

Returns the minimum of the list of data with corresponding frequencies.

`Min({1, 2, 3, 4, 5}, {0, 3, 4, 2, 3})` yields 2, the lowest number of the first list whose frequency is greater than 0.

__ | 

  * If you want the minimum of two functions `f(x)` and `g(x)` then you can define `(f(x) + g(x) - abs(f(x) - g(x)))/2`
  * See also [Max Command](../Max/), [Extremum Command](../Extremum/) and [Function Inspector Tool](../../tools/Function_Inspector/).

  
---|---  
  
## CAS Syntax

Min( <Function>, <Start x-Value>, <End x-Value> )
    

Unlike in the Algebra View, this syntax will give the minimum over the interval, including endpoints

  * `Min(x^2,-1,2)` yields the point _(0,0)_

  * `Min(-x^2,-1,2)` yields the point _(2,-4)_




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
