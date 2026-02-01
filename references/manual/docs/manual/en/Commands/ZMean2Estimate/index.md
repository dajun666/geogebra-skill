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
  * [ZMean2Estimate Command](./)



English

[Česky](../../../cs/commands/Z2StredniOdhad/) [Deutsch](../../../de/commands/Gauß2Schätzer/) [English](./) [Español](../../../es/commands/IntervaloMediasZ/) [Français](../../../fr/commands/ZEstimationMoyenne2/) [Italiano](../../../it/commands/StimaZMedia2/) [日本語](../../../ja/commands/ZMean2Estimate/) [Nederlands](../../../nl/commands/ZSchattingTweeGemiddelden/) [Język polski](../../../pl/commands/PrzedziałUfnościRóżnicyŚrednich/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands) [Magyar [Create] ](https://github.com/geogebra/manual/new/main/hu/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/ZMean2Estimate.adoc)

# ZMean2Estimate Command

ZMean2Estimate( <List of Sample Data 1>, <List of Sample Data 2>, <σ1>, <σ2>, <Confidence Level> )
    

Calculates a _Z_ confidence interval estimate of the difference between two population means using the given sample data sets, population standard deviations and _confidence level_. Results are returned in list form as {lower confidence limit, upper confidence limit}.

Two sample data `list1 = {1, 4, 5, 4, 1, 3, 4, 2}`, `list2 = {2, 1, 3, 1, 2, 5, 2, 4}` are given. The standard deviation of list1 is `σ_1 = sqrt(2)`, the standard deviation of list2 is `σ_2 = sqrt(1.75)` and the confidence level is 0.75. `ZMean2Estimate(list1, list2, σ_1, σ_2, 0.75)` yields _list3 = {-0.29, 1.29}_.

ZMean2Estimate( <Sample Mean 1>, <σ1>, <Sample Size 1>, <Sample Mean 2 >, <σ2>, <Sample Size 2>, <Confidence Level>)
    

Calculates a _Z_ confidence interval estimate of the difference between two population means using the given sample means, population standard deviations and _confidence level_. Results are returned in list form as {lower confidence limit, upper confidence limit}.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
