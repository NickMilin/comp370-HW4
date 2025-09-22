# Task 3

## How big is the dataset?
Command: `wc clean_dialog.csv`  
Output: 36860  670166 4870970 clean_dialog.csv  
Therefore there dataset is 36860 lines, 670166 words and 4870970 bytes


## What’s the structure of the data?
Command: `head -n 1 clean_dialog.csv`   
Output: "title","writer","pony","dialog"  
There are four fields and the values are the output above

## How many episodes does it cover?
Command: `csvtool col 1 clean_dialog.csv | tail -n +2 | sort | uniq | wc -l`   
Output: 197  
csvtool col 1 clean_dialog.csv - get the first column of the data  
tail -n +2 - retrieve all lines in a file except for the first line  
sort | uniq - sort the output and then select the unique lines  
wc -l - get the count of lines  

## Unexpected Findings
Command: `csvtool col 3 clean_dialog.csv | grep "<.*>"`  
Output:   
Eclair Cr\<e8>me  
Pi\<f1>ata  
There is a utf error causing some weird instances of names/dialog containing weird characters



Command: `csvtool col 3 clean_dialog.csv | grep ' and '`   
Output: *A long list but some notible mentions are:*  
Rainbow Dash and Pinkie Pie  
Fluttershy and Rainbow Dash  
In these cases when using grep, it will count both Fluttershy and Rainbow Dash


Command: `csvtool col 3 clean_dialog.csv | grep '[[:digit:]]'`  
Output: *A long list but some notible mentions are:*  
Pinkie Pie 2  
Pinkie Pie Duplicate 4  
In these cases when using grep, it will count Pinkie Pie as speaking when in reality it is her duplicates speaking

# Task 4
Command: `csvtool col 3 clean_dialog.csv | grep "Twilight Sparkle" | wc -l`  
Output: 4830

Command: `csvtool col 3 clean_dialog.csv | grep "Rarity" | wc -l`  
Output: 2722

Command: `csvtool col 3 clean_dialog.csv | grep "Pinkie Pie" | wc -l`  
Output: 2922

Command: `csvtool col 3 clean_dialog.csv | grep "Rainbow Dash" | wc -l`  
Output: 3154

Command: `csvtool col 3 clean_dialog.csv | grep "Fluttershy" | wc -l`  
Output: 2149

To caluclate the percentage, we will use  
`echo "scale=4; <COUNT>/<TOTAL_LINES>*100" | bc`  
See results in Line_percentages.csv