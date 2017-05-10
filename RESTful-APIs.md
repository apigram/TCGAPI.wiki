The following actions can be performed through this microservice:

* GET (/card or /card/{id}) - If the ID of the card is specified in the URL, the complete JSON string representing the card will be returned. If the ID is not specified, a summary of all cards will be returned as a JSON array.
* POST (/card) - Adds a new card to the database. The request consists of x-www-form-urlencoded data. This will return the JSON equivalent of the created card with an auto-generated ID included.
* PUT (/card/{id}) - Updates an existing card. The request only needs to have the JSON of the modified fields. This will return the full JSON of the updated card.
* DELETE (/card/{id}) - Delete a card from the database. This method returns the number of records deleted in plain text.