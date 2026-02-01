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
  * [PerpendicularLine Command](./)



English

[Česky](../../../cs/commands/Kolmice/) [Deutsch](../../../de/commands/Senkrechte/) [English](./) [Español](../../../es/commands/Perpendicular/) [Français](../../../fr/commands/Perpendiculaire/) [Magyar](../../../hu/commands/Merőleges/) [Italiano](../../../it/commands/Perpendicolare/) [日本語](../../../ja/commands/PerpendicularLine/) [Nederlands](../../../nl/commands/Loodlijn/) [Język polski](../../../pl/commands/Prostopadła/) [Türkçe](../../../tr/commands/DikDoğru/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/PerpendicularLine.adoc)

# PerpendicularLine Command

PerpendicularLine( <Point>, <Line> )
    

Creates a line through the point perpendicular to the given line.

Let `c: -3x + 4y = -6` be a line and `A = (-2, -3)` a point. `PerpendicularLine(A, c)` yields the line _d_ : -4 _x_ \- 3 _y_ = 17.

__ |  For 3D objects a third argument is added to this command to specify the behavior: if 2D view is active, plane _z=0_ is used as third argument, if 3D view is active, _space_ is used instead. See PerpendicularLine( <Point>, <Line>, <Context> ) further below for details.  
---|---  
  
PerpendicularLine( <Point>, <Segment> )
    

Creates a line through the point perpendicular to the given segment.

Let _c_ be the segment between the two points _A_ = (-3, 3) and _B_ = (0, 1). `PerpendicularLine(A, c)` yields the line _d: -3x + 2y = 15_.

PerpendicularLine( <Point>, <Vector> )
    

Creates a line through the point perpendicular to the given vector.

Let `u = Vector((5, 3), (1, 1))` and `A = (-2, 0)` a point. `PerpendicularLine(A, u)` yields the line _c: 2x \+ y = -4_.

PerpendicularLine( <Point>, <Plane> )
    

Creates a perpendicular line to the plane through the given point.

PerpendicularLine( <Line> , <Line> )
    

Creates a perpendicular line to the given lines through the intersection point of the two lines.

PerpendicularLine( <Point>, <Direction>, <Direction> )
    

Creates a perpendicular line to the given directions (that can be lines or vectors) through the given point.

PerpendicularLine( <Point>, <Line>, <Context> )
    

Creates a perpendicular line to the line through the point and depending on the context.

  * PerpendicularLine( <Point>, <Line>, <Plane> ) creates a perpendicular line to the given line through the point and parallel to the plane.

  * PerpendicularLine( <Point>, <Line>, space ) creates a perpendicular line to the given line through the point. The two lines have an intersection point. This command yields undefined if the point is on the line in 3D.




__ |  See also ![Mode linebisector.svg](../../_images/22px-Mode_linebisector.svg.png) [Perpendicular Line](../../tools/Perpendicular_Line/) tool.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
