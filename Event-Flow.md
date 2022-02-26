Events are executed in the following order:

- Finalize finished events
- Execute Events
  - Queue the successfull executed events up to be finalized in the next update
    - this will not happen if the event is requeued except we force it to by setting FinishEvenWithRequeue in the event to true
