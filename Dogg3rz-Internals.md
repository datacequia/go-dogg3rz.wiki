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
* **type**(string) - uniquely represents the primitive object type among all primitive object types used by Dogg3rz. Must start with the qualifier prefix **dogg3rz.**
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
  * **objects**(list) - contains a list of IPFS multi-hashes which point to objects in this commit 
  * **parents**(list) - _See Objects -> Attributes -> Parents_

### URL Format 
dgrz://_commit IPFS multi-hash_/

## Schemas
* **type**(string) - always assigned value **dogg3rz.schema**
* **metadata**(object)
  * **name** - name of the schema
* **data** (object)
  * **json.schema** (string) - the JSON schema that validates instances of this schema
* **parents** (list) - _See Objects -> Attributes -> Parents_

### URL Format 
dgrz://_commit IPFS multi-hash_/schemas/_schema name_


## Schema Instance
* **type**(string) - always assigned value **dogg3rz.schema-instance**
* **metadata**(object)
  * **name** - unique name of schema instance for this schema type
  * **schema** - IPFS multi-hash that points to the Schema object that this instance conforms to
* **data** (object) - the instance of the schema 
* **parents** (list) - _See Objects -> Attributes -> Parents_

### URL Format 
dgrz://_commit IPFS multi-hash_/schema-instances/_schema name_/_schema-instance name_


## Relationships ([Triples](https://en.wikipedia.org/wiki/Semantic_triple))
* **type**(string) - always assigned value **dogg3rz.relationship**
* **metadata**(object)
  * **subject** (string) - An IPFS multi-hash that points to the subject of the relationship 
  * **predicate** (string) - An string that describes the relationship between subject/object (i.e Joey(subject)->has a(predicate)->dog(object)
  * **object** (string) - An IPFS multi0hash that points the object of the relationship
* **parents** (list) - _See Objects -> Attributes -> Parents_

### URL Format 
dgrz://_commit IPFS multi-hash_/relationships/_subject multi-hash_/<predicate>/_object multi-hash_

# Directory Layout

A Dogg3rz node uses the local filesystem to keep track of the current state of all it repositories. 

## _USER HOME DIR_/.dogg3rz/

The 'dot' directory which is the root directory for all dogg3rz local configuration files.

## <USR HOME DIR>/.dogg3rz/config 

The JSON configuration file.

## <USER HOME DIR>/.dogg3rz/data/

Base directory for storing all data files that persist application state

## <USER HOME DIR>/.dogg3rz/data/repositories/

Base directory for persisting all repository state

## <USER HOME DIR>/.dogg3rz/data/repositories/<REPO NAME>/

Repository directory where <REPO NAME> is the the name of the repository.

## <USER HOME DIR>/.dogg3rz/data/repositories/<REPO NAME>/branches

Base directory for persisting the state of repository branches.

## <USER HOME DIR>/.dogg3rz/data/repositories/<REPO NAME>/branches/<BRANCH NAME>/

Base directory for persisting state of a repository branch where  <BRANCH NAME> is the name of the branch.

Note, all repositories upon creation will have a default branch called *master*.

## <USER HOME DIR>/.dogg3rz/data/repositories/<REPO NAME>/branches/<BRANCH NAME>/HEAD

File whose contents store the latest commit represents by an IPFS multi-hash for this repository branch.

## <USER HOME DIR>/.dogg3rz/data/repositories/<REPO NAME>/branches/<BRANCH NAME>/pull-requests/

Base directory for persisting state of all pull requests 

## <USER HOME DIR>/.dogg3rz/data/repositories/<REPO NAME>/branches/<BRANCH NAME>/pull-requests/<IPFS MULTI-HASH>/

Base directory for a pull request from a remote repository/branch where <IPFS MULTI-HASH> directory name references the commit object from the remote repository that is being requested to be merged into <REPO NAME>/<BRANCH NAME>.










