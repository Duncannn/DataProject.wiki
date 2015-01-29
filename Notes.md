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

### Monday 19 Jan 2015
* Able to add and decrease options
* Got most of the text for the tour, just need to figure out the box dimensions etc to place them
* Implemented one strategy, not sure how to do the others yet as there are so many exceptions and possible ways of creating the strats :/



### Tuesday 20 Jan 2015
* Cleaned up the code a little bit

### Wednesday 21 Jan 2015
* Code review Jiri
* Implemented the other strategies and edited some code at the payoff part

### Thursday 22 Jan 2015
* Created the tour and wrote the about section.
* Edited the strategies a little bit
* Worked on the layout


### Friday 23 - Sunday 25 Jan 2015
* Finalised the tour, created buttons for the tour (start, next and close)
* Added the new data and finished the results
* Instead of the true payoff, added a discretization scheme (Euler) to simulate the stock prices:
ST = S0*exp(sum_i=1^T[mu - .5*sigma^2)*dt + sigma*normpdf(0,1)*sqrt(dt)]) where T = 14 and dt = (14/252/1000)
* Added a vertical line to show where the stock price is after pressing the investment button
 
### Monday 26 - wednesday 28 Jan 2015
* Small edits to code/cleaned it up.
* Added the option information in the navigation bar
* Added a small list of terms
* Code review

### Thursday 29 Jan 2015
* Separate files for js, html and css
* Finished everything