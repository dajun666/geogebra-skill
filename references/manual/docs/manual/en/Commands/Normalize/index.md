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
  * [Normalize Command](./)



English

[Česky](../../../cs/commands/Normalizovat/) [Deutsch](../../../de/commands/Normalisiere/) [English](./) [Español](../../../es/commands/Normaliza/) [Français](../../../fr/commands/Normaliser/) [Magyar](../../../hu/commands/Normalizál/) [Italiano](../../../it/commands/Normalizza/) [日本語](../../../ja/commands/Normalize/) [Nederlands](../../../nl/commands/Normaliseren/) [Język polski](../../../pl/commands/Normalizuj/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Normalize.adoc)

# Normalize Command

__ |  ![Globe.png](../../_images/64px-Globe.png) This command differs among variants of English:

  * Normalize (US)
  * Normalise (UK + Aus)

  
---|---  
  
Normalize( <List of Numbers> )
    

Returns a list containing the _normalized_ form of the given numbers.

`Normalize({1, 2, 3, 4, 5})` returns _{0, 0.25, 0.5, 0.75, 1}_.

Normalize( <List of Points> )
    

Returns a list containing the _normalized_ form of the given points.

`Normalize({(1,5), (2,4), (3,3), (4,2), (5,1)})` returns _{(0,1), (0.25,0.75), (0.5,0.5), (0.75,0.25), (1,0)}_.

__ | 

  * If you are doing calculations using big or small numbers (eg using [FitGrowth](../FitGrowth/)) then normalizing them might avoid rounding/overflow errors
  * This command is not applicable to 3D points.
  * The operation of _normalization_ maps a value _x_ to the interval [0, 1] using the linear function \\(x \rightarrow \frac{x-Min(list)}{Max(list)-Min(list)}\\).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
