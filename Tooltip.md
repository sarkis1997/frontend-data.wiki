## Tooltip

### mouseover
Each node is hoverable and whenever the the node is hovered it shows its metadata, for specific the name and its quantity. To achieve this, I've added 2 event listeners. The first one is the `mouseover` event:
```javascript
.on("mouseover", function(d) {
	tooltip
		.transition()
		.duration(200)
		.style("opacity", .9);
	tooltip
		.html(d.geoName + "<br/>"  + d.qty)
		.style("left", (d3.event.pageX) + "px")
		.style("top", (d3.event.pageY - 30) + "px");
})
```
The tooltips opacity is being increased and it received dynamic data that's being inserted as html right into the nodes position.

### mouseout
The second event listener is the `mouseout` event listener. Whenever the cursor is out of the node the tooltips is set to invisible.
.on("mouseout", function(d) {
	tooltip.transition()
		.duration(500)
		.style("opacity", 0);
})