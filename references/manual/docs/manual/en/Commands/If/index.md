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
  * [If Command](./)



English

[Česky](../../../cs/commands/Kdyz/) [Deutsch](../../../de/commands/Wenn/) [English](./) [Español](../../../es/commands/Si/) [Français](../../../fr/commands/Si/) [Magyar](../../../hu/commands/Ha/) [Italiano](../../../it/commands/Se/) [日本語](../../../ja/commands/If/) [Nederlands](../../../nl/commands/Als/) [Język polski](../../../pl/commands/Jeżeli/) [Türkçe](../../../tr/commands/Eğer/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/If.adoc)

# If Command

If( <Condition>, <Then> )
    

Yields a copy of the object _Then_ if the condition evaluates to _true_ , and an undefined object if it evaluates to _false_.

  * Let _n_ = 3. `If(n==3, x + y = 4)` yields line _x_ \+ _y_ = 4, because the condition on number _n_ is met.

  * Let _n_ = 4. `If(n==3, x + y = 4)` creates an _undefined_ object, because the condition on number _n_ is not met .




If( <Condition>, <Then>, <Else> )
    

Yields a copy of object _Then_ if the condition evaluates to _true_ , and a copy of object _Else_ if it evaluates to _false_. **Both objects _must_ be of the same type.**

Let _n_ be a number. `If(n==3, x + y = 4, x - y = 4)` yields line _x_ \+ _y_ = 4 when _n_ = 3, and line _x_ \- _y_ = 4 for all _n_ not equal to 3.

If( <Condition 1>, <Then 1>, <Condition 2>, <Then 2>, …​ , <Else (optional)> )
    

Yields a copy of "Then 1" when first condition is satisfied, "Then 2" if second condition is satisfied etc. If none of the conditions are satisfied and Else is given, this command yields a copy of Else. Otherwise undefined is returned.

`If(a ≟ 1, "Matthew", a ≟ 2,"Larry", a ≟ 3, "Vivian", "Alex")` When _a_ =1 this returns the text "Matthew", for _a_ =2' it returns "Larry", for _a_ =3 "Vivian" and for all other values of _a_ it yields "Alex".

## Conditional Functions

The **If** command can be used to create conditional functions. Such conditional functions may be used as arguments in any command that takes a function argument, such as [Derivative](../Derivative/), [Integral](../Integral/), and [Intersect](../Intersect/).

  * `f(x) = If(x < 3, sin(x), x^2)` yields a piecewise function that equals _sin(x)_ for _x < 3_ and _x 2_ for _x ≥ 3_.

  * `f(x) = If(0 <= x <= 3, sin(x))` yields a function that equals _sin(x)_ for x between 0 and 3 (and undefined otherwise).




A shorter syntax for this is `f(x) = sin(x), 0 <= x <= 3`

  * `f(x) =If(x<-1,x²,-1<=x<=1,1,-x²+2)` yields the piecewise function \\(f(x) = \begin{cases} \begin{array}{rcl}x^{2} & :& x < -1 \\\ 1 & : &-1 \leq x \leq 1 \\\\-x^{2} + 2 & :& \text{otherwise}\end{array}\end{cases} \\).




## Multivariate Conditional Functions

The **If** command can also be used to create multivariate conditional functions. In this case, the definition of the pieces of the given function must contain all the variables of the given function.

Let `sliderVal = 1` be a slider in the interval [1,3]. The command `f(x,y,a,b,c) = If(sliderVal==1, x + 0y +a + 0b + c, sliderVal==2, 0x+ y^2 + 0a +2b +0c, x + y + 0a + b +0c)` yields a multivariate function that equals _x+a+c_ when the slider value is 1, _y 2 \+ 2b_ when the slider value is 2, and _x  
y + b_ when the slider value is 3.

__ | 

  * Derivative of _If(condition, f(x), g(x))_ gives _If(condition, f'(x), g'(x))_. It does not do any evaluation of limits at the critical points.
  * See section: [Boolean values](../../Boolean_values/) for the symbols used in conditional statements.

  
---|---  
  
## If Command in Scripting

**If** command can be used in scripts to perform different actions under certain conditions.

Let _n_ be a number, and _A_ a point. The command `If(Mod(n, 7) == 0, SetCoords(A, n, 0), SetCoords(A, n, 1))` modifies the coordinates of point _A_ according to the given condition. In this case it would be easier to use ` SetCoords(A, n, If(Mod(n, 7) == 0,0,1))`.

__ |  Arguments of **If** must be Objects or [Scripting Commands](../Scripting_Commands/), not assignments. Syntax `b = If(a > 1, 2, 3)` is correct, but _b = 2_ or _b = 3_ would not be accepted as parameters of **If**.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
