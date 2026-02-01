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
  * [Curve Command](./)



English

[Česky](../../../cs/commands/Krivka/) [Deutsch](../../../de/commands/Kurve/) [English](./) [Español](../../../es/commands/Curva/) [Français](../../../fr/commands/Courbe/) [Magyar](../../../hu/commands/GörbeParaméteres/) [Italiano](../../../it/commands/Curva/) [日本語](../../../ja/commands/Curve/) [Nederlands](../../../nl/commands/Kromme/) [Język polski](../../../pl/commands/Krzywa/) [Türkçe](../../../tr/commands/Eğri/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/Curve.adoc)

# Curve Command

Curve( <Expression>, <Expression>, <Parameter Variable>, <Start Value>, <End Value> )
    

Yields the Cartesian [parametric curve](../../Curves/) for the given _x_ -expression (first <Expression>) and _y_ -expression (second <Expression>) (using parameter variable) within the given interval [_Start Value_ , _End Value_].

`Curve(2 cos(t), 2 sin(t), t, 0, 2π)` creates a circle with radius _2_ around the origin of the coordinate system.

Curve( <Expression> , <Expression> , <Expression> , <Parameter Variable> , <Start Value> , <End Value> )
    

Yields the 3D Cartesian parametric curve for the given _x_ -expression (first <Expression>), _y_ -expression (second <Expression>) and _z_ -expression (third <Expression>) (using parameter variable) within the given interval [_Start Value_ , _End Value_].

`Curve(cos(t), sin(t), t, t, 0, 10π)` creates a 3D spiral.

__ | 

  * _End Value_ must be greater than or equal to _Start Value_ and both must be finite.
  * _x_ , _y_ and _z_ are not allowed as parameter variables.
  * See [Curves](../../Curves/) for details, also see the [Derivative Command](../Derivative/) and the [Parametric Derivative Command](../ParametricDerivative/).

  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
