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
  * [Intersect Command](./)



English

[Česky](../../../cs/commands/Prusecik/) [Deutsch](../../../de/commands/Schneide/) [English](./) [Español](../../../es/commands/Interseca/) [Français](../../../fr/commands/Intersection/) [Magyar](../../../hu/commands/Metszéspont/) [Italiano](../../../it/commands/Intersezione/) [日本語](../../../ja/commands/Intersect/) [Nederlands](../../../nl/commands/Snijpunten/) [Język polski](../../../pl/commands/Przecięcie/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Intersect.adoc)

# Intersect Command

Intersect( <Object>, <Object> )
    

Yields the intersection points of two objects.

  * Let `a: -3x + 7y = -10` be a line and `c: x^2 + 2y^2 = 8` be an ellipse. `Intersect(a, c)` yields the intersection points _E_ = (-1.02, -1.87) and _F_ = (2.81, -0.22) of the line and the ellipse.

  * `Intersect(y = x + 3, Curve(t, 2t, t, 0, 10))` yields _A_ =(3, 6).

  * `Intersect(Curve(2s, 5s, s,-10, 10), Curve(t, 2t, t, -10, 10))` yields _A_ =(0, 0).




Intersect( <Object>, <Object>, <Index of Intersection Point> )
    

Yields the nth intersection point of two objects. Each object must be a line, conic, polynomial function or implicit curve.

Let `a(x) = x^3 + x^2 - x` be a function and `b: -3x + 5y = 4` be a line. `Intersect(a, b, 2)` yields the intersection point _C_ = (-0.43, 0.54) of the function and the line.

Intersect( <Object>, <Object>, <Initial Point> )
    

Yields an intersection point of two objects by using a numerical, iterative method with initial point.

Let `a(x) = x^3 + x^2 - x` be a function, `b: -3x + 5y = 4` be a line, and _C_ = (0, 0.8) be the initial point. `Intersect(a, b, C)` yields the intersection point _D_ = (-0.43, 0.54) of the function and the line by using a numerical, iterative method.

Intersect( <Function>, <Function>, <Start x-Value>, <End x-Value> )
    

Yields the intersection points numerically for the two functions in the given interval.

Let `f(x) = x^3 + x^2 - x` and `g(x) = 4 / 5 + 3 / 5 x` be two functions. `Intersect(f, g, -1, 2)` yields the intersection points _A_ = (-0.43, 0.54) and _B_ = (1.1, 1.46) of the two functions in the interval [ -1, 2 ].

Intersect( <Curve 1>, <Curve 2>, <Parameter 1>, <Parameter 2> )
    

Finds one intersection point using a numerical, iterative method starting at the given parameters.

Let `a = Curve(cos(t), sin(t), t, 0, π)` and `b = Curve(cos(t) + 1, sin(t), t, 0, π)`. `Intersect(a, b, 0, 2)` yields the intersection point _A = (0.5, 0.87)_.

## CAS Syntax

Intersect( <Function>, <Function> )
    

Yields a list containing the intersection points of two objects.

Let `f(x):= x^3 + x^2 - x` and `g(x):= x` be two functions. `Intersect(f(x), g(x))` yields the intersection points list: _{(1, 1), (0, 0), (-2, -2)}_ of the two functions.

Intersect( <Object>, <Object> )

  * `Intersect( <Line> , <Object> )` creates the intersection point(s) of a line and a plane, segment, polygon, conic, etc.

  * `Intersect( <Plane> , <Object> )` creates the intersection point(s) of a plane and segment, polygon, conic, etc.

  * `Intersect( <Conic>, <Conic> )` creates the intersection point(s) of two conics

  * `Intersect( <Plane>, <Plane> )` creates the intersection line of two planes

  * `Intersect( <Plane>, <Polyhedron> )` creates the polygon(s) intersection of a plane and a polyhedron.

  * `Intersect( <Sphere>, <Sphere> )` creates the circle intersection of two spheres

  * `Intersect( <Plane>, <Quadric> )` creates the conic intersection of the plane and the quadric (sphere, cone, cylinder, …​)




__ | 

  * to get all the intersection points in a list you can use eg `{Intersect(a,b)}`
  * See also [IntersectConic](../IntersectConic/) and [IntersectPath](../IntersectPath/) commands.
  * See also ![Mode intersect.svg](../../_images/22px-Mode_intersect.svg.png) [Intersect](../../tools/Intersect/) tool.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
