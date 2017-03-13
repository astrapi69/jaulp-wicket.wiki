We will describe here how to replace dynamically wicket panels.

The project jaulp.wicket.components contains a generic implementation of this functionality. The class SwapComponentsFragmentPanel has two abstract factory methods that have to be implemented in the subclass to provide the view and the edit components.

A view examples of the SwapComponentsFragmentPanel are implemented in the [wicket-examples
](https://github.com/astrapi69/wicket-examples)-project, the [PersonPanel](https://github.com/astrapi69/wicket-examples/blob/master/jaulp.wicket.components.examples/src/main/java/de/alpharogroup/wicket/components/examples/fragment/swapping/person/PersonPanel.java).