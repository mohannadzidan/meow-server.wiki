Table of Contents
- [Overview](#overview)
- [Querying with specific fields](#querying-with-specific-fields)
### Overview
Some endpoints supports some features which allows them to change their behavior according to some parameters
### Querying with specific fields
Any endpoint that supports this feature, by setting the URI parameter `fields` to comma separated field names, will make the endpoint to return only these fields of it's object result (or of each object of it's result if it returns an array), If the response consists of array of objects and only one field name provided, an array of this field will be returned instead of an array of a single property. 