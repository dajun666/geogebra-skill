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
  * [Execute Command](./)



English

[Česky](../../../cs/commands/Vykonat/) [Deutsch](../../../de/commands/Ausführen/) [English](./) [Español](../../../es/commands/Ejecuta/) [Français](../../../fr/commands/Exécute/) [Magyar](../../../hu/commands/Végrehajt/) [Italiano](../../../it/commands/Esegui/) [日本語](../../../ja/commands/Execute/) [Nederlands](../../../nl/commands/Uitvoeren/) [Język polski](../../../pl/commands/Wykonaj/) [Türkçe](../../../tr/commands/Çalıştır/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Execute.adoc)

# Execute Command

__ |  The _Execute_ command works only if the **commands in the list are written in English (US)** , regardless the language chosen for your GeoGebra interface.  
---|---  
  
Execute( <List of Texts> )
    

Executes a list of commands entered as texts.

  * `Execute({"A=(1,1)","B=(3,3)","C = Midpoint(A, B)"})` creates points _A, B_ and their midpoint _C_.

  * `Execute(Join({"f_{1} = 1", "f_{2} = 1"}, Sequence("f_{"+(i + 2) + "} = f_{" + (i+1) + "} + f_{"+ i +"}", i, 1, 10)))` creates the first 10 elements of the [Fibonacci sequence](https://en.wikipedia.org/wiki/Fibonacci_sequence).




Execute( <List of Texts>, <Parameter>, …​ , <Parameter> )
    

Use the placeholders %1, %2 and so on as arguments of the commands in the list. The placeholders will be respectively replaced with the parameters used in the _Execute_ command. Up to 9 parameters can be specified. After the replacement, the resulting scripts will be executed.

`Execute({"Segment(%1,%2)","Midpoint(%1,%2)"}, A, B)` creates the segment _AB_ and its midpoint.

__ |  If the quote symbol (`"`) is not available in your keyboard, use the virtual keyboard of GeoGebra or the command `UnicodeToLetter(34)`  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
