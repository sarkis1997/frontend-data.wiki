# Monday, oct 18
* iterating on concept
* research functional programming

# Tuesday, oct 19
Today I've started figuring out what kind of data flow I need in my application. The first thing to get a good data flow is, writing code based on the functional programming concept. Because of my concept, I need to re-use fetch and plotting functions. On every event I need to plot some new data in my SVG and I don't even know how many categories the dataset contains.

The first step was the **data fetching function**, I wanted to write a function that receives data dynamically, did something with it and returns its value. Well the dataset I am using is the data of the 'Nationaal Museum Van Wereldculturen' (NMVW). The function fetches, reads and parse the data. The data paramaters that are passed in are `url` and `query`. 


```javascript
function fetchData(url, query) {
	return fetch(url+"?query="+ encodeURIComponent(query) +"&format=json")
		.then(response => response.json(response))
		.then(
			data => {
				return data.results.bindings;
			})
}
```

After returning the result, I could do more things in this function, but I decided to split my functions more to get a better structure. So I passed this function into another function as a callback function. 

This function calls the fetchData function and passes its parameters to it. This mapData functions maps through the result and returns for each item the geoName and Qty.
```javascript
export function mapData(url, query) {
	return fetchData(url, query)
		.then(
			result => {
				result.map(
					item => {
						let geoName = item.herkomstSuperLabel.value;
						let qty = item.choCount.value;
						return {
							geoName,
							qty
						}
					}
				)
			})
}
```

So now I can receive for each item the geoName and qty, the next step is to write some D3 code. I've started with creating a function that creates a SVG which will be the frame of the data visualisation.

**Sidenote:** Some of this code I'd already wrote in from my previous project. Within this project I've iterated on the code and made a functional programming pattern of it with some improvements in the code and structure.

So the underneath function receives one parameter that is used to define the selector. This selector selects the location of a DOM element and appends things, like a svg and attributes to it.

```javascript
export function createSVG(selector, width, height) {
	d3.select(selector)
		.append("svg")
		.attr("width", width)
		.attr("height", height)
		.append("g")
		.attr("class", "groupCircles")
		.attr("transform", "translate(" + width / 2.5 + ", " + height / 4 + ")");
}
```
After creating a the frame of the data visualisation, I've created a function that creates circles based on the data I pass it. This function receives 3 parameters, I've defined them as `findSelector`, `searchSelector` and `data`. 
1. `findSelector` parameter selects a DOM element with the `select` function.
2. `searchSelector` parameter checks inside the `findSelector` for its parameter.
3. `data` parameter passes its data to the `data` function which binds it to the selection.
4. D3 passes the leftover of the `searchSelector` to the `enter` function which created an item for each leftover data item. 
5. `append` function creates an element for each leftover in the `enter` function.

So if there is no DOM element, the searchSelector won't find anything. D3 receives the data and knows that there isn't a DOM element so it creates one with `enter` and appends elements and its attributes to it.

```javascript
export function createCircles(findSelector, searchSelector, data) {
	d3.select(findSelector).selectAll(searchSelector)
		.data(data)
		.enter()
		.append("circle")
		.attr("class", ".circle")
}
```

# Wednesday, oct 20
I've encountered a problem. I am loading data into my application, but as I want nested categories I had to figure out how I am going to do it. I've already wrote a functional pattern for fetching data and another function for returning the exact data I want from the data I fetch. Well the thing is now, how am I going to append svg and circles to each data fetch and connect it.

After many attempts I've made some progress. This piece of code is passing dynamically data to D3 through the 3rd parameter in the function createCircles. I was struggling on passing data dynamically on every execution of a fetch. I had already figured out with a lot of `console.log` that the data was not reaching the function, because the fetch wasn't fulfilled yet while the variable was passed empty to the function as 3rd parameter.

```javascript
async function createViz(url, query) {

	createSVG('.chart', 1000, 750);
	let qty = await mapDataQty(url, query);
	console.log(qty);
	createCircles('.groupCircles', '.circle', qty)

}
```

The next struggle is the first parameter that is passed in the `createCircles` function. That first parameter defines the DOM element on which the circles will be append. So what's happening now is that every time a new createViz function is executed, all the circles are being appended to the .groupCircles class. I need to figure out how I am going to append the circles to its own group.  

I still haven't figured it out, but in the meanwhile I've improved my code a bit. The variable I created was unnecessary. I've inserted the await function direct as parameter. The reason this is working, is because the execution of the function, will wait until the mapData function will resolve. When this function resolves, it returns its value, which is a array. This way the code is shorter and more readable.
 
```javascript
async function createViz(url, query) {
	createGroupCircles('.chart', 1000, 750, await mapData(url, query));
}
```

I've figured out how to add the circles to its own group. It was pretty easy, but I was struggling for a long time with it. I've made from the 2 different functions 1 function. I am creating a `g` and appending to this element. Very easy, I was just thinking to difficult.

