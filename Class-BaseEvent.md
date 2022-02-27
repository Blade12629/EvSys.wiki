The ``BaseEvent`` class is the barebones event class you should derive from if not deriving from a event type (``EventTypes`` folder)

# Properties
|Type|Name|Description|
|--|--|--|
|Guid|Id|Event Id|
|EventStatus|Status|The current status of the event, e.g.: Finished|
|bool|RequeueAfterExecution|Should the event be requeued for activation once it executed?|
|bool|FinishEvenWithRequeue|Should we finish the event even if it's requeued?|

# Methods
|AccessModifier|ReturnType|Name|Params|Description|
|--|--|--|--|--|
|public|void|EnqueueEvent|-|Queues the event up|
|public|bool|DequeueEvent|-|Dequeues the event|
|public|bool|TryExecute|-|Tries to execute the event|

# Overridable Methods
|AccessModifier|ReturnType|Name|Params|Description|
|--|--|--|--|--|
|public|void|OnEventFinish|-|Called when Execute returns true and RequeueAfterExecution is false. To force this to be called everytime Execute returns true, set FinishEvenWithRequeue to true|
|public|void|OnEventRequeue|-|Called when the event is requeued|
|public|void|OnEventQueued|-|Called when the event is queued. Does not get called should the event be requeued|

# Abstract Methods
|AccessModifier|ReturnType|Name|Params|Description|
|--|--|--|--|--|
|protected|bool|CanExecute|-|Executes the event|
|protected|bool|Execute|-|Can the event be executed?|

#

BaseEvents implements IEquatable<BaseEvent> which compares by the event id
