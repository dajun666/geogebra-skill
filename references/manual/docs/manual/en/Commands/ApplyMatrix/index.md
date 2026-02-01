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
  * [ApplyMatrix Command](./)



English

[Česky](../../../cs/commands/PouzitiMatice/) [Deutsch](../../../de/commands/MatrixAnwenden/) [English](./) [Español](../../../es/commands/AplicaMatriz/) [Français](../../../fr/commands/AppliquerMatrice/) [Magyar](../../../hu/commands/MátrixTranszformáció/) [Italiano](../../../it/commands/ApplicaMatrice/) [日本語](../../../ja/commands/ApplyMatrix/) [Nederlands](../../../nl/commands/MatrixToepassen/) [Język polski](../../../pl/commands/ZastosujMacierz/) [Türkçe](../../../tr/commands/MatrisUygula/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/ApplyMatrix.adoc)

# ApplyMatrix Command

ApplyMatrix( <[Matrix](../../Matrices/)>, <[Object](../../Geometric_Objects/)> )
    

Transforms the object _O_ so that point _P_ of _O_ is mapped to:

  * point _M*P_ , if _P_ is a _2D_ point and _M_ is a 2 x 2 matrix

  * point _project(M*(x(P), y(P), 1))_ , if _P_ is a _2D_ point and _M_ a 3 x 3 matrix: _project_ is a projection, mapping point _(x, y, z)_ to _(x/z, y/z)_.

  * point _M*P_ , if _P_ is a _3D_ point and _M_ a 3 x 3 matrix

  * point _N*P_ , if _P_ is a _3D_ point and _M_ a 2 x 2 matrix: the matrix _N_ is the _completion or order 3_ of _M_ : given _M_ = \\(\begin{pmatrix}a&b\\\ c&d \end{pmatrix}\\) then _N_ = \\(\begin{pmatrix}a&b&0\\\ c&d&0\\\0&0&1 \end{pmatrix}\\)




Let `M={{cos(π/2),-sin(π/2)}, {sin(π/2), cos(π/2)}}` be the transformation matrix and `u = (2,1)` a given vector (object). `ApplyMatrix(M,u)` yields the vector _u'=(-1,2)_ , i.e. the result of a mathematically positive rotation by 90° of vector _u_.

Let `M={{1,1,0},{0,1,1},{1,0,1}}` be a matrix and `u=(2,1)` a given vector. `ApplyMatrix(M,u)` yields vector _u'=(1,0.67)_. In effect \\(\begin{pmatrix}1&1&0\\\ 0&1&1\\\1&0&1 \end{pmatrix}\\) \\(\begin{pmatrix}2\\\ 1\\\1 \end{pmatrix}\\) = \\(\begin{pmatrix}3\\\ 2\\\3 \end{pmatrix}\\), and (3/3 = 1, 2/3 ≈ 0.67) (rounding to 2 decimal places)

__ |  This command also works with quadrics and [images](../../tools/Image/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
