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
  * [Corner Command](./)



English

[Česky](../../../cs/commands/RohovyBod/) [Deutsch](../../../de/commands/Eckpunkt/) [English](./) [Español](../../../es/commands/Esquina/) [Français](../../../fr/commands/Coin/) [Magyar](../../../hu/commands/SarokPont/) [Italiano](../../../it/commands/Corner/) [日本語](../../../ja/commands/Corner/) [Nederlands](../../../nl/commands/Hoeknummer/) [Język polski](../../../pl/commands/Narożnik/) [Türkçe](../../../tr/commands/Köşe/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Corner.adoc)

# Corner Command

Corner( <Number of Corner> )
    

For number _n = 1, 2, 3, 4_ creates a point at the corner of the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/), for _n = 5_ returns point _(w, h)_ , where _w_ and _h_ are width and height of the Graphics View in pixels. Always uses ![Menu view graphics1.svg](../../_images/16px-Menu_view_graphics1.svg.png) [first Graphics View](../../Graphics_View/), even if second is active.

__ |  Corner( <Number of Corner> ) won't work inside other commands. Instead create eg `C_1 = Corner(1)` and use that.  
---|---  
  
Corner( <Graphics View>, <Number of Corner> )
    

Creates a point at the corner of ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) Graphics View (1, 2) which is never visible in that view. Supported values of number _n_ are _1, 2, 3, 4_ and _5_ as above.

__ |  Corner( <Graphics View>, <Number of Corner> ) won't work inside other commands. Instead create eg `C_1 = Corner(1, 1)` and use that.  
---|---  
  
__ |  Use `-1` for the ![Perspectives algebra 3Dgraphics.svg](../../_images/16px-Perspectives_algebra_3Dgraphics.svg.png) [3D Graphics View](../../3D_Graphics_View/)'s corners (available values for _Number_ : from 1 to 8). Moreover:

  * `Corner(-1,9)` returns point (_w_ , _h_ , 0), where _w_ and _h_ are width and height of the 3D Graphics View in pixels
  * `Corner(-1,10)` returns point (_w_ , _h_ , 0), where _w_ and _h_ are width and height of the main window in pixels
  * `Corner(-1,11)` returns view direction (for parallel projections) or eye position (for e.g. perspective projection)
  * `Corner(-1,12)` returns screen left-to-right direction
  * `Corner(-1,13)` returns scales for _x_ , _y_ and _z_ axes.

  
---|---  
  
Corner( <Image>, <Number of Corner> )
    

Creates a point at the corner of the image (number _n_ = 1, 2, 3, 4).

Corner( <Text>, <Number of Corner> )
    

Creates a point at the corner of the text (number _n_ = 1, 2, 3, 4).

__ | 

  * `Corner( <Text>, <Number of Corner> )` won't work inside the [Sequence](../Sequence/) or [Zip](../Zip/) commands. Also the _Absolute Position on Screen_ property must be unchecked
  * The numbering of the corners is counter‐clockwise and starts at the lower left corner.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
