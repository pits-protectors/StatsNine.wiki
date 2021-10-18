# How the Screener works

## Table.js

This is the component that renders the table with the stock data for the screener view. When the component mounts, data is fetched by making an axios call to the backend and saved to a variable named `fetchedMap`. `fetchedMap` is used to load the data into this component's local state named `stocksMap`. 
```javascript
...
const [stocksMap, setStocksMap] = useState({})
const [loaded, setLoaded] = useState(false)

useEffect(() => {
  async function getStocksList() {
    const fetchedMap = await getScreenerData('', 500, 60)
    setStocksMap(fetchedMap)
    setLoaded(true)
  }
  getStocksList()
}, [])
...
```

<br/>

`stocksMap` is an object used for rendering the individual rows of stock information with one stock per row by mapping through the keys of `stocksMap`.
```javascript
function getTableBody(stocksMap) {
  if (Object.keys(stocksMap).length) {
    return Object.keys(stocksMap).map((stock, i) => (
      <Row key={stock} stock={stocksMap[stock]} index={i} />
    ))
  } else {
    return (
      <tr>
        <td>Hold tight while we find some companies for you...</td>
      </tr>
    )
  }
}
```

<br/>

## Row.js

This is the component that renders each row of stock information per stock. Props named `stock` and `index` passed down from `Table.js` are used to render the information for each individual stock. 
```javascript
export default function Row({ stock, index }) { 
...
```

<br/>

`stock` is used to populate the row with information pertaining to the specific stock for the row. The following is just one column of the row for simplicity purposes.
```javascript
...
<td className="screen-border screen-num pcontainer">
  <div className={`screener-price ${isUp}`}>{`$${roundNumberDec(stock.price)}`}</div>
  <div className="s-sm">
    <div className={`s-open`}>{`Open: $${roundNumberDec(stock.open)}`}</div>
    <div className={`s-high`}>{`Hi: $${roundNumberDec(stock.dayHigh)}`}</div>
    <div className={`s-low`}>{`Lo: $${roundNumberDec(stock.dayLow)}`}</div>
  </div>
</td>
...
```javascript

<br/>

`index` is used to alternate the background color of adjacent rows by working with `className`. 
```
...
const rowColor = index % 2 ? 'screen-color' : 'screen-color screen-row'
...
```javascript

<br/>

Each row has an `onClick` function named `handleClick` that sets the selected stock as the one in the redux store. Then, the stock profile is loaded and the user is sent to the `overviewpage`.
```javascript
...
async function handleClick() {
  try {
    await dispatch(setCurrentStock(stock.symbol, stock.companyName))
    await loadStockProfile()
    await history.push('/overviewpage')
  } catch (err) {
    console.log(err)
  }
}
...
```