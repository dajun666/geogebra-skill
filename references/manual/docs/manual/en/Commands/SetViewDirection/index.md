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
  * [SetViewDirection Command](./)



English

[Česky](../../../cs/commands/NastavitSmerPohledu/) [Deutsch](../../../de/commands/SetzeAnsichtsrichtung/) [English](./) [Español](../../../es/commands/DirecciónVista/) [Français](../../../fr/commands/SoitDirectionVue/) [Magyar](../../../hu/commands/NézetBeállítása/) [Italiano](../../../it/commands/ImpDirezioneVista/) [日本語](../../../ja/commands/SetViewDirection/) [Nederlands](../../../nl/commands/SetViewDirection/) [Język polski](../../../pl/commands/UstawWidokKierunku/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SetViewDirection.adoc)

# SetViewDirection Command

SetViewDirection( <Direction> )
    

Sets the direction of the 3D view orientation depending on the given object.

  * `SetViewDirection(Vector((0, 0, 1)))`

  * `SetViewDirection((0, 0, 1))`

  * `SetViewDirection(x + y + z = 1)`




SetViewDirection( )
    

Sets the direction of the 3D view orientation to the default position.

`SetViewDirection()`

SetViewDirection( <Direction>, <Boolean animated> )
    

Sets the direction of the 3D view orientation depending on the given object, with optional animation.

In order to obtain the rotation of the 3D view, depending on the values of a previously created slider _α_ , use the command `SetViewDirection(Vector((1; α; -30°)), false)` in the _OnUpdate_ scripting tab of slider _α_.

__ | 

  * The view direction can be set towards a line, segment, plane, etc.
  * If you do eg `SetViewDirection(x + y + z = 1)` twice then there are two possible outcomes and the _second_ one will rotate the view 180°. To avoid ambiguity use eg `SetViewDirection(Vector((0, 0, 1)))`
  * See also ![Mode viewinfrontof.png](../../_images/24px-Mode_viewinfrontof.png) [View in front of](../../tools/View_in_front_of/) tool.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
