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
  * [ZoomIn Command](./)



English

[Česky](../../../cs/commands/Zvetsit/) [Deutsch](../../../de/commands/ZoomIn/) [English](./) [Español](../../../es/commands/ZoomAcerca/) [Français](../../../fr/commands/Agrandir/) [Magyar](../../../hu/commands/Nagyítás/) [Italiano](../../../it/commands/ZoomAvanti/) [日本語](../../../ja/commands/ZoomIn/) [Nederlands](../../../nl/commands/Inzoomen/) [Język polski](../../../pl/commands/PrzybliżWidok/) [Türkçe](../../../tr/commands/Yakınlaştır/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/ZoomIn.adoc)

# ZoomIn Command

ZoomIn( )
    

Restores the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/) to the default initial position

ZoomIn( <Scale Factor> )
    

Zooms the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/) in by given factor with respect to current zoom, center of the screen is used as center point for the zoom.

`ZoomIn(1)` doesn't change the view, but does remove traces

`ZoomIn(2)` zooms the view in

`ZoomIn(0.5)` is equivalent to `ZoomOut(2)`, i.e. it zooms the view out.

ZoomIn( <Scale Factor>, <Center Point> )
    

Zooms the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/) in by given factor with respect to current zoom, second parameter specifies center point for the zoom.

`ZoomIn(2, (0, 0))`

ZoomIn( <Min x>, <Min y>, <Max x>, <Max y> )
    

Zooms the graphics view to the rectangle given by vertices (Min x, Min y), (Max x, Max y).

`ZoomIn(0, 1, 5, 6)`

__ |  If any of these parameters are dependent or has label set, the bounds of the view become dynamic. To avoid this behavior, use [CopyFreeObject Command](../CopyFreeObject/).  
---|---  
  
If _a_ is a slider, `ZoomIn(-a, -a, a, a)` makes the zoom of the view dependent on slider _a_.

ZoomIn( <Min x>, <Min y>, <Min z>, <Max x>, <Max y>, <Max z> )
    

Zooms the 3D graphics view to the cuboid given by vertices (Min x, Min y, Min z), (Max x, Max y, Max z).

`ZoomIn(-5, -5, -5, 5, 5, 5)`

__ |  The dynamic behavior of the 2D version isn't supported  
---|---  
  
__ | 

  * If multiple ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics Views](../../Graphics_View/) are present, the active one is used
  * See also [ZoomOut](../ZoomOut/), [SetActiveView](../SetActiveView/), [Pan](../Pan/) commands.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
