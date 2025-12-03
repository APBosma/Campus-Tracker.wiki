# graph.js

This will be a brief summary of how graph.js works so that if something breaks, you can take a look here to figure out what may have happened. I will organize things by function. Before I put anything, please keep in mind that `F12` is your friend. The first thing you should do to troubleshoot is hit `F12` so you can see the warning/error.

## document.addEventListener("DOMContentLoaded", function () {}

This is basically our main. DO NOT DELETE THE WAY IT IS CALLED. The reason that I used "DOMContentLoaded" was to make sure that the code wouldn't be ran until the HTML is created. If you remove it, the script will run before the HTML and break everything. This calls the following functions:
* getTime(location)
* setBarColors(hours)
* createGraph(name, hours, barColors, data)

The following lines are what allow this to work for everything:

`let titleElement = document.getElementById("title")`

`let graphName = titleElement.textContent;`

I made the h2 element that has the subtitle in each location's page have the id "title". This code gets the content of what is inside the h2 element with the id "title". If your HTML does not have the id set on the subtitle, it will not work.

## getTime(location)

Parameters: location (string)

Returns: A string array containing the hours the location is open

If you can't tell, I love a switch statement. Why not nest them? `const d = new Date();` gets the current date for the switch statements with `d.getDay()`. `d.getDay()` gets the current day so the times match. The day is returned as an int from 0-6 with 0 being Sunday and 6 being Saturday. The first switch statement used gets the location and the second switch statement nested inside holds the times for each day. 
PLEASE PUT THE TIMES IN YOURSELF! I know it sucks because I already did it three times. Please also verify that what the string you check for in the switch statement matches the what you have in your HTML with the id.

## setBarColors(hours)

Parameters: hours (string[])

Returns: A string array containing what colors each bar should be

```
const d = new Date(); // Gets current date
    let hour = d.getHours(); // Gets the current hour

    // Gets the hour and turns it into a string
    let currTime = "";
    if (hour > 12) {
        currTime = (hour-12).toString() + " pm";
    } else {
        currTime = hour.toString() + " am";
    }
```
These lines get the current date again and get the current hour. Luckily, the hour it returns is in military time. I use this information to help me convert this into a string to compare to with the location's hours. I just check if the hour is over 12 and if it is I convert it to pm. Otherwise, I just convert to a string and set it to am. As I write this, I realize this means I will get 12 am. I will correct this later. Probably. 

The rest of the code sets the colors for the bars. The index of the color corresponds with the later index of the data and the index of the hour it matches with. I use a boolean to check if I have already hit the current time as we have a color for the past, current time, and future for bars.

## function createGraph(name, hours, barColors, data)

Parameters: name (string), hours (string[]), barColors (string[]), data (int[])

Returns: Nothing

This makes the graph, you wouldn't believe it. I really wouldn't recommend changing any code in here without discussing it with me first. Name corresponds with the graph's label, hours sets the X-axis labels, barColors puts the color of the bars, and data sets the Y values for each bar. The graph variable grabs the canvas element that will become the graph so it can become what it is meant to be: A graph. Graph graph graph. Graphite. I am not even going to explain the little things that go into the call that actually makes the graph because that would encourage you to touch it. Don't do it without yapping to me. Also, all the names are very self explanatory so you shouldn't need an explanation from me.