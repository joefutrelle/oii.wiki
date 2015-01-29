# Definitions

A workflow is a graph of product dependencies. The workflow service manages information about products and their dependencies. A product has a permanent, global identifier or pid. Products are always in a state. States include:

* "available": the product is available and no work needs to be done to make it available
* "waiting": the product is not yet available because it depends on products that are not available
* "running": the product is currently in the process of being produced, but is not available yet
* "error": a failure has occurred while attempting to produce a product

Product state changes are called events. Events occur at specific times and have an event name and optional message associated with them.

Finally, products have a time-to-live, which is a number of seconds before they expire. When products expire, they are put in a specified expired state (e.g., "waiting").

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

Assert a dependency between 