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

Input: a json object of structure {'availableLocation': \<variable name X\>, 'type': \<location type, must be capitalized, e.g. Oven\>, 'kitchen': \<kitchen state or null\>, 'setWorldState': \<boolean; should not be true if kitchen is null\>}

Output: a json object of structure {'status': \<status; is ok if all went well\>, 'response': {\<variable name X\>: \<available location id\>}}


    `
    import requests
    import json
    
    go = {'availableLocation': '?available-oven', 'type': 'Oven', 'kitchen': None, 'setWorldState': False}
    r = requests.post("http://localhost:54321/abe-sim-command/to-get-location", data=bytes(json.dumps(go), "utf-8"))
    response = json.loads(r.text)
    response
    `

## Fetch an object to the counter


This command asks abe sim to bring a particular object to the countertop -- the large table next to the sink.

Input: a json object of structure {'object': \<object id\>, 'kitchenInputState': \<kitchen state or null\>, 'setWorldState': \<boolean; should not be true if kitchenInputState is null\>}

Output: a json object of structure {'status': \<status; is ok if all went well\>, 'response': {'fetchedObject': \<equals object id if fetching successful, otherwise null\>, 'kitchenOutputState': \<world state after fetch finishes\>}}

Note, it will take a long time to get a response to this request -- as long as the robot needs to actually fetch the item!

(Code snippet below assumes you run it in a python instance that was started at the abe_sim/src folder.)

    `
    import requests
    import json

    start = json.loads(open('bake_start_scene.json').read())
    dpo = {'object': 'bakingTray1', 'kitchenInputState': start, 'setWorldState': True}
    r = requests.post("http://localhost:54321/abe-sim-command/to-fetch", data=bytes(json.dumps(dpo), "utf-8"))
    response = json.loads(r.text)
    response
    `


## Fetch and portion from an object and have the portion on the counter


This command results in abe bringing an object (the newContainer) to the counter, and then pouring a portion of the contents of inputContainer. The portion is described by an amount, which is a number giving the portion's mass in grams.

Input: a json object of structure {'newContainer': \<object id\>, 'inputContainer': \<object id\>, 'amount': \<integer: mass in grams\>, 'kitchenInputState': \<kitchen state or null\>, 'setWorldState': \<boolean; should not be true if kitchenInputState is null\>}

Output: a json object of structure {'status': \<status; is ok if all went well\>, 'response': {'outputContainer': \<equals new container id if fetching/portioning successful, otherwise null\>, 'kitchenOutputState': \<world state after fetch finishes\>}}

Note, it will take a long time to get a response to this request -- as long as the robot needs to actually fetch the item!

(Code snippet below assumes you run it in a python instance that was started at the abe_sim/src folder.)

    `
    import requests
    import json

    dpo = {'inputContainer': 'sugarBag', 'newContainer': 'mediumBowl1', 'amount': 134, 'kitchenInputState': None, 'setWorldState': False}
    r = requests.post("http://localhost:54321/abe-sim-command/to-portion", data=bytes(json.dumps(dpo), "utf-8"))
    response = json.loads(r.text)
    print(response)
    `

