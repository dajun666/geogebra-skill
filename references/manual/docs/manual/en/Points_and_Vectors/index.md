[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Manual](../)

  *     * Commands
      * [3D Commands](../commands/3D_Commands/)
      * [Algebra Commands](../commands/Algebra_Commands/)
      * [Chart Commands](../commands/Chart_Commands/)
      * [Conic Commands](../commands/Conic_Commands/)
      * [Discrete Math Commands](../commands/Discrete_Math_Commands/)
      * [Function Commands](../commands/Functions_and_Calculus_Commands/)
      * [Geometry Commands](../commands/Geometry_Commands/)
      * [GeoGebra Commands](../commands/GeoGebra_Commands/)
      * [List Commands](../commands/List_Commands/)
      * [Logic Commands](../commands/Logic_Commands/)
      * [Optimization Commands](../commands/Optimization_Commands/)
      * [Probability Commands](../commands/Probability_Commands/)
      * [Scripting Commands](../commands/Scripting_Commands/)
      * [Spreadsheet Commands](../commands/Spreadsheet_Commands/)
      * [Statistics Commands](../commands/Statistics_Commands/)
      * [Financial Commands](../commands/Financial_Commands/)
      * [Text Commands](../commands/Text_Commands/)
      * [Transformation Commands](../commands/Transformation_Commands/)
      * [Vector and Matrix Commands](../commands/Vector_and_Matrix_Commands/)
      * [CAS Specific Commands](../commands/CAS_Specific_Commands/)
    * Tools
      * [Movement Tools](../tools/Movement_Tools/)
      * [Point Tools](../tools/Point_Tools/)
      * [Line Tools](../tools/Line_Tools/)
      * [Special Line Tools](../tools/Special_Line_Tools/)
      * [Polygon Tools](../tools/Polygon_Tools/)
      * [Circle and Arc Tools](../tools/Circle_and_Arc_Tools/)
      * [Conic Section Tools](../tools/Conic_Section_Tools/)
      * [Measurement Tools](../tools/Measurement_Tools/)
      * [Transformation Tools](../tools/Transformation_Tools/)
      * [Special Object Tools](../tools/Special_Object_Tools/)
      * [Action Object Tools](../tools/Action_Object_Tools/)
      * [General Tools](../tools/General_Tools/)
      * [CAS Tools](../tools/CAS_Tools/)
      * [Spreadsheet Tools](../tools/Spreadsheet_Tools/)
      * [3D Graphics Tools](../tools/3D_Graphics_Tools/)
      * [Custom Tools](../tools/Custom_Tools/)



Manual English

  * [Manual](../../en/)

  * [Reference](../../../reference/en/)




[](../)

  * [Manual](../)
  * [Points and Vectors](./)



English

[Česky](../../cs/Body_a_vektory/) [Deutsch](../../de/Punkte_und_Vektoren/) [English](./) [Español](../../es/Puntos_y_Vectores/) [Français](../../fr/Points_et_Vecteurs/) [Magyar](../../hu/Pontok_és_Vektorok/) [Italiano](../../it/Punti_e_vettori/) [日本語](../../ja/点とベクトル/) [Nederlands](../../nl/Punten_en_Vectoren/) [Język polski](../../pl/Punkty_i_Wektory/) [Türkçe](../../tr/Noktalar_ve_Vektörler/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Points_and_Vectors.adoc)

# Points and Vectors

Points and vectors may be entered via [Input Bar](../Input_Bar/) in Cartesian or polar coordinates (see [Numbers and Angles](../Numbers_and_Angles/)). Points can also be created using ![Mode point.svg](../_images/24px-Mode_point.svg.png) [Point tools](../tools/Point_Tools/) and vectors can be created using the ![Mode vectorfrompoint.svg](../_images/24px-Mode_vectorfrompoint.svg.png) [Vector from Point Tool](../tools/Vector_from_Point/) or the ![Mode vector.svg](../_images/24px-Mode_vector.svg.png) [Vector Tool](../tools/Vector/) and a variety of [commands](../Commands/).

__ |  Upper case labels denote points, whereas lower case labels refer to vectors. This convention is not mandatory.  
---|---  
  
  * To enter a point _P_ or a vector _v_ in 2D in Cartesian coordinates you may use `P = (1, 0)` or `v = (0, 5)`.

  * To enter a point _P_ or a vector _v_ in 3D in Cartesian coordinates you may use `P = (1, 0, 2)` or `v = (0, 5, -1)`.

  * To enter a point _P_ in 2D in polar coordinates, you may use `P = (1; 0°)` or `v = (5; 90°)`.

  * To enter a point _P_ in 3D in spherical coordinates, enter three coordinates of the type (ρ, θ, φ) like e.g. `P = (1; 60°; 30°)`.

  * To enter a point in the ![Menu view spreadsheet.svg](../_images/16px-Menu_view_spreadsheet.svg.png) [Spreadsheet View](../Spreadsheet_View/), name it using its cell address, e.g.: `A2 = (1, 0)`




__ | 

  * You need to use a semicolon to separate polar coordinates. If you don’t type the degree symbol, GeoGebra will treat the angle as if entered in radians
  * Coordinates of points and vectors can be accessed using [predefined functions](../Predefined_Functions_and_Operators/) `x()` and `y()` (and `z()` for 3D points).
  * Polar coordinates of point _Q_ can be obtained using `abs(Q)` and `arg(Q)` (and also `alt(Q)` for 3D points).

  
---|---  
  
  * If `P=(1,2)` is a point and `v=(3,4)` is a vector, `x(P)` returns 1 and `y(v)` returns 4.

  * `abs(P)` returns 2.24 and `arg(P)` returns 63.43°.




## Calculations

In GeoGebra, you can also do calculations with points and vectors.

  * You can create the midpoint M of two points A and B by entering `M = (A + B) / 2` into the Input Bar.

  * You may calculate the _length_ of a vector _v_ using `length = sqrt(v * v)` or `length = Length(v)`

  * You can get the coordinates of the _starting and terminal point_ of a vector _v_ using the commands `Point(v, 0) ` and `Point(v, 1) ` respectively.

  * If _A = (a, b)_ , then `A + 1` returns _(a + 1, b + 1)_. If _A_ is a [complex number](../Complex_Numbers/) _a+bί_ , then `A+1` returns _a + 1 + bί_.




## Vector Product

Let _(a, b)_ and _(c, d)_ be two points or vectors. Then `(a, b) ⊗ (c, d)` returns the z-coordinate of vector product _(a, b, 0) ⊗ (c, d, 0)_ as single number.

Similar syntax is valid for lists, but the result in such case is a list.

  * `{1, 2} ⊗ {4, 5}` returns _{0, 0, -3}_

  * `{1, 2, 3} ⊗ {4, 5, 6}` returns _{3, 6, -3}_.




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
