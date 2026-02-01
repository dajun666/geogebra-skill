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
  * [Length Command](./)



English

[Česky](../../../cs/commands/Delka/) [Deutsch](../../../de/commands/Länge/) [English](./) [Español](../../../es/commands/Longitud/) [Français](../../../fr/commands/Longueur/) [Magyar](../../../hu/commands/Hossz/) [Italiano](../../../it/commands/Lunghezza/) [日本語](../../../ja/commands/Length/) [Nederlands](../../../nl/commands/Lengte/) [Język polski](../../../pl/commands/Długość/) [Türkçe](../../../tr/commands/Uzunluk/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Length.adoc)

# Length Command

Length( <Object> )
    

Yields the length of the object.

  * `Length( <Vector> )` yields the length of the vector.

  * `Length( <Point> )` yields the length of the position vector of the given point.

  * `Length( <List> )` yields the length of the list, which is the number of elements in the list.

  * `Length( <Text> )` yields the number of characters in the text.

  * `Length( <Locus> )` returns the number of points that the given locus is made up of. Use [Perimeter](../Perimeter/)(Locus) to get the length of the locus itself. For details see the article about [First Command](../First/).

  * `Length( <Arc> )` returns the _arc length_ (i.e. just the length of the curved section) of an arc or sector.




Length( <Function>, <Start x-Value>, <End x-Value> )
    

Yields the length of the function graph in the given interval.

`Length(2x, 0, 1)` returns _2.236067977_ , about \\(\sqrt{5}\\).

Length( <Function>, <Start Point>, <End Point> )
    

Yields the length of the function graph between the two points.

__ |  If the given points do not lie on the function graph, their x‐coordinates are used to determine the interval.  
---|---  
  
Length( <Curve>, <Start t-Value>, <End t-Value> )
    

Yields the length of the curve between the two values **of the parameter**.

Length( <Curve>, <Start Point>, <End Point> )
    

Yields the length of the curve between the two points that lie on the curve.

## CAS Syntax

Length( <Function>, <Start x-Value>, <End x-Value> )
    

Calculates the length of a function graph between the two points.

`Length(2 x, 0, 1)` yields \\(\sqrt{5}\\).

Length( <Function>, <Variable>, <Start x-Value>, <End x-Value> )
    

Calculates the length of a function graph from _Start x-value_ to _End x-value_.

`Length(2 a, a, 0, 1)` yields \\(\sqrt{5}\\).

__ |  See also ![Mode distance.svg](../../_images/22px-Mode_distance.svg.png) [Distance or Length](../../tools/Distance_or_Length/) tool.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
