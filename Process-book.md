## Before the first week

I wanted to be fully prepared for the first week by already having all my data available. So before the course stated I began getting the data off Yahoo Finance and transformed it into JSON. I also created a scraper to obtain the option data which could not be downloaded from the sama site. 
I looked through some of the d3 examples as I had already forgotten some of the ins and outs of js and d3 

## First week

Started off as expected, went straight to coding my stock charts. After the first week I had implemented the stock charts and was able to change the opacities after selecting a stock from the legend. I have also added the horizontal brush and am wondering how I can incorporate my options data as well as the payoff graph.

## Second week
* Input field for the shares.
* I tried to fix the brush in the weekend but after selecting ranges the graph would span the entire page. The solution was very straightforward, all I had to do was speficy the clippath in CSS.
* Finally finished my option data. It is shown in my design document.
* Created a vertical brush because the ranges of the stocks is kind of large. Now the user is able to inspect the graphs in more detail.
* Changed the layout by removing the box with selected information. Also added some horizontal and vertical lines so that the user is now able to see the different sections.
* Jiri said that the code looked alright.
* The x-axis of my payoff graph stays at the middle of the height of the graph, but it should move to where the yaxis is zero. Thus I calculated the intersection point and multiplied that by the height of the graph.
* I previously had hardcoded option data just to see how my graph was responding. I have now added all the option data to the file and it randonly selects some options when clicked. Gives me an even better view on how my payoffgraph is working, and I can already see a problem: Line for the combined total profit does not stand out, but it should. Also it is too chaotic if there are too many lines.
* Decided to use a bar chart for the option data, so i'm starting to implement it. Has to be two different charts: one for the calls and one for the puts

## Week 3

* Finished the bar charts, but initially had some trouble with the interaction. The user can now click on the bar chart and that then buys that specific option instead of investing in random options i did previously. but what I want is that the user can buy and sell options so I'm going to have to create an input.
* Created a slider so that the user can now buy stocks. Not very interesting further, but it is much better than the input field I had.
* Totally changed the way I calculate the data for my payoff graph. First I would calculate the payoff after clicking the option bars, by just pushing it to the payoff array. But that isn't possible now that we can add and remove options. So I'm creating a dictionary where the key is the strike price with either "p" or "c"  denoting if its a put or call. The value is then an array with length two denoting the amount and the price of the key. I now calculate all the payoff data from that dictionary.
* Have to clean up the code a little bit because its very messy and has no comments whatsoever, to the extent that I even sometimes have no idea what I did.
* Added the strategies, so that the user can now press a strategy instead of buying single options. I decided to remove all previous data each time you select a different strategy because the radio buttons do not have an action on change but only on click.
* Started creating a tour because a person looking at the site for the first time has no idea whats happening.

## Week 4
* Finalised the tour. Constantly have to edit the locations of the divs because i'm adding text and then the height of the box changes. But in general is looks good. Added a next and exit button and some special things when we are at specific boxes.
* Created an about button that explains what I'm doing.
* Created an info button which clearly explains all the strategies that i'm using, all information is with respect to Apple.
* Created a box with terms I use.
* Made some layout changes, hope it looks better now (I think it does).
* Added the data untill 23 Jan 2014, so that now the program calculates the profit when the user wants to invest. 
* Same final dates is kind of boring, so I added the option where the user can simulate his own stock path.

## Design
Design choices made are shown in the design document