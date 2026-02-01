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
  * [TrigExpand Command](./)



English

[Česky](../../../cs/commands/TrigonometrickyRozsirit/) [Deutsch](../../../de/commands/TrigErweitere/) [English](./) [Español](../../../es/commands/TrigDesarrolla/) [Français](../../../fr/commands/TrigoDévelopper/) [Magyar](../../../hu/commands/TrigFelbont/) [Italiano](../../../it/commands/TrigSviluppa/) [日本語](../../../ja/commands/TrigExpand/) [Nederlands](../../../nl/commands/Goniometrie_Werkuit/) [Język polski](../../../pl/commands/RozwinięcieTryg/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/TrigExpand.adoc)

# TrigExpand Command

TrigExpand( <Expression> )
    

Expands trigonometric functions of a sum of variables into trigonometric functions of a single variable, or expands products of trigonometric functions into linear expressions.

`TrigExpand(tan(x + y))` gives \\(\frac{\frac{\sin(x)}{\cos(x)}+\frac{\sin(y)}{\cos(y)}} {1-\frac{\sin(x)}{\cos(x)} \cdot \frac{\sin(y)}{\cos(y)}} \\).

`TrigExpand(sin(x)sin(x/3))` gives \\(\frac{1}{2} \; \cos \left( 2 \cdot \frac{x}{3} \right) - \frac{1}{2} \; \cos \left( 4 \cdot \frac{x}{3} \right) \\).

TrigExpand( <Expression>, <Target Function> )
    

Expands trigonometric functions of a sum of variables into expressions containing (when possible) the given target function of a single variable.

`TrigExpand(tan(x + y), tan(x))` gives \\(\frac{-\tan(x) - \tan(y)}{\tan(x) \tan(y) - 1}\\).

## CAS Syntax

CAS syntaxes may show different results, depending on the selected output mode:

`TrigExpand(tan(x + y))` in ![Mode evaluate.svg](../../_images/32px-Mode_evaluate.svg.png) _Evaluate_ mode gives \\(\frac{\frac{\sin(x)}{\cos(x)}+\frac{\sin(y)}{\cos(y)}} {1-\frac{\sin(x)}{\cos(x)} \cdot \frac{\sin(y)}{\cos(y)}} \\) in ![Mode numeric.svg](../../_images/32px-Mode_numeric.svg.png) _Numeric_ mode gives \\(\frac{\sin(x) \cos(y) + \sin(y) \cos(x)}{- \sin(x) \sin(y) +\cos(x) \cos(y) }\\) .

The following commands are only available in the ![Menu view cas.svg](../../_images/16px-Menu_view_cas.svg.png) [CAS View](../../CAS_View/):

TrigExpand( <Expression>, <Target Function>, <Target Variable> )
    

Expands trigonometric expressions into expressions containing (when possible) only the given target function and variable.

  * `TrigExpand(sin(x), sin(x), x/2)` gives \\(2\cos \left( \frac{x}{2} \right) \sin \left( \frac{x}{2} \right) \\)

  * `TrigExpand(sin(x)/(1+cos(x)), tan(x), x/2)` gives \\(\tan \left( \frac{x}{2} \right)\\).




TrigExpand( <Expression>, <Target Function>, <Target Variable>, <Target Variable> )
    

Expands trigonometric expressions into expressions containing (when possible) only the given target function and variables.

`TrigExpand(csc(x) - cot(x) + csc(y) - cot(y), tan(x), x/2, y/2)` gives \\(\tan \left( \frac{x}{2} \right) +\tan \left( \frac{y}{2} \right) \\).

__ |  See also [TrigSimplify Command](../TrigSimplify/) and [TrigCombine Command](../TrigCombine/).  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
