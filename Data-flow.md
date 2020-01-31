## Setup of the project
For a nice and clean flow I use modules.
 * D3-force-layout
   * css
     * global.css
   * js
     * utils
       * changeColorOnQty.js
       * d3Functions.js
       * fetchData.js
       * queries.js
     * app.js
   * media
   * index.html
   * LICENSE
   * README.md

## Data flow

### index.html
The root file is the index.html which calls the first function
```javascript   
<script type="module"> import "./js/app.js" </script>
```

### app.js
The app.js file imports 3 modules:
```javascript
import { url_NMVW07, makeQuery, URI } from './utils/queries.js';
import { mapData } from './utils/fetchData.js';
import { createFramework } from './utils/d3Functions.js';
```
and runs the async `createViz()` function:
```javascript
async function createViz(url, query) {
	createFramework(url, await mapData(url, query));
}

createViz(url_NMVW07, makeQuery(URI));
```
The parameters are imported from the queries.js file.
This functions invokes another function called `createFramework` which receives 2 parameters.
The first parameter is the `url` and the second one is promise function. It waits for the result of the `mapData` function. The `mapData` function invokes the `fetchData` function which returns the data. Then it creates for each item of the data array specific attributes.

```javascript
function fetchData(url, query) {
	return fetch(url+"?query="+ encodeURIComponent(query) +"&format=json")
		.then(response => response.json(response))
		.then(
			data => {
				return data.results.bindings;
			})
}

export function mapData(url, query) {
	return fetchData(url, query)
		.then(
			data => {
				return data.map(
					item => {
						let geoName = item.herkomstSuperLabel.value;
						let geoURI = item.herkomstSuper.value;
						let qty = item.choCount.value;
						let clicked= item.clicked;
						clicked = false;
						return {
							geoName,
							geoURI,
							qty,
							clicked
						}
					}
					)
			})
}
```

After this is done the `createFramework` function gets invoked with the new data array as parameter.

### queries.js
The queries.js file requires 1 parameter when it gets invoked, `URI`.
It returns a sparql query string with the `URI` parameter, which is hardcoded.
```javascript
export const url_NMVW07 = "https://api.data.netwerkdigitaalerfgoed.nl/datasets/ivo/NMVW/services/NMVW-07/sparql";
export let URI = `https://hdl.handle.net/20.500.11840/termmaster2`;

export function makeQuery(URI) { return `
PREFIX rdf: <http://www.w3.org/1999/02/22-rdf-syntax-ns#>
PREFIX dc: <http://purl.org/dc/elements/1.1/>
PREFIX dct: <http://purl.org/dc/terms/>
PREFIX skos: <http://www.w3.org/2004/02/skos/core#>
PREFIX edm: <http://www.europeana.eu/schemas/edm/>
PREFIX foaf: <http://xmlns.com/foaf/0.1/>

SELECT ?herkomstSuper ?herkomstSuperLabel (COUNT(?cho) AS ?choCount) 
WHERE {
  <${URI}> skos:narrower ?herkomstSuper .
  ?herkomstSuper skos:prefLabel ?herkomstSuperLabel .

  ?herkomstSuper skos:narrower* ?herkomstSub .
  ?herkomstSub skos:prefLabel ?herkomstSubLabel .

  ?cho dct:spatial ?herkomstSub .
  
} GROUP BY ?herkomstSuper ?herkomstSuperLabel
`
}
```

#### createFramework() --> d3Functions.js
The createFramework function is the main D3 function and is build of small functions.
On the run it automatically executes this code
```javascript
let data = await createDataSet(url_NMVW07, makeQuery(URI));
	let dataComplete = [{geoName: 'startPoint', children: data, qty: 0}][0];
	let width = 1000;
	let height = 700;

	let nodes = [dataComplete];
	dataComplete.children[0].map(item => { nodes.push((item)) });
	let links = [];

	//calculating the total objects and setting its value to startpoint
	let objectsAmount = nodes.map(item => {return Number(item.qty)});
	let objectsSum = function (array) {
		return array.reduce(function (a, b) {
			return a + b;
		})
	};

	dataComplete.qty = objectsSum(objectsAmount);


	let simulation = d3.forceSimulation();

	let svg = d3.select('svg')
		.attr('width', width)
		.attr('height', height)
		.attr('class', 'frame')

	let link = svg
		.append('g')
		.attr('class', 'linkGroup')
		.attr("stroke", "black").attr("stroke-width", 1)
		.selectAll('.link');

	let node = svg
		.append('g')
		.attr('class', 'nodeGroup')
		.attr("stroke", "black").attr("stroke-width", 1)
		.selectAll('.node');

	let tooltip = d3.select("body").append("div")
		.attr("class", "tooltip")
		.style("opacity", 0);

	restart();
```
After setting the visualisation ready it invokes the `restart` function.
The `restart` function creates the links and nodes which are used to connect with eachother in the visualisation.
The d3 simulation is also invoked to create a force so it looks like a forced layout.
```javascript
function restart() {
		if (links.length === 0) {
			links.push(
				{source: "startPoint", target: "Oceanen"},
				{source: "startPoint", target: "Antarctica"},
				{source: "startPoint", target: "Eurazië"},
				{source: "startPoint", target: "Amerika"},
				{source: "startPoint", target: "Azië"},
				{source: "startPoint", target: "Afrika"},
				{source: "startPoint", target: "Oceanië"}
			)
		}

	//	let dataqty = nodes.map(item => { return item.qty });
	//	let radiusScale = d3.scaleSqrt().domain([d3.min(dataqty), d3.max(dataqty)]).range([1, 10]);

		node = node.data(nodes, function(d) { return d.geoName });
		node.exit().remove();
		node = node.enter()
			.append('circle')
			.attr('r', function(d) {
				if (d.geoName === 'startPoint') { return 5 }
				else if (d.qty <= 1000 ) { return 5 }
				else if (d.qty > 1000 && d.qty <= 50000) { return 10 }
				else if (d.qty > 50000 && d.qty <= 100000) { return 20 }
				else if (d.qty > 100000 && d.qty <= 300000) { return 30 }
				else if (d.qty >= 300000) { return 40 }

			})
			.attr('fill', function (d) {
				if (d.geoName === 'startPoint') {
					return 'orange'
				} else {
					return changeColorOnQtyCircle(d.qty)
				}
			})
			.call(d3.drag()
				.on("start", dragstarted)
				.on("drag", dragged)
				.on("end", dragended))
			.on('click', function(d) {
				if ( d.geoName === 'startPoint' ) { return }
				else {
					update(d)
				}
			})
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
			.on("mouseout", function(d) {
				tooltip.transition()
					.duration(500)
					.style("opacity", 0);
			})
			.merge(node);


		link = link.data(links);
		link.exit().remove();
		link = link.enter().append("line").merge(link);
// merging local variable link with array, with the global variable link array, so creating 1 array.

		simulation.nodes(nodes)
		simulation.force("link", d3.forceLink(links).id(function(d) { return d.geoName }).distance(100).strength(1));
		simulation.force("charge", d3.forceManyBody().strength(-30))
			.force("center", d3.forceCenter(width / 2, height / 2))
			.velocityDecay(0.4)
			.force("collide",d3.forceCollide( function(d){return d.r + 8 }).iterations(16) )
			.alphaTarget(1)
			.on("tick", ticked);

	}
```

On click of a node the `update` function will run which basically do does the same as the restart function, but with the new nodes and links that are created.