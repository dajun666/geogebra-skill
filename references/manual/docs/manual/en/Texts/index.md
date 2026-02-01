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
  * [Texts](./)



English

[Česky](../../cs/Texty/) [Deutsch](../../de/Texte/) [English](./) [Español](../../es/Textos/) [Français](../../fr/Textes/) [Magyar](../../hu/Szövegek/) [Italiano](../../it/Testi/) [日本語](../../ja/テキスト/) [Nederlands](../../nl/Teksten/) [Język polski](../../pl/Teksty/) [Türkçe](../../tr/Metinler/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Texts.adoc)

# Texts

Text objects can be easily created using [Text Command](../commands/Text/) or ![Mode text.svg](../_images/24px-Mode_text.svg.png) [Insert Text Tool](../tools/Text/), or by dragging an object from the ![Menu view algebra.svg](../_images/16px-Menu_view_algebra.svg.png) [Algebra View](../Algebra_View/) to the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/). Another way **for advanced users** (described below) is typing into [Input Bar](../Input_Bar/) directly.

## Terms

Static text
    

does not depend on any mathematical objects and is usually not affected by changes of the construction.

Dynamic text
    

contains values of objects that automatically adapt to changes made to these objects.

Mixed text
    

is a combination of static and dynamic text. In order to create a mixed text you may enter the static part of the text using the keyboard (e.g. Point A =). Then, click on the object whose value you want to display in the dynamic part of the text.

## Input via Input Bar

Texts can also be created using the Input Bar. In this case the syntax, which seperates the dynamic and static parts, is to be considered.

__ |  GeoGebra automatically adds the syntax ("Point A = " + A ) necessary to create your mixed text: quotation marks around the static part of the text and a plus (+) symbol to connect the different parts of the text.  
---|---  
  
Input | Description  
---|---  
This is static text | Static text  
A | Dynamic text (if point A exists)  
"Point A = " + A | Two-part mixed text using the value of point A  
"a = " + a + "cm" | Three-part mixed text using the value of number a  
  
__ |  If an object with the name xx already exists and you want to create a static text using the object’s name, you need to enter it with quotation marks ("xx"). Otherwise, GeoGebra will automatically create a dynamic text that gives you the value of object xx instead of its name. However, you can type any text that doesn’t match any existing object’s name without the quotation marks.  
---|---  
  
__ |  Within a mixed text, the static part needs to be in between a pair of quotation marks. Different parts of a text (e.g. static and dynamic parts) can be connected using plus (+) symbols. Since 4.0, the + symbols are not mandatory.  
---|---  
  
__ |  Text objects can also use [LaTeX](../LaTeX/) for typesetting math.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
