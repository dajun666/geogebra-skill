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
  * [Redefine Dialog](./)



English

[Česky](../../cs/Dialog_předefinovat/) [Deutsch](../../de/Umdefinieren_Dialog/) [English](./) [Español](../../es/Cuadro_de_Redefinición/) [Français](../../fr/Dialogue_Redéfinir/) [Magyar](../../hu/Újradefiniálás_párdbeszédablak/) [Italiano](../../it/Finestra_di_dialogo_Ridefinisci/) [日本語](../../ja/再定義ダイアログ/) [Nederlands](../../nl/Verfijn_dialoogvenster/) [Język polski](../../pl/Okno_ponownej_definicji/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Redefine_Dialog.adoc)

# Redefine Dialog

Redefining objects is a very versatile way to change a construction. Please note that this may also change the order of the construction steps in the ![Menu view construction protocol.svg](../_images/16px-Menu_view_construction_protocol.svg.png) [Construction Protocol](../Construction_Protocol/).

__ |  The redefined element can only depend on elements defined earlier in the construction order, so you may need to change order of the elements in ![Menu view construction protocol.svg](../_images/16px-Menu_view_construction_protocol.svg.png) [Construction Protocol](../Construction_Protocol/).  
---|---  
  
In GeoGebra, an object may be redefined in different ways:

  * Select ![Mode move.svg](../_images/22px-Mode_move.svg.png)[Move Tool](../tools/Move/) and double click on any object in the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) [Algebra View](../Algebra_View/).

    * For free objects an editing field is opened allowing you to directly change the algebraic representation of the object. Hit the Enter key in order to apply these changes.

    * For dependent objects the Redefine dialog is opened allowing you to redefine the object.

  * Select ![Mode move.svg](../_images/22px-Mode_move.svg.png)[Move Tool](../tools/Move/) and double click on any object in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/). This opens the Redefine dialog and allows you to redefine the object.

  * Change any object by entering its name and the new definition into the [Input Bar](../Input_Bar/).

  * Open the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) [Properties Dialog](../Properties_Dialog/) and change the definition of an object on tab _Basic_.




__ |  Fixed objects cannot be redefined. In order to redefine a fixed object, you need to free it first using tab _Basic_ of the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Properties Dialog_.  
---|---  
  
__ |  You can also redefine existing objects in the _Input Bar_. For example type `a:Segment[A, B]` to redefine `a` to be a segment.  
---|---  
  
## Examples

In order to place an existing free point A onto an existing line h, you first need to double click on the point A to open the Redefine dialog window. Then change the definition to `Point[h]` in the appearing text field and press Enter. To remove point A from this line and make it free again, you need to redefine it to some free coordinates, e.g. (1, 2).

Another example is the conversion of a line h through two points A and B into a segment. Open the Redefine dialog for line h and change `Line[A, B]` into `Segment[A, B]`

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
