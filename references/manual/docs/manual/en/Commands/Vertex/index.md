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
  * [Vertex Command](./)



English

[Česky](../../../cs/commands/Vrchol/) [Deutsch](../../../de/commands/Scheitel/) [English](./) [Español](../../../es/commands/Vértices/) [Français](../../../fr/commands/Sommet/) [Magyar](../../../hu/commands/Csúcspont/) [Italiano](../../../it/commands/Vertice/) [日本語](../../../ja/commands/Vertex/) [Nederlands](../../../nl/commands/Hoekpunt/) [Język polski](../../../pl/commands/Wierzchołek/) [Türkçe](../../../tr/commands/TepeNoktası/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Vertex.adoc)

# Vertex Command

Vertex( <Conic> )
    

Returns (all) vertices of the conic section.

Vertex( <Inequality> )
    

Returns the points of intersection of the borders.

  * `Vertex((x + y < 3) && (x - y > 1))` returns point _A = (2, 1)_.

  * `{Vertex((x + y < 3) ∧ (x - y > 1) && (y > - 2))}` returns _list1 = {(2, 1), (5, -2), (-1, -2)}_.

  * `Vertex((y > x²) ∧ (y < x))` returns two points _A = (0, 0)_ and _B = (1, 1)_.

  * `{Vertex((y > x²) ∧ (y < x))}` returns _list1 = {(0, 0), (1, 1)}_.




Vertex( <Polygon> )
    

Returns (all) vertices of the polygon.

Vertex( <Polygon>, <Index n> )
    

Returns _n_ -th vertex of the polygon.

__ |  To get the vertices of the objects polygon / conic / inequality in a [list](../../Lists/), use `{Vertex(Object)}`.  
---|---  
  
Vertex( <Segment>, <Index> )
    

Returns the start-point (Index = 1) or end-point (Index = 2) of the Segment.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
