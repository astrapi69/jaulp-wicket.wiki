We will describe here how to replace dynamically wicket panels.

The project jaulp.wicket.components contains a generic implementation of this functionality. The class SwapComponentsFragmentPanel has two abstract factory methods that have to be implemented in a subclass to provide the view and the edit components.