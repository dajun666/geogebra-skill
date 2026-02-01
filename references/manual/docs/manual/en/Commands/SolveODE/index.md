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
  * [SolveODE Command](./)



English

[Česky](../../../cs/commands/VyresitODE/) [Deutsch](../../../de/commands/LöseDgl/) [English](./) [Español](../../../es/commands/ResuelveEDO/) [Français](../../../fr/commands/RésolEquaDiff/) [Magyar](../../../hu/commands/DifferenciálEgyenletNumerikusan/) [Italiano](../../../it/commands/RisolviEDO/) [日本語](../../../ja/commands/SolveODE/) [Nederlands](../../../nl/commands/DV/) [Język polski](../../../pl/commands/RozwiążRównanieRóżniczkoweZwyczajne/) [Türkçe](../../../tr/commands/ÇözDD/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SolveODE.adoc)

# SolveODE Command

SolveODE( <f'(x, y)> )
    

Attempts to find the exact solution of the first order ordinary differential equation (ODE) \\(\frac{dy}{dx}(x)=f'(x, y(x))\\).

`SolveODE(2x / y)` yields _\\(\sqrt{2} \sqrt{-c_{1}+x^{2}}\\)_ , where \\(c_{1}\\) is a constant.

__ |  \\(c_{1}\\) will be created as an auxiliary object with a corresponding slider.  
---|---  
  
SolveODE( <f'(x, y)>, <Point on f> )
    

Attempts to find the exact solution of the first order ODE \\(\frac{dy}{dx}(x)=f'(x, y(x))\\) and returns the solution through the given point (Cauchy problem).

`SolveODE(y / x, (1, 2))` yields _y = 2x_.

SolveODE( <f'(x, y)>, <Start x>, <Start y>, <End x>, <Step> )
    

Solves first order ODE \\(\frac{dy}{dx}=f'(x, y)\\) numerically with given start point, end and step for _x_.

`SolveODE(-x*y, x(A), y(A), 5, 0.1)` solves \\(\frac{dy}{dx}=-xy\\) using previously defined _A_ as a starting point.

__ | 

  * [Length](../Length/)( <Locus> ) allows you to find out how many points are in the computed locus.
  * [First](../First/)( <Locus>, <Number> ) allows you to extract the points as a list.
  * To find the "reverse" solution, just enter a negative value for _End x_ , for example `SolveODE(-x*y, x(A), y(A), -5, 0.1)`

  
---|---  
  
SolveODE( <y'>, <x'>, <Start x>, <Start y>, <End t>, <Step> )
    

Solves first order ODE \\(\frac{dy}{dx}=\frac{f(x, y)}{g(x, y)}\\) with given start point, maximal value of an internal parameter _t_ and step for _t_. This version of the command may work where the first one fails e.g. when the solution curve has vertical points.

`SolveODE(-x, y, x(A), y(A), 5, 0.1)` solves \\(\frac{dy}{dx}=- \frac{x}{y} \\) using previously defined _A_ as a starting point.

__ |  To find the "reverse" solution, just enter a negative value for _End t_ , for example `SolveODE(-x, y, x(A), y(A), -5, 0.1)`.  
---|---  
  
SolveODE( <b(x)>, <c(x)>, <f(x)>, <Start x>, <Start y>, <Start y'>, <End x>, <Step> )
    

Solves second order ODE \\(y'' + b(x) y' + c(x) y = f(x)\\).

`SolveODE(x^2, 2x, 2x^2 + x, x(A), y(A), 0, 5, 0.1)` solves the second order ODE using previously defined _A_ as a starting point.

__ |  Always returns the result as locus. The algorithms are currently based on [Runge-Kutta numeric methods](https://en.wikipedia.org/wiki/Runge-Kutta_methods).  
---|---  
  
__ |  See also [SlopeField command](../SlopeField/).  
---|---  
  
## CAS Syntax

SolveODE( <Equation> )
    

Attempts to find the exact solution of the first or second order ODE. For first and second derivative of _y_ you can use _y'_ and _y''_ respectively.

`SolveODE(y' = y / x)` yields _y = c 1 x_.

SolveODE( <Equation>, <Point(s) on f> )
    

Attempts to find the exact solution of the given first or second order ODE which goes through the given point or list of points.

`SolveODE(y' = y / x, (1, 2))` yields _y = 2x_.

SolveODE( <Equation>, <Point(s) on f>, <Point(s) on f'> )
    

Attempts to find the exact solution of the given first or second order ODE and goes through the given _point (or list of points) on f_ and _f'_ goes through the given _point (or list of points) on f'_ .

`SolveODE(y'' - 3y' + 2 = x, (2, 3), (1, 2))` yields \\( y = \frac{-9 x^2 e^3 + 30 x e^3 - 32 {(e^3)}^2 + 138 e^3 + 32 e^{3 x} }{54 e^3} \\).

SolveODE( <Equation>, <Dependent Variable>, <Independent Variable>, <Point(s) on f> )
    

Attempts to find the exact solution of the given first or second order ODE which goes through the given point (or list of points).

`SolveODE(v' = v / w, v, w, (1, 2))` yields _v = 2w_.

SolveODE( <Equation>, <Dependent Variable>, <Independent Variable>, <Point(s) on f>, <Point(s) on f'> )
    

Attempts to find the exact solution of the given first or second order ODE which goes through the given _point (or list of points) on f_ and _f'_ goes through the given _point (or list of points) on f'_ .

`SolveODE(v' = v / w, v, w, (1, 2), (0, 2))` yields _v = 2w_.

__ |  For compatibility with input bar, if the first parameter is just an expression without _y'_ or _y''_ , it is supposed to be right hand side of ODE with left hand side _y'_.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
