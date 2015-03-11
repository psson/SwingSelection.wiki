# Construction overview
This is an overview of the order of construction of the SwingSelection
## Basic construction
The first version should be basic and just be a basic click-and-drag selection.
The selection should be simple to add to a Swing Container. For this reason it probably should use the functionality from of a JComponent. Since JComponent is an abstract class a new class is needed. In addition this class should be encapsulated in the SwingSelection class to expose a limited interface to the user. The internal class should then be added to the target Container for drawing.