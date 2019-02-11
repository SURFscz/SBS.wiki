The table below depicts the authorisation of the server API. Super-users are implicitly granted access to all endpoints. For all endpoints other than those whitelisted a user must be logged in. 

| Endpoint | Method | Allowed | Note |
| --- | --- | --- | --- |
| /health | `GET` | Whitelisted | returns `{"status":"UP"}` |
| /config | `GET` | Whitelisted | returns `{"base_url":"http://localhost:3000","local":true}` |
| /api/users/me | `GET` | Whitelisted | if not logged in returns `{"admin":false,"guest":true,"uid":"anonymous"}` |
| /health | `GET` | Whitelisted |
| api/collaborations/find_by_name | `GET` | Whitelisted | Only returns id & name |