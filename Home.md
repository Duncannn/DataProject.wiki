# Visualising Investment Returns

## Duncan Barker

Introduction

Earning money on the stock market is an attraction for most people, you hear stories about people becoming millionaires overnight, but many start investing without much knowledge. One of the most famous books regarding investing in the stock market - the Intelligent Investor" - by Benjamin Graham, first released in 1949 and updated many times since, tries to portray the message that one should not roam the stock market emotionally, but stick to a number of rules. However, many people do not adhere to these rules, and lose an unnecessarily large amount of money.

Two popular ways of trading on the stock market are in shares and in options. Shares are units of ownership in a corporation or financial asset which anybody can buy or sell. Options are somewhat more complicated. An option is the right, but not the obligation, to enter into a contract to buy or sell shares. A contract usually consists of 100 shares of the stock. There are many different types of options, the two most popular are the call and put option. A call option allows the holder to buy the underlying from the seller at a specific price (strike price) at a specific time (expiration date), and a put allows the holder to sell the underlying. Trading in options can often lead to both very high profits and losses relative to trading in shares, shown in the PDF file "Proposal".

Project

In this project I will visualise 12 different stocks, where the user is able to pan and zoom. The user then has the option to click on the stocks and invest in either shares, in random options, and in different option strategies. The program shows the user the payoff function of each of the stocks. For the options, the user has the choice to select the expiration date and strike price. Examples of the strategies are bear, bull, butterfly, straddle and strangle spreads, but there are many more.

Data to be used was obtained via Yahoo Finance on January 2nd 2015. Yahoo Finance show stock prices which can be downloaded to a csv file, and subsequently transformed to JSON. The option information (strike, maturity and price) was scraped from the options page. This data still has to be changed to JSON. There are 5 expiration dates for the options, one of which was the second of January. If additional stocks are chosen past this date, the time reference for them will have to be different than the already chosen 12 stocks.

This application has four different components. First, the page displays a graph of all the stocks used. Second, the application will allow the user to choose both an amount of shares to invest in or specify his option strike and price for the selected stock. The user may choose some option strategy or blindly invest in some options given some still to be determined initial investment. Third, the application shows the profit/loss graph for the selected options and then allows the user to pick another stock by going back to the first component, or finalise his investment. Finally the result of the users' investment is shown.

Javascript is used to visualise the project, with the D3.js library. Python is used for scraping and simplifying data. In case the decision is made to update the stock graphs a Yahoo Finance API is used so that the stocks are updated realtime.

Finally, potential problems may lay in the correct aspect in calling the sidebars with option data and both calculation and visualisation of the payoff graphs. These may become complex and thus unclear or plain incorrect.