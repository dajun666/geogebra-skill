[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Manual](../)

  *     * Commands
      * [3D Commands](../commands/3D_Commands/)
      * [Algebra Commands](../commands/Algebra_Commands/)
      * [Chart Commands](../commands/Chart_Commands/)
      * [Conic Commands](../commands/Conic_Commands/)
      * [Discrete Math Commands](../commands/Discrete_Math_Commands/)
      * [Function Commands](../commands/Functions_and_Calculus_Commands/)
      * [Geometry Commands](../commands/Geometry_Commands/)
      * [GeoGebra Commands](../commands/GeoGebra_Commands/)
      * [List Commands](../commands/List_Commands/)
      * [Logic Commands](../commands/Logic_Commands/)
      * [Optimization Commands](../commands/Optimization_Commands/)
      * [Probability Commands](../commands/Probability_Commands/)
      * [Scripting Commands](../commands/Scripting_Commands/)
      * [Spreadsheet Commands](../commands/Spreadsheet_Commands/)
      * [Statistics Commands](../commands/Statistics_Commands/)
      * [Financial Commands](../commands/Financial_Commands/)
      * [Text Commands](../commands/Text_Commands/)
      * [Transformation Commands](../commands/Transformation_Commands/)
      * [Vector and Matrix Commands](../commands/Vector_and_Matrix_Commands/)
      * [CAS Specific Commands](../commands/CAS_Specific_Commands/)
    * Tools
      * [Movement Tools](../tools/Movement_Tools/)
      * [Point Tools](../tools/Point_Tools/)
      * [Line Tools](../tools/Line_Tools/)
      * [Special Line Tools](../tools/Special_Line_Tools/)
      * [Polygon Tools](../tools/Polygon_Tools/)
      * [Circle and Arc Tools](../tools/Circle_and_Arc_Tools/)
      * [Conic Section Tools](../tools/Conic_Section_Tools/)
      * [Measurement Tools](../tools/Measurement_Tools/)
      * [Transformation Tools](../tools/Transformation_Tools/)
      * [Special Object Tools](../tools/Special_Object_Tools/)
      * [Action Object Tools](../tools/Action_Object_Tools/)
      * [General Tools](../tools/General_Tools/)
      * [CAS Tools](../tools/CAS_Tools/)
      * [Spreadsheet Tools](../tools/Spreadsheet_Tools/)
      * [3D Graphics Tools](../tools/3D_Graphics_Tools/)
      * [Custom Tools](../tools/Custom_Tools/)



Manual English

  * [Manual](../../en/)

  * [Reference](../../../reference/en/)




[](../)

  * [Manual](../)
  * [Layers](./)



English

[Česky](../../cs/Vrstvy/) [Deutsch](../../de/Ebenen/) [English](./) [Español](../../es/Capas/) [Français](../../fr/Calques/) [Magyar](../../hu/Rétegek/) [Italiano](../../it/Livelli/) [日本語](../../ja/レイヤー/) [Nederlands](../../nl/Lagen/) [Język polski](../../pl/Warstwy/) [Türkçe](../../tr/Katmanlar/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Layers.adoc)

# Layers

__ |  In GeoGebra, layers are used to determine which object to select or drag when the user clicks on multiple objects at the same time.  
---|---  
  
By default, all objects are drawn on layer 0, which is basically the background layer of the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/). A total of 10 layers are available (numbers 0 to 9) and higher numbered layers are drawn on top of lower numbered layers.

Using the _Advanced_ tab of the [Properties Dialog](../Properties_Dialog/), you can change the layer for a certain object (layers from 0 to 9 available). Once you change the layer number for at least one object to be different from layer 0 (e.g. to layer 3), all new objects will be drawn on the layer with the highest number that is used for any object - with the exception of layer 9 (so you can reserve layer 9 for objects that must always remain on top)

__ |  After selecting any object in the GeoGebra Desktop Version, you can select all objects in the same layer by selecting item _Select Current Layer_ (keyboard shortcut: Ctrl \+ L) from the Edit menu. This menu item is only available if all selected objects lie on the same layer.  
---|---  
  
## Further use of layers

  * For SVG export, objects are grouped by layer.

  * Layers can be controlled using the JavaScript Interface for [GeoGebra applets](../Export_Worksheet_Dialog/).




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
