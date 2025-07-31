## Scenario
Update interval: 15m

## accessible (Step 1)
URL: ```https://{$ENDPOINT}/fdsnws/station/1/```

Retrieve mode: ```Headers```

Timeout: ```15s```

Required status codes: ```200```

## short request (Step 2)
URL: ```https://{$ENDPOINT}/fdsnws/station/1/query```

Query fields:
| name    | value                     
| ------- | --------------------
| net     | {$ONLINECHECK_NET}
| sta     | {$ONLINECHECK_STA}
| loc     | {$ONLINECHECK_LOC}
| cha     | {$ONLINECHECK_CHA}
| level   | response

Retrieve mode: ```Headers```

Timeout: ```15s```

Required status codes: ```200```

## application.wald (Step 3)
URL: ```https://{$ENDPOINT}/fdsnws/station/1/application.wadl```

Retrieve mode: ```Body```

Timeout: ```15s```

Required string: ```<application```

Required status codes: ```200```
