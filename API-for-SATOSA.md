SBS provides a simple endpoint for SAML proxies (and other components) to request the attributes/claims for a user/service combination.  Specifically, for a specific user, it will return all user attributes (memberships etc) for all its COs to which the specified Service has access.

Call the GET endpoint `/api/users/attributes`. The call takes two parameters:
* `uid`: the user identifier
* `service_entity_id`: the entityid of the service

## Example

