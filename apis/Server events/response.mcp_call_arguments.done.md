## response.mcp_call_arguments.done

Returned when MCP tool call arguments are finalized during response generation.

- **arguments** (string): The final JSON-encoded arguments string.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the function call item.

- **output_index** (integer): The index of the output item in the response.

- **response_id** (string): The ID of the response.

- **type** (string): The event type, must be response.mcp_call_arguments.done.


### OBJECT response.mcp_call_arguments.done
```json
{
    "event_id": "event_6202",
    "type": "response.mcp_call_arguments.done",
    "response_id": "resp_001",
    "item_id": "mcp_call_001",
    "output_index": 0,
    "arguments": "{\"q\":\"docs\"}"
}
```