# Scenario
External programe, deploy in kubernetes at EPOS-France datacenter, run every sunday at 2pm UTC+2.

Report publish here https://eida-oculus.orfeus-eu.org/consistency/ every sunday at 10pm UTC+2.

for view the .json, juste replace the / at the end of url report:

Exemple:
report: https://eida-oculus.orfeus-eu.org/consistency/EPOSFR/2026/EPOSFR_2026-05-31_140145_580632/

json: https://eida-oculus.orfeus-eu.org/consistency/EPOSFR/2026/EPOSFR_2026-05-31_140145_580632.json

## Global score
Node: `BGR`, `BGS`, `EPOSFR`, `ETH`, `GEOFON`, `IGN`, `INGV`, `KOERI`, `LMU`, `NIEP`, `NOA`, `ODC`, `UIB-NORSAR`

Type: `Zabbix trapper`

Key: `score.eida_consistency`

Type of information: `Numeric (float)`

History: `365d`

Trends: `3000d`

Tags:
| name        | value
| ------------| --------
| Application | consistency
| score