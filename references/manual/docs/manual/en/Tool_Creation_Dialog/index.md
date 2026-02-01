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
  * [Tool Creation Dialog](./)



English

[Česky](../../cs/Tvorba_Nástroje/) [Deutsch](../../de/Werkzeug_erstellen_Dialog/) [English](./) [Español](../../es/Nueva_herramienta/) [Français](../../fr/Dialogue_Création_Outil/) [Italiano](../../it/Finestra_di_dialogo_Crea_nuovo_strumento/) [日本語](../../ja/ツール作成ダイアログ/) [Nederlands](../../nl/Macro_dialoogvenster/) [Język polski](../../pl/Okno_Dialogowe_Utwórz_nowe_narzędzie/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages) [Magyar [Create] ](https://github.com/geogebra/manual/new/main/hu/modules/ROOT/pages)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Tool_Creation_Dialog.adoc)

# Tool Creation Dialog

First, create the construction your tool should be able to create later on. In the ![Menu-tools.svg](../_images/18px-Menu-tools.svg.png) [Tools menu](../Tools_Menu/), select ![Menu-tools-new.svg](../_images/18px-Menu-tools-new.svg.png) _Create New Tool_ in order to open the corresponding dialog box. Now you need to fill in the three tabs _Output Objects_ , _Input Objects_ , and _Name and Icon_ in order to create your custom tool.

Create a Square-tool that creates a square whenever you click on two existing points or on two empty spots in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/).

  * Construct a square starting with two points A and B. Construct the other vertices and connect them with the tool ![Mode polygon.svg](../_images/22px-Mode_polygon.svg.png) Polygon to get the square poly1.

  * Select ![Menu-tools-new.svg](../_images/18px-Menu-tools-new.svg.png) _Create New Tool_ in the ![Menu-tools.svg](../_images/18px-Menu-tools.svg.png) _Tools Menu_.

  * Specify the Output Objects: Click on the square or select it from the drop down menu. Also, specify the edges of the square as Output Objects.

  * Specify the Input Objects: GeoGebra automatically specifies the Input Objects for you (here: points A and B). You can also modify the selection of input objects using the drop down menu or by clicking on them in your construction.

  * Specify the Tool Name and Command Name for your new tool.




The Tool Name will appear in GeoGebra's [Toolbar](../Toolbar/), while the Command Name can be used in GeoGebra's [Input Bar](../Input_Bar/).

  * You may also enter text to be shown in the [Toolbar Help](../Toolbar/).

  * You can also choose an image from you computer for the Toolbar icon. GeoGebra resizes your image automatically to fit on a Toolbar button.




__ |  Outputs of the tool are not moveable, even if they are defined as `Point(<Path>)`. In case you need moveable output, you can define a list of commands and use it with [Execute Command](../commands/Execute/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
