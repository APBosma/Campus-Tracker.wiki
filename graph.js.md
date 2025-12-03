### graph.js

This will be a brief summary of how graph.js works so that if something breaks, you can take a look here to figure out what may have happened. I will organize things by function. Before I put anything, please keep in mind that `F12` is your friend. The first thing you should do to troubleshoot is hit `F12` so you can see the warning/error.

## document.addEventListener("DOMContentLoaded", function () {}

This is basically our main. DO NOT DELETE THE WAY IT IS CALLED. The reason that I used "DOMContentLoaded" was to make sure that the code wouldn't be ran until the HTML is created. If you remove it, the script will run before the HTML and break everything. This calls the following functions:
* getTime(string)
* setBarColors(string[])
* createGraph(string, string[], string[], int[])

The following lines are what allow this to work for everything:
    ```let titleElement = document.getElementById("title")```
    ```let graphName = titleElement.textContent;```

I made the h2 element that has the subtitle in each location's page have the id "title". This code gets the content of what is inside the h2 element with the id "title"