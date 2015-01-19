### Monday 12 Jan 2015
* Brush works after specifying the clipPath in CSS
* Converted my option CSV to JSON with a hand made python file (dropbox cleanOption.py)
* Played around with the payoff graph, thinking about how to implement the option graphs
* Thinking about creating a vertical brush

### Tuesday 13 Jan 2015
* Added a vertical brush and subsequently kind of changed the layout
* Cleaned up the code and added some comments

### Wednesday 14 Jan 2015
* Did my code review with Jiri
* Fixed the JSON option data
* Hardcoded an option line
* x axis of the payoff graph is now able to move to the zero point of the y axis

### Thursday 15 Jan 2015
* Incorporated the stock splits for Colgate, Apple and Master Card
* Made my option data much smaller and am now able to use it for my payoff graph
* My program now randomly picks a call and put option for each stock after buying shares

### Friday 16 Jan 2015
* Started working on the bar chart for the options

### Saturday 17 Jan 2015
* Finished the bar charts and started editing/designing the layout of the visualisation

### Sunday 18 Jan 2015
* After clicking on one of the option bar charts you buy that option
* Payoff graph gets updated correctly now, no random options, but user specified
* Amount of stocks selected with a slider
* Code isn't pretty and kind of weird on some parts, should do something about that on Monday/Tuesday

***
### _Monday 19 Jan 2015_
* _Aiming to implement being able to add and decrease options_
* _Start with creating the tour: create some hidden div elements and make them visible when someone presses the "tour button"_
* _Implement the strategies_
* _Have to be able to short stocks and options (interest of 5% pm)!!!!_

***
Questions:
* Payoff result code very untidy:
 - Object with 8 different (initially empty) lists
 - Calculation of everything really sucks
 - Removing all the graphs and then plotting most of them again, very unhandy, but is the other way easy to implement, as I have to hand pick the lines that are to be removed? 
* I'm removing all the bars from the option chart, is there an easier way? (Hidden until I click the legend, and hide again when no legend is clicked)
* Are bars suitable for the options?
* Opacity SVG element for when I want to do the tour
