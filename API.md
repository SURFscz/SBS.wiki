# API examples
## cURL
```
$ curl --user <api_user>:<api_password> https://sbs.<server>/api/users/attribute_aggregation?edu_person_principal_name=urn:john
```
## python
This example uses the python requests package.
```
#!/usr/bin/env python3
import requests

api_user = "***"
api_pwd  = "***"

url = "https://sbs.***/api"
api = "users"
query = "attribute_aggregation"
payload = { 'edu_person_principal_name': 'urn:john' }

print("api: {}\nquery: {}\nparams: {}\n".format(api, query, payload))

r = requests.get("{}/{}/{}".format(url,api,query), params=payload, auth=(api_user, api_pwd))
print(r.text)
```