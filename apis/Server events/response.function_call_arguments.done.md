## response.function_call_arguments.done

Returned when the model-generated function call arguments are done streaming. Also emitted when a Response is interrupted, incomplete, or cancelled.

- **arguments** (string): The final arguments as a JSON string.

- **call_id** (string): The ID of the function call.    

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the function call item.

- **output_index** (integer): The index of the output item in the response.

- **response_id** (string): The ID of the response.

- **type** (string): The event type, must be response.function_call_arguments.delta.


### OBJECT response.function_call_arguments.done
```json
{
    "event_id": "event_5556",
    "type": "response.function_call_arguments.done",
    "response_id": "resp_002",
    "item_id": "fc_001",
    "output_index": 0,
    "call_id": "call_001",
    "arguments": "{\"location\": \"San Francisco\"}"
}
```