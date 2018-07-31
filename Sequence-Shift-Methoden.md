Shift-Methoden

shiftWithinTagNameSiblings(@NotNull String shiftElementId, int targetPosition)

String shiftElementId
Die ID des Elementes, das verschoben werden soll
int targetPosition
Die Position, an die das Element verschoben werden soll

Berücksichtigt werden dabei nur Elemente, die den selben Tag-Namen haben, wie das Element, das verschoben werden soll.

sequence.shiftWithinTagNameSiblings(„b“, 3);

Ausgang
Ergebnis
<root>
  <b pos="1" id="a">A</b>
  <b pos="2" id="b">B</b>
  <b pos="3" id="c">C</b>
  <b pos="4" id="d">D</b>
  <c pos="1" id="xyz">XYZ</c>
</root>
<root>
  <b pos="1" id="a">A</b>
  <b pos="3" id="b">B</b>
  <b pos="2" id="c">C</b>
  <b pos="4" id="d">D</b>
  <c pos="1" id="xyz">XYZ</c>
</root>



shiftWithinTagNameSiblings(@NotNull Element shiftElement, int targetPosition)

String shiftElement
Element vom Typ org.jdom2.Element
int targetPosition
Die Position, an die das Element verschoben werden soll

Berücksichtigt werden dabei nur Elemente, die den selben Tag-Namen haben, wie das Element, das verschoben werden soll.

Element shiftElement = "//b[@id='c']";
sequence.shiftWithinTagNameSiblings(shiftElement, 2);

Ausgang
Ergebnis
<root>
  <b pos="1" id="a">A</b>
  <b pos="2" id="b">B</b>
  <b pos="3" id="c">C</b>
  <b pos="4" id="d">D</b>
  <c pos="1" id="xyz">XYZ</c>
</root>
<root>
  <b pos="1" id="a">A</b>
  <b pos="3" id="b">B</b>
  <b pos="2" id="c">C</b>
  <b pos="4" id="d">D</b>
  <c pos="1" id="xyz">XYZ</c>
</root>




shiftWithinAllSiblings(@NotNull String shiftElementId, int targetPosition)

String shiftElementId
Die ID des Elementes, das verschoben werden soll
int targetPosition
Die Position, an die das Element verschoben werden soll

Berücksichtigt werden alle Element, unabhängig ihres Tag-Namens

sequence.shiftWithinTagNameSiblings(„b“, 3);

Ausgang
Ergebnis
<root>
  <b pos="1" id="a">A</b>
  <b pos="2" id="b">B</b>
  <b pos="3" id="c">C</b>
  <b pos="4" id="d">D</b>
  <c pos="5" id="xyz">XYZ</c>
</root>
<root>
  <b pos="1" id="a">A</b>
  <b pos="3" id="b">B</b>
  <b pos="2" id="c">C</b>
  <b pos="4" id="d">D</b>
  <c pos="5" id="xyz">XYZ</c>
</root>




shiftWithinAllSiblings(@NotNull Element shiftElement, int targetPosition)

String shiftElement
Element vom Typ org.jdom2.Element
int targetPosition
Die Position, an die das Element verschoben werden soll

Berücksichtigt werden alle Element, unabhängig ihres Tag-Namens

Element shiftElement = "//b[@id='c']";
sequence.shiftWithinTagNameSiblings(shiftElement, 2);

Ausgang
Ergebnis
<root>
  <b pos="1" id="a">A</b>
  <b pos="2" id="b">B</b>
  <b pos="3" id="c">C</b>
  <b pos="4" id="d">D</b>
  <c pos="5" id="xyz">XYZ</c>
</root>
<root>
  <b pos="1" id="a">A</b>
  <b pos="3" id="b">B</b>
  <b pos="2" id="c">C</b>
  <b pos="4" id="d">D</b>
  <c pos="5" id="xyz">XYZ</c>
</root>

