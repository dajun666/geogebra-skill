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
  * [Polygon Command](./)



English

[Česky](../../../cs/commands/Mnohouhelnik/) [Deutsch](../../../de/commands/Vieleck/) [English](./) [Español](../../../es/commands/Polígono/) [Français](../../../fr/commands/Polygone/) [Magyar](../../../hu/commands/Sokszög/) [Italiano](../../../it/commands/Poligono/) [日本語](../../../ja/commands/Polygon/) [Nederlands](../../../nl/commands/Veelhoek/) [Język polski](../../../pl/commands/Wielokąt/) [Türkçe](../../../tr/commands/Çokgen/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Polygon.adoc)

# Polygon Command

Polygon( <Point>, …​, <Point> )
    

Returns a polygon defined by the given points.

`Polygon((1, 1), (3, 0), (3, 2), (0, 4))` yields a quadrilateral.

Polygon( <Point>, <Point>, <Number of Vertices> )
    

Creates a regular polygon with _n_ vertices.

`Polygon((1, 1), (4, 1), 6)` yields a hexagon.

Polygon( <List of Points> )
    

Returns a polygon defined by the points in the list.

`Polygon({(0, 0), (2, 1), (1, 3)})` yields a triangle.

Polygon( <Point>, <Point>, <Number of Vertices n>, <Direction> )
    

Creates a regular polygon with _n_ vertices, and directed by the _direction_ (e.g. a plane to which the polygon will be parallel, if possible).

__ |  See also ![Mode polygon.svg](../../_images/24px-Mode_polygon.svg.png) [Polygon](../../tools/Polygon/) and ![Mode regularpolygon.svg](../../_images/24px-Mode_regularpolygon.svg.png) [Regular Polygon](../../tools/Regular_Polygon/) tools.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
