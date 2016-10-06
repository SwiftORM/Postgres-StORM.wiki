# Creating, Saving, Finding & Deleting

For the purposes of this documentation the class "Users" from "[Setting up a class](https://github.com/SwiftORM/Postgres-Storm/wiki/Setting-up-a-class)" will be used for most examples.

## Creating and Updating Rows

The act of creating and saving a record is remarkably similar: The `save` method will create a new row if the primary key property is 0 or empty, otherwise it will attempt to execute an update.

To create a new row:

``` swift
let obj = User(connect)
obj.firstname = "Joe"
obj.lastname = "Smith"

do {
	try obj.save {id in obj.id = id as! Int }
} catch {
	print("There was an error: \(error)")
}
```

Note that the `.email` property was omitted in the initial save. Lets fix that:

``` swift
email = "joe.smith@example.com"
try obj.save()
```

Because the `.id` property was set, an update is performed.

## Retrieving Rows

There are three ways to retrieve one or more rows: `.get`, `.find`, and `.select`