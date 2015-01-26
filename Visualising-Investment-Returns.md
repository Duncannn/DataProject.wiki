# Visualising Investment Returns

## Duncan Barker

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

**Project**

In this project I will visualise 8 different stocks, where the user is able to select stocks and zoom into them, both vertically and horizontally. After the user has selected his preferred stock, he can invest in shares, in random options, and in different option strategies. The program shows the user the payoff function of each of the stocks. For the random options, the user has the choice to select out of a range of strike prices. Examples of the strategies are bear, bull, butterfly, straddle and strangle spreads, but there are many more.

To shortly explain a strategy, take the bull spread. This spread expects the stock prices to rise (bullish
market). We can formulate the bull spread as a bull call or bull put spread. The bull call spread is created
by going long (buying) a call at strike K1 and shorting (selling) a call at strike K2, where K1 < K2. If we
again take NewCompany as reference, currently trading at $80, and assume that a call option with strike
K1 is selling at $6 and with strike K2 is selling at $4. Following the strategy, the speculator then takes a long position on the K1 strike price for $600 and a short position on the K2 strike price worth $400. For this strategy the investor must have an initial fund of $200. If the stock price of NewCompany is above $82, the strategy pays off, and the profit will increase linearly until the stock price hits K2, then flatten out. Thus the maximum loss is equal to the initial fund, and the maximum profit is equal to 100∗(K2− ST − funding). We see that when using this strategy, the maximum loss is much less than just only buying call options. The figure below shows the profits for both call options and the combined profit.

![](http://i62.tinypic.com/15i9eol.png)

Data to be used was obtained via Yahoo Finance on January 2nd and 24th of 2015. The former was obtained for the option prices and the latter for the stock prices. Yahoo Finance show stock prices which can be downloaded to a csv file, and subsequently transformed to JSON. The option information (strike, maturity and price) was scraped from the options page and was subsequently transformed to JSON. 

This visualisation has four steps to it. First, the user is able to inspect the stock graph. In this graph, he is able to zoom both vertically as horizontally using the brushed left of and below the graph. Additionally, to select a stock, all the user has to do is click on its legend name. Secondly, the user is able to see which stock he is currently investing in, how much money he still has left, what the stock price of the selected stock is and if he wants to invest "normally" or with simulated stock paths ( Euler discretizetion scheme). Thirdly we have the payoff graph, this will show the user what his payoff will be given a possible future stock price, x domains (prices) are fixed, but y domains (profits) will depend on the selected options or shares. Finally we have the investment section. Here, the user can invest in shares, option strategies and single options. After each investment, the payoff graph gets updated to what the user has specified. After changing strategies, all investment for that stock will start again. (Theoretically it is useless to invest in options and then change strategies, thus all single options will be reset).

Javascript is used to visualise the project, with the D3.js library. Python is used for scraping and simplifying data. In case the decision is made to update the stock graphs a Yahoo Finance API is used so that the stocks are updated realtime.

Finally, potential problems may lay in the correct aspect in calling the sidebars with option data and both calculation and visualisation of the payoff graphs. These may become complex and thus unclear or plain incorrect.