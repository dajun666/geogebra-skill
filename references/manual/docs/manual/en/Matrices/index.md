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
  * [Matrices](./)



English

[Česky](../../cs/Matice/) [Deutsch](../../de/Matrizen/) [English](./) [Español](../../es/Matrices/) [Français](../../fr/Matrices/) [Magyar](../../hu/Mátrixok/) [Italiano](../../it/Matrici/) [日本語](../../ja/行列/) [Nederlands](../../nl/Matrices/) [Język polski](../../pl/Macierze/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Matrices.adoc)

# Matrices

GeoGebra supports real matrices, which are represented as a list of [lists](../Lists/) that contain the rows of the matrix.

In GeoGebra, `{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}` represents the 3x3 matrix \\(\begin{pmatrix}1&2&3\\\ 4&5&6\\\ 7&8&9 \end{pmatrix}\\)

To display a matrix using LaTeX formatting in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/), use the [FormulaText](../commands/FormulaText/) command or drag and drop the matrix definition from _Algebra View_ to _Graphics View_.

In the [Input Bar](../Input_Bar/) type `FormulaText[{{1, 2, 3}, {4, 5, 6}, {7, 8, 9}}]` to display the matrix using LaTeX formatting.

## Accessing Elements of Matrices

To access particular elements of a matrix you can use the [Element Command](../commands/Element/) or the simplified syntax shown in the example below:

Let `matrix={{1, 2}, {3, 4}}`, then:

  * `matrix(1, 1) ` returns the first element in the first line: _1_

  * `matrix(2, 2)`, `matrix(-1,2)`, `matrix(2,-1) ` and `matrix(-1,-1) ` all return the second element of the second line: _4_.

  * In general, `matrix(i, j) `, where _i_ and _j_ are integers, returns the element of the matrix that occupies the _i-th_ row and the _j-th_ column.




## Matrix Operations

Matrix operations are _operations with lists_ , so the following syntaxes produce the described results.

__ |  Some syntaxes can represent operations which are not defined in the same way in the matrices set.  
---|---  
  
### Addition and subtraction

  * `Matrix1 + Matrix2`: adds the corresponding elements of two compatible matrices.

  * `Matrix1 – Matrix2`: subtracts the corresponding elements of two compatible matrices.




### Multiplication and division

  * `Matrix * Number`: multiplies each element of _Matrix_ by the given _Number_.

  * `Matrix1 * Matrix2`: uses matrix multiplication to calculate the resulting matrix.




{{1, 2}, {3, 4}, {5, 6}} * {{1, 2, 3}, {4, 5, 6}} yields the matrix {{9, 12, 15}, {19, 26, 33}, {29, 40, 51}}.

__ |  The rows of the first and columns of the second matrix need to have the same number of elements.  
---|---  
  
  * `2x2 Matrix * Point (or Vector)`: multiplies the _Matrix_ by the given _Point / Vector_ and yields a point.




`{{1, 2}, {3, 4}} * (3, 4)` yields the point _A_ = (11, 25).

  * `3x3 Matrix * Point (or Vector)`: multiplies the _Matrix_ by the given _Point / Vector_ and yields a point.




`{{1, 2, 3}, {4, 5, 6}, {0, 0, 1}} * (1, 2)` gives you the point A = (8, 20).

__ |  This is a special case for affine transformations where homogeneous coordinates are used: (x, y, 1) for a point and (x, y, 0) for a vector. This example is therefore equivalent to: `{{1, 2, 3}, {4, 5, 6}, {0, 0, 1}} * {1, 2, 1}`.  
---|---  
  
  * `Matrix1 / Matrix2`: Divides each element of _Matrix1_ by the corresponding element in _Matrix2_.




__ |  However, GeoGebra supports the syntax `Matrix1 * Matrix2 ^(-1)` .  
---|---  
  
## Other operations

The section [Matrix Commands](../commands/Vector_and_Matrix_Commands/) contains the list of all available commands related to matrices, such as:

  * [Determinant](../commands/Determinant/)[Matrix]: calculates the determinant for the given matrix.

  * [Invert](../commands/Invert/)[Matrix]: inverts the given matrix

  * [Transpose](../commands/Transpose/)[Matrix]: transposes the given matrix

  * [ApplyMatrix](../commands/ApplyMatrix/)[Matrix,Object]: apply affine transform given by matrix on object.

  * [ReducedRowEchelonForm](../commands/ReducedRowEchelonForm/)[Matrix]: converts the matrix to a reduced row-echelon form




© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