```javascript
export function createGroupCircles(selector, width, height, data) {
	d3.select(selector)
		.append("g")
		.attr("class", "groupCircles")
		.attr("transform", "translate(" + width / 2.5 + ", " + height / 4 + ")")
		.selectAll('.circle')
		.data(data)
		.enter()
		.append("circle")
		.attr("class", function(data, index){
			return 'item'+index;})
}
```

# Thursday, oct 21
I've started to play around with adding force, but soon I've figured out that the next step for me is to clean my data. I am fetching now data with a static query, but this query needs to be dynamic. I should write a function that does something like checking if this query have a child (Narrower skos geoname). So the first step is to escape the es6 string also called string interpolation. 

```javascript
`SELECT ?herkomstSuper ?herkomstSuperLabel (COUNT(?cho) AS ?choCount) 
WHERE {
  ${url} skos:narrower ?herkomstSuper .
`
```
When I fetch the first query, I receive 'herkomstSuper' which is a URI. I think that if I can pass this URI dynamically and keep checking if there is any child URI, I could go all the way from top to down in the object structure of the NMVW database.

I am trying to check the length of the returned array, if that's 0: log something, else map through the array and set for each item the URI and fetch it's data with the fetchData function. This isn't going as expected, it return me 7 for each item the same array. It looks like the changed URI isn't passed into the function.

```javascript
function checkURIchild() {
	fetchData(url_NMVW07, query)
		.then(
			data => {
				if (data.length < 1) {
					console.log('no children more')
				}
				else {
					data.map(
						async item => {
							URI = item.herkomstSuper.value
							console.log(fetchData(url_NMVW07, query))
						}
					)
				}
			}
		)
}

```

After a few hours of trial and error I've made a little progress. I am able to add a array called children to the first fetched array. The only thing is that It's receiving the same query, the URI is not changing. And I think that is because I've passed in the higher order function the query and it's still using the same URI.

```javascript
data.forEach(
	item => {
		console.log(item)
		URI = item.herkomstSuper.value
		item.children = fetchData(url, query)
	}
)
```

```javascript
console.log(URI)
URI = item.herkomstSuper.value
console.log(URI)
```

This is going well, so that means that it's going wrong calling the fetchData function, the parameters don't change.

# Friday, oct 22

🎊 🎊 🎊\
🎊 🎊 🎊\
I've succeed to map through the fetched data and fetch its children.

I turned the variable query into a function that returns a string. The function can receive a parameter `URI`, this sets the URI in the query dynamically.

```javascript
export function makeQuery(URI) {...}
```

When invoking the `checkURIchild` function, I'm passing the URI as parameter. Above the function, in the file I've set the URI variable as follow:
```javascript
let URI = `https://hdl.handle.net/20.500.11840/termmaster2`;
```
In the function `checkURIchild` I am changing this variable to the current item URI and set the current items child to a new fetch function witch receives the new URI as parameter.

```javascript
function checkURIchild(url, query) {
	fetchData(url, query)
		.then(
			data => {
				if (data.length < 1) {
					console.log('no children more')
				} else {

					data.forEach(
						item => {
							console.log(item)
							URI = item.herkomstSuper.value;
							item.children = fetchData(url, makeQuery(URI))
						}

					)
				}
			}
		)
}

checkURIchild(url_NMVW07, makeQuery(URI));
```

The next step is to keep doing this (looping) pattern until the last level of objects.

I've figured out that keep mapping over the results and appending children works. Now I need to figure out how I can make this automatically instead of writing it manually.

```javascript
function checkURIchild(url, query) {
	fetchData(url, query)
		.then(
			data => {
				console.log(data)
				if (data.length < 1) {
					console.log('no children more')
				} else {
					data.forEach(
						item => {
							URI = item.herkomstSuper.value;
							item.children = fetchData(url, makeQuery(URI))
								.then(
									data => {
										console.log(data)
										data.forEach(
											item => {
												URI = item.herkomstSuper.value;
												item.children = fetchData(url, makeQuery(URI))
											}
										)
									}
								)
						}

					)
				}
			}
		)
}
```

I've figured out how to loop over each object and keep checking. This codes runs on fetch a function called `checkCild`. This functions checks if the array is contains any value, if that's true it creates for each item a new URI and calls the higher order function passing its own URI. This keeps looping until the child array doesn't contain anything.

```javascript
fetchAllData(url_NMVW07, makeQuery(URI));

function fetchAllData(url, query) {
	fetchData(url, query)
		.then(
			result => checkChild(url, query, result)
		)
}

function checkChild(url, query, result) {
	if (result.length > 0) {
		result.forEach(
			item => {
				let newURI = item.herkomstSuper.value;
				console.log(item)
				fetchAllData(url_NMVW07, makeQuery(newURI))

			}
		)
	}
}
```

The next step is to find a solution on adding all the nested objects to each other as child to create 1 big object.

# Monday, oct 25
I've found a way to manually nest the child elements. The only problem is that I need to keep writing the same code over and over to map over the data. This is not functional, I need to figure out a way to do this automatically. Also is the data saved in a promise, I need to find a way to nest all the data on a correct way to use in D3.

```javascript
function checkURIchild(url, query) {
	mapData(url, query)
		.then(
			data => {
				console.log(data)
				return data.map(
						item => {
							console.log(item)
							return item.child = mapData(url, makeQuery(item.uri))
								.then(
									data => {
										console.log(data)
										return data.map(
											item => {
												console.log(item)
												return item.child = mapData(url, makeQuery(item.uri))
													.then(
														data => {
															console.log(data)
															return data.map(
																item => {
																	console.log(item)
																	return item.child = mapData(url, makeQuery(item.uri))
																})
														})
											})
									})
						})
			})
}
```

# Tuesday, oct 26

For now I've left it aside. I've started creating colors which depends on the qty objects. The colors get appended to the circles and the sidebar. In HTML I've created a sidebar and appended a `h1` and `h2`. The `h1` will receive the location names and the h2 the qty objects. Underneath I've created the filter. This filter has a select list. Each option is getting passed dynamically. I am doing this by creating a function which I've called 'addToList'. This function uses another function which I've created earlier to fetch data, the `mapData` function. This function fetches data and maps through it and returns for each item the geoName, geoURI and objQTY. After calling this function, I'm assigning for each each item the following code:

```javascript
let select = document.querySelector('#select');
select.addEventListener('change', checkSelection)
let option = document.createElement('option')
option.value = item.geoURI
option.innerHTML = item.geoName;
select.appendChild(option)
```

I select the HTML `select` element and append a event listener which invokes the function `checkSelection` on change of its value. Then I create a variable that creates a HTML `option` element and set its value to the URI of the current item and the name to the geoName of its item. After creating the `option` element, I append it to the `select` element.

the `checkSelection` function creates a variable `selectedURI` which value is equal to the selected option value. Once knowing the selected option, I re-render the data visualisation calling the `createViz` function and passing the new `selectedURI` as parameter to fetch the data of this URI.

```javascript
export function addToList(url, query) {
	mapData(url, query)
		.then(
			data => {
				data.forEach(item => {
					let select = document.querySelector('#select');
					select.addEventListener('change', checkSelection)
					let option = document.createElement('option')
					option.value = item.geoURI
					option.innerHTML = item.geoName;
					select.appendChild(option)
				})
			})
}

function checkSelection() {
	var selectedURI = this.options[select.selectedIndex].value;
	createViz(url_NMVW07, makeQuery(selectedURI))
}
```

## SIDENOTE :boom::boom::boom::boom::boom::boom::boom::boom::boom::boom:
### Had a talk with Laurens about nesting and linking data.
**Before I was trying to nest all the children (all data) into 1 object. Well this is not necessary. Instead I need to create a variable called 'parent' on every fetch. The next step is to create a child object which returns a data fetch with its parents URI. The last step is to create a line with D3. The parent node will be the source and the child node will be the target.**

# Wednesday, oct 27
Sick 🤧 

# Thursday, oct 28
I've started with a fresh look to my code and I figured out that I was thinking too complicated. The solution is much easier. The main issue was, that I was trying to map through the same data a few times. Instead I could use the return function and do things after the return. So I threw away my code and started thinking in steps again. Step by step I came to the following code:

```javascript
export function mapData(url, query) {
	return fetchData(url, query)
		.then(
			// result is the promiseValue Array
			data => {
				//mapping through the array and returning for each item the geoName and qty
				return data.map(
					item => {
						let geoName = item.herkomstSuperLabel.value;
						let geoURI = item.herkomstSuper.value;
						let qty = item.choCount.value;
						return {
							geoName,
							geoURI,
							qty
						}
					}
					)
			})
}


export function createNodes(data) {
	return data.map(
			item => {
				item.childNode = mapData(url_NMVW07, makeQuery(item.geoURI));
				let childNode = item.childNode;
				let parentNode = item.geoName;
				console.log(parentNode)
				console.log(childNode)
				return {
					childNode,
					parentNode
				}
			}
		)
}
```

At this point, I am able to pass the geoURI to and receive the childNode. The parentNode is equal to the items geoName which I've declared before. The childNode is a array, so I need to map through the array and return its geoURI to make links with the parent node.

I've reduced the createNodes function to:
```javascript
function createChildAndParentNode(data) {
	return data.map(
			item => {
				item.childNode = mapData(url_NMVW07, makeQuery(item.geoURI))
			})
}
```
This creates also a childNode property. The parent property I was creating was unnecessary, because the parentNode is already declared as the geoURI property.

After doing research, I found out that I need to specify a object that contains objects with "source" and "target" properties.

```javascript
let nodeLinks = [];
console.log(nodeLinks);

export function createLinks(data) {
	createChildAndParentNode(data);
	data.map(item => {
	//	console.log(item);
		nodeLinks.push(
			{source: item.geoURI,
			target: item.childNode}
			)
	})
}
```

