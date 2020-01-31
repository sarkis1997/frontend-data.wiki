## Creating data
On start of the application the nodes and links are created with the transformed data.
The links variable is an empty array, which will receive hardcoded data for the first time to create a starting point.
```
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
```
node = node.data(nodes, function(d) { return d.geoName });
	node.exit().remove();
	node = node.enter()
		.append('circle')
```


