# Definitions

A workflow is a graph of product dependencies. The workflow service manages information about products and their dependencies. A product has a permanent, global identifier or pid. Products are always in a state. States include:

* "available": the product is available and no work needs to be done to make it available
* "waiting": the product is not yet available because it depends on products that are not available
* "running": the product is currently in the process of being produced, but is not available yet
* "error": a failure has occurred while attempting to produce a product

Product state changes are called events. Events occur at specific times and have an event name and optional message associated with them.

Finally, products have a time-to-live, which is a number of seconds before they expire. When products expire, they are put in a specified expired state (e.g., "waiting").

# Methods

## `GET /wakeup[/{key}]`

Wake up asynchronous workers, with an optional wakeup key. Workers can interpret the key however they want; it's best used the way topics are using in AMQP systems, as a way of ignoring irrelevant work.

## `PUT /create/{pid}` + form data

Create a product with the given ID. Form data can specify the following properties:

* `state`: the state that the product is in (default: "available")
* `event`: blah