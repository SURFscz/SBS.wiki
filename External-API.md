# Create Collaboration

The POST endpoint `/api/collaborations` can be used to create a new Collaboration. Use the API Key for the organisation to authenticate:
```
Authorization: Bearer ${API_KEY}
{
    "name": "new_collaboration",
    "description": "a description of the new CO",
    "administrators": ["the@ex.org", "that@ex.org"],
    "short_name": "new_short_name",
    "accepted_user_policy": "https://example.edu/aup.txt"
}
```
The admin of the Collaboration is one of the admins of the Organisation. The response:
```
{
    "accepted_user_policy": null,
    "access_type": null,
    "created_at": 1560842558.0,
    "created_by": "ext_api",
    "description": null,
    "enrollment": null,
    "global_urn": "uuc:new_short_name",
    "id": 4447,
    "identifier": "8d43c1e8-b3da-4466-a343-e39bbd5f4e13",
    "name": "new_collaboration",
    "organisation_id": 4441,
    "short_name": "new_short_name",
    "status": null,
    "updated_by": "ext_api"
}
```