In week 4 I started making the stacked bar chart. For this I first had to clean up the collected data and prepare it for use in d3.js.

## Years
First I collected all `unitdate` tags and tried to extract the year by means of a regular expression. I did this by mapping over the data and creating a new array that only returned 4 letters in a row. This had to be because dates are displayed in many different ways and this seemed to be the only way to find a year.

## Counting online or offline
Then I wanted to know whether each tag was available online or not. I had already taken care of this by counting the links but I only knew the number of links and not what it belonged to. Finally, I created a new object that counts the number of times a year (eg 1801) occurs and counts whether it is online or offline.

<img width="1270" alt="Screenshot 2023-01-23 at 13 02 29" src="https://user-images.githubusercontent.com/74241562/214646763-74bb3b3a-9e05-41a3-a867-b7ccfacd11f8.png">

In the end I got an array of objects that looks like this:
`total` has to do with how d3.js should organize the data to create a stacked barchart.

```javascript

[
    {
        "year": "1800",
        "online": 72,
        "offline": 20,
        "total": [
            {
                "year": "online",
                "totalCount": 72
            },
            {
                "year": "offline",
                "totalCount": 20
            }
        ],
        "allTotal": 92
]


```

## D3.js
I wanted to show a stacked bartchart that dynamically shows the years and how much is available online in that year. For this, the data must be formatted differently. Stacked bar charts work in layers. Online is 1 layer and offline is 1 layer. To make the "stack", each layer needs to know where the previous one ended. for this you can use `d3.stack()` to generate an x,y and y0 key/value pair. y0 is about what position the block ends below so that the next layer can start there. When this finally came through, the barchart was quickly made.


### D3.js axis
The axis in this chart are also dynamic. The amount of bars shown is determined by the amount of years in the array of objects and the numbers on the y-axis are determined by the amount of total files for a year.