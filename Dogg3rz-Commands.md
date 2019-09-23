# Overview

This page shows the dogg3rz commands that will be implemented. It borrows from Kubernetes kubectl utility syntax format which follow the general command line pattern as follows

dogg3rz **[command] [TYPE] [NAME] [flags]**

where command, **TYPE**, **NAME**, and **flags** are:

* command - Specifies the operation that you want to perform on one or more resources, for example **create**, **get**, **describe**, **delete**.
* TYPE: Specifies the resource type. Resource types are case-insensitive and you can specify the singular, plural, or abbreviated forms. For example, the following commands produce the same output:

```dogg3rz get schema  
dogg3rz get schemas  
dogg3rz get schema
```




