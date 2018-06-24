The data cleaning pipeline is split across several Jupyter notebooks.
Below what is done in each.

### Data clean first
1. Check if any text was pulled with encoding <> 'utf-8'
2. Clean characters that failed translation in encoding
3. Remove rows without a person's name, i.e. 
    ```df['givenn1'] != -1```
### Data clean second
4. Shift right the rows that have an extra column
5. Flip [contract] and [department] in some rows
6. Clean non-digits from [salary] and transform into integer
### Data clean third
7. Translate date of data into a datetime column called [datets]
  - When data is from whole year, it is marked as January 1st of that year
  - When data is from a specific month, it is marked as the first day of that month
### Timeline estimation scaleup
8. Standardizing names of employees using fuzzy matching
9. Transform the whole database into monthly records, for each person
  - If data was saved yearly, it is resampled to monthly
  - If a person has a custom [start] and [end] dates, the data is transformed to match



