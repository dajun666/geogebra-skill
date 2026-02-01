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
  * [Angle Command](./)



English

[Česky](../../../cs/commands/Uhel/) [Deutsch](../../../de/commands/Winkel/) [English](./) [Español](../../../es/commands/Ángulo/) [Français](../../../fr/commands/Angle/) [Magyar](../../../hu/commands/Szög/) [Italiano](../../../it/commands/Angolo/) [日本語](../../../ja/commands/Angle/) [Nederlands](../../../nl/commands/Hoek/) [Język polski](../../../pl/commands/Kąt/) [Türkçe](../../../tr/commands/Açı/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Angle.adoc)

# Angle Command

Angle( <Object> )

  * **Conic:** Returns the angle of twist of a conic section’s major axis (see command [Axes](../Axes/)).




`Angle(x²/4+y²/9=1)` yields _90°_ or _1.57_ if the default angle unit is _radians_.

__ |  It is not possible to change the Angle Unit to Radian in GeoGebra 5.0 Web and Tablet App Version.  
---|---  
  
  * **Vector:** Returns the angle between the _x_ ‐axis and given vector.




`Angle(Vector((1, 1)))` yields _45°_ or the corresponding value in _radians_.

  * **Point:** Returns the angle between the _x_ ‐axis and the position vector of the given point.




`Angle((1, 1))` yields _45°_ or the corresponding value in _radians_.

  * **Number:** Converts the number into an angle (result in [0,360°] or [0,2π] depending on the default angle unit).




`Angle(20)` yields _65.92°_ when the default unit for angles is _degrees_.

  * **Polygon:** Creates all angles of a polygon in mathematically positive orientation (counter clockwise).




`Angle(Polygon((4, 1), (2, 4), (1, 1)))` yields _56.31°_ , _52.13°_ and _71.57°_ or the corresponding values in _radians_.

__ |  If the polygon was created in counter clockwise orientation, you get the interior angles. If the polygon was created in clockwise orientation, you get the exterior angles.  
---|---  
  
Angle( <Vector>, <Vector> )
    

Returns the angle between two vectors (result in [0,360°] or [0,2π] depending on the default angle unit).

`Angle(Vector((1, 1)), Vector((2, 5)))` yields _23.2°_ or the corresponding value in _radians_.

Angle( <Line>, <Line> )
    

Returns the angle between the direction vectors of two lines (result in [0,360°] or [0,2π] depending on the default angle unit).

  * `Angle(y = x + 2, y = 2x + 3)` yields _18.43°_ or the corresponding value in _radians_.

  * `Angle(Line((-2, 0, 0), (0, 0, 2)), Line((2, 0, 0), (0, 0, 2)))` yields _90°_ or the corresponding value in _radians_.




and in _CAS View_ :

  * `Angle(x + 2, 2x + 3)` yields \\(acos \left( 3 \cdot \frac{\sqrt{10}}{10} \right)\\).

  * Define `f(x) := x + 2` and `g(x) := 2x + 3` then command `Angle(f(x), g(x))` yields \\(acos \left(3 \cdot \frac{\sqrt{10}}{10} \right)\\).




Angle( <Line>, <Plane> )
    

Returns the angle between the line and the plane.

  * `Angle(Line((1, 2, 3),(-2, -2, 0)), z = 0)` yields _30.96°_ or the corresponding value in _radians_.




Angle( <Plane>, <Plane> )
    

Returns the angle between the two given planes.

  * `Angle(2x - y + z = 0, z = 0)` yields _114.09°_ or the corresponding value in _radians_.




Angle( <Point>, <Apex>, <Point> )
    

Returns the angle defined by the given points (result in [0,360°] or [0,2π] depending on the default angle unit).

`Angle((1, 1), (1, 4), (4, 2))` yields _56.31°_ or the corresponding value in _radians_.

Angle( <Point>, <Apex>, <Angle> )
    

Returns the angle of size _α_ drawn from _point_ with _apex_.

  * `Angle((0, 0), (3, 3), 30°)` yields _30°_ and the point _(1.9, -1.1)_.




__ |  The point _Rotate( <Point>, <Angle>, <Apex> )_ is created as well.  
---|---  
  
Angle( <Point>, <Point>, <Point>, <Direction> )
    

Returns the angle defined by the points and the given _Direction_ , that may be a line or a plane (result in [0,360°] or [0,2π] depending on the default angle unit).

`Angle((1, -1, 0),(0, 0, 0),(-1, -1, 0), zAxis)` yields _270°_ and `Angle((-1, -1, 0),(0, 0, 0),(1, -1, 0), zAxis)` yields _90°_ or the corresponding values in _radians_.

__ |  Using a _Direction_ allows to bypass the standard display of angles in 3 _D_ which can be set as just [0,180°] or [180°,360°], so that given three points _A_ , _B_ , _C_ in 3 _D_ the commands `Angle(A, B, C)` and `Angle(C, B, A)` return their real measure instead of the one restricted to the set intervals.  
---|---  
  
__ |  See also ![Mode angle.svg](../../_images/20px-Mode_angle.svg.png) [Angle](../../tools/Angle/) and ![Mode anglefixed.svg](../../_images/20px-Mode_anglefixed.svg.png) [Angle with Given Size](../../tools/Angle_with_Given_Size/) tools.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
