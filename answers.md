# api-ethics-assignment
This is about the api ethics

Task -1:
--------
```
full_name ->	Direct ->	Drop
email	-> Direct ->	Pseudonymize
date_of_birth ->	Indirect ->	Mask
zip_code ->	Indirect ->	Mask
job_title ->	Indirect ->	Not a problem
diagnosis_notes	-> Direct	-> Pseudonymize
```

Task -2:
--------
```
import requests

API_URL = "https://healthstats-api.example.com/records"
API_KEY = "free_tier_key_abc123"

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])

save_to_database(records)
```

> The above python script is using a for loop 100 times - There is a rate limit we have to adhere to it. Adding wait time for each loop helps from server crash. We are saving the records in a database without any permission this is another violation. We need to store the data only if we have permission.

Here is the corrected version of mine:
```
import requests
import time

API_URL = "https://healthstats-api.example.com/records"
API_KEY = "free_tier_key_abc123"

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])
    time.sleep(1) 
if api_is_allowed:
    save_to_database(records)
else: 
    print("Cannot save the records without permission")
```
