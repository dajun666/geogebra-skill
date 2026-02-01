[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Manual](../../)

  *     * Commands
      * [3D Commands](../../commands/3D_Commands/)
      * [Algebra Commands](../../commands/Algebra_Commands/)
      * [Chart Commands](../../commands/Chart_Commands/)
      * [Conic Commands](../../commands/Conic_Commands/)
      * [Discrete Math Commands](../../commands/Discrete_Math_Commands/)
      * [Function Commands](../../commands/Functions_and_Calculus_Commands/)
      * [Geometry Commands](../../commands/Geometry_Commands/)
      * [GeoGebra Commands](../../commands/GeoGebra_Commands/)
      * [List Commands](../../commands/List_Commands/)
      * [Logic Commands](../../commands/Logic_Commands/)
      * [Optimization Commands](../../commands/Optimization_Commands/)
      * [Probability Commands](../../commands/Probability_Commands/)
      * [Scripting Commands](../../commands/Scripting_Commands/)
      * [Spreadsheet Commands](../../commands/Spreadsheet_Commands/)
      * [Statistics Commands](../../commands/Statistics_Commands/)
      * [Financial Commands](../../commands/Financial_Commands/)
      * [Text Commands](../../commands/Text_Commands/)
      * [Transformation Commands](../../commands/Transformation_Commands/)
      * [Vector and Matrix Commands](../../commands/Vector_and_Matrix_Commands/)
      * [CAS Specific Commands](../../commands/CAS_Specific_Commands/)
    * Tools
      * [Movement Tools](../Movement_Tools/)
      * [Point Tools](../Point_Tools/)
      * [Line Tools](../Line_Tools/)
      * [Special Line Tools](../Special_Line_Tools/)
      * [Polygon Tools](../Polygon_Tools/)
      * [Circle and Arc Tools](../Circle_and_Arc_Tools/)
      * [Conic Section Tools](../Conic_Section_Tools/)
      * [Measurement Tools](../Measurement_Tools/)
      * [Transformation Tools](../Transformation_Tools/)
      * [Special Object Tools](../Special_Object_Tools/)
      * [Action Object Tools](../Action_Object_Tools/)
      * [General Tools](../General_Tools/)
      * [CAS Tools](../CAS_Tools/)
      * [Spreadsheet Tools](../Spreadsheet_Tools/)
      * [3D Graphics Tools](../3D_Graphics_Tools/)
      * [Custom Tools](../Custom_Tools/)



Manual English

  * [Manual](../../../en/)

  * [Reference](../../../../reference/en/)




[](../../)

  * [Manual](../../)
  * [Image Tool](./)



English

[Česky](../../../cs/tools/Obrázek/) [Deutsch](../../../de/tools/Bild/) [English](./) [Español](../../../es/tools/Imagen/) [Français](../../../fr/tools/Image/) [Magyar](../../../hu/tools/Kép_beszúrása/) [Italiano](../../../it/tools/Immagine/) [日本語](../../../ja/tools/画像の挿入/) [Nederlands](../../../nl/tools/Afbeelding_invoegen/) [Język polski](../../../pl/tools/Obraz/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/tools)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/tools/Image.adoc)

# Image Tool

Activate the ![Mode image.svg](../../_images/20px-Mode_image.svg.png) _Image_ tool to open a dialog window that allows to browse the content of your device and select the image file that will be inserted in the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../../Graphics_View/). On mobile and Web versions it is also possible to import live images from the camera.

__ | 

  * Transparent [GIF](https://en.wikipedia.org/wiki/GIF) and [PNG](https://en.wikipedia.org/wiki/Portable_Network_Graphics) files are supported, but for PNGs it is necessary to make sure that they have an alpha channel (for example if editing is made using [IrfanView](http://www.irfanview.com/), save using the PNGOUT plugin and choose **RGB+Alpha**)
  * Inserted images will be auxiliary objects by default.

  
---|---  
  
## Position and Properties of Images

The position of an image can be absolute on screen or relative to the coordinate system: this setting can be specified in the _Position_ tab of the ![Menu-options.svg](../../_images/16px-Menu-options.svg.png) [Properties Dialog](../../Properties_Dialog/) of the image.

GeoGebra creates automatically 2 points at the bottom corners of the image, that can be used to place and resize the image. These points are defined in the settings as:

  * _Corner 1_ : position of the bottom left corner of the image

  * _Corner 2_ : position of the bottom right corner of the image




You can specify up to three corner points of the image in the _Position_ tab of the ![Menu-options.svg](../../_images/16px-Menu-options.svg.png) _Properties Dialog_ of the image. This gives you the flexibility to scale, rotate, and distort images (see also the [Corner](../../commands/Corner/) command). Besides the previous ones, it is possible to define the

  * _Corner 4_ : position of the upper left corner of the image




__ |  _Corner 2_ controls the width of the image, and _Corner 4_ controls the height of the image. Both of them can be set only if _Corner 1_ has been set before.  
---|---  
  
Create three points _A_ , _B_ , and _C_ and insert an image into the ![Menu view graphics.svg](../../_images/16px-Menu_view_graphics.svg.png) _Graphics View_ to explore the effects of the corner points.

  * Set point _A_ as the first and point _B_ as the second corner of your image. Activate the ![Mode move.svg](../../_images/22px-Mode_move.svg.png) _Move_ tool and drag points _A_ and _B_ to change the width of the image.

  * Now, remove point _B_ as the second corner of the image. Set point _A_ as the first and point _C_ as the fourth corner and explore how dragging the points now influences the height of the image.

  * Finally, set all three corner points and see how dragging the points distorts your image.




In order to attach your image to a point _A_ , and set its size (e.g. width = 3 and height = 4 units):

  * Set _Corner 1_ to _A_

  * Set _Corner 2_ to _A + (3, 0)_

  * Set _Corner 4_ to _A + (0, 4)_




__ |  If you activate the ![Mode move.svg](../../_images/22px-Mode_move.svg.png) _Move_ tool and drag point _A_ , the size of your image does not change.  
---|---  
  
You may specify an image as a _Background_ image in the _Basic_ tab of the ![Menu-options.svg](../../_images/16px-Menu-options.svg.png) _Properties Dialog_ of the image. A background image lies behind the coordinate axes and becomes non selectable.

__ |  In order to change the background setting of an image, open the ![Menu-options.svg](../../_images/16px-Menu-options.svg.png) _Properties Dialog_ of the image by selecting ![Menu-options.svg](../../_images/16px-Menu-options.svg.png) _Object Properties_ from the ![Menu-edit.svg](../../_images/16px-Menu-edit.svg.png) [Edit Menu](../../Edit_Menu/). In the Web version and the apps, it is necessary to check the _Show Auxiliary Objects_ option in the ![Menu view algebra.svg](../../_images/16px-Menu_view_algebra.svg.png) _Algebra View_ properties first, so the image is displayed in the list of objects in the _Algebra View_ , then select the image in the ![Menu view algebra.svg](../../_images/16px-Menu_view_algebra.svg.png)Algebra View, and open its _Properties_ dialog.  
---|---  
  
The _Opacity_ of an image can be changed in order to see objects or axes that lie behind the image: use the slider to specify an _Opacity_ value between 0 and 100 in the _Color_ tab of the ![Menu-options.svg](../../_images/16px-Menu-options.svg.png) _Properties Dialog_ of the image.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
