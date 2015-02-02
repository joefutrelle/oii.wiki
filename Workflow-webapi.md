# Definitions

A workflow is a graph of product dependencies. The workflow service manages information about products and their dependencies. A product has a permanent, global identifier or pid. Products are always in a state. States include:

* "available": the product is available and no work needs to be done to make it available
* "waiting": the product is not yet available because it depends on products that are not available
* "running": the product is currently in the process of being produced, but is not available yet
* "error": a failure has occurred while attempting to produce a product

Any string can be used as a state, but the above short words are used as defaults in several places in the API.

Product state changes are called events. Events occur at specific times and have an event name and optional message associated with them.

Finally, products have a time-to-live, which is a number of seconds before they expire. When products expire, they are put in a specified expired state (e.g., "waiting"). A product can have a time-to-live of -1 (aka `FOREVER`), in which case it will never expire.

Products may depend on other products. The product that depends on another one is called a downstream product and the product it depends on is called an upstream product. Each dependency (between a single downstream product and single upstream product) is also associated with a role name. For example a product representing a composited image might depend on a background image and a foreground image, in which case "background" and "foreground" could be used as role names.

# Methods

### `GET /wakeup[/{key}]`

Wake up asynchronous workers, with an optional wakeup key. Workers can interpret the key however they want; it's best used the way topics are using in AMQP systems, as a way of ignoring irrelevant work.

### `GET/PUT/POST /create/{pid}`

Create a product with the given pid. Form data can specify the following properties:

* `state`: the state that the product is in (default: "available")
* `event`: the event that most recently ocurred (default: "created")
* `message`: a message associated with the event (default: none)
* `ttl`: a time-to-live, in seconds

### `GET/POST/DELETE /delete/{pid}`

Delete the product with the given pid. All state information is immediately discarded.

### `GET/POST/DELETE /delete_tree/{pid}`

Delete the product and all of the products it depends on, and all of the products those products depends on, etc.

### `POST/PATCH /update/{pid}`

Update the product. Form data can specify any of the same properties as `/create`, except the defaults are different, as follows:

* `event`: "heartbeat"
* `state`: "running"
* `message`: none
* `ttl`: never expire

### `POST/PUT /depend/{downstream pid}`

Assert a dependency between a downstream product and an upstream product. If either product does not exist it will be created with default values. Form data can include

* `upstream`: the pid of the upstream product (no default, must be provided)
* `role`: the dependency role name (default: "any")
* `state`: the downstream product's state (default: "waiting")

If the upstream product does not exist it will be created and given the state "available" and event "implicit_create"

### `GET/POST /downstream[/{role}]*`

Find all products which are in the given state and whose upstream dependencies are all in the given state for the given roles. States must be specified with the following form params:

* `state`: downstream product state (default any)
* `upstream_state`: upstream product state (default any)

### `GET/POST /start_next[/{role}]*`

This method allows a client to atomically change the state of a single product whose immediate upstream products are all in the given state. Normally, this is used to find, for the given roles, a product that is in the state "waiting" and whose immediate upstream products are all in the state "available", and place the waiting product in the "running" state. That is, start a job, and prevent any other client from simultaneously starting that job. Form parameters include:

* `state`: the state the downstream product must be in before starting it (default "waiting")
* `upstream_state`: the state the upstream products must be in before starting it (default "available")

### `POST/PATCH /update_if/{pid}`

Update the given product, but only if it is in the given state. Parameters:

* `state`: the state the product must be in (default: "waiting")
* `new_state`: the new state if updating is successful (default: "running")
* `event`: an event name (default none)
* `message`: a message (default none)
* `ttl`: a time-to-live (default forever)

### `POST/DELETE /expire`

Update all products that have outlived their time-to-live and place them in the specified state. Params:

* `new_state`: the state (default: "waiting")
* `event`: the event (default "expired"
* `message`: the message (default none)
* `ttl`: new ttl

### `GET /most_recent[/{n}]`

Return the products with the most recent events, limited to n results (default 25)

### `GET /get/{pid}`

Return the product with the given pid.

### `GET /get_graph/{pid}`

Get the entire workflow graph containing the product with the given pid.

### `GET /search/{text}`

Search products for the given text, which can partially match a product pid, state, event, or message.