# How the Screener works

## Table.js

This is the component that renders the table with the stock data for the screener view. When the component mounts, data is fetched by making an axios call to the backend and saved to a variable named `fetchedMap`. `fetchedMap` is used to load the data into this component's local state named `stocksMap`. `stocksMap` is an object used for rendering the individual rows of stock information with one stock per row by mapping through the keys of `stocksMap`.

## Row.js

This is the component that renders each row of stock information per stock. 