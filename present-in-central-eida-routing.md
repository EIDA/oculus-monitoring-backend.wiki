## Scenario
Update interval: 60m

## EIDA Routing infomation (Step 1)
URL: ```https://www.orfeus-eu.org/eidaws/routing/1/query```

Query fields:
| name      | value                     
| ----------| --------------------
| service   | station
| network   | {$ONLINECHECK_NET}

Retrieve mode: ```Body```

Timeout: ```15s```

Required string: ```{$ENDPOINT}```

Required status codes: 200