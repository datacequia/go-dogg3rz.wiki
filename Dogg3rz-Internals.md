This page describes internals of Dogg3rz.

# Dogg3rz URL
A Dogg3rz URL uniquely identifies a Dogg3rz object in a given repository

The [components](https://en.wikipedia.org/wiki/URL#Syntax) are as follows...
* **scheme** -  dgrz
* **host** - The IPFS multi-hash of the dogg3rz commit object
* **path** - defined by each dogg3rz primitive type

# Primitives
Dogg3rz primitives are the building blocks of a Dogg3rz repository

## Objects
A Dogg3rz object is the common structural representation of all other dogg3rz object primitives as they are written to or read from IPFS as an IPLD object. 

### Attributes
* **type**(string) - uniquely represents the primitive object type among all primitive object types used by Dogg3rz. Must start with the qualifier prefix **doggerz.**
* **metadata** (object) - contains object and/or user defined attributes where attribute values are limited to strings (In the future may support lists of strings)
* **data** (object) - contains object specific attributes which may be assigned other objects, lists, or simple types (string, number)
* **parents** (list) - contains list of IPFS multi-hashes which point to previous Dogg3rz (IPLD) object revisions from which this object was derived. A Dogg3rz object typically has one parent but may have multiple parents in cases where a merge occurs between two or more branches and/or repositories.

## Commits
* **type**(string) - always assigned value **dogg3rz.commit**
* **metadata**(object)
  * **email.address** - the email address of the creator of the commit. This is retrieved from the Dogg3rz node configuration where the commit was performed
  * **repository.name** - the name of the repository
  * **commit.time** - the ISO-8601 formatted date/time/timezone when this commit occurred
* **data**(object)
  * ** objects(list)** - contains a list of IPFS multi-hashes which point to objects in this commit 
  * ** parents(list)** - _See Objects -> Attributes -> Parents_

### URL Format 
dgrz://<commit IPFS multi-hash>/

## Schemas
* **type**(string) - always assigned value **dogg3rz.schema**
* **metadata**(object)
  * **name** - name of the schema
* **data** (object)
  * **json.schema** (string) - the JSON schema that validates instances of this schema
* **parents** (list) - _See Objects -> Attributes -> Parents_

### URL Format 
dgrz://<commit IPFS multi-hash>/schemas/<schema name>


## Schema Instance
* **type**(string) - always assigned value **dogg3rz.schema-instance**
* **metadata**(object)
  * **name** - unique name of schema instance for this schema type
  * **schema** - IPFS multi-hash that points to the Schema object that this instance conforms to
* **data** (object) - the instance of the schema 
* **parents** (list) - _See Objects -> Attributes -> Parents_

### URL Format 
dgrz://<commit IPFS multi-hash>/schema-instances/<schema name>/<schema-instance name>


## Relationships ([Triples](https://en.wikipedia.org/wiki/Semantic_triple))
* **type**(string) - always assigned value **dogg3rz.relationship**
* **metadata**(object)
  * **subject** (string) - An IPFS multi-hash that points to the subject of the relationship 
  * **predicate** (string) - An string that describes the relationship between subject/object (i.e Joey(subject)->has a(predicate)->dog(object)
  * **object** (string) - An IPFS multi0hash that points the object of the relationship
* **parents** (list) - _See Objects -> Attributes -> Parents_

### URL Format 
dgrz://<commit IPFS multi-hash>/relationships/<subject multi-hash>/<predicate>/<object multi-hash>


