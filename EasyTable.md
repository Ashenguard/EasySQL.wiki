**Notes:**  
> You can check the source [here](https://github.com/Ashengaurd/EasySQL/blob/master/EasySQL/Classes.py#L149-L245 "Forward to source code")  
> Arguments with `[O]` before the name are optional and not passing them will not cause any issues.  
> Arguments with `[R]` before the name are required and not passing them will cause python to raise an exception.  
> Arguments with `[D <value>]` before the name have default values that will be used if you do not pass them, But it is not guaranteed there will be no exceptions.  
> Arguments with `[E <value>]` before the name have default values but the value will cause an exception.  
> The `STC-<Version>` Methods/Properties are subjects to be changed or are depressed and might get removed in the specified version. If no version is specified it means there is no solid plan.  
> The `PUO` Methods/Properties are for Private use only which you won't need to use yourself, They just exist for other classes to use.

## Initializing
To initialize the class you need to pass the following arguments:
* [R] `database`: The EasyDatabase you have created
* [R] `name`: The name of the table
* [R] `columns`: The columns of the table which is a list of [EasyColumn](https://github.com/Ashengaurd/EasySQL/wiki/EasyColumn "A small class, But the most important")s you have, It also accepts an empty list and will synchronize with the existing table. For more information check [prepare](#prepare) method
* [O] `auto_prepare`: If the [prepare](#prepare) method should be called automatically or not. It is recommended to have it set to true. If you pass None for columns it will be overridden by true

## assert_columns
![[PUO]](https://img.shields.io/badge/PUO-True-darkred)  
A method that will make sure you are using the right columns

## manage_values
![[PUO]](https://img.shields.io/badge/PUO-True-darkred)  
A method that will match columns and values for data management commands

## prepare
![[PUO]](https://img.shields.io/badge/PUO-True-darkred) ![[STC]](https://img.shields.io/badge/STC-2.0-orange)  
An advanced method that makes sure your table is ready to use.  
If the table doesn't exist it will create one with columns defined. If the columns' argument is an empty list or `None` it will raise an exception.  
If the table exists, it will get the existing columns, If the columns argument is an empty list or `None`, it will use the founded columns. If you have provided columns yourself, It will match the columns and raise an exception if they do not match.

## columns
A property of the class that will return the columns of this table, Found or given.

## name
A property of the class that will return the name of the table.

## get_column
Will try to find the column based on the value given.  
If the value given is an EasyColumn itself, The exact one will be returned unless the column does not belong to the table.
If the value is a string, The column with the matching name will be returned.
If no match was found, `None` will be returned

## select
This method will search and return data from table.  
* [O] `columns`: The columns that should be selected and returned to you. If you do not specify it all columns will be selected.
* [O] `where`: The [Where Clause](https://github.com/Ashenguard/EasySQL/wiki/Where-Clauses) to be applied while searching in the data. If you do not specify it, all data will be selected.  
  
If there was nothing found on the table, `None` will be returned.  
If only one row was found, Data will be returned as a [SelectData](https://github.com/Ashenguard/EasySQL/blob/master/EasySQL/Classes.py#L249-L277). This class has a `data` property that will return a `dict` and `get` that will return data related to that column.
If more than one row was matched, Data will be returned as a list of [SelectData](https://github.com/Ashenguard/EasySQL/blob/master/EasySQL/Classes.py#L249-L277)s

## insert
This method will **insert** data into the table
* [R] `values`: The data that is going to be inserted, can be a list (which will be matched one by one with the table columns) or a dictionary of columns to values.

## update
This method will **update** data into the table
* [R] `values`: The data that is going to be placed in the table, Same as [insert](#insert) values.
* [O] `where`: The [Where Clause](https://github.com/Ashenguard/EasySQL/wiki/Where-Clauses) to be applied while updating. If you do not specify it, Probably the `DatabaseSaftyException` will be raised.

## set
This method will use insert or update the data based on their existence.
* [R] `values`: The data that is going to be placed in the table, Same as [insert](#insert) values.
* [O] `where`: The [Where Clause](https://github.com/Ashenguard/EasySQL/wiki/Where-Clauses) to be applied while updating. If you do not specify it, Probably the `DatabaseSaftyException` will be raised.