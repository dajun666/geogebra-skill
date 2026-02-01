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
  * [Labels and Captions](./)



English

[Česky](../../cs/Štítky_a_popisky/) [Deutsch](../../de/Namen_und_Beschriftungen/) [English](./) [Español](../../es/Etiquetas_y_rótulos/) [Français](../../fr/Étiquettes_et_Légendes/) [Magyar](../../hu/Címkék_és_feliratok/) [Italiano](../../it/Etichette_e_legende/) [日本語](../../ja/ラベルと見出し/) [Nederlands](../../nl/Labels_en_titels/) [Język polski](../../pl/Etykiety_i_Opisy/) [Türkçe](../../tr/Etiketler_ve_Başlıklar/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Labels_and_Captions.adoc)

# Labels and Captions

In GeoGebra, each object has its unique **label**. For labeling you can choose one or more letters, possibly with subscript. For details see [Naming Objects](../Naming_Objects/).

## Show and Hide Labels

You can show or hide the objects labels in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/) in different ways:

  * Select the ![Mode showhidelabel.svg](../_images/22px-Mode_showhidelabel.svg.png) [Show / Hide Label Tool](../tools/Show_Hide_Label/) and select the object whose label you would like to show or hide.

  * Open the [Context Menu](../Context_Menu/) for the desired object and select ![Mode showhidelabel.svg](../_images/22px-Mode_showhidelabel.svg.png) _Show Label_.

  * Open the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) [Properties Dialog](../Properties_Dialog/) for the desired object and check or un-check the checkbox _Show Label_ on tab _Basic_.




## Name and Value

In GeoGebra, every object has a unique name that can be used to label the object in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) _Graphics View_. In addition, an object can also be labeled using its value or its name and value. You can change this label setting in the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Properties Dialog_ on tab _Basic_ by selecting the corresponding option _Name_ , _Value_ , or _Name & Value_ from the drop down menu next to the checkbox _Show Label_.

__ |  The value of a point is its coordinates, while the value of a function is its equation.  
---|---  
  
## Caption

However, sometimes you might want to give several objects the same label, for example, to label the four edges of a square _a_. In this case, GeoGebra offers captions for all objects, in addition to the three labeling options mentioned above. You can set the caption of an object on tab _Basic_ of the ![Menu-options.svg](../_images/16px-Menu-options.svg.png) _Properties Dialog_ by entering the desired caption into the text field called "Caption". Afterwards, you can select the labeling option "Caption" from the drop down menu next to the checkbox "Show Label".

You can use following placeholders in captions:

Placeholder | Meaning  
---|---  
%c | The value of the adjacent spreadsheet cell (to the right), which should be an independent text. Not dynamic: i.e. the caption won't be updated unless you press F9 or Ctrl \+ R  
%v | Value  
%n | Name  
%d | Description  
%f | Definition  
%x | _x_ coordinate (or _x_ coefficient for the line a x + b y + c = 0)  
%y | _y_ coordinate (or _y_ coefficient for the line a x + b y + c = 0)  
%z | _z_ coordinate (or constant _c_ term for the line a x + b y + c = 0)_  
  
Let A be a point and (1,2) be its coordinates. Setting the caption to "Point %n has coordinates %v" results in caption "Point A has coordinates (1,2)"

### LaTeX in Captions

You can also use [LaTeX](../LaTeX/) in your labels, enclosing the desired LaTeX command in dollar characters (e.g. `$ x^{2} $`), and choose from a list of most commonly used Greek letters and operators, just clicking on the little box displayed at the end of the _Caption_ field.

If you want to display a nicely formatted math text, use LaTeX in captions, e.g. to display a fraction like \\( \frac{a}{b} \\), in the caption field type: **`$\frac{a}{b}$`**.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
