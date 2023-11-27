SQLite in Android: A Basic Guide


Introduction
SQLite is a lightweight database that is used for mobile app development in Android. It's an open-source, server less, self-contained, transactional SQL database engine.


Step 1: Create a Database
To create a database in SQLite, use the openOrCreateDatabase method. This method takes the database name and mode as a parameter and returns an instance of SQLiteDatabase.


SQLiteDatabase mydatabase = openOrCreateDatabase("your_database_name",MODE_PRIVATE,null);

Step 2: Create a Table
To create a table in your database, you can use the execSQL method:


mydatabase.execSQL("CREATE TABLE IF NOT EXISTS Your_Table_Name(ColumnName1 DataType, ColumnName2 DataType);");

Step 3: Insert Data
To insert data into your table, use the execSQL method again:


mydatabase.execSQL("INSERT INTO Your_Table_Name(ColumnName1, ColumnName2) VALUES(Value1, Value2);");

Step 4: Retrieve Data
To retrieve data from your table, use the rawQuery method. This method returns a Cursor object, which can be used to navigate through the data.


Cursor resultSet = mydatabase.rawQuery("Select * from Your_Table_Name",null);

Step 5: Update Data
To update data in your table, use the execSQL method:


mydatabase.execSQL("UPDATE Your_Table_Name SET ColumnName1 = 'Value1' WHERE ColumnName2 = 'Value2';");

Step 6: Delete Data
To delete data from your table, use the execSQL method:


mydatabase.execSQL("DELETE FROM Your_Table_Name WHERE ColumnName1 = 'Value1';");

Step 7: Close Database
After performing all the database operations, close the database connection:


mydatabase.close();

Conclusion
SQLite is a powerful tool for handling data in Android apps. It's lightweight, easy to use, and requires no server setup. With these basic commands, you can create, update, retrieve, and delete data in your own SQLite database.


Remember to replace "Your_Table_Name", "ColumnName1", "ColumnName2", "Value1", and "Value2" with your actual table names,