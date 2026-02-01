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
  * [TableText Command](./)



English

[Česky](../../../cs/commands/TextovaTabulka/) [Deutsch](../../../de/commands/TabellenText/) [English](./) [Español](../../../es/commands/TablaTexto/) [Français](../../../fr/commands/Tableau/) [Magyar](../../../hu/commands/TáblázatSzöveg/) [Italiano](../../../it/commands/TabellaTesto/) [日本語](../../../ja/commands/TableText/) [Nederlands](../../../nl/commands/TabeLT/) [Język polski](../../../pl/commands/TabelaZTekstem/) [Türkçe](../../../tr/commands/TabloMetni/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/TableText.adoc)

# TableText Command

TableText( <List>, <List>, …​ )
    

Creates a text that contains a table of the list objects.

  * `TableText({x^2, 4}, {x^3, 8}, {x^4, 16})` creates a table as a text object with three rows and two columns. All items of the table are left aligned.

  * `TableText(Sequence(i^2, i, 1, 10))` creates a table as a text object with one row. All items of the table are left aligned.




__ |  By default, each list is displayed in its own row of the table.  
---|---  
  
TableText( <List>, <List>, …​, <Alignment of Text> )
    

Creates a text that contains a table of the list objects. The optional text “Alignment of text” controls the orientation and alignment of the table text, as well as the alignment of the separator in decimal values.

__ |  Possible values are "vl", "vc", "vr", "v", "h", "hl", "hc", "hr" and "." or "%" - the default value is "hl".

  * "v" = vertical, i. e. lists are columns
  * "h" = horizontal, i. e. lists are rows
  * "l" = left aligned
  * "r" = right aligned
  * "c" = centered
  * "." = aligned on decimal points
  * "a" = like "." but also displays the padding zeros
  * "%" = converted to a percentage, and aligned on decimal points
  * "p" = like "%" but also displays the padding zeros

  
---|---  
  
  * `TableText({1, 2, 3, 4}, {1, 4, 9, 16}, "v")` creates a text with two columns and four rows whose elements are left aligned.

  * `TableText({1, 2, 3, 4}, {1, 4, 9, 16}, "h")` creates a text with two rows and four columns whose elements are left aligned.

  * `TableText({11.2, 123.1, 32423.9, "234.0"}, "vr")` creates a text with one column whose elements are right aligned.

  * `TableText({A1:A10, B1:B10, C1:C10}, "vl")` creates a text with three columns whose elements (left aligned) are the objects in the given _Spreadsheet_ cells.

  * `TableText({{2011.56, 2, 3.7, 4}, {1, 4.2, 9, 16.365}}, "v.")` creates a text whose elements are aligned on decimal points ![TabPtDec.png](../../_images/TabPtDec.png)

  * `TableText({{2011.56, 2, 3.7, 4}, {1, 4.2, 9, 16.365}}, "v%")` creates a text whose elements are converted to a percentage, and aligned on decimal points ![TableuPourCent.png](../../_images/200px-TableuPourCent.png)




TableText( <List>, <List>, …​, <Alignment of Text>, <Minimum Cell Width>)
    

Creates a text that contains a table of the list objects, with given alignment and cell width (in pixels).

`TableText({x², 4}, {x³, 8}, {x⁴, 16}, "c", 50)` creates a table with three rows and two columns. All items in the table are centered and the cell width is 50 px.

TableText( <List>, <List>, …​, <Alignment of Text>, <Minimum Cell Width>, <Minimum Cell Height>)
    

Creates a text that contains a table of the list objects, with given alignment, cell width and height (in pixels).

`TableText({{"left", "center", "right"}, {"l", "c", "r"}}, "lcr", 45, 80)` creates a table with two rows and three columns. All items in the table have a different alignment. Each cell of the table is 45 px wide and 80 px high.

__ |  The _width_ and the _height_ of a _TableText_ depend on the font size setting.  
---|---  
  
It's also possible to insert:

  * different types of brackets, using the following symbols ||||, ||, {}, [] or ()

  * line separators, using the symbol _

  * column separators, using the symbol |

  * different colourings




  * `TableText({1, 2}, {3, 4}, "c()")` creates the text \\(\begin{pmatrix}{} 1 & 2 \\\ 3 & 4 \\\ \end{pmatrix} \\)

  * `TableText({1, 2}, {3, 4}, "c|_")` creates the text ![TabellaTesto.png](../../_images/50px-TabellaTesto.png)

  * `TableText({1, 2}, {3, 4}, "||")` creates the text \\( \begin{vmatrix}{} 1 & 2 \\\ 3 & 4 \\\ \end{vmatrix} \\)

  * `TableText({1, 2}, {3, 4}, "||||")` creates the text \\(\begin{Vmatrix}{} 1 & 2 \\\ 3 & 4 \\\ \end{Vmatrix} \\)

  * `TableText({{"2x+3y=5","5x+8y=12"}},"{v")` creates the text \\( \left\\{\begin{matrix} 2x+3y=5\\\ 5x+8y=12 \end{matrix}\right.\\)

  * `TableText({{1, 2, 3, 4}, {1, 2, 3, 4}, {1, 2, 3, 4}, {1, 2, 3, 4}, {1, 2, 3, 4}}, "-/|_v")` creates a table with border and no separation lines.

  * `TableText({{1, 2, 3, 4}, {1, 2, 3, 4}, {1, 2, 3, 4}, {1, 2, 3, 4}, {1, 2, 3, 4}}, "|11001 _110001 h")` creates a table with border and one separation line to the right of the first column and under the first row of contents. The value 1 in the syntax means that there is a separation line between the numbers and the value 0 means that there is no separation line or border.

  * `TableText({{"\blue{0, 1, 2, 3, 4}", "\red{4, 3, 2, 1, 0}"}}, "v")` creates a table having the objects in the first row coloured in blue, the ones in the second row coloured in red.




__ |  The [Style Bar](../../Style_Bar/) of a _TableText_ object allows the user to customize the object's appearance, background and text colour and text style.  
---|---  
  
[Online examples by Mike](https://www.geogebra.org/m/Eq5T3vV3)

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
