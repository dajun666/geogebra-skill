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
      * [Custom Tools](./)



Manual English

  * [Manual](../../../en/)

  * [Reference](../../../../reference/en/)




[](../../)

  * [Manual](../../)
  * Tools
  * [Custom Tools](./)



English

[Česky](../../../cs/Uživatelské_nástroje/) [Deutsch](../../../de/Benutzerdefinierte_Werkzeuge/) [English](./) [Español](../../../es/tools/Herramientas_personalizadas/) [Français](../../../fr/Utilisateur/) [Magyar](../../../hu/tools/Egyéni_eszközök/) [Italiano](../../../it/tools/Strumenti_Personalizzati/) [日本語](../../../ja/tools/カスタムツール/) [Język polski](../../../pl/tools/Narzędzia_niestandardowe/) [Türkçe](../../../tr/Özel_Araçlar/) [Nederlands [Create] ](https://github.com/geogebra/manual/new/main/nl/modules/ROOT/pages)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/tools/Custom_Tools.adoc)

# Custom Tools

GeoGebra Classic allows you to create your own construction tools based on an existing construction.

Once created, your custom tool can be activated by clicking on the related icon or using the related a command in the [Input Bar](../../Input_Bar/).

All tools are automatically saved in the GeoGebra file in which they have been created.

__ |  The outputs of a tool are not movable, therefore they cannot be dragged with the mouse even if they are defined as objects on a path. In case you need a movable output, define instead a list of commands and use it with the [Execute Command](../../commands/Execute/).  
---|---  
  
## Creating custom tools

Create the construction that you want to save as a tool, then select ![Menu-tools-new.svg](../../_images/16px-Menu-tools-new.svg.png) [Create new tool](../../Tool_Creation_Dialog/) in the ![Menu-tools.svg](../../_images/16px-Menu-tools.svg.png) [Tools Menu](../../Tools_Menu/).

In the appearing dialog window, select the _Output objects_ and the _Input Objects_ from the available drop down lists, then assign a _Name_ to the tool.

GeoGebra will automatically assign the same name to the _Command_ that will allow you to use the tool in the input bar. The command name can be customized.

Enter a brief set of instructions in the _Tool help_ box (optional) and upload an image file for the tool's icon (optional).

Select _Finish_ to complete the creation of your custom tool.

## Saving custom tools

When you save a construction as .ggb file, all the custom tools created in the construction are stored in it. To save the tools in separate file(s) use the [Tool Manager Dialog](../../Tool_Manager_Dialog/) by selecting ![Menu-tools.svg](../../_images/16px-Menu-tools.svg.png) _Manage Tools_ in the ![Menu-tools.svg](../../_images/16px-Menu-tools.svg.png) [Tools Menu](../../Tools_Menu/).

__ |  Custom tools will be saved as .ggt files, to distinguish them from standard GeoGebra files (.ggb).  
---|---  
  
## Accessing custom tools

After creating a custom tool, when opening a new GeoGebra file by selecting ![Menu-file-new.svg](../../_images/16px-Menu-file-new.svg.png) _New_ in the ![Menu-file.svg](../../_images/16px-Menu-file.svg.png) [File Menu](../../File_Menu/), the tool's icon will be visible in the GeoGebra toolbar. However, if you open a new GeoGebra window by selecting ![Menu New.png](../../_images/Menu_New.png) _New Window_ in the ![Menu-file.svg](../../_images/16px-Menu-file.svg.png) _File Menu_ , or open GeoGebra after a computer restart, your custom tool won’t be part of the toolbar any longer.

In order to have a custom tool always displayed in the GeoGebra toolbar, save your current settings by selecting ![Menu-file-save.svg](../../_images/16px-Menu-file-save.svg.png) _Save Settings_ in the ![Menu-options.svg](../../_images/16px-Menu-options.svg.png) [Options Menu](../../Options_Menu/).

__ |  To remove a custom tool from the toolbar, select ![Menu-tools-customize.svg](../../_images/16px-Menu-tools-customize.svg.png) _Customize Toolbar_ in the ![Menu-tools.svg](../../_images/16px-Menu-tools.svg.png) _Tools Menu_. Then select the custom tool to remove from the list shown on the left and press the _Remove_ button (GeoGebra desktop) or drag and drop it to the right side (GeoGebra Web and apps). Don’t forget to save your settings after removing the custom tool.  
---|---  
  
## Importing custom tools

When a custom tool is saved on your computer (as a .ggt file), you can import it into any GeoGebra file at any time by selecting ![Menu-file-open.svg](../../_images/16px-Menu-file-open.svg.png) _Open_ in the ![Menu-file.svg](../../_images/16px-Menu-file.svg.png) _File Menu_ , and selecting the custom tool file.

__ | 

  * Opening a GeoGebra tool file (.ggt) in GeoGebra doesn’t affect your construction: it only makes this tool part of the current GeoGebra toolbar.
  * You can also load the .ggt file by dragging it from the computer's File Manager and dropping it into the GeoGebra window.

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
