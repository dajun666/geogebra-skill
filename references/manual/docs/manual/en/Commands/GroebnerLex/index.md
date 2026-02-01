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
  * [GroebnerLex Command](./)



English

[Česky](../../../cs/commands/GroebnerLex/) [Deutsch](../../../de/commands/GröbnerLex/) [English](./) [Español](../../../es/commands/GroebnerLex/) [Français](../../../fr/commands/GroebnerLex/) [Italiano](../../../it/commands/GroebnerLex/) [日本語](../../../ja/commands/GroebnerLex/) [Nederlands](../../../nl/commands/GroebnerLex/) [Język polski](../../../pl/commands/BazaGroebneraLeks/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands) [Magyar [Create] ](https://github.com/geogebra/manual/new/main/hu/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/GroebnerLex.adoc)

# GroebnerLex Command

## CAS Syntax

GroebnerLex( <List of Polynomials> )
    

Computes the Gröbner basis of the list of the polynomials with respect to lexicographical ordering of the variables (also known as _lex_ , _plex_ or _pure lexical_ ordering).

`GroebnerLex({x^3-y-2,x^2+y+1})` yields {\\( y^{3} + 4 y^{2} + 7 y + 5, x - y^{2} - 3 y - 3 \\)}.

GroebnerLex( <List of Polynomials>, <List of Variables> )
    

Computes the Gröbner basis of the list of the polynomials with respect to lexicographical ordering of the given variables (also known as _lex_ , _plex_ or _pure lexical_ ordering).

`GroebnerLex({x^3-y-2,x^2+y+1},{y,x})` yields {\\( -x^{3} - x^{2} + 1, -y - x^{2} - 1 \\)}.

__ |  See also [GroebnerDegRevLex](../GroebnerDegRevLex/) and [GroebnerLexDeg](../GroebnerLexDeg/) commands.  
---|---  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
