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

# Wednesday, oct 20
# Thursday, oct 21
# Friday, oct 22
# Monday, oct 25
# Tuesday, oct 26
# Wednesday, oct 27
# Thursday, oct 28
# Friday, oct 29

