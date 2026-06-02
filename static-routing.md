# Scenario
## Routing information published at node
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `UIB-NORSAR`

Type: `HTTP agent`

Key: `routing.local`

Type of information: `text`

URL: `https://{$ENDPOINT}/{$EIDAROUTINGFILE}`
Exemple: `https://seisdata.epos-france.fr/routing/eida/routing.xml`

Headers:
| name        | value
| ------------| ------------------
| User-Agent  | oculus-monitor

Required status codes: `200`

Retrive mode: `body`

Update interval: `2h`

Timeout: `15s`

History: `31d`

Preprocessing:
| name        | parameters
| ------------| ------------------
| XML XPath   | //*[local-name()='route'][@networkCode='{$ONLINECHECK_NET}']
Type of information: `text`

Tags:
| name        | value
| ------------| --------
| format      | xml
| routing     | local


## FDSN datacenter registry published at node
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `UIB-NORSAR`

Type: `HTTP agent`

Key: `fdsn_dc_registry.json`

Type of information: `text`

URL: `https://{$ENDPOINT}/{$FDSNROUTINGFILE}`
Exemple: `https://seisdata.epos-france.fr/routing/eida/routing.json`

Required status codes: `200`

Update interval: `2h`

Timeout: `15s`

History: `31d`

Tags:
| name        | value
| ------------| --------
| format      | json
| routing     | local