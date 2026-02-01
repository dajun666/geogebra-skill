[ Manual ](https://geogebra.github.io/docs)

[Home](https://www.geogebra.org) [Resources](https://www.geogebra.org/math) [Download](https://www.geogebra.org/download)

### [Manual](../)

  *     * Commands
      * [3D Commands](../commands/3D_Commands/)
      * [Algebra Commands](../commands/Algebra_Commands/)
      * [Chart Commands](../commands/Chart_Commands/)
      * [Conic Commands](../commands/Conic_Commands/)
      * [Discrete Math Commands](../commands/Discrete_Math_Commands/)
      * [Function Commands](../commands/Functions_and_Calculus_Commands/)
      * [Geometry Commands](../commands/Geometry_Commands/)
      * [GeoGebra Commands](../commands/GeoGebra_Commands/)
      * [List Commands](../commands/List_Commands/)
      * [Logic Commands](../commands/Logic_Commands/)
      * [Optimization Commands](../commands/Optimization_Commands/)
      * [Probability Commands](../commands/Probability_Commands/)
      * [Scripting Commands](../commands/Scripting_Commands/)
      * [Spreadsheet Commands](../commands/Spreadsheet_Commands/)
      * [Statistics Commands](../commands/Statistics_Commands/)
      * [Financial Commands](../commands/Financial_Commands/)
      * [Text Commands](../commands/Text_Commands/)
      * [Transformation Commands](../commands/Transformation_Commands/)
      * [Vector and Matrix Commands](../commands/Vector_and_Matrix_Commands/)
      * [CAS Specific Commands](../commands/CAS_Specific_Commands/)
    * Tools
      * [Movement Tools](../tools/Movement_Tools/)
      * [Point Tools](../tools/Point_Tools/)
      * [Line Tools](../tools/Line_Tools/)
      * [Special Line Tools](../tools/Special_Line_Tools/)
      * [Polygon Tools](../tools/Polygon_Tools/)
      * [Circle and Arc Tools](../tools/Circle_and_Arc_Tools/)
      * [Conic Section Tools](../tools/Conic_Section_Tools/)
      * [Measurement Tools](../tools/Measurement_Tools/)
      * [Transformation Tools](../tools/Transformation_Tools/)
      * [Special Object Tools](../tools/Special_Object_Tools/)
      * [Action Object Tools](../tools/Action_Object_Tools/)
      * [General Tools](../tools/General_Tools/)
      * [CAS Tools](../tools/CAS_Tools/)
      * [Spreadsheet Tools](../tools/Spreadsheet_Tools/)
      * [3D Graphics Tools](../tools/3D_Graphics_Tools/)
      * [Custom Tools](../tools/Custom_Tools/)



Manual English

  * [Manual](../../en/)

  * [Reference](../../../reference/en/)




[](../)

  * [Manual](../)
  * [Lists](./)



English

[Česky](../../cs/Seznamy/) [Deutsch](../../de/Listen/) [English](./) [Español](../../es/Listas/) [Français](../../fr/Listes/) [Magyar](../../hu/Listák/) [Italiano](../../it/Liste/) [日本語](../../ja/リスト/) [Nederlands](../../nl/Lijsten/) [Język polski](../../pl/Listy/) [Türkçe](../../tr/Listeler/)

[Edit this Page](https://github.com/geogebra/manual/edit/main/en/modules/ROOT/pages/Lists.adoc)

# Lists

Using curly braces you can create a _list_ of several objects (e.g. points, segments, circles).

  * `L = {A, B, C}` gives you a list consisting of three prior defined points _A_ , _B_ , and _C_.

  * `L = {(0, 0), (1, 1), (2, 2)}` produces a list that consists of the entered points and also creates these nameless points.

  * The short syntax `..` creates a list of successive integers: e.g. `-5..5` creates the list _{-5, -4, -3, -2, -1, 0, 1, 2, 3, 4, 5}_.

  * When a rectangular set of cells in the spreadsheet is filled with data, the short syntax `:` creates the list of the data contained in the portion of the spreadsheet defined by the first and last given cell. The list is filled by columns, e.g. `A1:A5` creates the list containing the data _{A1, A2, A3, A4, A5}_ and `A1:B5` creates the list containing the data _{A1, A2, A3, A4, A5, B1, B2, B3, B4, B5}_.




__ | 

  * By default, the elements of this list are not shown in the ![Menu view graphics.svg](../_images/16px-Menu_view_graphics.svg.png) [Graphics View](../Graphics_View/).
  * Lists can also be used as arguments in list operations (mentioned further in this article) or [List Commands](../commands/List_Commands/).
  * Lists must contain objects of the same type (e.g. lists of numbers, lists of points…​), otherwise lists operations or using lists as commands arguments might yield unreliable results.

  
---|---  
  
## Accessing Elements of Lists

To access particular elements of a list you can use the [Element Command](../commands/Element/) or the simplified syntax shown in the example below:

Let `list = {1, 2, 3, 4, 5}`, then:

  * `list(1)` returns the first element of the list: _1_

  * `list(2)` returns the second element of the list: _2_

  * …​/…​

  * `list(-1)` returns the last element of the list: _5_

  * `list(-5)` returns the first element of the list: _1_

  * `list(0)` returns _undefined_ , as well as `list(k)` for k > 5 or k < -5




## Comparing Lists of Objects

You can compare two lists of objects by using the following syntaxes and commands:

  * `List1 == List2`: checks if the two lists are equal as ordered [tuples](https://en.wikipedia.org/wiki/Tuple), and yields _true_ or _false_.

  * `List1 != List2`: checks if the two lists are not equal as ordered tuples, and yields _true_ or _false_.

  * `Unique(list1) == Unique(list2)` or `list1 \ list2 == {}` : checks if the two lists are equal as sets (i.e. all repeated elements are ignored, as well as the elements order) and yields _true_ or _false_.

  * `Sort(list1) == Sort(list2)`: checks if the two lists are equal as [multisets](https://en.wikipedia.org/wiki/Multiset) (i.e. the elements order is ignored) and yields _true_ or _false_.




See also [Unique](../commands/Unique/) and [Sort](../commands/Sort/) commands.

## List Operators

`<Object> ∈ <List>`: returns _true_ if _Object_ is an element of _List_

`<List1> ⊆ <List2>`: returns _true_ if _List1_ is subset of _List2_

`<List1> ⊂ <List2>`: returns _true_ if _List1_ is a strict subset of _List2_

`<List1> \ <List2>`: creates the set difference of _List1_ and _List2_

## Apply Predefined Operations and Functions to Lists

If you apply [Predefined Functions and Operators](../Predefined_Functions_and_Operators/) to lists, you will always get a new list as a result.

### Addition and subtraction

  * `List1 + List2`: adds the corresponding elements of two lists.

__ |  The two lists need to be of the same length.  
---|---  
  
  * `List + Number`: adds _Number_ to every element of _List_.

  * `List1 – List2`: subtracts the elements of _List2_ from corresponding elements of _List1_.

__ |  The lists need to be of the same length.  
---|---  
  
  * `List – Number`: subtracts _Number_ from every element of _List_.




### Multiplication and division

  * `List1 * List2`: multiplies the corresponding elements of two lists.

__ |  The lists need to be of the same length. If the two lists are compatible matrices, matrix multiplication is used.  
---|---  
  
  * `List * Number`: multiplies every _List_ element by the given _Number_.

  * `List1 / List2`: divides the elements of _List1_ by the corresponding elements of _List2_.

__ |  The two lists need to be of the same length.  
---|---  
  
  * `List / Number`: divides every _List_ element by _Number_.

  * `Number / List`: divides _Number_ by every element of _List_.




__ |  See also [Vector product](../Points_and_Vectors/).  
---|---  
  
### Other examples

  * `List ^ 2`: squares every element of _List_.

  * `2 ^ List`: creates a list of powers of two, using the _List_ elements as exponents.

  * `List1 ^ List2`: creates a list containing _a^b_ , where _a_ and _b_ are corresponding elements of _List1_ and _List2_.

  * `sin(List)`: applies the sine function to every element of _List_.




User defined [functions](../Functions/) can be applied the same way as well.

© GeoGebra® | [License](https://www.geogebra.org/license) | [Help Center](https://help.geogebra.org/) | Built using [Antora](https://antora.org/)

[ ](https://www.youtube.com/user/GeoGebraChannel "Youtube") [ ](https://www.instagram.com/geogebra "Instagram") [ ](https://twitter.com/geogebra "Twitter") [ ](https://www.facebook.com/geogebra "Facebook")
