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
  * [AreEqual Command](./)



English

[Česky](../../../cs/commands/JsouTotozne/) [Deutsch](../../../de/commands/SindGleich/) [English](./) [Español](../../../es/commands/SonIguales/) [Français](../../../fr/commands/SontÉgaux/) [Magyar](../../../hu/commands/EgyenlőE/) [Italiano](../../../it/commands/TestUguaglianza/) [日本語](../../../ja/commands/AreEqual/) [Nederlands](../../../nl/commands/ZijnGelijk/) [Język polski](../../../pl/commands/SąRówne/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/AreEqual.adoc)

# AreEqual Command

AreEqual( <Object>, <Object> )
    

Decides if the objects are equal.

Normally this command computes the result numerically. This behavior can be changed by using the [Prove](../Prove/) command.

`AreEqual(Circle((0, 0),1),x^2+y^2=1)` yields _true_ since the two circles have the same center and radius.

__ | 

  * `AreEqual(Segment((1, 2), (3, 4)), Segment((3, 4), (1, 6)))` is different from `Segment((1, 2), (3, 4)) == Segment((3, 4), (1, 6))` as the latter compares just the lengths
  * See also [AreCollinear](../AreCollinear/), [AreConcyclic](../AreConcyclic/), [AreConcurrent](../AreConcurrent/), [AreCongruent](../AreCongruent/), [ArePerpendicular](../ArePerpendicular/), [AreParallel](../AreParallel/), [IsTangent](../IsTangent/) commands.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
