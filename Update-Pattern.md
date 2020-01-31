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

Whenever the user clicks on a node, you will only see other nodes that are directly references by that node. This provides a cleaner view of the requested data where you only see what you need. From here the user can either click on another node which will show nodes that are referenced by that one or reset the entire graph so you will see everything again.

