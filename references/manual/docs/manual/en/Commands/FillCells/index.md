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
  * [FillCells Command](./)



English

[Česky](../../../cs/commands/NaplnitBunky/) [Deutsch](../../../de/commands/FülleZellen/) [English](./) [Español](../../../es/commands/RellenaCeldas/) [Français](../../../fr/commands/RemplirCellules/) [Magyar](../../../hu/commands/MásolásCellákba/) [Italiano](../../../it/commands/RiempiCelle/) [日本語](../../../ja/commands/FillCells/) [Nederlands](../../../nl/commands/CellenVullen/) [Język polski](../../../pl/commands/WypełnijKomórki/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/FillCells.adoc)

# FillCells Command

FillCells( <CellRange>, <Object> )
    

Copies the value/equation etc. of the object to the given cellrange. Resulting cells are [free objects](../../Free_Dependent_and_Auxiliary_Objects/), i.e. independent of object.

__ | 

  * _CellRange_ has to be entered like this: e.g.: _B2:D5_.
  * _Object_ can be anything, e.g.: _3_ , _RandomBetween(0, 10)_ , _Circle(A, B)_.
  * Cells are labelled by column and row, e.g.: _B2_.

  
---|---  
  
FillCells( <Cell>, <List> )
    

Copies values from the list to the first cells on the right of the given cell. Resulting cells are ([Free, Dependent and Auxiliary Objects|free objects)], i.e. independent of the list.

FillCells( <Cell>, <Matrix> )
    

Copies values from the matrix into the spreadsheet. The upper left corner of the matrix is matched to the given cell. Resulting cells are [free objects](../../Free_Dependent_and_Auxiliary_Objects/), i.e. independent of the matrix.

__ |  See also [FillRow](../FillRow/) and [FillColumn](../FillColumn/) commands.  
---|---  
  
__ |  You can use `FillCell(cell, Transpose({list}))` to fill vertically. The extra braces convert the list into a matrix thus `{list}`  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
