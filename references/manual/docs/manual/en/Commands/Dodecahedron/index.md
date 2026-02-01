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
  * [Dodecahedron Command](./)



English

[Česky](../../../cs/commands/Dvanactisten/) [Deutsch](../../../de/commands/Dodekaeder/) [English](./) [Español](../../../es/commands/Dodecaedro/) [Français](../../../fr/commands/Dodécaèdre/) [Magyar](../../../hu/commands/Dodekaéder/) [Italiano](../../../it/commands/Dodecaedro/) [日本語](../../../ja/commands/Dodecahedron/) [Nederlands](../../../nl/commands/Twaalfvlak/) [Język polski](../../../pl/commands/Dwunastościan/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Dodecahedron.adoc)

# Dodecahedron Command

Dodecahedron( <Regular pentagon> )
    

Creates a dodecahedron having the given regular pentagon as base.

Dodecahedron( <Point>, <Point>, <Direction> )
    

Creates a dodecahedron having the segment between two points as an edge. The other vertices are univocally determined by the given direction, that needs to be:

  * a vector, a segment, a line, a ray **orthogonal** to the segment, or

  * a polygon, a plane **parallel** to the segment.

The created dodecahedron will have:

  * a face with the segment as an edge in a plane orthogonal to the given vector/segment/line/ray, or

  * a face with the segment as an edge in a plane parallel to the polygon/plane.




Dodecahedron( <Point>, <Point>, <Point>)
    

Creates a dodecahedron with three (adjacent) points of the first face. The points have to start a regular pentagon for the dodecahedron to be defined.

Dodecahedron( <Point>, <Point>)
    

Creates a dodecahedron with two (adjacent) points of the first face, and the third point automatically created on a circle, so that the dodecahedron can rotate around its first edge.

__ |  `Dodecahedron(A, B)` is a shortcut for `Dodecahedron(A, B, C)` with `C = Point(Circle(((1 - sqrt(5)) A + (3 + sqrt(5)) B) / 4, Distance(A, B) sqrt(10 + 2sqrt(5)) / 4, Segment(A, B)))`.  
---|---  
  
__ |  See also [Cube](../Cube/), [Tetrahedron](../Tetrahedron/), [Icosahedron](../Icosahedron/), [Octahedron](../Octahedron/) commands.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
