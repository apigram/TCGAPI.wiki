The following actions can be performed through this microservice:

* GET (/{model} or /{model}/{id}) - If the ID of the entity (either deck or card) is specified in the URL, the complete JSON string representing the entity will be returned. If the ID is not specified, a summary of all entities of the specified type will be returned as a JSON array.
* POST (/{model}) - Adds a new entity to the database. The request consists of JSON data. This will return the JSON equivalent of the created entity with an auto-generated ID included.
* PUT (/{model}/{id}) - Updates an existing entity. The request only needs to have the JSON of the modified fields. This will return the full JSON of the updated entity.
* DELETE (/{model}/{id}) - Delete an entity from the database. This method returns the number of records deleted in plain text.