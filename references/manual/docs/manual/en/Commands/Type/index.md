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
  * [Type Command](./)



English

[Česky](../../../cs/commands/Typ/) [English](./) [Español](../../../es/commands/Tipo/) [Français](../../../fr/commands/Type/) [Italiano](../../../it/commands/Tipo/) [日本語](../../../ja/commands/Type/) [Nederlands](../../../nl/commands/Type/) [Język polski](../../../pl/commands/Typ/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands) [Magyar [Create] ](https://github.com/geogebra/manual/new/main/hu/modules/ROOT/pages/commands) [Deutsch [Create] ](https://github.com/geogebra/manual/new/main/de/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Type.adoc)

# Type Command

Type( <Object> )
    

For conics and quadrics this command returns a number representing the conic/quadric type according to the table below. In this context, an _empty conic_ (or quadric) is one whose coefficients are defined, but that does not contain any real point, e.g. _x_ 2 \+ _y_ 2 = -1. For conics, GeoGebra distinguishes double line (special case of parallel lines with distance 0) and single line (special case of circle with infinite diameter, may result from circle inversion). For quadrics there is no such distinction.

`Type(x²+y²=1)` yields 4 which stands for circle.

Value | Type of conic | Type of quadric  
---|---|---  
1 | Single point | Single point  
2 | Intersecting lines |   
3 | Ellipse | Ellipsoid  
4 | Circle | Sphere  
5 | Hyperbola |   
6 | Empty | Empty  
7 | Double line |   
8 | Parallel lines |   
9 | Parabola | Paraboloid  
10 | Line | Line  
30 |  | Cone  
31 |  | Cylinder  
33 |  | Plane  
34 |  | Parallel planes  
35 |  | Intersecting planes  
36 |  | Hyperboloid of one sheet  
37 |  | Hyperboloid of two sheets  
38 |  | Parabolic cylinder  
39 |  | Hyperbolic cylinder  
40 |  | Hyperbolic paraboloid  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
