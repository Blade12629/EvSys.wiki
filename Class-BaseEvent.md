The ``BaseEvent`` class is the barebones event class you should derive from if not deriving from a event type (``EventTypes`` folder)

# Properties
|Type|Name|Description|
|--|--|--|
|Guid|Id|Event Id|
|EventStatus|Status|The current status of the event, e.g.: Finished|
|bool|RequeueAfterExecution|Should the event be requeued for activation once it executed?|
|bool|FinishEvenWithRequeue|Should we finish the event even if it's requeued?|

# Methods
|ReturnType|Name|Params|Description|
|--|--|--|--|
|void|EnqueueEvent|-|Queues the event up|
|bool|DequeueEvent|-|Dequeues the event|
|bool|TryExecute|-|Tries to execute the event|
