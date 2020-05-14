# Today I am going to go over several large changes that I have made to my code over the past few weeks.

These include: 
1) The ability to switch between data types (recovered, dead, and confirmed cases)
2) changes to convert.py and my leaf.txt **File(s)** to allow me to isolate the data for my different data types
3) css and HTML changes to my index.html to make it look a little nicer. 


## Number 1.
### The ability to switch between data types (recovered, dead, and confirmed cases)
This was quite a large project and a goal of mine from the beginning. Basically, the way my code works is that I have a select on my index where the user can pick which data they would like to see displayed. When the user changes the data type, it triggers a function that initially makes the map blank, then checks which code the user wants to see, and then puts that code up on the map. This is something that I have been trying to achieve since the start of this project, and I'm really proud of it. 

## Number 2.
### changes to convert.py and my leaf.txt **File(s)** to allow me to isolate the data for my different data types
Okay, so this was the method that I used to go about isolating the map data that I would need to write my maps later on. Basically, I copied my convert.py into three different files. Within those files, I designed them to create their own leaf.txt file corresponding to either recoveries, deaths, or total confirmed cases. So I had a recovery convert.py, a death convert.py, and a confirmed convert.py, with leaf.txt files corresponding to each. These were the building blocks that allowed me to build my function to change data types later on.

## Number 3
###   css and HTML changes to my index.html to make it look a little nicer. 
These changes weren't nearly as drastic or significant as my previous ones on this list, but I thought I might as well include them for completionist's sake. Firstly, I made a few changes to the layout of my index.html above my map, for aesthetic purposes. Also while I was at that, I included the new date for my data update. The other change I made on my index.html was the addition of some styling for my select button. On the whole, these were pretty minor changes, but I plan to make some much larger scale such changes later on in the project to make my site look a little nicer; for the moment I'm mainly focusing on the central code aspects and will be putting more time into the visual aspects later down the road. Until next time!
