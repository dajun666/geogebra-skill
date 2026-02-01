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
  * [ReducedRowEchelonForm Command](./)



English

[Česky](../../../cs/commands/SchodovityTvar/) [Deutsch](../../../de/commands/Treppennormalform/) [English](./) [Español](../../../es/commands/EscalonadaReducida/) [Français](../../../fr/commands/MatriceEchelonnéeRéduite/) [Magyar](../../../hu/commands/RedukáltLépcsősAlakúMátrix/) [Italiano](../../../it/commands/MatriceRigheRidotte/) [日本語](../../../ja/commands/ReducedRowEchelonForm/) [Nederlands](../../../nl/commands/RREF/) [Język polski](../../../pl/commands/PostaćSchodkowaZredukowana/) [Türkçe](../../../tr/commands/İndirgenmişSatırEşelonBiçimi/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/ReducedRowEchelonForm.adoc)

# ReducedRowEchelonForm Command

ReducedRowEchelonForm( <Matrix> )
    

Returns the [reduced echelon form](https://en.wikipedia.org/wiki/Row_echelon_form) of the matrix.

  * `ReducedRowEchelonForm({{1, 6, 4}, {2, 8, 9}, {4, 5, 6}})` yields the matrix \\( \begin{pmatrix} 1 & 0 & 0 \\\ 0 & 1 & 0 \\\ 0 & 0 & 1 \end{pmatrix}\\).

  * `ReducedRowEchelonForm({{2, 10, 11, 4}, {2, (-5), (-6), 12}, {2, 5, 3, 2}})` yields the matrix \\( \begin{pmatrix} 1 & 0 & 0 & 5\\\ 0 & 1 & 0 & -2.8\\\ 0 & 0 & 1 & 2\end{pmatrix}\\).




## CAS Syntax

ReducedRowEchelonForm( <Matrix> )
    

Returns the [reduced echelon form](https://en.wikipedia.org/wiki/Row_echelon_form) of the matrix.

  * `ReducedRowEchelonForm({{1, 6, 4}, {2, 8, 9}, {4, 5, 6}})` yields the matrix \\( \begin{pmatrix} 1 & 0 & 0 \\\ 0 & 1 & 0 \\\ 0 & 0 & 1 \end{pmatrix}\\).

  * `ReducedRowEchelonForm({{2, 10, 11, 4}, {2, (-5), (-6), 12}, {2, 5, 3, 2}})` yields the matrix \\( \begin{pmatrix} 1 & 0 & 0 & 5\\\ 0 & 1 & 0 & \frac{-14}{5} \\\ 0 & 0 & 1 & 2\end{pmatrix}\\).




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
