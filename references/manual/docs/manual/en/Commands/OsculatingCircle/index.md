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
  * [OsculatingCircle Command](./)



English

[Česky](../../../cs/commands/OskulacniKruznice/) [Deutsch](../../../de/commands/Krümmungskreis/) [English](./) [Español](../../../es/commands/CírculoOsculador/) [Français](../../../fr/commands/CercleOsculateur/) [Magyar](../../../hu/commands/SimulóKör/) [Italiano](../../../it/commands/CerchioOsculatore/) [日本語](../../../ja/commands/OsculatingCircle/) [Nederlands](../../../nl/commands/Osculatiecirkel/) [Język polski](../../../pl/commands/OkrągStyczny/) [Türkçe](../../../tr/commands/YapışıkÇember/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/OsculatingCircle.adoc)

# OsculatingCircle Command

OsculatingCircle( <Point>, <Function> )
    

Yields the osculating circle of the function in the given point.

`OsculatingCircle((0, 0), x^2)` yields _x² + y² - y = 0_.

OsculatingCircle( <Point>, <Curve> )
    

Yields the osculating circle of the curve in the given point.

`OsculatingCircle((1, 0), Curve(cos(t), sin(2t), t, 0, 2π))` yields _x² + y² + 6x = 7_.

OsculatingCircle( <Point>, <Object> )
    

Yields the osculating circle of the object (function, curve, conic) in the given point.

  * `OsculatingCircle((0, 0), x^2)` yields _x² + y² - y = 0_

  * `OsculatingCircle((1, 0), Curve(cos(t), sin(2t), t, 0, 2π))` yields _x² + y² + 6x = 7_

  * `OsculatingCircle((-1, 0), Conic({1, 1, 1, 2, 2, 3}))` yields _x² + y² + 2x + 1y = -1_




__ | 

  * This command is for 2D objects only. For 3D, you can make a custom tool for example <https://www.geogebra.org/m/tan7dxjt>

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
