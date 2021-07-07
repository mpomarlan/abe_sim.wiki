Page is a work in progress. Documents currently available commands via the HTTP post interface, together with code snippets to exemplify how to send these requests from python.


In general, a command is sent to a particular "child address" of abe sim, and data -- both command arguments and response -- is represented as a json object.


## Retrieve world state


The command asks abe sim to bind the current world state to some variable name.


Input: a json object of the structure {'kitchen': <variable name X>}

Output: a json object of the structure {<variable name X>: <current world state>}

`
    import requests
    import json

    dws = {'kitchen': '?kitchen-state-1'}
    r = requests.post("http://localhost:54321/abe-sim-command/to-get-kitchen", data=bytes(json.dumps(dws), "utf-8"))
    worldState = json.loads(r.text)['response']
    worldState.keys()
    worldState['?kitchen-state-1'].keys()
`

