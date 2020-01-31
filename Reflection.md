## My experience with D3.js
There is a pretty good documentation, but it's still hard to create a visualisation from scratch. In matter of fact it's almost impossible to create a complex data visualisation without any example. But I do also think that this depends on the complexity of the visualisation. 

There are many examples on the internet of all kind of data visualisation. I think that every thinkable visualisation is already created, maybe not exact as you design, but all the elements you need are findable online. You just need to transform the data into a usable format or transform the functions to be usable for your data. 

The force layout chart I used, was pretty hard. There were some examples online, that wasn't the problem. The problem I was struggling with was that all the examples had dummy data, which were nicely set and nested. I was struggling with the 700.000 key/elements which I fetched from the NMVW database. The most of the time I spent on this project was to create a usable dataset. The linked force layout which I used, does need a parent and target node, which also need to be linked. The hard part was to create those links between the parents and the targets. This was the hardest part of whole D3 for me. Understanding D3 isn't that hard. All the functions I needed, were online and pretty well explained. It was just a matter of logically thinking and following the flow. 

I've read online that D3 is mostly used with React. That was pretty nice to read, because I do like React. So I was 

Transforming data
The charts I've worked with used a strict data pattern. This means you can;t change much about the structure. Transforming data is something you need to spend al lot of time on as the chart simply won't work without a good structure. I've struggled a bit with what I should do with vanilla javascript and what can be done with d3. Although I think I have some basic understanding, I think I need to work with d3 more to truly understand its capabilities.

Altering the example
I ended up with having to use a lot of different examples before I had the basic structure that did what I wanted. It took about 5-6 tries to find the right example. Changing the example also took al lot of work. It is really important that you first understand the example and then fully understand the features you want to add, because otherwise you will break the whole thing.

Updating the data
The update pattern in d3 is clearly the hardest thing to grasp. I've had many trials and error to get even to most basic pattern working. After that worked I tried to use merge. That didn't work at all and I've ultimately took a look at v5 update pattern. I've got some help to work on the latest update pattern in v5. That does work now but it is not used optimally. The pattern is clean but I still have some redundant code in my app.