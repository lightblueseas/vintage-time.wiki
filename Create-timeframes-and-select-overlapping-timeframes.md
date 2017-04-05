In this small blog where we will create a table timeframes with two date fields. Than we will create some test data to overlapping entries.

So lets create a table:
```sql
create table timeframes (
	startDate date,
    endDate date
);
```

Insert some timeframes entries for test the select statement
```sql
insert into timeframes (startDate, endDate) value ('2017-04-03', '2017-04-11');
insert into timeframes (startDate, endDate) value ('2017-04-04', '2017-04-04');
insert into timeframes (startDate, endDate) value ('2017-04-02', '2017-04-03');
insert into timeframes (startDate, endDate) value ('2017-04-05', '2017-04-07');
insert into timeframes (startDate, endDate) value ('2017-04-04', '2017-04-05');
insert into timeframes (startDate, endDate) value ('2017-04-03', '2017-04-04');
```
And create a 'select'-statement for find overlapping timeframes:
```sql
SELECT distinct * FROM timeframes as i
 where
 (
 ((i.startDate <= '2017-04-04' and i.endDate >= '2017-04-04' ) 
	or (i.startDate <= '2017-04-04' and i.endDate >= '2017-04-04')) 
	or 
    ((i.startDate >= '2017-04-04' and i.startDate <= '2017-04-04') 
		or (i.endDate >= '2017-04-04' and i.endDate <= '2017-04-04'))
        );
```

The result is as follows:
```
startDate | endDate
2017-04-03|2017-04-11
2017-04-04|2017-04-04
2017-04-04|2017-04-05
2017-04-03|2017-04-04
```