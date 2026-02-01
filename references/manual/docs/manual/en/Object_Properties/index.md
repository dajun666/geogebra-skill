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
  * [Object Properties](./)



English

[Česky](../../cs/Vlastnosti_objektu/) [Deutsch](../../de/Objekteigenschaften/) [English](./) [Español](../../es/Propiedades_de_Objeto/) [Français](../../fr/Propriétés_d_un_objet/) [Magyar](../../hu/Objektum_tulajdonságai/) [Italiano](../../it/Proprietà_degli_oggetti/) [日本語](../../ja/オブジェクトのプロパティ/) [Nederlands](../../nl/Eigenschappen_van_object/) [Język polski](../../pl/Ustawienia_Obiektu/) [Türkçe](../../tr/Nesne_Özellikleri/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Object_Properties.adoc)

# Object Properties

Following properties can be set via ![Menu-options.svg](../_images/16px-Menu-options.svg.png) [Properties Dialog](../Properties_Dialog/).

## Visibility

You may show or hide objects in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/) in different ways.

  * You may use tool ![Mode showhideobject.svg](../_images/20px-Mode_showhideobject.svg.png) [Show_/_Hide Object Tool](../tools/Show_Hide_Object/) to show or hide objects.

  * Open the [Context Menu](../Context_Menu/) and select item ![Mode showhideobject.svg](../_images/20px-Mode_showhideobject.svg.png) _Show Object_ to change the visibility status of the selected object.

  * In the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) [Algebra View](../Algebra_View/), the icon to the left of every object shows its current visibility state (shown or hidden). You may directly click on the little marble icon in order to change the visibility status of an object.

  * You can also use the ![Mode showcheckbox.svg](../_images/20px-Mode_showcheckbox.svg.png) [Check Box Tool](../tools/Check_Box/) in order to show or hide one or several objects.




__ |  To make an object "invisible" in the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) _Algebra View_ , make it [Auxiliary](../Free_Dependent_and_Auxiliary_Objects/).  
---|---  
  
## Fixed objects

You can define an object to be fixed via ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Properties Dialog_. Fixed objects (both [free and dependent](../Free_Dependent_and_Auxiliary_Objects/)) cannot be moved. To stop an object being selected / deleted you can uncheck its "Selection Allowed" option in the Advanced Tab.

## Filling

For closed [Curves](../Curves/) and [regions](../Geometric_Objects/) you can specify filling using the _Style_ tab of ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Object properties dialog_. There are three types of filling:

Standard
    

Fills the object by color specified in the _Color_ tab. The same color is used to draw border of that object. Using _Style_ tab you can define opacity -- e.g. Conics have by default opacity 0 which means they are transparent.

Hatching
    

The object is hatched, angle of hatches and distance between them can be specified. Thickness of hatches equals the thickness of object's border.

Cross-hatching
    

The object is cross-hatched (available angle for hatches: 0° - 45°) and the distance between lines can be specified. Thickness of hatches equals the thickness of object's border.

Chessboard
    

Fills the object using a chessboard pattern (available angle for squares: 0° - 45°). The squares' heights can be specified.

Dots
    

Fills the object using a dotted pattern, distance between dots can be specified.

Honeycomb
    

Fills the object using a honeycomb pattern, distance between the cells can be specified.

Bricks
    

Fills the object using a brick pattern, angles and bricks' heights can be specified.

Weaving
    

Fills the object using a weaving pattern, angles and spacing can be specified.

Symbol
    

Fills the object using a special symbol chosen from a list, distance between symbols can be specified.

Image
    

You can specify location of image on the local disc. The image is repeated periodically, its size is fixed in pixels and top left corner is aligned to the top left corner of the view.

__ |  You can also check the _Inverse filling_ box to fill with the selected pattern the whole ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) _Graphics View_ , except the selected object.  
---|---  
  
## Advanced properties

Advanced properties such as [Dynamic Colors](../Dynamic_Colors/) and [Conditional Visibility](../Conditional_Visibility/) are listed in article [Advanced Features](../Advanced_Features/).

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
