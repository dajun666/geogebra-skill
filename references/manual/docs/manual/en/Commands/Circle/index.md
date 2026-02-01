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
  * [Circle Command](./)



English

[Česky](../../../cs/commands/Kruznice/) [Deutsch](../../../de/commands/Kreis/) [English](./) [Español](../../../es/commands/Circunferencia/) [Français](../../../fr/commands/Cercle/) [Magyar](../../../hu/commands/Kör/) [Italiano](../../../it/commands/Circonferenza/) [日本語](../../../ja/commands/Circle/) [Nederlands](../../../nl/commands/Cirkel/) [Język polski](../../../pl/commands/Okrąg/) [Türkçe](../../../tr/commands/Çember/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Circle.adoc)

# Circle Command

Circle( <Point>, <Radius Number> )
    

Yields a circle with given center and radius.

Circle( <Point>, <Segment> )
    

Yields a circle with given center and radius equal to the length of the given segment.

Circle( <Point>, <Point> )
    

Yields a circle with given center through a given point.

Circle( <Point>, <Point>, <Point> )
    

Yields a circle through the three given points (if they do not lie on the same line).

__ |  See also ![Mode compasses.svg](../../_images/20px-Mode_compasses.svg.png) [Compass](../../tools/Compass/), ![Mode circle2.svg](../../_images/20px-Mode_circle2.svg.png) [Circle with Center through Point](../../tools/Circle_with_Center_through_Point/), ![Mode circlepointradius.svg](../../_images/20px-Mode_circlepointradius.svg.png) [Circle with Center and Radius](../../tools/Circle_with_Center_and_Radius/), and ![Mode circle3.svg](../../_images/20px-Mode_circle3.svg.png) [Circle through 3 Points](../../tools/Circle_through_3_Points/) tools.  
---|---  
  
Circle( <Line>, <Point> )
    

Creates a circle with line as axis and through the point.

Circle( <Point>, <Radius>, <Direction> )
    

Creates a circle with center, radius, and axis parallel to direction, which can be a line, vector or plane.

Circle( <Point>, <Point>, <Direction> )
    

Creates a circle with center, through a point, and axis parallel to direction.

__ |  In order to avoid the ambiguity line/plane of notations in 2D and 3D, don't use equations like `x = 0` or `y = 0` for the _Direction_. For example, you want the _Direction_ to be the plane `x = 0`, use an expression like `x + 0y + 0z = 0` instead.  
---|---  
  
__ |  See also [![Mode circleaxispoint.svg](../../_images/24px-Mode_circleaxispoint.svg.png)](../../tools/Circle_with_Axis_through_Point/) [Circle with Axis through Point](../../tools/Circle_with_Axis_through_Point/) and [![Mode circlepointradiusdirection.svg](../../_images/24px-Mode_circlepointradiusdirection.svg.png)](../../tools/Circle_with_Center_Radius_and_Direction/) [Circle with Center, Radius and Direction](../../tools/Circle_with_Center_Radius_and_Direction/) tools.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
