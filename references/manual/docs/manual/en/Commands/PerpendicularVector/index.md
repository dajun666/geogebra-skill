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
  * [PerpendicularVector Command](./)



English

[Česky](../../../cs/commands/NormalovyVektor/) [Deutsch](../../../de/commands/Normalvektor/) [English](./) [Español](../../../es/commands/VectorNormal/) [Français](../../../fr/commands/VecteurOrthogonal/) [Magyar](../../../hu/commands/NormálVektor/) [Italiano](../../../it/commands/VettorePerpendicolare/) [日本語](../../../ja/commands/PerpendicularVector/) [Nederlands](../../../nl/commands/Normaalvector/) [Język polski](../../../pl/commands/WektorProstopadły/) [Türkçe](../../../tr/commands/DikVektör/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/PerpendicularVector.adoc)

# PerpendicularVector Command

PerpendicularVector( <Line> )
    

Returns one of the perpendicular vector to the line.

Let `Line((1, 4), (5, -3))` be the line _j_. `PerpendicularVector(j)` yields vector _u=(7, 4)_.

__ |  The components of the perpendicular vector to a line of equation _ax + by = c_ are _(a, b)_.  
---|---  
  
PerpendicularVector( <Segment> )
    

Returns one of the perpendicular vector to the segment, having the same length.

Let `Segment((3, 2), (14, 5))` be the segment _k_. `PerpendicularVector(k)` yields vector _u=(-3, 11)_.

PerpendicularVector( <Vector> )
    

Returns one of the perpendicular vector to the given vector.

Let `Vector((-12, 8))` be the vector _u_. `PerpendicularVector(u)` yields vector _v=(-8, -12)_.

__ |  If a point is specified in the definition of the line, segment, or vector, the perpendicular vector will originate from that point. Otherwise, the origin will be at (0, 0).  
---|---  
  
  * If point A is _(1, 4)_ and point B is _(5, -3)_ , let `Line(A, B)` be the line _i_ ,`PerpendicularVector(i)` will have its origin at A.

  * Let `Line((1, 4), (5, -3))` be the line _j_. `PerpendicularVector(j)` will have its origin at (0, 0).




__ |  In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) undefined variables are allowed as well.  
---|---  
  
`PerpendicularVector((a, b))` yields the vector _{-b, a}_.

PerpendicularVector( <Plane> )
    

Creates a vector orthogonal to the plane, with starting point at (0,0,0).

`PerpendicularVector(xOyPlane)` yields the perpendicular vector _u=(0, 0, 1)_ to the xOy plane.

__ |  See also [UnitPerpendicularVector Command](../UnitPerpendicularVector/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
