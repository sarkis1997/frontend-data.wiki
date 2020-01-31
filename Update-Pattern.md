## Enter, exit, remove, update & merge
On start of the application the nodes and links are created with the transformed data.
The links variable is an empty array, which will receive hardcoded data for the first time to create a starting point.
```javascript
links.push(
	{source: "startPoint", target: "Oceanen"},
	{source: "startPoint", target: "Antarctica"},
	{source: "startPoint", target: "Eurazië"},
	{source: "startPoint", target: "Amerika"},
	{source: "startPoint", target: "Azië"},
	{source: "startPoint", target: "Afrika"},
	{source: "startPoint", target: "Oceanië"}
```
The nodes are created by selecting svg container and appending a group element. In this group all the 'node' classes are selected. On the first selection the group is empty, so I assign the nodes array from the transformed data to the node group. Before I append all the nodes with the `enter()` function, I check with the `exit()` function for surplus nodes and remove them with the `remove()` function. 
```javascript
node = node.data(nodes, function(d) { return d.geoName });
	node.exit().remove();
	node = node.enter()
		.append('circle')
```

When a node is clicked, the update function is ran which which checks if the node attribute `clicked` is true or false (boolean). If it's not clicked, the clicked attribute is set to true and the addChildrenNodes() function is ran. This functions checks if the node `children` attribute is empty or not. If it contains children, it creates a new node and link from the parent to the child. After doing this for all the child nodes, the function `restart()` is called again. The `exit().remove().enter()` functions are called and the nodes get merged through the d3 `merge()` function. 

This same update pattern is also applied for the links.
```javascript
link = link.data(links);
	link.exit().remove();
	link = link.enter().append("line").merge(link);
```

To reset the visualisation I've added a reset button.
With d3 I've added a click event listener. The nodes and links array are set to default and the update function is called.
```javascript
d3.select('#reset')
	.on('click', () => {
	nodes = [dataComplete];
	dataComplete.children[0].map(item => { nodes.push((item)) });

	links = [];
	links.push(
		{source: "startPoint", target: "Oceanen"},
		{source: "startPoint", target: "Antarctica"},
		{source: "startPoint", target: "Eurazië"},
		{source: "startPoint", target: "Amerika"},
		{source: "startPoint", target: "Azië"},
		{source: "startPoint", target: "Afrika"},
		{source: "startPoint", target: "Oceanië"}
		);

	restart()
	})
```