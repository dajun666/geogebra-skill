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
  * [Curves](./)



English

[Česky](../../cs/Křivky/) [Deutsch](../../de/Kurven/) [English](./) [Español](../../es/Curvas/) [Français](../../fr/Courbes/) [Magyar](../../hu/Görbék/) [Italiano](../../it/Curve/) [日本語](../../ja/曲線/) [Nederlands](../../nl/Krommen/) [Język polski](../../pl/Krzywe/) [Türkçe](../../tr/Eğriler/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Curves.adoc)

# Curves

GeoGebra supports the following types of curves:

## Parametric curves

Parametric curves of the form _a(t)_ = _(f(t), g(t))_ where _t_ is real parameter within a certain range can be created:

  * using the [Curve Command](../commands/Curve/) or

  * by typing their expression directly in the _input bar_ , e.g.`(t^2,t^3)`.




Parametric curves can be used as arguments in the following commands: [Tangent](../commands/Tangent/), [Point](../commands/Point/), [Intersect](../commands/Intersect/), [Derivative](../commands/Derivative/), [Length](../commands/Length/), [Curvature](../commands/Curvature/), [CurvatureVector](../commands/CurvatureVector/) and [OsculatingCircle](../commands/OsculatingCircle/).

__ | 

  * Parametric curves can be used with pre-defined functions and arithmetic operations. For example, input `c(3)` returns the point at parameter position 3 on curve _c_.
  * You can also place a point on a curve using tool ![Mode point.svg](../_images/24px-Mode_point.svg.png) [Point](../tools/Point/) or command [Point](../commands/Point/). Since the endpoints _a_ and _b_ are dynamic you can use slider variables as well (see tool ![Mode slider.svg](../_images/24px-Mode_slider.svg.png) [Slider](../tools/Slider/)).

  
---|---  
  
Creating a parametric curve through some given points is not possible. You can however try e.g. [FitPoly Command](../commands/FitPoly/) to get a function going through these points.

## Polar curves

In order to draw a curve defined using polar coordinates, it is possible to use one of the following (equivalent) syntaxes:

`ρ=sin(2 θ)`, or `sin(2 θ)`, or `f(t)=(sin(2*t); t)`, or `(sin(2*t); t)`, or `f(t)=(sin(2*t); t), 0< t < pi`, or `(sin(2*t); t), 0 < t < pi`, or `Curve[(sin(2*t); t), t, 0, 2pi]`.

## Implicit curves

Implicit curves are polynomials in variables _x_ and _y_. The can be entered directly using the [Input Bar](../Input_Bar/). The [ImplicitCurve](../commands/ImplicitCurve/) command generates an implicit curve through a list of points.

`x^4 + y^3 = 2xy`

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
