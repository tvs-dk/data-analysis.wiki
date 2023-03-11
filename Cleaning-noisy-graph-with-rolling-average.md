# Background
A graph showing a general trend but containing noisy outliers can be "cleaned" by calculating a rolling average (e.g. over 10 points), and masking any data points that lies some percentage above or below this average.   

# The Python script
* [Here is a script that can be used for this purpose](https://github.com/tvs-dk/data-analysis/blob/main/Cleaning_noisy_scatterplots_timestamps.ipynb)

In this example the time values are timestamps and contain 2 data columns:

```
'%Y-%m-%d_%H-%M-%S' data data
```
But is changed to a dataframe where the time axis is in minutes, and only one of the data columns are used data.
```
time   data[1]
0      data
1      data
2      data
```
The general idea of the script can therefore also be used for data simply containing a time column and one data column.
