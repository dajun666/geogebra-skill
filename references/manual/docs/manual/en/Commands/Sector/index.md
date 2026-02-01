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
  * [Sector Command](./)



English

[Česky](../../../cs/commands/Vysec/) [Deutsch](../../../de/commands/Sektor/) [English](./) [Español](../../../es/commands/Sector/) [Français](../../../fr/commands/Secteur/) [Magyar](../../../hu/commands/Cikk/) [Italiano](../../../it/commands/Settore/) [日本語](../../../ja/commands/Sector/) [Nederlands](../../../nl/commands/KegelsnedeSector/) [Język polski](../../../pl/commands/WycinekKołowy/) [Türkçe](../../../tr/commands/Dilim/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Sector.adoc)

# Sector Command

Sector( <Conic>, <Point>, <Point> )
    

Yields a conic sector between two points on the conic section and calculates its area.

  * Let `c: x^2 + 2y^2 = 8` be an ellipse, `D = (-2.83, 0)` and `E = (0, -2)` two points on the ellipse. `Sector(c, D, E)` yields _d = 4.44_.

  * Let `c: x^2 + y^2 = 9` be a circle, `A = (3, 0)` and `B = (0, 3)` two points on the circle. `Sector(c, A, B)` yields _d = 7.07_




__ |  This works only for a circle or ellipse.  
---|---  
  
Sector( <Conic>, <Parameter Value>, <Parameter Value> )
    

Yields a conic sector between two parameter values between _0_ and _2π_ on the conic section and calculates its area.

Let `c: x^2 + y^2 = 9` be a circle. `Sector(c, 0, 3/4 π)` yields _d = 10.6_

__ |  Internally the following parametric forms are used:

  * Circle: _(r cos(t), r sin(t))_ where _r_ is the circle's radius.
  * Ellipse: _(a cos(t), b sin(t))_ where _a_ and _b_ are the lengths of the semimajor and semiminor axes.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
