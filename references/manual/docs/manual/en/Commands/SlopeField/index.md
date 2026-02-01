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
  * [SlopeField Command](./)



English

[Česky](../../../cs/commands/SmerovePole/) [Deutsch](../../../de/commands/Richtungsfeld/) [English](./) [Español](../../../es/commands/CampoDirecciones/) [Français](../../../fr/commands/ChampVecteurs/) [Magyar](../../../hu/commands/IrányMező/) [Italiano](../../../it/commands/CampoDirezioni/) [日本語](../../../ja/commands/SlopeField/) [Nederlands](../../../nl/commands/Raakveld/) [Język polski](../../../pl/commands/PoleKierunków/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SlopeField.adoc)

# SlopeField Command

SlopeField( <f(x,y)> )
    

Plots a [slope field](https://en.wikipedia.org/wiki/Slope_field) of the differential equation \\(\frac{dy}{dx}=f(x,y)\\)

`SlopeField(x+y)` plots the slope field of the differential equation \\(\frac{dy}{dx}=x+y\\).

SlopeField( <f(x,y)>, <Number n> )
    

Plots a slope field of the differential equation \\(\frac{dy}{dx}=f(x,y)\\) on an n by n grid (if the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/) is square) or a smaller grid if not. Default is 40.

SlopeField( <f(x,y)>, <Number n>, <Length Multiplier a> )
    

Plots a slope field of the differential equation \\(\frac{dy}{dx}=f(x,y)\\). The Length Multiplier 0<a≤1 determines how long the segments are.

SlopeField( <f(x,y)>, <Number n>, <Length Multiplier a>, <Min x>, <Min y>, <Max x>, <Max y> )
    

Plots a slope field of the differential equation \\(\frac{dy}{dx}=f(x,y)\\) inside the specified rectangle (rather than filling the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/))

__ | 

  * Use the following tools: ![Mode translateview.svg](../../_images/22px-Mode_translateview.svg.png) [Move Graphics View](../../tools/Move_Graphics_View/), ![Mode zoomin.svg](../../_images/22px-Mode_zoomin.svg.png) [Zoom In](../../tools/Zoom_In/), ![Mode zoomout.svg](../../_images/22px-Mode_zoomout.svg.png) [Zoom Out](../../tools/Zoom_Out/) and observe the effect.
  * See also [SolveODE](../SolveODE/), [Locus](../Locus/), [Integral](../Integral/)

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
