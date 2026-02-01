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
  * [FitLogistic Command](./)



English

[Česky](../../../cs/commands/RegreseLogisticka/) [Deutsch](../../../de/commands/TrendLogistisch/) [English](./) [Español](../../../es/commands/AjusteLogístico/) [Français](../../../fr/commands/AjustLogistique/) [Magyar](../../../hu/commands/GörbeillesztésLogisztikus/) [Italiano](../../../it/commands/RegLogistica/) [日本語](../../../ja/commands/FitLogistic/) [Nederlands](../../../nl/commands/LogistischeRegr/) [Język polski](../../../pl/commands/RegresjaLogistyczna/) [Türkçe](../../../tr/commands/YaklaştırLojistik/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/FitLogistic.adoc)

# FitLogistic Command

FitLogistic( <List of Points> )
    

Calculates the regression curve in the form \\(\frac{a}{1+b e^{-kx}}\\).

`FitLogistic({(-6, 2), (0, 2), (3, 4), (3.4, 8)})` yields \\( \frac{1.98}{1 - 0.03 e^{1x}}\\).

__ | 

  * The first and last data points should be fairly close to the curve. The list should have at least 3 points, preferably more. All points should have positive y-coordinates
  * See also [Fit](../Fit/), [FitExp](../FitExp/), [FitGrowth](../FitGrowth/), [FitLine](../FitLine/), [FitLineX](../FitLineX/), [FitLog](../FitLog/), [FitPoly](../FitPoly/), [FitPow](../FitPow/) and [FitSin](../FitSin/).
  * If you work with big/small numbers, you should consider normalizing them for a more accurate result, see [Normalize Command](../Normalize/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
