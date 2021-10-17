# **How the Financial Table works**

## **The Structure of the Data**

After data is fetched from API and processed through our getLocalData function the below Object is in the components state. Each one of these attributes was specifically asked for in the fetch so as to not fetch data we won’t use. 

```javascript
fetchedData = {

costAndExpenses: {keys: Array(36), values: Array(36)}
costOfRevenue: {keys: Array(36), values: Array(36)}
grossProfit: {keys: Array(36), values: Array(36)}
incomeBeforeTax: {keys: Array(36), values: Array(36)}
incomeTaxExpense: {keys: Array(36), values: Array(36)}
interestExpense: {keys: Array(36), values: Array(36)}
netIncome: {keys: Array(36), values: Array(36)}
operatingExpenses: {keys: Array(36), values: Array(36)}
operatingIncome: {keys: Array(36), values: Array(36)}
revenue: {keys: Array(36), values: Array(36)}
[[Prototype]]: Object

}
```

Each one of these attributes represents a row in the table. 
Each attribute has two arrays, labeled ‘key’ and ‘value’.
Below is what the ‘key’ and ‘value’ of an attribute look like.

```javascript
grossProfit:
keys: (36) ['1985-09-30', '1986-09-30', '1987-09-30', '1988-09-30', '1989-09-30', '1990-09-30', '1991-09-30', '1992-09-30', '1993-09-30', '1994-09-30', '1995-09-29', '1996-09-27', '1997-09-26', '1998-09-25', '1999-09-25', '2000-09-30', '2001-09-29', '2002-09-28', '2003-09-27', '2004-09-25', '2005-09-24', '2006-09-30', '2007-09-29', '2008-09-27', '2009-09-26', '2010-09-25', '2011-09-24', '2012-09-29', '2013-09-28', '2014-09-27', '2015-09-26', '2016-09-24', '2017-09-30', '2018-09-29', '2019-09-28', '2020-09-26']
values: (36) [842300000, 1061900000, 1435400000, 2158200000, 2714000000, 3154900000, 3199100000, 3312300000, 2894300000, 2343833000, 2858000000, 968000000, 1368000000, 1479000000, 1696000000, 2166000000, 1235000000, 1603000000, 1708000000, 2259000000, 4043000000, 5598000000, 8154000000, 11145000000, 13140000000, 25684000000, 43818000000, 68662000000, 64304000000, 70537000000, 93626000000, 84263000000, 88186000000, 101839000000, 98392000000, 104956000000]
[[Prototype]]: Object
```

As you can see there are _**dates(keys) and numbers(values)**_, each date has a corresponding number. In other words _**keys.length === values.length**_

## **The Dates**

The fetched Object also has a date attribute but in testing I noticed that the length of the dates attribute was not always equal to the length of the other attributes. Below you can see that **dates.keys.length = 30 but costOfRevenue.keys.length = 36**.
```javascript
costOfRevenue: {keys: Array(36), values: Array(36)}
dates: {keys: Array(30), values: Array(30)}
```



So for the row of dates, I extracted the dates from an attribute(at this point it doesn’t matter which attribute. From testing it seems they all have the same length)

Once I’ve extracted the dates I trim them down using a util function called _**‘formatDates()’**_. The dates go from ‘2020-12-31’ to ‘2020. 

Dates are now ready to be sent to the table.



## **The unformattedData**

After the object is fetched I need to _**extract all the ‘values’ array from each attribute**_. I do so using a util function, returnUnformattedData().

```javascript
const unformattedData = returnUnformattedData(fetchedData)
```


The result is a 2D array of numbers. Their type is Number, so they can be used for calculations. Below is an example of what the unformattedData may look like. 

```javascript
const unformattedData = [
      [132000000, 134350000, 75600000, 35435000, etc...] 
      [132000000, 134350000, 75600000, 35435000, etc...] 
      [132000000, 134350000, 75600000, 35435000, etc...]
      etc...
[
```
unformattedData is ready to be processed

## **The Processing**

The processing needs to do this work...
* account for two situations(enough data to fill 14 rows, or not enough)
* somehow reverse the data so it can be display the latest year first
* produce two 2D arrays(one for the row data and one for the yearly change). The indexes of these 2D arrays must correspond.  

The below function does all of that.
* In order to account for enough data AND reverse the data I loop starting from the back of the innerArray and keep going forward. I stop if one of two conditions is met. Either I'm at the end of the innerArray(the row) or I've already touched enough data in the innerArray(the row) to fill the entire row.

