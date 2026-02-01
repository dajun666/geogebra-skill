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
  * [IntersectPath Command](./)



English

[Česky](../../../cs/commands/PrunikovaCara/) [Deutsch](../../../de/commands/SchneideBahnkurven/) [English](./) [Español](../../../es/commands/IntersecaRecorridos/) [Français](../../../fr/commands/IntersectionChemins/) [Magyar](../../../hu/commands/UtakMetszete/) [Italiano](../../../it/commands/IntersezioneCammini/) [日本語](../../../ja/commands/IntersectPath/) [Nederlands](../../../nl/commands/SnijpuntenPaden/) [Język polski](../../../pl/commands/PrzecięcieŚcieżek/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/IntersectPath.adoc)

# IntersectPath Command

IntersectPath( <Line>, <Polygon> )
    

Creates the intersection path between line and polygon.

`IntersectPath(a, triangle)` creates a segment between the first and second intersection point of line _a_ and polygon _triangle_.

IntersectPath( <Polygon>, <Polygon> )
    

Creates the intersection polygon between two given polygons.

`IntersectPath(quadrilateral, triangle)` creates a new polygon as intersection of the two given polygons.

__ |  The new polygon can either be a quadrilateral, a pentagon or a hexagon. This depends on the position of the vertices of the given polygons.  
---|---  
  
IntersectPath( <Plane>, <Polygon> )
    

Creates the intersection path between plane and polygon.

`IntersectPath(a, triangle)` creates a segment between the first and second intersection point of plane _a_ and polygon _triangle_ in the plane of the polygon.

IntersectPath( <Plane>, <Quadric> )
    

Creates the intersection path between plane and quadric.

`IntersectPath(a, sphere)` creates a circle as intersection between plane _a_ and quadric _sphere_.

__ |  See also [Intersect](../Intersect/) and [IntersectConic](../IntersectConic/) commands.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
