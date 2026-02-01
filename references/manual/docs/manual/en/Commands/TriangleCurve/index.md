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
  * [TriangleCurve Command](./)



English

[Česky](../../../cs/commands/TrojuhelnikovaKrivka/) [Deutsch](../../../de/commands/Dreieckskurve/) [English](./) [Español](../../../es/commands/CurvaTriangular/) [Français](../../../fr/commands/TriangleCourbe/) [Magyar](../../../hu/commands/BaricentrikusGörbe/) [Italiano](../../../it/commands/CurvaTriangolo/) [日本語](../../../ja/commands/TriangleCurve/) [Nederlands](../../../nl/commands/Driehoekskromme/) [Język polski](../../../pl/commands/KrzywaTrójkątna/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/TriangleCurve.adoc)

# TriangleCurve Command

TriangleCurve( <Point P>, <Point Q>, <Point R>, <Equation in A, B, C> )
    

Creates implicit polynomial, whose equation in [barycentric coordinates](https://en.wikipedia.org/wiki/Barycentric_coordinate_system_\(mathematics\)) with respect to points _P_ , _Q_ , _R_ is given by the fourth parameter; the barycentric coordinates are referred to as _A_ , _B_ , _C_.

If _P_ , _Q_ , _R_ are points, `TriangleCurve(P, Q, R, (A - B)*(B - C)*(C - A) = 0)` gives a cubic curve consisting of the medians of the triangle _PQR_.

`TriangleCurve(A, B, C, A*C = 1/8)` creates a hyperbola such that tangent, through _A_ or _C_ , to this hyperbola splits triangle _ABC_ in two parts of equal area.

`TriangleCurve(A, B, C, A² + B² + C² - 2B C - 2C A - 2A B = 0)` creates the [Steiner inellipse](https://en.wikipedia.org/wiki/Steiner_inellipse) of the triangle _ABC_ , and `TriangleCurve(A, B, C, B C + C A + A B = 0)` creates the [Steiner circumellipse](https://en.wikipedia.org/wiki/Steiner_ellipse) of the triangle _ABC_.

__ |  The input points can be called _A_ , _B_ or _C_ , but in this case you cannot use e.g. _x(A)_ in the equation, because _A_ is interpreted as the barycentric coordinate.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
