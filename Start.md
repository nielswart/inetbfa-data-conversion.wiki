# INETBFA Data

This wiki page explains the process of downloading, converting and merging equity data downloaded with the INETBFA Excel Add-In to csv files for convenient processing in programming languages such as Python, R and Matlab.

In order to use the tool it is assumed that you have a subscription to the INETBFA Expert Excel Add-In: http://www.inetbfa.com/

## Getting Started

## Download

The downloaded data should be in the correct format.  It is assumed that the columns are the tickers and the rows are the dates of the data.  Only one field, e.g Close, Open, Book Value per Share should be contained in the file.  Name the file with the exact same name as the field it contains.

Currently the converter can only process specific fields as each field is handled somewhat differently.

The following fields are currently supported:

- Open
- High
- Low
- Close
- DY
- EY
- PE
- Market Cap
- Total Number of Shares
- Volume
- VWAP
- Book Value per Share
- Dividend Declaration Date
- Dividend Ex Date
- Dividend Payment Date
- Last Bid
- Last Offer
 
## Convert

It is assumed that you have python and all the project dependencies set up and ready to go.  Now run:

   doit convert

## Merge


## Adjust


## Transform