```javascript
export function processUnformattedData(data) {
  //These are the two 2D arrays I will return from this function  
  const yearlyChanges = [];
  const rows = [];

  //Looping through every nested array
  data.forEach(function (innerArray) {
    //Producing an innerArray for yearly change(a row)
    const changeArr = [];
    //Producing an innerArray for row data(a row)    
    const rowsArr = [];
    
    //For every innerArray I will start from the back and work my way forward 
    //until I'm either done with the array or I've gathered enough to fill 14 rows.
    //I need start at innerArray.length - 15 because in order to calculate the yearly 
    //change I need one extra position to the left 
    
    //If the innerArray.length is < 14, there won't be enough data to do the last yearlyChange calculation. 
    //In that case push '-' for that position.

    for (let i = innerArray.length - 1; i > innerArray.length - 15; i--) {
      //calculating the change
      const change = innerArray[i] - innerArray[i - 1];
      //pushing the formatted change
      //if the change is NaN, push '-'
      changeArr.push(formatNumber(change) ? formatNumber(change) : '-');
      
      //pushing the formatted number for display
      const formattedNum = formatNumber(innerArray[i]);
      rowsArr.push(formattedNum);
    }
    //here i'm pushing each innerArray(row) to the arrays that will be returned from this function
    yearlyChanges.push(changeArr);
    rows.push(rowsArr);
  });
  //returning two 2D arrays in an object
  return {
    yearlyChanges,
    rows,
  };
}
```


## **The Table**

There are 5 items sent to the table. 
```javascript
const tableInfo = {
   tabledates,
   rows,
   yearlyChanges,
   labels: incomeTableLabels,
   attributes: incomeIdentifiers,
 };
```
* tableDates = the dates above the table(1D array)
* rows = the actual numbers being placed in the table(2D array)
* yearlyChanges = yearly change corresponding to each data point in rows(2D array)
* labels = an array of labels that i’ll start every row with(1D array)
* attributes = an array I use to help modify the state depending on which row is clicked(1D array)    

```javascript
export default function FinTable(props) {
  const handleTableClick = props.handleTableClick;
  //tableInfo is being passed as prop from each Financials sub page
  if (props.tableInfo) {
    const { tabledates, rows, yearlyChanges, labels, attributes } =
      props.tableInfo;

    //We are mapping over the 2D rows array keeping track of the index so we can
    //attach the corresponding yearly change to it

    //The DatesRow component simply takes in the tabledates and produces one row of <td> elements. Each being a date.
    //SimpleBar component houses the table and allows for a window within window affect

    //We map over each nested array passing each one to the FinRow component. I also pass it the current index, this helps to keep 
    //track of where we are in the 2D array so we can attach the right label     
    return (
      <div className="fin-table-container">
        <DatesRow dates={tabledates} />
        <SimpleBar className="fin-table-scroll">
          <table className="fin-table">
            {rows.map((rowInfo, index) => (
              <FinRow
                rowInfo={rowInfo}
                yearlyChanges={yearlyChanges}
                key={`${rowInfo}${index}`}
                labels={labels}
                index={index}
                attributes={attributes}
                handleTableClick={handleTableClick}
              />
            ))}
          </table>
        </SimpleBar>
      </div>
    );
  } else {
    return <div className="table-space">Loading...</div>;
  }
}
```

## **The Row**


```javascript
/*------------------------------------------------------*/
 //CREATING THE ROW
 /*------------------------------------------------------*/

 //This is the process of creating a row...
 //Put the label <td> first
 //Map over the rowInfo making a <td> for every info
 //That <td> element contains the info and yearly change

 //Using the index will help us know where we are in the array
 const index = props.index;
 //This is the current row we will be mapping over
 const rowInfo = props.rowInfo;
 //The array of yearly changes corresponds to the rowInfo array, so they match index for index
 const yearlyChanges = props.yearlyChanges[index];
 //This is the label that will be placed before we map over rowInfo
 const label = props.labels[index];
 //Attribute to use for identifying which row is being clicked and setting that in state
 const attribute = props.attributes[index];

 //creating the light or dark className for the row depending on if it's odd or even
 let rowClassName;
 let color = props.index % 2 ? 'light' : 'dark';
 rowClassName = `${color} bold fin-row center-text`;

 return (
   <tbody>
     <tr
       className={rowClassName}
       onClick={() =>
         handleTableClick([
           attribute,
           label,
           chartColors[randomIndex][0],
           chartColors[randomIndex][1],
         ])
       }
     >
       <td className="fin-col fin-label">{label}</td>
       {rowInfo.map((info, index) => (
         <td key={index} className="fin-col">
           <div>{info}</div>
           <YearlyChanges yearlyChanges={yearlyChanges} index={index} />
         </td>
       ))}
     </tr>
   </tbody>
 );
}
```



