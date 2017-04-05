// create the table for timeframes
```sql
create table timeframes (
	startDate date,
    endDate date
);
```
```sql
// insert timeframes for test the select statement
insert into timeframes (startDate, endDate) value ('2017-04-03', '2017-04-11');
insert into timeframes (startDate, endDate) value ('2017-04-04', '2017-04-04');
insert into timeframes (startDate, endDate) value ('2017-04-02', '2017-04-03');
insert into timeframes (startDate, endDate) value ('2017-04-05', '2017-04-07');
insert into timeframes (startDate, endDate) value ('2017-04-04', '2017-04-05');
insert into timeframes (startDate, endDate) value ('2017-04-03', '2017-04-04');
```
// select overlapping timeframes:
```sql
SELECT distinct * FROM timeframes as i
 where 
 ((i.startDate <= '2017-04-04' and i.endDate >= '2017-04-04' ) 
 or (i.startDate <= '2017-04-04' and i.endDate >= '2017-04-04')) 
 or ((i.startDate >= '2017-04-04' and i.startDate <= '2017-04-04') 
	or (i.endDate >= '2017-04-04' and i.endDate <= '2017-04-04'));
```