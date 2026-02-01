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
  * [Dynamic Colors](./)



English

[Česky](../../cs/Dynamické_barvy/) [Deutsch](../../de/Dynamische_Farben/) [English](./) [Español](../../es/Colores_Dinámicos/) [Français](../../fr/Couleurs_dynamiques/) [Magyar](../../hu/Dinamikus_színek/) [Italiano](../../it/Colori_dinamici/) [日本語](../../ja/動的な色/) [Nederlands](../../nl/Dynamische_kleuren/) [Język polski](../../pl/Kolory_Dynamiczne/) [Türkçe](../../tr/Dinamik_Renkler/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Dynamic_Colors.adoc)

# Dynamic Colors

In GeoGebra, you can change the objects' colour using the _Colour_ tab of the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) [Properties Dialog](../Properties_Dialog/). The colour of an object can also be set to change dynamically: open the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Properties Dialog_ of the object whose colour you would like to define, then select the _Advanced_ tab. The _Dynamic Colours_ sections contains three input boxes which allow you to enter the main colour's components: _Red_ , _Green_ , and _Blue_.

__ | 

  * The RGB values of the main colours are displayed to the right of the _Preview_ box in the _Colour_ tab of the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Properties Dialog_.
  * Dynamic colours can also be defined entering a function with range [0,1].

  
---|---  
  
  * Create three [sliders](../tools/Slider/) a, b, and c with an interval from 0 to 1.

  * Create a polygon, whose colour will be dynamically related to the sliders values.

  * Open the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Properties Dialog_ for the polygon, then enter the names of the three sliders into the _Red_ , _Green_ and _Blue_ input boxes.

  * Close the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Properties Dialog_ and change the values of the sliders in order to find out how each colour component influences the resulting colour of the polygon.




You may also [animate](../Animation/) the sliders with different speeds, in order to see the colour of the polygon change automatically.

The _Dynamic Colours_ section also contains an input box which allows you to change the _Opacity_ of the selected object. You can enter a number ranging in [0,1] (where 0 means transparent, and 1 means 100% opaque), as well as a slider, in order to obtain a dynamic opacity. Other numbers will be ignored.

## RGB / HSV / HSL

Some dynamic colouring patterns can be obtained using a different colour model. Besides the default [RGB](https://en.wikipedia.org/wiki/RGB), GeoGebra offers two more models, [HSV](https://en.wikipedia.org/wiki/HSL_and_HSV) and [HSL](https://en.wikipedia.org/wiki/HSL_and_HSV), that can be selected in the drop down list displayed at the bottom of the _Dynamic Colours_ section of the _Advanced_ tab of the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Properties Dialog_.

To make a point _A_ go through all the colours of the rainbow when moved left and right, switch to _HSV_ mode, then set _Saturation_ and _Value_ to 1, and _Hue_ to `x(A)`.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
