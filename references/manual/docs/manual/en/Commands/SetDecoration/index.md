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
  * [SetDecoration Command](./)



English

[Česky](../../../cs/commands/NastavitDekoraci/) [English](./) [Español](../../../es/commands/Decoración/) [Français](../../../fr/commands/SoitDécoration/) [Italiano](../../../it/commands/ImpDecorazione/) [日本語](../../../ja/commands/SetDecoration/) [Nederlands](../../../nl/commands/Markering/) [Język polski](../../../pl/commands/UstawDekorację/) [Türkçe [Create] ](https://github.com/geogebra/manual/new/main/tr/modules/ROOT/pages/commands) [Magyar [Create] ](https://github.com/geogebra/manual/new/main/hu/modules/ROOT/pages/commands) [Deutsch [Create] ](https://github.com/geogebra/manual/new/main/de/modules/ROOT/pages/commands)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/commands/SetDecoration.adoc)

# SetDecoration Command

SetDecoration( <Object>, <Number> )
    

Sets the decoration of the given object (see also the _Style_ tab in the _Properties_ window of the object). The object must be an angle, a segment or a "fillable object". The second argument in the command is the numeric code of the decoration / fill-style, as described in the following table.

Value | Segment decoration | Angle decoration | Fill-style  
---|---|---|---  
0 | Remove decoration | Remove decoration | Solid fill  
1 | One tick | Two arcs | Hatched  
2 | Two ticks | Three arcs | Cross-hatched  
3 | Three ticks | One tick | Chessboard  
4 | One arrow | Two ticks | Dotted  
5 | Two arrows | Three ticks | Honeycomb  
6 | Three arrows | Clockwise arrow | Brick  
7 | (None) | Anticlockwise arrow | Weave pattern  
  
SetDecoration(<Segment>, <Number>, <Number>)
    

Sets the aspect of the line start and end of a segment. In order to view the decoration, it's necessary to hide the two points that define the vertices of the segment. The segment decoration can also be set in the _Style_ tab of the _Properties_ window of the segment. The first number used as command parameter defines the style of the line segment start, and the second number sets the style of the line segment end, as described in the following table.

Value | Decoration  
---|---  
0 | No decoration  
1 | vertical bar  
2 | empty square  
3 | filled square  
4 | arrow  
5 | filled arrow  
6 | empty dot  
7 | filled dot  
  
© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
