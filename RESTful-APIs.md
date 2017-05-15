The following actions can be performed through this microservice:

* GET (/api/{model} or /api/{model}/{id}) - If the ID of the entity (either deck or card) is specified in the URL, the complete JSON string representing the entity will be returned. If the ID is not specified, a summary of all entities of the specified type will be returned as a JSON array.
* POST (/api/{model}) - Adds a new entity to the database. The request consists of JSON data. This will return the JSON equivalent of the created entity with an auto-generated ID included.
* PUT (/api/{model}/{id}) - Updates an existing entity. The request only needs to have the JSON of the modified fields. This will return the full JSON of the updated entity.
* DELETE (/api/{model}/{id}) - Delete an entity from the database. This method returns the number of records deleted in plain text.