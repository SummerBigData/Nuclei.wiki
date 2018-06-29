Much of this week, I was experimenting with methods of creating a directed graph from each image and running graph algorithms on the result. The rules for graph creation are:

`if a pixel has a neighbor that is at least 2 less than it's value:`  
`    create an edge from the current pixel to all pixels at least 1 less than it's value`  
`else:`  
`    create an edge from the current pixel to all pixels at least 2 less than it's value`  