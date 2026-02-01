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
  * [PathParameter Command](./)



English

[Česky](../../../cs/commands/ParametrCesty/) [Deutsch](../../../de/commands/PfadParameter/) [English](./) [Español](../../../es/commands/ParámetroRecorrido/) [Français](../../../fr/commands/ParamètreChemin/) [Magyar](../../../hu/commands/ÚtParaméter/) [Italiano](../../../it/commands/ParametroCammino/) [日本語](../../../ja/commands/PathParameter/) [Nederlands](../../../nl/commands/PadParameter/) [Język polski](../../../pl/commands/ParametrKrzywej/) [Türkçe](../../../tr/commands/YolParametresi/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/PathParameter.adoc)

# PathParameter Command

PathParameter( <Point On Path> )
    

Returns the parameter (i.e. a number ranging from _0_ to _1_) of the point that belongs to a [path](../../Geometric_Objects/).

Let `f(x) = x² + x - 1` and _A_ is a point attached to this function with coordinates (1,1) (you can create such point using the point on object tool or `A=Point(f)`, `SetCoords(A,1,1)` commands). Then `PathParameter(A)` yields _a = 0.47_.

In the following table \\(f(x)=\frac{x}{1+|x|}\\) is a function used to map all real numbers into interval (-1,1) and \\(\phi(X,A,B)=\frac{\overrightarrow{AX}\cdot\overrightarrow{AB}}{|AB|^2}\\) is a linear map from line AB to reals which sends A to 0 and B to 1.

Line AB | \\(\frac{f(\phi(X,A,B))+1}2\\)  
---|---  
Ray AB | \\(f(\phi(X,A,B))\\)  
Segment AB | \\(\phi(X,A,B)\\)  
Circle with center _C_ and radius _r_ | Point \\(X=C+(r\cdot \cos(\alpha),r\cdot \sin(\alpha))\\), where \\(\alpha\in ]-\pi,\pi]\\) has path parameter \\(\frac{\alpha+\pi}{2\pi}\\)  
Ellipse with center _C_ and semiaxes \\(\vec{a}\\), \\(\vec{b}\\) | Point \\(X=C+ \vec{a} \cdot \cos(\alpha) + \vec{b} \cdot \sin(\alpha) \\) , where \\(\alpha\in ]-\pi,\pi]\\) has path parameter \\(\frac{\alpha+\pi}{2\pi}\\)  
Hyperbola | Point \\(X = C \pm \vec{a} · \cosh(t) + \vec{b} · \sinh(t)\\) has path parameter \\( \frac{f(t)+1}{4}\\) or \\(\frac{f(t)+3}{4}\\)  
Parabola with vertex V and direction of axis \\(\vec{v}\\). | Point \\(V+\frac{1}{2}p\cdot t^2\cdot \vec{v}+p\cdot t \cdot \vec{v}^{\perp}\\) has path parameter \\(\frac{f(t)+1}2\\).  
Polyline A1…​An | If X lies on AkAk+1, path parameter of _X_ is \\(\frac{k-1+\phi(X,A,B)}{n-1}\\)  
Polygon A1…​An | If X lies on AkAk+1 (using An+1=A1), path parameter of _X_ is \\(\frac{k-1+\phi(X,A,B)}{n}\\)  
List of paths L={p1,…​,pn} | If X lies on pk and path parameter of X w.r.t. pk is _t_ , path parameter of _X_ w.r.t._L_ is \\(\frac{k-1+t}{n}\\)  
List of points L={A1,…​,An} | Path parameter of Ak is \\(\frac{k-1}{n}\\). Point[L,t] returns \\(A_{\lfloor tn\rfloor+1}\\).  
Locus |   
Implicit polynomial | No formula available.  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
