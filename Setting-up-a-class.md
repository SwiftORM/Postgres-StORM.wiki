# Setting up a class to use Postgres-StORM

The first thing you need to do is import the Library:

``` swift
import PostgresSTORM
```

When you create a new class that will model a database table, it should inherit from the `PostgresSTORM` class. This will provide most of the goodness you will need.

``` swift
class User: PostgresStORM {
}
```

Next, you will need to add properties to the class. They will mirror closely your columns in the associated table. It's strongly recommended that you keep funky characters out of the column names and therefore property names too.

The first property should be your table's primary key. Convention is that this column is called `id` but in reality it can be any valid column name. Common data types for primary keys in PostgreSQL are integers, strings, and UUID's. If your primary key is not an auto-incrementing integer sequence, take care with setting your id and maintaining integrity!

``` swift
// NOTE: First param in class should be the ID.
var id				: Int = 0
var firstname		: String = ""
var lastname		: String = ""
var email			: String = ""
```

You will see above that I have set default values for each property rather than set via an `init()`. This is simply to make this explanation easier. If you choose to write your own `init()` function, please include `super.init()` and beware of the need to add the connection property. The init's are documented in a seperate chapter.

### Specifying the table

In some other ORM's the table *must* be called the same as the class or struct. I have found this limiting and have chosen to require the table name to be manually specified. While it could be set as a property, that conflicts with the principle of structure being determined from property introspection.

Include a function to specify the table as follows:

``` swift
override open func table() -> String {
	return "users"
}
```

### Class-specific assignment functions

In order for your class to do certain things, like take a result set from the database and convert these rows to an array of classed objects, you will have to add two functions to your class:

``` swift
override func to(_ this: StORMRow) {
	id				= this.data["id"] as! Int
	firstname		= this.data["firstname"] as! String
	lastname		= this.data["lastname"] as! String
	email			= this.data["email"] as! String
}

func rows() -> [User] {
	var rows = [User]()
	for i in 0..<self.results.rows.count {
		let row = User()
		row.to(self.results.rows[i])
		rows.append(row)
	}
	return rows
}
```

Note that in the `to` function you are assigning each property and typing it.
This has the added benefit that you can at this stage add validation, or any other special processing you wish.

The `rows` function is simply an array processor. Copy-paste this function and change the 3 ocurrances of the class name.

> Swift's introspection is great, but doesn't allow certain things which is why we need to add these special assignment functions.


### Putting it all together


``` swift
import PostgresSTORM

class User: PostgresStORM {
	// NOTE: First param in class should be the ID.
	var id				: Int = 0
	var firstname		: String = ""
	var lastname		: String = ""
	var email			: String = ""


	override open func table() -> String {
		return "users"
	}

	override func to(_ this: StORMRow) {
		id				= this.data["id"] as! Int
		firstname		= this.data["firstname"] as! String
		lastname		= this.data["lastname"] as! String
		email			= this.data["email"] as! String
	}

	func rows() -> [User] {
		var rows = [User]()
		for i in 0..<self.results.rows.count {
			let row = User()
			row.to(self.results.rows[i])
			rows.append(row)
		}
		return rows
	}
}
```