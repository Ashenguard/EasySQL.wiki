**Notes:**  
> You can check the source [here](https://github.com/Ashengaurd/EasySQL/blob/master/EasySQL/Classes.py#L13-L49 "Forward to source code")  
> Arguments with `[O]` before the name are optional and not passing them will not cause any issues.  
> Arguments with `[R]` before the name are required and not passing them will cause python to raise an exception.  
> Arguments with `[D <value>]` before the name have default values that will be used if you do not pass them, But it is not guaranteed there will be no exceptions.  
> Arguments with `[E <value>]` before the name have default values but the value will cause an exception.  
> The `STC-<Version>` Methods/Properties are subjects to be changed or are depressed and might get removed in the specified version. If no version is specified it means there is no solid plan.  
> The `PUO` Methods/Properties are for Private use only which you won't need to use yourself, They just exist for other classes to use.

Where clauses are basically the filters of SQL and EasySQL. Just instance one with requird arguments, merge them with `&`(`AND`), `|`(`OR`), `~`(`NOT`), and pass them where you need them.  
  
All where clauses require an EasyColumn and some values. The column is used to cast and parse the values given.

```py
WhereIsEqual(column, value)
WhereIsNotEqual(column, value)
WhereIsGreater(column, value)
WhereIsGreaterEqual(column, value)
WhereIsLesser(column, value)
WhereIsLesserEqual(column, value)
WhereIsLike(column, value)
WhereIsIn(column, list)
WhereIsBetween(column, a, b)
``` 
If you feel limited you can use `Where('SQL PHRASE')` for custom ones.