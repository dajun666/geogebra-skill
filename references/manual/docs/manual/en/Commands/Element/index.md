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
  * [Element Command](./)



English

[Česky](../../../cs/commands/Prvek/) [Deutsch](../../../de/commands/Element/) [English](./) [Español](../../../es/commands/Elemento/) [Français](../../../fr/commands/Elément/) [Magyar](../../../hu/commands/Elem/) [Italiano](../../../it/commands/Elemento/) [日本語](../../../ja/commands/Element/) [Nederlands](../../../nl/commands/Element/) [Język polski](../../../pl/commands/Element/) [Türkçe](../../../tr/commands/Öğe/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Element.adoc)

# Element Command

Element( <List>, <Position of Element n> )
    

Yields the _n_ th element of the list.

`Element({1, 3, 2}, 2)` yields _3_ , the second element of _{1, 3, 2}_.

__ |  In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) undefined variables can be used as well.  
---|---  
  
`Element({a, b, c}, 2)` yields _b_ , the second element of _{a, b, c}_.

Element( <Matrix>, <Row>, <Column> )
    

Yields the element of the matrix in the given row and column.

`Element({{1, 3, 2}, {0, 3, -2}}, 2, 3)` yields _-2_ , the third element of the second row of \\(\begin{pmatrix}1&3&2\\\0&3&-2\end{pmatrix}\\).

__ |  In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) undefined variables can be used as well.  
---|---  
  
`Element({{a, b, c}, {d, e, f}}, 2, 3)` yields _f_ , the third element of the second row of \\(\begin{pmatrix}a&b&c\\\d&e&f\end{pmatrix}\\).

Element( <List>, <Index1>, <Index2>, …​)
    

Provided list is _n_ -dimensional list, one can specify up to _n_ indices to obtain an element (or list of elements) at given coordinates.

Let _L = {{{1, 2}, {3, 4}}, {{5, 6}, {7, 8}}}_.

Then `Element(L, 1, 2, 1)` yields _3_ , `Element(L, 2, 2)` yields _{7, 8}_.

__ | 

  * This command only works, if the list or matrix contains elements of one object type (e. g. only numbers or only points).
  * See also [First Command](../First/), [Last Command](../Last/) and [RandomElement Command](../RandomElement/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
