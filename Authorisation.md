The table below depicts the authorisation of the server API. Super-users are implicitly granted access to all endpoints. For all endpoints other than those whitelisted a user must be logged in. 

| Endpoint | Method | Allowed | Note |
| --- | --- | --- | --- |
| **Miscellaneous** |
| /health | `GET` | Whitelisted | returns `{"status":"UP"}` |
| /config | `GET` | Whitelisted |  |
| /api/users/me | `GET` | Whitelisted | if not logged in returns `{"admin":false,"guest":true,"uid":"anonymous"}` 
| **Collaboration** |
| /api/collaborations/find_by_name | `GET` | Whitelisted | Only returns `[id,name]` |
| /api/collaborations/name_exists | `GET` | Valid user | |
| /api/collaborations/search | `GET` | Super user | |
| /api/collaborations/services/<collaboration_id> | `GET` | Collaboration admin | |
| /api/collaborations/members | `GET` | Basic Auth | |
| /api/collaborations/my_lite | `GET` | Collaboration member | returns limited data |
| /api/collaborations/<collaboration_id> | `GET` | Collaboration admin | Only my collaborations - lite |
| /api/collaborations/ | `GET` | Collaboration admin | Only my collaborations |
| /api/collaborations/invites | `PUT` | Collaboration admin | |
| /api/collaborations/ | `POST` | Organisation admin ||
| /api/collaborations/ | `PUT` | Collaboration admin | No child cascade |
| /api/collaborations/<id> | `DELETE` | Organisation admin | |
| **CollaborationMembership** |
| /api/collaboration_memberships/<collaboration_id>/<user_id> | `DELETE` | Collaboration admin | |
| /api/collaboration_memberships/ | `PUT` | Collaboration admin | |
| /api/collaboration_memberships/ | `GET` | Collaboration member | Only my memberships |
| **Service** |
| /api/services/search | `GET` | Super user| |
| /api/services/name_exists | `GET` | Super user| |
| /api/services/entity_id_exists | `GET` | Super user| |
| /api/services/<service_id> | `GET` | UserServiceProfile for user| |
| /api/services/| `POST` | Super user| |
| /api/services/| `PUT` | Super user| |
| /api/services/| `DELETE` | Super user| |
| **User** |
| /api/users/search | `GET` | Super user| |
| /api/users/refresh | `GET` | Organisation admin| |
| /api/users/other | `GET` | Super user| |
| /api/users/error | `POST` | Valid user| |
