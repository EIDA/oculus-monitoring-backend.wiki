Sends a request like:

    ENDPOINT=ws.resif.fr curl --head -H "Origin: https://orfeus-eu.org" https://${ENDPOINT}/fdsnws/station/1/

expect a return code 200 with the following header present:

    access-control-allow-origin: *
