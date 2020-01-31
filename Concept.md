## NMVW database force layout
The NMVW database contains more than 700.000 objects. The NMVW knows that most of their collection is from Indonesia, but it is still hard to imagine how the origin tree looks like of all those objects. That's why I wanted to create a interactive visualisation which the user can explore.

### Target Audience
This app is for the client.
This data visualisations brings better insight in the collection the NMVW owns.

## Graph type
I've chosen for a tree lookalike graph. It's also called a force layout.
It is used to show the connectivity between data(points), which is handy for my case.

### Interaction
* Click on a node to toggle its children.
* Click on a node with children to toggle off the children.
* Hover over a node to display its meta.
* Click on the reset button to reset the whole visualisation.
* Drag nodes to create a better sight.