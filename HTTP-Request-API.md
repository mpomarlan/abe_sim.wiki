Page is a work in progress. Documents currently available commands via the HTTP post interface, together with code snippets to exemplify how to send these requests from python.


In general, a command is sent to a particular "child address" of abe sim, and data -- both command arguments and response -- is represented as a json object.


## Retrieve world state


The command asks abe sim to bind the current world state to some variable name.


Input: a json object of the structure {'kitchen': \<variable name X\>}

Output: a json object of the structure {'status': \<status; is ok if all went well\>, 'response': {\<variable name X\>: \<current world state\>}}

    `
    import requests
    import json

    dws = {'kitchen': '?kitchen-state-1'}
    r = requests.post("http://localhost:54321/abe-sim-command/to-get-kitchen", data=bytes(json.dumps(dws), "utf-8"))
    worldState = json.loads(r.text)['response']
    worldState.keys()
    worldState['?kitchen-state-1'].keys()
    `

## Get available location


This command asks abe sim to bind a particular variable name to a location of a given type (oven, pantry, fridge etc) in the scene. Optionally, first sets the world state and then queries for the location.

Input: a json object of structure {'available-location': \<variable name X\>, 'type': \<location type, must be capitalized, e.g. Oven\>, 'kitchen': \<kitchen state or null\>, 'set-world-state': \<boolean; should not be true if kitchen is null\>}

Output: a json object of structure {'status': \<status; is ok if all went well\>, 'response': {\<variable name X\>: \<available location id\>}}


    `
    import requests
    import json
    
    go = {'available-location': '?available-oven', 'type': 'Oven', 'kitchen': None, 'set-world-state': False}
    r = requests.post("http://localhost:54321/abe-sim-command/to-get-location", data=bytes(json.dumps(go), "utf-8"))
    response = json.loads(r.text)
    response
    `

## Fetch an object to the counter


This command asks abe sim to bring a particular object to the countertop -- the large table next to the sink.

Input: a json object of structure {'object': \<object id\>, 'kitchen-input-state': \<kitchen state or null\>, 'set-world-state': \<boolean; should not be true if kitchen-input-state is null\>}

Output: a json object of structure {'status': \<status; is ok if all went well\>, 'response': {'fetched-object': \<equals object id if fetching successful, otherwise null\>, 'kitchen-output-state': \<world state after fetch finishes\>}}

Note, it will take a long time to get a response to this request -- as long as the robot needs to actually fetch the item!

(Code snippet below assumes you run it in a python instance that was started at the abe_sim/src folder.)

    `
    import requests
    import json

    start = json.loads(open('bake_start_scene.json').read())
    dpo = {'object': 'bakingTray1', 'kitchen-input-state': start, 'set-world-state': True}
    r = requests.post("http://localhost:54321/abe-sim-command/to-fetch", data=bytes(json.dumps(dpo), "utf-8"))
    response = json.loads(r.text)
    response
    `

## Place an object on some other


This command asks abe sim to bring a particular object onto/in some other.

Input: a json object of structure {'input': \<object id\>, 'container': \<destination object id\>, 'kitchen-input-state': \<kitchen state or null\>, 'set-world-state': \<boolean; should not be true if kitchen-input-state is null\>}

Output: a json object of structure {'status': \<status; is ok if all went well\>, 'response': {'inner-container': \<equals input object id if fetching successful, otherwise null\>, 'outer-container': \<destination object id\>, 'kitchen-output-state': \<world state after fetch finishes\>}}

Note, it will take a long time to get a response to this request -- as long as the robot needs to actually transport the item!

(Code snippet below assumes you run it in a python instance that was started at the abe_sim/src folder.)

    `
    import requests
    import json

    start = json.loads(open('bake_start_scene.json').read())
    dpo = {'input': 'bakingTray1', 'container': 'counterTop1', 'kitchen-input-state': start, 'set-world-state': True}
    r = requests.post("http://localhost:54321/abe-sim-command/to-transfer", data=bytes(json.dumps(dpo), "utf-8"))
    response = json.loads(r.text)
    response
    `
