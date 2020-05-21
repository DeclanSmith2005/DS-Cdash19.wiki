Today I added the function that I've been talking about for some time, the one where the user can type in the name of a country, province, or state, and find the Covid-19 data for that place displayed for them. This has been coming for a long time, and I'm really happy with the way it turned out. 

## Steps:

### 1) I created JSON document

The reason that I had to copy my CSV into the JSON format was that in order to create the sequential search that I was going to use for this project, I needed to use JSON. Originally I thought this was going to be a much more difficult project than it actually was; I had thought that I was going to need to create a Python converter document much like the one we used to create our map data, but luckily I remembered that these types of converters can be found online. YAY! So anyway, now I had the JSON document to get the thing to work. 

### 2) I wrote the function

Basically, the way my function works is first, it retrieves the user input inside my input element so that the function knows the data that it will be looking for. Then I simply created a For Loop that goes through my JSON document and compares the input value from the user to the province and country values for each object in the JSON file. If it finds a match, it uses string concatenation to write that object's values for recoveries, deaths, and confirmed cases to a variable. Finally, I write the string within that variable to a div element on my webpage. If the function didn't find any matches, then the div will come up blank, but otherwise it will display the information as requested. A handy function of the way that I did this is that it overwrites the writing on the div each time the user puts in a new request, without any extra code to do that needed. That was one of the things that I was worried about having to fix later down the road, so I'm happy it worked out this way. It took quite a bit of bug fixing and trial and error, but this seems like a reasonably efficient way to write the code, and I feel like I did a good overall job with the product. 

So yeah, that was one of my larger overall goals for the project, and I'm excited that I was able to finally complete it. Until next time!