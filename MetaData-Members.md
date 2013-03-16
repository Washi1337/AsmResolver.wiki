## The MetaDataTable class

The MetaDataTable class represents a table in the **TablesHeap**. Each table consists of members of the same kind, which can be accessed from the `Members` property. Getting a table can be done by using the following snippet:

`MetaDataTable methodsTable = TablesHeap.GetTable(MetaDataTableType.Method);

## MetaDataMember

The MetaDataMember class is an abstract class which represents a member in a **MetaDataTable**. This class is being inherited by every possible member.

The MetaDataMember consists of the following properties

* **MetaDataToken**  
Gets the metadata token (id) of the member.
* **MetaDataRow**  
Gets the raw metadata row of the member. 
* **NETHeader**  
Gets the containing .NET Header of the metadata member.
* **Table**  
Gets the table ID that contains this member.

Classes that inherit the MetaDataMember class, will have properties that work with a cache. Once the value is being retreived, it's being stored in a temporary value. This prevents reading values over and over again, but when you have edited a value not by using the setter method of the property, but by using for example the MetaDataRow, you have to clear the cache to update the properties.

`member.ClearCache();`

To apply changes to the assembly image, use:

`member.ApplyChanges();`


## MetaDataRow

Every MetaDataMember has got a MetaDataRow. This is the raw representation of a member. It consists of *Parts*, which can be compared to columns. 

Example usage

`member.MetaDataRow.Parts[1] = 0x1234;`

To save the changes that are made, use the *ApplyChanges* method from the container member.

`member.ApplyChanges();`