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
  * [Invert Command](./)



English

[Česky](../../../cs/commands/Invertovat/) [Deutsch](../../../de/commands/Invertiere/) [English](./) [Español](../../../es/commands/Inversa/) [Français](../../../fr/commands/Inverser/) [Magyar](../../../hu/commands/Inverz/) [Italiano](../../../it/commands/Inversa/) [日本語](../../../ja/commands/Invert/) [Nederlands](../../../nl/commands/Inverteer/) [Język polski](../../../pl/commands/Odwrotność/) [Türkçe](../../../tr/commands/TersiniAl/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Invert.adoc)

# Invert Command

Invert( <Matrix> )
    

Inverts the given matrix.

`Invert({{1, 2}, {3, 4}})` yields \\(\begin{pmatrix}-2 & 1\\\1.5 & -0.5\end{pmatrix}\\), the inverse matrix of \\(\begin{pmatrix}1 & 2\\\3 & 4\end{pmatrix}\\).

__ | 

  * In the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/) undefined variables are allowed too.

  
---|---  
  
`Invert({{a, b}, {c, d}})` yields \\(\begin{pmatrix}\frac{d}{ad- bc} & \frac{-b}{ad- bc}\\\\\frac{-c}{ad- bc}& \frac{a}{ad- bc}\end{pmatrix}\\), the inverse matrix of \\(\begin{pmatrix}a & b\\\c & d\end{pmatrix}\\).

Invert( <Function> )
    

Gives the inverse of the function.

`Invert(sin(x))` yields _asin(x)_.

__ | 

  * No account is taken of domain or range, for example for f(x) = x2 or f(x) = sin(x).
  * The command works faster for functions that only contain one _x_. To make your construction more efficient you may want to rearrange your functions and use eg `NInvert((x+1)^2-1)` rather than `NInvert(x^2+2x)`.
  * See also [NInvert Command](../NInvert/), [Eigenvalues Command](../Eigenvalues/), [Eigenvectors Command](../Eigenvectors/), [SVD Command](../SVD/), [Transpose Command](../Transpose/), [JordanDiagonalization Command](../JordanDiagonalization/)

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
