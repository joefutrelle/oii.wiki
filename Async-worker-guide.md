Here's a skeleton application using async wakeup and workflow client APIs.

The worker finds work based on the roles it is configured with by calling `start_all`. Conceptually roles name the inputs of a worker's job, and each role is associated with a single upstream product.

It's possible to write workers that periodically poll the workflow service for jobs, but this version uses an asynchronous notification system backed by RabbitMQ. Note that you must import `async` in addition to `wakeup_task` for async notification to work, as shown in this example.

_FIXME explain how to configure async worker and workflow client to point to specific RabbitMQ and workflow service endpoints_

```python
from oii.workflow import PID, ERROR
from oii.workflow.async import async, wakeup_task
from oii.workflow.client import WorkflowClient

MY_ROLES=[...{your role names here}...]

client = WorkflowClient(...{configure here}...)

@wakeup_task
def my_wakeup():
    # acquire the next job
    for job in client.start_all(MY_ROLES):
        pid = job[PID]
        try:
            ... do some work ...
            client.complete(pid,message="a job well done")
            client.wakeup()
        except:
            client.update(pid,state=ERROR,message="a helpful error message")
```