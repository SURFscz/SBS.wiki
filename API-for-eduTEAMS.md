# Authorization
SBS provides a simple endpoint for SAML proxies (and other components) to request the attributes/claims for a user/service combination.  Specifically, for a specific user, it will return all user attributes (memberships etc) for all its COs to which the specified Service has access.

SBS offers an additional endpoint to retrieve the user attributes:
Call the POST endpoint `/api/users/proxy_authz`. The HTTP body requires the following data:
```
{
    "user_id": "urn:sarah",
    "service_id": "service_entity_id"
}
```
## Example response
```
{
    "attributes": {
        "eduPersonEntitlement": [
            "urn:example:sbs:group:uuc:ai_computing",
            "urn:example:sbs:group:uuc:ai_computing:ai_dev",
            "urn:example:sbs:group:uuc:ai_computing:ai_res"
        ],
        "eduPersonPrincipalName": [
            "sarah@test.sram.surf.nl"
        ],
        "sshkey": [
            "some-ssh-key"
        ],
        "uid": [
            "sarah"
        ]
    },
    "status": {
        "result": "authorized"
    }
}
```
If the user is unknown, or suspended, or the service is unknown or the service is not connected to any of the collaborations of the user then an unauthorized result is returned with a redirect_url for a custom error page and a error_status:
```
{
    "status": {
        "error_status": 2,
        "redirect_url": "http://localhost:3000/service-denied?service_name=Network+Services&error_status=2",
        "result": "unauthorized"
    }
}
```
The possible statuses are
```
USER_UNKNOWN = 1
USER_IS_SUSPENDED = 2
SERVICE_UNKNOWN = 3
SERVICE_NOT_CONNECTED = 4
COLLABORATION_NOT_ACTIVE = 5
MEMBERSHIP_NOT_ACTIVE = 6

```# Attributes (deprecated)
SBS provides a simple endpoint for SAML proxies (and other components) to request the attributes/claims for a user/service combination.  Specifically, for a specific user, it will return all user attributes (memberships etc) for all its COs to which the specified Service has access.

Call the GET endpoint `/api/users/attributes`. The call takes two parameters:
* `uid`: the user identifier
* `service_entity_id`: the entityid of the service

## Example response
```
{
    "cuid": [
        "urn:sarah"
    ],
    "eduPersonEntitlement": [
        "urn:example:sbs:group:uuc:ai_computing:ai_dev",
        "urn:example:sbs:group:uuc:ai_computing",
        "urn:example:sbs:group:uuc:ai_computing:ai_res"
    ],
    "sshKey": [
        "some-lame-key"
    ],
    "uid": [
        "sarah"
    ]
}
```

