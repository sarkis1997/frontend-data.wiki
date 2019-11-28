In this last 2 weeks I'd set the focus on functional programming. I knew what it was, but it was difficult to apply it writing code. In this project I've learned a lot about functional programming. In my code I've used a lot of higher-order functions.

Here is my functional programming pattern I've written:
```javascript
export async function createViz(url, query) {
	createGroupCircles('.chart', 1000, 750, await mapData(url, query));
	addToList(url, query)
}

createViz(url_NMVW07, makeQuery(URI));
```
I've written a createViz function, which creates the complete visualisation. The function receives 2 parameters, the first one is the URL and the second one the query. This 2 parameters are used for fetching data. This function executes 2 other functions. The first one is createGroupCircles, which receives 4 parameters: selector, width, height & data.

```javascript 
createGroupCircles('.chart', 1000, 750, await mapData(url, query));
```

These parameters are used further in the function.\
* `data` is used
    * to pass the data to D3.
    * to pass to a map function and receive the quantity.
    * for many other functions.
* `selector` is used to select the DOM element to apply the visualisation on.
* `width` and `height` are used to to set the format of the visualisation.

The second function that gets executed is the addToList function.
```javascript
addToList(url, query);
```

This function receives the URL and QUERY, which I've mentioned before and maps through it. It selects the DOM select element and append its fetched data as option to it. It also adds a event listener, which executes a function that checks the selected option and passes its URI to the createViz function. This time the createViz function received a function as parameter. The function `makeQuery` returns the query I've written, the only difference is that it receives a parameter. The URI is passed as parameter which is dynamically set in the query. 

```javascript
function checkSelection() {
	var selectedURI = this.options[select.selectedIndex].value;
	createViz(url_NMVW07, makeQuery(selectedURI))
}
```

This are the functions which get executed on executing the createViz function. So the cool thing is that on every executes of `createGroupCircles`, D3 removes all it's elements before executing and creating the new ones. 

```javscript
d3.selectAll('circle')
		.data(data)
		.exit().remove();
```

Further in D3, I am using more functional programming.\
This code created a class for each item (circle), returns and sets it's index dynamically as classname.

```javascript
.attr("class", function(data, index){
			return 'item'+index;})
```

This function returns the radiusScale attribute dynamically as the data quantity property.

```javascript
.attr("r", function(d) {
			return radiusScale(d.qty)
		})
```

This same principal is used a few times more in the code.
