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
  * [AttachCopyToView Command](./)



English

[Deutsch](../../../de/commands/KopieAnAnsichtHeften/) [English](./) [Español](../../../es/commands/CopiaObjetoEn/) [Français](../../../fr/commands/AttacherCopieAVue/) [Magyar](../../../hu/commands/MásolatCsatolásaNézethez/) [Italiano](../../../it/commands/InviaCopiaInVista/) [日本語](../../../ja/commands/AttachCopyToView/) [Nederlands](../../../nl/commands/Aanhechtenkopie/) [Język polski](../../../pl/commands/DołączKopięDoWidoku/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands) [Česky [Create] ](https://github.com/geogebra/manual/new/main/cs/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/AttachCopyToView.adoc)

# AttachCopyToView Command

AttachCopyToView( <Object>, <View 0|1|2> )
    

If _View = 0_ , a copy of given object is created. For _View = 1_ or _View = 2_ this command creates a dependent copy of given object whose size in given ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/) is constant.

Let `poly = Polygon((0, 0), (1, 0), (1, 1), (0, 1))`. If Graphics View 1 is active, `AttachCopyToView(poly, 1)` creates a square with the same size at the same position.

__ |  Once the copy is created, four more arguments are added to the command definition.  
---|---  
  
AttachCopyToView( <Object>, <View 0|1|2>, <Point 1>, <Point 2>, <Screen Point 1>, <Screen Point 2> )
    

If _View = 0_ , a copy of given object is created. For _View = 1_ or _View = 2_ this command creates a dependent copy of given object whose size in given ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/) is transformed using the affine transform that maps _Point 1_ to a point whose screen coordinates (in pixels) are equal to _Screen Point 1_ , and _Point 2_ to a point with screen coordinates equal to _Screen Point 2_.

Let `poly = Polygon((0, 0), (1, 0), (1, 1), (0, 1))`. If Graphics View 1 is active, `AttachCopyToView(poly, 1, (0, 0), (1, 1), (0, 0), (100, 100))` creates a _100px x 100px_ square in the top left corner of the Graphics View.

__ |  All points of the object are copied, even if they lie outside the view.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
