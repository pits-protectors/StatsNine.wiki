 This is the main component of '/home' that renders 4 components: StockNews, DashboardPriceChart Calendar, Alert. 
-       Newsfeed component requires data from https://financialmodelingprep.com/ via IPA. It displays current news about the stock market. 
-       StockPriceChart component requires data from https://financialmodelingprep.com/ via IPA. It displays S&P 500 history market (~20years) by time range.
-       Welcome component displays a welcome message.
-       Calendar component is synchronized with the newsfeed component to render news of the date selected.


 ### Newsfeed in depth
Code Snippets ``` function  StockNews() ```

 ### StockPriceChart in depth
Code Snippets 
` function DashboardPriceChart() `

 ### Welcome in depth
` function getScrollText() `
 
 ### Calendar in depth
Code snippets
` function NewsDatePicker({ selectedDay, setSelectedDay }) `
