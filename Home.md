# Postgres-StORM Documentation

Postgres-StORM is the PostgreSQL module for StORM - a Swift ORM.

It aims to be easy to use, but flexible. Drawing on previous experiences, whether they be good, bad or ugly, of other ORM's, I have tried to build a system that allows you write great code without worrying about the details of how to interact with the database.

Other database wrappers will be available shortly. They will all use the StORM base, and provide as much consistency between datasources as possible.

StORM is built on top of [Perfect](https://github.com/PerfectlySoft/Perfect) - the most mature of the Server Side Swift platforms.

### Including in your project

When including the following line in your project's Package.swift dependancies, you will have access to all nested dependancies including the Perfect PostgreSQL connector.

``` swift
.Package(url: "https://github.com/SwiftORM/Postgres-Storm.git", majorVersion: 0, minor: 0)
```

Remember after you change your `Package.swift` file, you need to regenerate your Xcode Project file using:

```
swift package generate-xcodeproj 
```

### What does it do?

* Abstracts the database layer from your code.
* Provides a way of adding save, delete, find to your Swift classes
* Gives you access to more powerful select, insert, update, delete, and raw SQL querying.
* Maps result sets to your classes
* Gives you access to JSON, JSONB, and XML datatypes in PostgreSQL


### What does it not do?

Right now there are a few things missing, but the basics are there. 

On the "TODO" list are:

* complete joins
* complete having
* complete group by
* upsert
* documentation
* complete test coverage
