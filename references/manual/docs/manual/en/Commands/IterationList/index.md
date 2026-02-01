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
  * [IterationList Command](./)



English

[Česky](../../../cs/commands/SeznamIterace/) [Deutsch](../../../de/commands/Iterationsliste/) [English](./) [Español](../../../es/commands/ListaIteración/) [Français](../../../fr/commands/ItérationListe/) [Magyar](../../../hu/commands/IterációLista/) [Italiano](../../../it/commands/IterazioneLista/) [日本語](../../../ja/commands/IterationList/) [Nederlands](../../../nl/commands/IteratieLijst/) [Język polski](../../../pl/commands/ListaIteracji/) [Türkçe](../../../tr/commands/DöngüListesi/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/IterationList.adoc)

# IterationList Command

IterationList( <Function>, <Start Value>, <Number of Iterations> )
    

Gives you a list of length _n+1_ (_n_ = number of iterations) whose elements are iterations of the function starting with the start value.

After defining `f(x) = x^2` the command `IterationList(f, 3, 2)` gives you the list _{3, 9, 81}_.

You can also use this command to define a sequence where _a k+1_ depends on _a k_ and _k_. If the input function _f_ is a function of two variables and start value is a list of two numbers _{s, a s}_, then the output list consists of numbers _a s_,_a s+1_,…​.,_a s+n_ where for _k >s_ we have _a k+1=f(k, ak)_.

Define `f(k,a)=(k+1)*a`, which corresponds to the recursive definition of factorial. The command `IterationList(f, {3, 6}, 4)` gives you the list _{6, 24, 120, 720, 5040}_.

IterationList( <Expression>, <Variable Name>, …​, <Start Values>, <Number of Iterations> )
    

Gives you a list of length _n+1_ (_n_ = number of iterations) whose elements are iterations of the expression starting with the given start value. In each iteration the variables in the expression are substituted by last elements of the list. There should be at least as many start values as there are variables, otherwise the result is _undefined_.

Let _A_ , _B_ be points. The command `IterationList(Midpoint(A, C), C, {B}, 3)` internally computes values _C_ 0 = _B_ , _C_ 1 = _Midpoint_(_A_ , _C_ 0), _C_ 2 = _Midpoint_(_A_ , _C_ 1), _C_ 3 = _Midpoint_(_A_ , _C_ 2) and yields {_C_ 0, _C_ 1, _C_ 2, _C_ 3}. Hence for _A_ = (0,0) and _B_ = (8,0) the result will be {(8,0), (4,0), (2,0), (1,0)}.

Let _f_ 0, _f_ 1 be numbers. `IterationList(a + b, a, b, {f_0, f_1}, 5)` fills the first 2 values of the resulting list from the start values. Afterwards the values are computed as _f_ 2 = _f_ 0 \+ _f_ 1, _f_ 3 = _f_ 1 \+ _f_ 2, _f_ 4 = _f_ 2 \+ _f_ 3, _f_ 5 = _f_ 3 \+ _f_ 4. Hence for _f_ 0 = _f_ 1 = 1 the result will be {1, 1, 2, 3, 5, 8}.

__ |  Only the first syntax is supported in the CAS currently  
---|---  
  
__ |  See also [Iteration Command](../Iteration/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
