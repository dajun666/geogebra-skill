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
  * [SetColor Command](./)



English

[Česky](../../../cs/commands/NastavitBarvu/) [Deutsch](../../../de/commands/SetzeFarbe/) [English](./) [Español](../../../es/commands/Color/) [Français](../../../fr/commands/SoitCouleur/) [Magyar](../../../hu/commands/Szín/) [Italiano](../../../it/commands/ImpColore/) [日本語](../../../ja/commands/SetColor/) [Nederlands](../../../nl/commands/SetColor/) [Język polski](../../../pl/commands/UstawKolor/) [Türkçe](../../../tr/commands/RenkAyarla/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SetColor.adoc)

# SetColor Command

__ |  ![Globe.png](../../_images/64px-Globe.png) This command differs among variants of English:

  * SetColor (US)
  * SetColour (UK + Aus)

  
---|---  
  
SetColor( <Object>, <Red>, <Green>, <Blue> )
    

Changes the color of given object. The red, green and blue represent amount of corresponding color component, 0 being minimum and 1 maximum. Number _t_ exceeding this interval is mapped to it using function \\(2\left|\frac{t}2-\mathrm round\left(\frac{t}2\right)\right|\\).

SetColor( <Object>, <"Color"> )
    

Changes the color of given object. The color is entered as [text](../../Texts/), that may be:

  * an English color name (see [the list of colors](../../../../reference/en/Colors/)). Some of them can be also used in national languages and are listed below.




__ |  If you use this command in a GeoGebraScript, you must use the English color names  
---|---  
  
  * an hexadecimal string of the type #AARRGGBB or #RRGGBB, where _AA_ defines transparency (01 full transparency to FF full opacity), _RR_ defines the red component, _GG_ the green one and _BB_ the blue one.




`SetColor(text1, "#80FF0000")` sets the color of existing _text1_ as red, with a 50% white transparency.

  * Black

  * Dark Gray

  * Gray

  * Dark Blue

  * Blue

  * Dark Green

  * Green

  * Maroon

  * Crimson

  * Red

  * Magenta

  * Indigo

  * Purple

  * Brown

  * Orange

  * Gold

  * Lime

  * Cyan

  * Turquoise

  * Light Blue

  * Aqua

  * Silver

  * Light Gray

  * Pink

  * Violet

  * Yellow

  * Light Yellow

  * Light Orange

  * Light Violet

  * Light Purple

  * Light Green

  * White




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
