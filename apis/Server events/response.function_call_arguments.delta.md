## response.function_call_arguments.delta

Returned when the model-generated function call arguments are updated.

- **call_id** (string): The ID of the function call.    

- **delta** (string): The arguments delta as a JSON string.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the function call item.

- **output_index** (integer): The index of the output item in the response.

- **response_id** (string): The ID of the response.

- **type** (string): The event type, must be response.function_call_arguments.delta.


### OBJECT response.function_call_arguments.delta
```json
{
    "event_id": "event_5354",
    "type": "response.function_call_arguments.delta",
    "response_id": "resp_002",
    "item_id": "fc_001",
    "output_index": 0,
    "call_id": "call_001",
    "delta": "{\"location\": \"San\""
}
```