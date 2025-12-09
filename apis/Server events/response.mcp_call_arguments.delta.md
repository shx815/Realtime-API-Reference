## response.mcp_call_arguments.delta

Returned when MCP tool call arguments are updated during response generation.

- **delta** (string): The JSON-encoded arguments delta.

- **event_id** (string): The unique ID of the server event.

- **item_id** (string): The ID of the MCP tool call item.

- **obfuscation** (string): If present, indicates the delta text was obfuscated.

- **output_index** (integer): The index of the output item in the response.

- **response_id** (string): The ID of the response.

- **type** (string): The event type, must be response.mcp_call_arguments.delta.


### OBJECT response.mcp_call_arguments.delta
```json
{
    "event_id": "event_6201",
    "type": "response.mcp_call_arguments.delta",
    "response_id": "resp_001",
    "item_id": "mcp_call_001",
    "output_index": 0,
    "delta": "{\"partial\":true}"
}
```