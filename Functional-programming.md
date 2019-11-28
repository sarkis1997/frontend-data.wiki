In this last 2 weeks I'd set the focus on functional programming. I knew what it was, but it was difficult to apply it writing code.

Here is my functional programming pattern I've written:
```javascript
export async function createViz(url, query) {
	createGroupCircles('.chart', 1000, 750, await mapData(url, query));
	addToList(url, query)
}

createViz(url_NMVW07, makeQuery(URI));
```
I've written a createViz function, which creates the complete visualisation. The function receives 2 parameters, the first one is the URL and the second one the query. This 2 parameters are used for fetching data. This function executes 2 other functions. The first one is createGroupCircles, which receives 4 parameters: selector, width, height & data.

These parameters are used further in the function.\
* `data` is used to pass the data to D3.
* `selector` is used to select the DOM element to apply the visualisation on.
* `width` and `height` are used to to set the format of the visualisation.




