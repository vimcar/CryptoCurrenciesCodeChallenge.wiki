# Vimcar iOS code challenge

## Definition
Your task is to write a simple two-screen application that displays trade market information about popular cryptocurrencies.

### Overview
First screen contains the list of top **150** cryptocurrencies that have the highest market capitalization value. This list should be sorted by the relevance for a broker, i.e. most recently updated currency should be displayed on the top, whereas the oldest value is on the bottom. If two currencies have the same relevance, the one with the higher market capitalization should be displayed first. 

For each currency a brief set of data is displayed in the overview screen:
1. Currency name and code,
2. Market capitalization,
3. Price in **EUR** per one coin, and it changed (percentage) as compared to one week ago,
4. Timestamp of the last update.

Additional requirements (bonus points for satisfying these):
* Coin price formatting should have the precision of 0.01 **EUR**,
* Show the cryptocurrency icon next to its' name,
* Market capitalization should be formatted to the highest human-readable order of magnitude, with a precision of 0.01: if bitcoin has market capitalization of 146.245.757.832€, display it as "146.25 B €" (146.25 billion **EUR**). 267.878.12€ should be displayed as "267.88 M" (267.88 million **EUR**),
* Next to the weekly change in price, "↑"

Below this list some simple statistics should be displayed:
1. Number of active currencies
2. Bitcoin market share in percents
3. The date of the last refresh

Below you see how this screen could look like.



## Result

The result of your work should be a link to the github repository that contains a complete XCode project which could be compiled and run in an iOS simulator. Provide build instructions, if needed/wanted.

## Tools of the trade 
You should be using the [Coinmarketcap public API](https://coinmarketcap.com/api/) or any other publicly available API of your choice.

Required image assets can be found [at this repository](https://github.com/cjdowner/cryptocurrency-icons).

You may use any third-party frameworks and dependencies management utilities, such as [cocoapods](https://cocoapods.org).

Use Objective-C or Swift.