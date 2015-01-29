# Visualising Investment Returns

**Introduction**

Earning money on the stock market is an attraction for most people, you hear stories about people becoming millionaires overnight, but many start investing without much knowledge. One of the most famous books regarding investing in the stock market - the Intelligent Investor" - by Benjamin Graham, first released in 1949 and updated many times since, tries to portray the message that one should not roam the stock market emotionally, but stick to a number of rules. However, many people do not adhere to these rules, and lose an unnecessarily large amount of money.

Two popular ways of trading on the stock market are in shares and in options. Shares are units of ownership in a corporation or financial asset which anybody can buy or sell. Options are somewhat more complicated. An option is the right, but not the obligation, to enter into a contract to buy or sell shares. A contract usually consists of 100 shares of the stock. There are many different types of options, the two most popular are the call and put option. A call option allows the holder to buy the underlying from the seller at a specific price (strike price) at a specific time (expiration date), and a put allows the holder to sell the underlying. Trading in options can often lead to both very high profits and losses relative to trading in shares.

Assume a speculator has $4,000 to invest, and obtains some positive information about NewCompany. He expects its stock to rise from $80 at May 1st to $100 at June 1st. Now suppose the stock did indeed rise from 80 to 100, if the speculator traded in stocks, he would obtain a profit of $4,000/$80 ∗ ($100 − $80) = $1, 000. But if the stock fell to $70 the holder would lose $4,000/$80 ∗ ($75 − $80) = $250. As we can see, the profit (loss)
rises (declines) linearly as #Stocks ∗ (ST − St).

Now assume the speculator wanted to trade in options. Assume the price of a call option with strike $80
is $4.00, thus the total price is $400 (100 shares), and the investor buys 10 call options (1,000 shares) at the
price of $4,000. If the price of the stock rises to $100 at expiration date, the holder would make a profit of
$1000 ∗ ($100 − $80) − $4, 000 = $16, 000, but if the stock price was below the strike price, the option would
not be exercised, and the speculator would lose all his money! Thus in short, the profit the speculator makes
when buying one call option is 100 ∗ (max(ST − K, 0) − Price).

From the previous example we can see that trading in options can produce much larger gains, but also
much larger losses than trading in shares. As a recap, the table below shows the gains/losses when trading
in stocks and options.

![](http://i57.tinypic.com/n1tout.png)

##Project

In this project I will visualise 8 different stocks, where the user is able to select stocks and zoom into them, both vertically and horizontally. After the user has selected his preferred stock, he can invest in shares, in random options, and in different option strategies. The program shows the user the payoff function of each of the stocks. For the random options, the user has the choice to select out of a range of strike prices. The strategies considered are bull, bear, back, straddle and butterfly spreads.
  
##Data

**Data Collection**

Data to be used was obtained via Yahoo Finance on January 2nd and 24th of 2015. The former was obtained for the option prices and the latter for the stock prices. Yahoo Finance show stock prices which can be downloaded to an excel file. The option information (strike, maturity and price) had to be scraped from the options page on the site, which was saved as csv.

**Data Refinement**

The excel sheets for each stock that YF gives has a lot of information on it, and I only needed the date and the closing price. I transferred all the data into a single file and saved it as csv. The option data needed a lot of refinement as there can be up to 100 options for each stock. I decided to only use strike price increments of $5 for the larger stocks and $2 for the smaller stocks.

**Data conversion**

The stock data was converted into JSON data by codebeautify.org. I decided to have my stock JSON as:

![](https://raw.githubusercontent.com/Duncannn/DataProject/master/doc/stockData.png)

The option data was a little different, as I have to have the option to select either call or put options from a specific stock, using a python script I converted the option data to the form:

![](https://raw.githubusercontent.com/Duncannn/DataProject/master/doc/optionData.png)

## Visualising the Data

**D3.js**

D3 plays a major part in my visualisation. It is used to visualise my stock and option data, aswel as my results.

**Line chart (stocks)**

To display the stock data I used a line chart, with an x-axis of time and y-axis of price. Some elements of each graph are not able to be captured because the data is relatively long, thus I added a horizontal and vertical brush so that the user can inspect graphs in more detail.
An important aspect in the line charts is that the user must be able to distinguish the lines from each other. D3 has a 10 category color scale which is perfect for my visualisation.

**Legend (stocks)**

The user must be able to activate and recognise his selected stock. Initially my idea was to click on the stock line itself, but this posed some problems and I decided that a better solution would be to select on a legend. The legend name colours are the same as the line chart colours.

**Bar chart (options)**

I incorporated bar charts for the data as that seemed more suitable than a scatterplot. It may seem a bit misleading at first, as the user may think the horizontal axis of the charts are numbers, but in fact they are prices. The color of the bar chart is the most used bar chart color, as I saw no need to change it (steelblue). By clicking on one of the bars the user has the option to invest in that option. he can buy or sell a maximum of 15 options of the same strike.

**Line chart (payoff)**

Finally the investment has to be visualised. This is done by another line chart. Each investment has a specific payoff at future stock price. Stock prices usually do not move more than $30 in the 3 week time frame, thus the domain of the graph is [-30 + stockPrice, 30 + stockPrice].

The line chart is updated each time the user selects an investment. The range of the chart changes to the maximum and the minimum of all the lines. If the user wants to invest in more than 5 types, the graph becomes very chaotic, so I decided to have a maximum of 5 graphs, one of which is the graph that adds up all the elements of the separate graphs (the total profit). As this is the most important line, the stoke width is increased so that it stands out. I also decided to give it the same color as the stock, and change the other lines to maroon, dashed and with a decreased opacity.

## Layout Visualisation 

This visualisation has four steps to it. First, the user is able to inspect the stock graph. In this graph, he is able to zoom both vertically as horizontally using the brushed left of and below the graph. Additionally, to select a stock, all the user has to do is click on its legend name. Secondly, the user is able to see which stock he is currently investing in, how much money he still has left, what the stock price of the selected stock is and if he wants to invest "normally" or with simulated stock paths. Thirdly we have the payoff graph, this will show the user what his payoff will be given a possible future stock price, x domains (prices) are fixed, but y domains (profits) will depend on the selected options or shares. Finally we have the investment section. Here, the user can invest in shares, option strategies and single options. After each investment, the payoff graph gets updated to what the user has specified. After changing strategies, all investment for that stock will start again. (Theoretically it is useless to invest in options and then change strategies, thus all single options will be reset).

## Changes

There were not that many changes between my proposal and my final visualisation. The layout may be a little bit different, but that is only because I was unsure about the webpage dimensions. Further, I wanted to show the user that investing in options is vary dangerous if you do not use a strategy, as your total investment me be lost. This would have been done by comparing the users investment with some strategies. But in the end I wanted to focus more on showing the user lots of different payoff combinations and kind of ignoring the results.